### 1. ランディングページ認証フロー

```mermaid
sequenceDiagram
    participant Staff as スタッフ
    participant Frontend as フロントエンド
    participant API as Express API
    participant DB as MongoDB

    Staff->>Frontend: アプリにアクセス
    Frontend->>Staff: ランディングページ表示
    Staff->>Frontend: パスワード入力
    Frontend->>API: POST /api/landingPage{password: "xxx"}
    API->>API: hashPassword(password)
    API->>DB: findOne({password: hash})
    DB-->>API: LandingPageDoc or null
    
    alt ドキュメント存在
        API-->>Frontend: LandingPageDoc
        Frontend->>Staff: メイン画面へ遷移
    else ドキュメント不存在
        API-->>Frontend: null
        Frontend->>Staff: エラー表示
    end
```

**エンドポイント**: `POST /api/landingPage`

**実装**:
```typescript
app.post('/api/landingPage', async (req, res) => {
  await models.landingModel
    .findOne({password: hashPassword(req.body.password)})
    .then(doc => {
      return res.send(doc)  // doc が null なら認証失敗
    })
})
```

**特徴**:
- ✅ シンプル
- ❌ セッション不使用
- ❌ エラーメッセージ不明確
- ❌ ブルートフォース攻撃対策なし

---

### 2. 管理者ログインフロー

```mermaid
sequenceDiagram
    participant Admin as 管理者
    participant Frontend as フロントエンド
    participant API as Express API
    participant Passport as Passport.js
    participant Session as Express Session
    participant DB as MongoDB

    Admin->>Frontend: ログイン画面でID/パスワード入力
    Frontend->>API: POST /api/auth{id: "xxx", password: "yyy"}
    API->>Passport: authenticate('id+password')
    
    Passport->>DB: findById(id)
    DB-->>Passport: UserDoc or null
    
    alt ユーザー存在 & パスワード一致
        Passport->>Passport: passwordIsMatched(dbPassword, userPassword)
        Passport-->>API: done(null, user)
        API->>Session: serializeUser(user)
        Session->>Session: session.passport = {user}
        API-->>Frontend: 201 {message, user, auth: true}
        Frontend->>Admin: 管理画面へ遷移
    else 認証失敗
        Passport-->>API: done(null, false)
        API-->>Frontend: 401 {failureMessage}
        Frontend->>Admin: エラー表示
    end
```

**エンドポイント**: `POST /api/auth`

**Passport Strategy実装**:
```typescript
passport.use('id+password', new Strategy({
  usernameField: 'id',      // リクエストボディの 'id' フィールド
  passwordField: 'password'  // リクエストボディの 'password' フィールド
}, async (id, password, done) => {
  try {
    await models.userModel.findById(id).then(doc => {
      // ユーザー不存在
      if (!doc) {
        return done(null, false)
      }
      
      // パスワード不一致
      if (!passwordIsMatched(doc.password, password)) {
        return done(null, false)
      }
      
      // 認証成功
      return done(null, doc)
    }).catch(err => {
      if (err) {
        return done(err)
      }
    })
  } catch (error) {
    done(error)
  }
}))
```

**ルートハンドラ**:
```typescript
app.post('/api/auth', 
  passport.authenticate('id+password', {
    failureMessage: "auth failed"
  }),
  (req, res) => {
    res.status(201).send({
      message: "auth success", 
      user: req.user, 
      auth: true
    })
  }
)
```

---

### 3. セッション管理

#### セッション設定

```typescript
const baseCookieOptions = {
  name: "wagaya-session",
  secret: "Asuka is the most beautiful woman in the world",  // ⚠️ ハードコード
  httpOnly: false,  // ⚠️ XSS脆弱性
  signed: true
}

app.use(session({
  ...baseCookieOptions,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: false,     // ⚠️ HTTPS必須にすべき
    maxAge: 300000     // 5分 = 300,000ms
  }
}))
```

