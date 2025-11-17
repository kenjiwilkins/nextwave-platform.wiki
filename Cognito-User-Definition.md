# Cognito User Pool 設計ドキュメント

## 目次
1. [システム要件の整理](#システム要件の整理)
2. [アーキテクチャ設計方針](#アーキテクチャ設計方針)
3. [User Pool設定](#user-pool設定)
4. [Lambda Triggers設計](#lambda-triggers設計)
5. [セキュリティ方針](#セキュリティ方針)

---

## システム要件の整理

### ユーザータイプの定義

#### タイプ1: スタッフ（Staff）- 非認証ユーザー
- 認証不要で出退勤記録
- 職員リストから自分を選択するだけ
- パスワード不要、共有デバイス使用
- DynamoDBの`staff`テーブルで管理
- **Cognitoには登録しない**

#### タイプ2: 管理者（Manager）- 認証必須ユーザー
- メール + パスワード認証
- 管理画面専用アクセス
- MFA推奨（オプション）
- ダッシュボード、スタッフ管理、レポート機能
- **Cognito User Poolで管理**

---

## アーキテクチャ設計方針

### データ管理の分離

```
┌─────────────────────────────┐
│   Frontend (Next.js)        │
│                             │
│  /staff  →  Public          │
│  /admin  →  Protected       │
└─────────────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│   API Gateway + Lambda      │
│                             │
│  Public API (No Auth)       │
│  Protected API (JWT Auth)   │
└─────────────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  DynamoDB                   │
│  - staff (非認証)           │
│  - timeclock                │
│  - managers (メタデータ)    │
└─────────────────────────────┘

┌─────────────────────────────┐
│  Cognito User Pool          │
│  (管理者のみ)               │
└─────────────────────────────┘
```

### API設計方針

**Public API（認証不要）:**
- `GET /v1/staff` - スタッフ一覧
- `POST /v1/clock-in` - 出勤打刻
- `POST /v1/clock-out` - 退勤打刻

**Protected API（JWT必須）:**
- `/v1/admin/*` - 全ての管理機能
- JWT AuthorizerでCognito検証

---

## User Pool設定

### 基本方針

```typescript
// sst.config.ts - 主要設定のみ
const userPool = new Cognito(stack, "UserPool", {
  login: ["email"],
  
  cdk: {
    userPool: {
      userPoolName: `${app.name}-${app.stage}-managers`,
      selfSignUpEnabled: false,  // 招待制
      accountRecovery: AccountRecovery.EMAIL_ONLY,
      
      // 標準属性
      standardAttributes: {
        email: { required: true, mutable: true },
        givenName: { required: true, mutable: true },
        familyName: { required: true, mutable: true },
      },
      
      // カスタム属性
      customAttributes: {
        role: new StringAttribute({
          minLen: 1,
          maxLen: 20,
          mutable: false,  // 作成後変更不可
        }),
      },
      
      // パスワードポリシー
      passwordPolicy: {
        minLength: 12,
        requireLowercase: true,
        requireUppercase: true,
        requireDigits: true,
        requireSymbols: true,
        tempPasswordValidity: Duration.days(7),
      },
      
      // MFA設定
      mfa: Mfa.OPTIONAL,
      mfaSecondFactor: {
        sms: false,  // コスト削減
        otp: true,   // TOTP（無料）
      },
      
      // Lambda Triggers
      lambdaTriggers: {
        preSignUp: preSignUpFunction,
        postConfirmation: postConfirmationFunction,
        preAuthentication: preAuthenticationFunction,
        postAuthentication: postAuthenticationFunction,
        preTokenGeneration: preTokenGenerationFunction,
      },
    },
  },
});
```

### ユーザー属性設計

#### 標準属性
| 属性 | 必須 | 変更可 | 用途 |
|------|------|--------|------|
| email | ✅ | ✅ | ログインID |
| given_name | ✅ | ✅ | 名 |
| family_name | ✅ | ✅ | 姓 |

#### カスタム属性
| 属性 | 必須 | 変更可 | 用途 |
|------|------|--------|------|
| custom:role | ✅ | ❌ | 固定値"manager" |
| custom:organizationId | ❌ | ❌ | 将来のマルチテナント対応 |

### パスワードポリシー

- **最小長**: 12文字
- **必須文字種**: 大文字、小文字、数字、記号
- **一時パスワード有効期限**: 7日間
- **例**: `MyP@ssw0rd2025!`

### MFA方針

- **設定**: Optional（ユーザーが任意で有効化）
- **SMS**: 無効（$0.05/SMS）
- **TOTP**: 有効（Google Authenticator等、無料）
- **推奨対象**: スーパー管理者は必須、一般管理者は推奨

---

## Lambda Triggers設計

### トリガーのライフサイクル

```
招待 → Pre Sign Up → Post Confirmation → Pre Auth → Post Auth → Pre Token
      (検証)       (初期化)           (状態確認)  (記録)     (JWT拡張)
```

### 実装するトリガーと役割

#### 1. Pre Sign Up（サインアップ前検証）

**目的**: 招待制の実装、不正サインアップをブロック

**処理内容**:
- 招待テーブルで招待済みメールか確認
- メールドメイン検証（許可リスト）
- 招待が未使用か確認
- 自動メール検証（`autoConfirmUser: true`）

**実装例**:
```typescript
export const handler: PreSignUpTriggerHandler = async (event) => {
  const email = event.request.userAttributes.email;
  
  // 招待チェック
  const invitation = await getInvitation(email);
  if (!invitation || invitation.used) {
    throw new Error("無効な招待です");
  }
  
  // 自動検証
  event.response.autoConfirmUser = true;
  event.response.autoVerifyEmail = true;
  
  return event;
};
```

#### 2. Post Confirmation（サインアップ完了後）

**目的**: 初期データ作成、招待消費、通知送信

**処理内容**:
- 管理者メタデータをDynamoDBに保存
- 招待を使用済みにマーク
- ウェルカムメール送信（SES）

**データ構造**:
```typescript
// DynamoDB: managers テーブル
{
  managerId: "cognito-sub-uuid",
  email: "manager@example.com",
  givenName: "太郎",
  familyName: "山田",
  role: "manager",
  createdAt: "2025-01-15T10:00:00Z",
  lastLoginAt: null,
  status: "active"
}
```

#### 3. Pre Authentication（認証前チェック）

**目的**: アカウント状態確認、ログイン制限

**処理内容**:
- DynamoDBから管理者ステータス取得
- `status: "inactive"`の場合はログイン拒否
- IPアドレス制限（オプション）

**実装例**:
```typescript
export const handler: PreAuthenticationTriggerHandler = async (event) => {
  const manager = await getManager(event.userName);
  
  if (manager.status !== "active") {
    throw new Error("アカウントが無効化されています");
  }
  
  return event;
};
```

#### 4. Post Authentication（認証後処理）

**目的**: ログイン記録、アナリティクス

**処理内容**:
- 最終ログイン時刻を更新
- ログイン履歴テーブルに記録（IP、User-Agent等）
- ログイン回数カウント

**データ構造**:
```typescript
// DynamoDB: login_history テーブル
{
  loginId: "manager-id#timestamp",
  managerId: "cognito-sub-uuid",
  timestamp: "2025-01-15T10:00:00Z",
  ipAddress: "192.168.1.1",
  userAgent: "Mozilla/5.0..."
}
```

#### 5. Pre Token Generation（トークン生成前）

**目的**: JWTにカスタムクレームを追加

**処理内容**:
- DynamoDBから管理者情報取得
- ロール、権限情報をJWTに埋め込み
- Lambda AuthorizerでJWT検証時に使用

**JWT拡張例**:
```typescript
export const handler: PreTokenGenerationTriggerHandler = async (event) => {
  const manager = await getManager(event.userName);
  
  event.response = {
    claimsOverrideDetails: {
      claimsToAddOrOverride: {
        role: manager.role,
        permissions: JSON.stringify([
          "staff:read",
          "staff:write",
          "timeclock:read",
          "timeclock:write",
          "reports:read",
        ]),
      },
    },
  };
  
  return event;
};
```

**結果のJWT**:
```json
{
  "sub": "abc-123-def-456",
  "email": "manager@example.com",
  "role": "manager",
  "permissions": "[\"staff:read\",\"staff:write\",...]",
  "exp": 1705315945
}
```

### DynamoDBテーブル設計

#### invitations テーブル
```typescript
{
  email: string (PK),
  inviteId: string,
  inviteToken: string,
  givenName: string,
  familyName: string,
  invitedBy: string,
  invitedAt: string,
  expiresAt: string,
  used: boolean,
  usedAt?: string,
  userId?: string
}
```

#### managers テーブル
```typescript
{
  managerId: string (PK), // Cognito Sub
  email: string,
  givenName: string,
  familyName: string,
  role: string,
  status: "active" | "inactive",
  createdAt: string,
  lastLoginAt?: string,
  loginCount: number
}
```

#### login_history テーブル
```typescript
{
  loginId: string (PK), // managerId#timestamp
  managerId: string,
  timestamp: string,
  ipAddress: string,
  userAgent: string
}
```

### SST設定

```typescript
// sst.config.ts
const preSignUpFunction = new Function(stack, "PreSignUp", {
  handler: "packages/functions/src/auth/pre-signup.handler",
  environment: {
    INVITATIONS_TABLE: invitationsTable.tableName,
  },
  permissions: [invitationsTable],
});

// 同様に他のトリガーも定義...

const userPool = new Cognito(stack, "UserPool", {
  cdk: {
    userPool: {
      lambdaTriggers: {
        preSignUp: preSignUpFunction,
        postConfirmation: postConfirmationFunction,
        preAuthentication: preAuthenticationFunction,
        postAuthentication: postAuthenticationFunction,
        preTokenGeneration: preTokenGenerationFunction,
      },
    },
  },
});
```

---

## セキュリティ方針

### 1. 認証フロー

**管理者招待制**:
- 自己サインアップ無効（`selfSignUpEnabled: false`）
- 既存管理者が招待メール送信
- 招待トークンでサインアップ可能
- Pre Sign Upトリガーで検証

**認証方法**:
- Email + Password
- Optional MFA (TOTP)
- パスワードリセット（メール検証コード）

### 2. トークン管理

**有効期限**:
- Access Token: 1時間
- ID Token: 1時間
- Refresh Token: 30日間

**セキュリティ**:
- トークン失効機能有効（`enableTokenRevocation: true`）
- ユーザー存在エラーの隠蔽（`preventUserExistenceErrors: true`）

### 3. アカウント保護

**Advanced Security Mode**:
- `ENFORCED`モード有効
- 異常なログイン試行を自動検知
- アカウント乗っ取り対策

**アカウントロックアウト**:
- 連続ログイン失敗で一時ロック
- Cognitoが自動管理

### 4. データ保護

**機密情報**:
- パスワードはCognito内でハッシュ化保存
- JWTトークンは署名付き（RS256）
- 環境変数でシークレット管理（SST Secret）

**HTTPS強制**:
- 全API通信はHTTPS必須
- API GatewayでHTTPSエンドポイント

### 5. 監査ログ

**記録対象**:
- ログイン成功/失敗（Post Authentication）
- アカウント作成（Post Confirmation）
- 招待発行（DynamoDB + CloudWatch Logs）

**保持期間**:
- CloudWatch Logs: 30日間（コスト削減）
- DynamoDBログイン履歴: 90日間（TTL設定）

### 6. スタッフデータ（非認証）

**考慮事項**:
- スタッフはCognitoに登録しない
- DynamoDBで`staffId`で管理
- Public APIは読み取り専用を推奨
- 管理APIでのみCRUD操作

**不正利用対策**:
- API Gateway WAFでレート制限
- CloudFrontでDDoS対策
- 管理APIはJWT Authorizer必須