#### セッションシリアライゼーション

```typescript
// ユーザーオブジェクトをセッションに保存
passport.serializeUser((user, done) => {
  done(null, user)  // user全体を保存 (⚠️ 本来はIDのみ推奨)
})

// セッションからユーザーオブジェクトを復元
passport.deserializeUser(async (id, done) => {
  try {
    await models.userModel.findById(id).then(user => {
      done(null, user)
    })
  } catch (error) {
    console.log(error)
  }
})
```

**⚠️ 問題点**:
- `serializeUser` でユーザーオブジェクト全体を保存
- 本来は `done(null, user.id)` でIDのみ保存すべき
- セッションサイズが大きくなる

---

### 4. 認証状態確認フロー

```mermaid
sequenceDiagram
    participant Client as クライアント
    participant API as Express API
    participant Session as Express Session

    Client->>API: GET /api/auth(Cookie: wagaya-session)
    API->>Session: req.isAuthenticated()
    
    alt セッション有効
        Session-->>API: true
        API-->>Client: 200 {message: "logged in", auth: true}
    else セッション無効/期限切れ
        Session-->>API: false
        API-->>Client: 200 {message: "not logged in", auth: false}
    end
```

**エンドポイント**: `GET /api/auth`

**実装**:
```typescript
app.get('/api/auth', (req, res) => {
  if (!req.isAuthenticated()) {
    res.status(200).send({
      message: "not logged in", 
      auth: false
    })
  } else {
    res.status(200).send({
      message: "logged in", 
      auth: true
    })
  }
})
```

**`req.isAuthenticated()`**:
- Passport.jsが提供するヘルパーメソッド
- セッションに `req.session.passport.user` が存在するかチェック

---

### 5. ログアウトフロー

```mermaid
sequenceDiagram
    participant Admin as 管理者
    participant Frontend as フロントエンド
    participant API as Express API
    participant Session as Express Session

    Admin->>Frontend: ログアウトボタンクリック
    Frontend->>API: GET /api/auth/logout(Cookie: wagaya-session)
    API->>Session: req.session.passport = undefined
    API-->>Frontend: 200 {message: "logged out", auth: false}
    Frontend->>Admin: ログイン画面へ遷移
```

**エンドポイント**: `GET /api/auth/logout`

**実装**:
```typescript
app.get('/api/auth/logout', async (req, res) => {
  // @ts-ignore
  req.session.passport = undefined

  res.status(200).send({
    message: "logged out", 
    auth: false, 
    user: req.user
  })
})
```

**⚠️ 問題点**:
- `req.logout()` (Passport.jsの標準メソッド) を使用していない
- 手動でセッションをクリア (不安定な可能性)
- TypeScriptの型エラーを無視 (`@ts-ignore`)

**正しい実装**:
```typescript
app.get('/api/auth/logout', (req, res) => {
  req.logout((err) => {
    if (err) {
      return res.status(500).send({message: "logout failed"})
    }
    res.status(200).send({
      message: "logged out", 
      auth: false
    })
  })
})
```

---

### 6. 保護されたエンドポイントのアクセス制御

```mermaid
sequenceDiagram
    participant Client as クライアント
    participant API as Express API
    participant Handler as Route Handler

    Client->>API: POST /api/manage/*(Cookie: wagaya-session)
    API->>Handler: リクエスト処理
    
    Handler->>Handler: if (!req.user)
    
    alt 認証なし
        Handler-->>Client: 401 {message: "not logged in or expired", auth: false}
    else 認証あり
        Handler->>Handler: ビジネスロジック実行
        Handler-->>Client: 200/201 {success response}
    end
```

**実装パターン**:
```typescript
app.post('/api/manage/approve/:shiftId', async (req, res) => {
  // 認証チェック
  if (!req.user) {
    res.status(401).send({
      message: "not logged in or expired", 
      auth: false
    })
    return
  }
  
  // ビジネスロジック
  await models.shiftModel
    .findByIdAndUpdate(req.params.shiftId, {approved: true}, {new: true})
    .exec()
    .then(shift => {
      res.status(200).send({
        message: "shift has been approved", 
        shift
      })
    })
})
```

**`req.user` の由来**:
- Passport.jsが自動的に設定
- `deserializeUser` で復元されたユーザーオブジェクト
- セッションが有効な場合のみ存在

---

## 🔓 認証なしエンドポイント (セキュリティ課題)

### スタッフ操作エンドポイント

以下のエンドポイントは**認証なし**で利用可能:

#### 1. シフト開始
```typescript
POST /api/startShift/:id
```
- 任意のユーザーIDでシフト開始可能
- なりすまし可能

#### 2. シフト終了
```typescript
POST /api/finishShift/:shiftId
```
- 任意のシフトIDでシフト終了可能
- 他人のシフトを終了可能

#### 3. ユーザー一覧取得
```typescript
GET /api/users/all
```
- 全ユーザー情報が取得可能
- プライバシー侵害リスク

#### 4. ユーザーシフト取得
```typescript
GET /api/users/shift/:id
```
- 任意のユーザーのシフト情報取得可能
- データ漏洩リスク

### 影響度

| エンドポイント | 影響度 | リスク |
|-------------|--------|--------|
| `/api/startShift/:id` | 🔴 高 | なりすまし、不正なシフト操作 |
| `/api/finishShift/:shiftId` | 🔴 高 | 他人のシフト改ざん |
| `/api/users/all` | 🟠 中 | 個人情報漏洩 |
| `/api/users/shift/:id` | 🟠 中 | プライバシー侵害 |
| `/api/landingPage` | 🟡 低 | ブルートフォース攻撃 |

---

## 🚀 AWS Cognitoへの移行計画

### 現行システムの課題

1. **パスワードハッシュ化**
   - SHA-512単体 → bcrypt/argon2相当 (Cognito)
   - ソルトなし → ソルト自動生成 (Cognito)

2. **セッション管理**
   - Cookie-based → JWT-based
   - 5分のタイムアウト → 柔軟な設定 (Access Token + Refresh Token)
   - サーバー側セッション → ステートレス

3. **認証レベル**
   - 2段階認証 (Landing + Admin) → 1段階 (Cognito)
   - スタッフ認証なし → Cognito User Pools

4. **セキュリティ**
   - ハードコードされたシークレット → AWS Secrets Manager
   - HTTPS未強制 → Cognito強制HTTPS
   - XSS脆弱性 → HttpOnly Cookie / Authorization Header

---

### 移行後のアーキテクチャ

```mermaid
flowchart TD
    A[クライアント] -->|1. ログイン| B[Cognito]
    B -->|2. JWT発行| A
    A -->|3. API呼び出しAuthorization: Bearer token| C[API Gateway]
    C -->|4. JWT検証| D[Lambda Authorizer]
    D -->|5. 認可| E[Lambda Function]
    E -->|6. データ操作| F[DynamoDB]
    E -->|7. レスポンス| A
```

### Cognito User Pool設計

#### ユーザー属性
```typescript
{
  // 標準属性
  sub: string,              // UUID (Cognito自動生成)
  email: string,            // メールアドレス (必須)
  email_verified: boolean,
  
  // カスタム属性
  "custom:firstName": string,     // 名前
  "custom:isManager": boolean,    // 管理者フラグ
  "custom:priority": number,      // 表示順序
  "custom:isWorking": boolean     // 勤務中フラグ
}
```

#### パスワードポリシー
```typescript
{
  minimumLength: 8,
  requireLowercase: true,
  requireUppercase: true,
  requireNumbers: true,
  requireSymbols: true,
  temporaryPasswordValidityDays: 7
}
```

#### トークン設定
```typescript
{
  accessTokenValidity: 1,      // 1時間
  idTokenValidity: 1,          // 1時間
  refreshTokenValidity: 30,    // 30日
  tokenValidityUnits: {
    accessToken: "hours",
    idToken: "hours",
    refreshToken: "days"
  }
}
```

---

### Lambda Authorizer実装

```typescript
import { APIGatewayTokenAuthorizerEvent } from 'aws-lambda';
import { CognitoJwtVerifier } from 'aws-jwt-verify';

const verifier = CognitoJwtVerifier.create({
  userPoolId: process.env.USER_POOL_ID!,
  tokenUse: 'access',
  clientId: process.env.CLIENT_ID!
});

export const handler = async (event: APIGatewayTokenAuthorizerEvent) => {
  try {
    // JWT検証
    const token = event.authorizationToken.replace('Bearer ', '');
    const payload = await verifier.verify(token);
    
    // ポリシー生成
    return {
      principalId: payload.sub,
      policyDocument: {
        Version: '2012-10-17',
        Statement: [{
          Action: 'execute-api:Invoke',
          Effect: 'Allow',
          Resource: event.methodArn
        }]
      },
      context: {
        userId: payload.sub,
        email: payload.email,
        isManager: payload['custom:isManager']
      }
    };
  } catch (error) {
    throw new Error('Unauthorized');
  }
};
```

---

### 移行ステップ

#### Phase 1: Cognito User Pool作成
```typescript
// SST v3
new Cognito(stack, "Auth", {
  login: ["email"],
  cdk: {
    userPool: {
      passwordPolicy: {
        minLength: 8,
        requireLowercase: true,
        requireUppercase: true,
        requireDigits: true,
        requireSymbols: true
      },
      accountRecovery: AccountRecovery.EMAIL_ONLY
    }
  }
});
```

#### Phase 2: 既存ユーザーの移行

**オプションA: Migration Lambda**
```typescript
// Cognito User Migration Trigger
export const handler = async (event: any) => {
  if (event.triggerSource === "UserMigration_Authentication") {
    // 既存DBでユーザー確認
    const user = await getUserFromMongoDB(event.userName);
    
    if (user && verifyPassword(event.request.password, user.password)) {
      return {
        ...event,
        response: {
          userAttributes: {
            email: event.userName,
            email_verified: "true",
            "custom:firstName": user.firstName,
            "custom:isManager": user.isManager.toString()
          },
          finalUserStatus: "CONFIRMED",
          messageAction: "SUPPRESS"
        }
      };
    }
  }
  throw new Error("Bad credentials");
};
```

**オプションB: 一括インポート**
```bash
# CSVファイル作成
aws cognito-idp create-user-import-job \
  --user-pool-id us-east-1_xxx \
  --job-name InitialImport \
  --cloud-watch-logs-role-arn arn:aws:iam::xxx
```

#### Phase 3: フロントエンド統合

```typescript
// AWS Amplify統合
import { Amplify } from 'aws-amplify';
import { signIn, signOut, getCurrentUser } from 'aws-amplify/auth';

Amplify.configure({
  Auth: {
    Cognito: {
      userPoolId: process.env.NEXT_PUBLIC_USER_POOL_ID!,
      userPoolClientId: process.env.NEXT_PUBLIC_CLIENT_ID!,
      region: 'ap-northeast-1'
    }
  }
});

// ログイン
async function handleLogin(email: string, password: string) {
  try {
    const { isSignedIn } = await signIn({ 
      username: email, 
      password 
    });
    return isSignedIn;
  } catch (error) {
    console.error('Login error:', error);
    throw error;
  }
}

// API呼び出し
async function callAPI(endpoint: string) {
  const session = await fetchAuthSession();
  const token = session.tokens?.idToken?.toString();
  
  const response = await fetch(`${API_URL}${endpoint}`, {
    headers: {
      'Authorization': `Bearer ${token}`
    }
  });
  
  return response.json();
}
```