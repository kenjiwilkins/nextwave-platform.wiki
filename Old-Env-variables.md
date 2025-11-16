# 環境変数・設定項目チェックリスト

## ドキュメント概要

このドキュメントは、レガシーシステム（React + Express + MongoDB）と新システム（Next.js + Lambda + DynamoDB）の環境変数・設定項目を整理し、移行時の設定漏れを防ぐためのチェックリストです。

---

## 目次

1. [旧システム（Legacy）環境変数](#旧システムlegacy環境変数)
2. [新システム（Next.js + AWS Serverless）環境変数](#新システムnextjs--aws-serverless環境変数)
3. [環境別設定マトリックス](#環境別設定マトリックス)
4. [移行マッピング](#移行マッピング)
5. [設定ファイルテンプレート](#設定ファイルテンプレート)

---

## 旧システム（Legacy）環境変数

### サーバーサイド（Express.js on Heroku）

#### 必須環境変数

| 変数名 | 説明 | 値の例 | 用途 |
|-------|------|--------|------|
| `NODE_ENV` | 実行環境 | `development`, `test`, `production` | 環境分岐、CORS設定、MongoDB接続先 |
| `PORT` | サーバーポート | `5000` (開発), Heroku自動設定 (本番) | Expressサーバーのリスニングポート |
| `MONGODB_URI` | MongoDB接続文字列 | `mongodb+srv://user:pass@cluster.mongodb.net/dbname` | データベース接続 |

#### セッション・Cookie設定

| 設定項目 | 値 | 説明 |
|---------|-----|------|
| Cookie Name | `wagaya-session` | セッションCookie名 |
| Cookie Secret | `Asuka is the most beautiful woman...` | Cookie署名用シークレット（ハードコード） |
| Cookie HttpOnly | `false` | JavaScriptからのアクセス可否 |
| Cookie Secure | `false` | HTTPS必須設定（開発環境を考慮） |
| Cookie MaxAge | `300000` (5分) | セッション有効期限 |
| Session Resave | `false` | セッション再保存設定 |
| Session SaveUninitialized | `false` | 未初期化セッション保存 |

#### MongoDB接続設定（環境別）

```typescript
// Development/Test環境
mongodb+srv://development:jGOnjNvjpMhxWcnI@domo.djl3v.mongodb.net/test-for-wagaya-shift-app?retryWrites=true&w=majority

// Production環境
mongodb+srv://development:jGOnjNvjpMhxWcnI@domo.djl3v.mongodb.net/development?retryWrites=true&w=majority
```

**⚠️ セキュリティ警告**: 認証情報がハードコードされています（移行時に修正必要）

#### CORS設定

| 環境 | Origin | Credentials |
|------|--------|-------------|
| Development/Test | `http://localhost:3000` | `true` |
| Production | `https://wagaya-staff.herokuapp.com` | `true` |

### クライアントサイド（React on Heroku）

#### ビルド時環境変数

| 変数名 | 説明 | 値の例 | 用途 |
|-------|------|--------|------|
| `NODE_ENV` | 実行環境 | `development`, `production` | API URL切り替え |
| `REACT_APP_API_URL` | API ベースURL | `http://localhost:5000` (開発), `https://wagaya-staff.herokuapp.com` (本番) | axios呼び出しのベースURL |

#### 動的API URL設定

```javascript
// client/src/helper/utils.js
export function URL() {
  return process.env.NODE_ENV === "development" 
    ? "http://localhost:5000" 
    : "https://wagaya-staff.herokuapp.com"
}
```

### Heroku設定

| 設定項目 | 説明 | 設定方法 |
|---------|------|---------|
| Config Vars | 環境変数 | Heroku Dashboard または CLI |
| Buildpacks | ビルドパック | `heroku/nodejs` |
| Dynos | プロセスタイプ | `web: node dist/server.js` |

---

## 新システム（Next.js + AWS Serverless）環境変数

### 環境の種類

新システムでは **Beta** と **Production** の2環境を運用します。

### フロントエンド（Next.js on Vercel）

#### 環境変数（.env.local / Vercel環境変数）

| 変数名 | 説明 | 値の例 | 用途 | 公開 |
|-------|------|--------|------|------|
| `NEXT_PUBLIC_API_URL` | API Gateway URL | `https://api-beta.yourdomain.com` (Beta)<br>`https://api.yourdomain.com` (Production) | APIクライアントのベースURL | ✅ 公開 |
| `NEXT_PUBLIC_AWS_REGION` | AWSリージョン | `ap-northeast-1` | Cognito等のリージョン指定 | ✅ 公開 |
| `NEXT_PUBLIC_USER_POOL_ID` | Cognito User Pool ID | `ap-northeast-1_aBcDeFgHi` | Cognito認証 | ✅ 公開 |
| `NEXT_PUBLIC_USER_POOL_WEB_CLIENT_ID` | Cognito App Client ID | `1a2b3c4d5e6f7g8h9i0j` | Cognito認証 | ✅ 公開 |
| `NEXT_PUBLIC_IDENTITY_POOL_ID` | Cognito Identity Pool ID | `ap-northeast-1:12345678-abcd-1234-abcd-123456789012` | AWS認証情報取得 | ✅ 公開 |
| `NEXT_PUBLIC_STAGE` | デプロイステージ | `beta`, `production` | 環境判定 | ✅ 公開 |
| `NEXT_PUBLIC_APP_VERSION` | アプリバージョン | `1.0.0` | バージョン表示 | ✅ 公開 |

**注意**: `NEXT_PUBLIC_` プレフィックスは、クライアントサイドで利用可能にするために必須です。

#### Amplify設定（aws-exports.js）

```typescript
// lib/aws-config.ts
export const awsConfig = {
  Auth: {
    Cognito: {
      userPoolId: process.env.NEXT_PUBLIC_USER_POOL_ID!,
      userPoolClientId: process.env.NEXT_PUBLIC_USER_POOL_WEB_CLIENT_ID!,
      identityPoolId: process.env.NEXT_PUBLIC_IDENTITY_POOL_ID!,
    }
  }
};
```

### バックエンド（Lambda Functions + API Gateway）

#### Lambda環境変数

| 変数名 | 説明 | 値の例 | 用途 | 設定方法 |
|-------|------|--------|------|---------|
| `DYNAMODB_TABLE_NAME` | DynamoDBテーブル名 | `nextwave-platform-beta-main`<br>`nextwave-platform-production-main` | データベースアクセス | SST自動設定 |
| `AWS_REGION` | AWSリージョン | `ap-northeast-1` | AWS SDK設定 | SST自動設定 |
| `STAGE` | デプロイステージ | `beta`, `production` | 環境分岐 | SST自動設定 |
| `USER_POOL_ID` | Cognito User Pool ID | `ap-northeast-1_aBcDeFgHi` | JWT検証 | SST設定 |
| `JWT_ISSUER` | JWT発行者 | `https://cognito-idp.ap-northeast-1.amazonaws.com/ap-northeast-1_aBcDeFgHi` | JWT検証 | SST設定 |
| `CORS_ORIGINS` | CORS許可オリジン | `https://beta.yourdomain.com,https://yourdomain.com` | CORS設定 | SST設定 |
| `LOG_LEVEL` | ログレベル | `info`, `debug`, `error` | CloudWatch Logsレベル | SST設定 |

#### SST Secret（機密情報）

| 変数名 | 説明 | 値の例 | 用途 | 設定方法 |
|-------|------|--------|------|---------|
| `LANDING_PASSWORD_HASH` | ランディングパスワードハッシュ | `$2b$10$...` | ランディング認証 | `sst secret set` |
| `ADMIN_MASTER_PASSWORD` | 管理者マスターパスワード | `SecurePassword123!` | 緊急アクセス用（オプション） | `sst secret set` |
| `SENTRY_DSN` | Sentry DSN | `https://xxx@sentry.io/yyy` | エラートラッキング | `sst secret set` |

**SST Secret設定コマンド例:**
```bash
# Beta環境
sst secret set LANDING_PASSWORD_HASH  --stage beta

# Production環境
sst secret set LANDING_PASSWORD_HASH  --stage production
```

### Infrastructure（SST v3）

#### sst.config.ts 環境別設定

```typescript
// sst.config.ts
export default $config({
  app(input) {
    return {
      name: "nextwave-platform",
      region: "ap-northeast-1",
      profile: input.stage === "production" ? "production" : "default",
    };
  },
  async run() {
    const stage = $app.stage;
    
    // 環境別パラメータ
    const config = {
      beta: {
        domain: "beta.yourdomain.com",
        apiDomain: "api-beta.yourdomain.com",
        allowedOrigins: ["https://beta.yourdomain.com"],
      },
      production: {
        domain: "yourdomain.com",
        apiDomain: "api.yourdomain.com",
        allowedOrigins: ["https://yourdomain.com"],
      },
    }[stage];
    
    // リソース定義...
  },
});
```

### Vercel設定

#### プロジェクト環境変数

Vercel Dashboardで以下を設定：

| 環境 | 変数名 | 値 |
|------|--------|-----|
| Preview (Beta) | `NEXT_PUBLIC_API_URL` | `https://api-beta.yourdomain.com` |
| Preview (Beta) | `NEXT_PUBLIC_STAGE` | `beta` |
| Production | `NEXT_PUBLIC_API_URL` | `https://api.yourdomain.com` |
| Production | `NEXT_PUBLIC_STAGE` | `production` |

#### ビルドコマンド

```bash
# package.json
{
  "scripts": {
    "build": "next build",
    "build:beta": "NEXT_PUBLIC_STAGE=beta next build",
    "build:production": "NEXT_PUBLIC_STAGE=production next build"
  }
}
```

---

## 環境別設定マトリックス

### Beta環境

| コンポーネント | 設定項目 | 値 |
|--------------|---------|-----|
| **Frontend (Vercel)** | URL | `https://beta.yourdomain.com` |
| | API URL | `https://api-beta.yourdomain.com` |
| | Cognito User Pool | `nextwave-beta-userpool` |
| **Backend (Lambda)** | DynamoDB Table | `nextwave-platform-beta-main` |
| | API Gateway | `https://api-beta.yourdomain.com` |
| | CloudWatch Log Group | `/aws/lambda/nextwave-platform-beta-*` |
| **Database** | Table Prefix | `nextwave-platform-beta-` |
| | Billing Mode | On-Demand |

### Production環境

| コンポーネント | 設定項目 | 値 |
|--------------|---------|-----|
| **Frontend (Vercel)** | URL | `https://yourdomain.com` |
| | API URL | `https://api.yourdomain.com` |
| | Cognito User Pool | `nextwave-production-userpool` |
| **Backend (Lambda)** | DynamoDB Table | `nextwave-platform-production-main` |
| | API Gateway | `https://api.yourdomain.com` |
| | CloudWatch Log Group | `/aws/lambda/nextwave-platform-production-*` |
| **Database** | Table Prefix | `nextwave-platform-production-` |
| | Billing Mode | On-Demand |

---

## 移行マッピング

### 認証関連

| 旧システム | 新システム | 変換 |
|----------|----------|------|
| Cookie Secret (ハードコード) | Cognito User Pool | Cognitoで管理 |
| Session Cookie | JWT Token (ID Token) | Cookie → Authorization Header |
| MongoDB User Password | Cognito User Password | bcrypt → Cognito Password |
| Landing Password (MongoDB) | SST Secret | `LANDING_PASSWORD_HASH` |

### データベース接続

| 旧システム | 新システム | 変換 |
|----------|----------|------|
| `MONGODB_URI` | `DYNAMODB_TABLE_NAME` | MongoDB接続文字列 → テーブル名 |
| MongoDB Database名 | Table Prefix | `development` → `nextwave-platform-{stage}-` |
| MongoDB認証情報 | IAM Role | ハードコード → Lambda実行ロール |

### API URL

| 旧システム | 新システム | 変換 |
|----------|----------|------|
| `http://localhost:5000` | `http://localhost:3000/api` | 開発環境: Express → Next.js API Routes |
| `https://wagaya-staff.herokuapp.com` | `https://api.yourdomain.com` | 本番環境: Heroku → API Gateway |

### CORS設定

| 旧システム | 新システム | 変換 |
|----------|----------|------|
| `http://localhost:3000` | Next.js Same-Origin | 開発環境: 不要（同一オリジン） |
| `https://wagaya-staff.herokuapp.com` | Lambda環境変数 | `CORS_ORIGINS` で管理 |

---

## 設定ファイルテンプレート

### 1. Next.js .env.local (開発環境)

```bash
# .env.local
# API Gateway URL
NEXT_PUBLIC_API_URL=http://localhost:3000/api

# AWS設定
NEXT_PUBLIC_AWS_REGION=ap-northeast-1
NEXT_PUBLIC_USER_POOL_ID=ap-northeast-1_XXXXXXXXX
NEXT_PUBLIC_USER_POOL_WEB_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxx
NEXT_PUBLIC_IDENTITY_POOL_ID=ap-northeast-1:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# ステージ
NEXT_PUBLIC_STAGE=development

# アプリバージョン
NEXT_PUBLIC_APP_VERSION=1.0.0
```

### 2. Vercel環境変数（Beta環境）

```bash
# Vercel Dashboard > Settings > Environment Variables

# Preview環境（Beta）
NEXT_PUBLIC_API_URL=https://api-beta.yourdomain.com
NEXT_PUBLIC_AWS_REGION=ap-northeast-1
NEXT_PUBLIC_USER_POOL_ID=ap-northeast-1_BETA12345
NEXT_PUBLIC_USER_POOL_WEB_CLIENT_ID=betaclientid123456789
NEXT_PUBLIC_IDENTITY_POOL_ID=ap-northeast-1:beta-1234-5678-90ab-cdef
NEXT_PUBLIC_STAGE=beta
```

### 3. Vercel環境変数（Production環境）

```bash
# Vercel Dashboard > Settings > Environment Variables

# Production環境
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
NEXT_PUBLIC_AWS_REGION=ap-northeast-1
NEXT_PUBLIC_USER_POOL_ID=ap-northeast-1_PROD12345
NEXT_PUBLIC_USER_POOL_WEB_CLIENT_ID=prodclientid123456789
NEXT_PUBLIC_IDENTITY_POOL_ID=ap-northeast-1:prod-1234-5678-90ab-cdef
NEXT_PUBLIC_STAGE=production
```

### 4. SST Secrets設定スクリプト

```bash
#!/bin/bash
# scripts/setup-secrets.sh

STAGE=${1:-beta}

echo "Setting up secrets for stage: $STAGE"

# ランディングパスワードハッシュ
sst secret set LANDING_PASSWORD_HASH "" --stage $STAGE

# Sentry DSN（オプション）
sst secret set SENTRY_DSN "https://xxx@sentry.io/yyy" --stage $STAGE

echo "Secrets configured for $STAGE"
```

**使用方法:**
```bash
chmod +x scripts/setup-secrets.sh
./scripts/setup-secrets.sh beta
./scripts/setup-secrets.sh production
```

### 5. Lambda環境変数（SST自動設定）

```typescript
// infra/functions.ts
export function createApiFunction(name: string) {
  return new sst.aws.Function(`${name}Function`, {
    handler: `packages/functions/src/${name}.handler`,
    environment: {
      DYNAMODB_TABLE_NAME: table.name,
      STAGE: $app.stage,
      USER_POOL_ID: userPool.id,
      CORS_ORIGINS: config.allowedOrigins.join(","),
      LOG_LEVEL: $app.stage === "production" ? "info" : "debug",
    },
    link: [table, userPool],
  });
}
```

### 6. GitHub Actions環境変数

```yaml
# .github/workflows/deploy-beta.yml
env:
  AWS_REGION: ap-northeast-1
  STAGE: beta
  NODE_VERSION: 20

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Beta
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          pnpm run deploy:beta
```

**GitHub Secrets設定:**
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `SENTRY_AUTH_TOKEN`（オプション）

---

## チェックリスト

### Phase 1: 開発環境セットアップ

- [ ] ローカル `.env.local` 作成
- [ ] AWS認証情報設定（`~/.aws/credentials`）
- [ ] SST v3 インストール
- [ ] Cognito User Pool作成（開発用）

### Phase 2: Beta環境構築

#### バックエンド
- [ ] SST Secrets設定（Beta）
  - [ ] `LANDING_PASSWORD_HASH`
  - [ ] `SENTRY_DSN`（オプション）
- [ ] `sst deploy --stage beta` 実行
- [ ] API Gateway URL確認
- [ ] DynamoDBテーブル確認
- [ ] CloudWatch Logs確認

#### フロントエンド
- [ ] Vercel プロジェクト作成
- [ ] Vercel環境変数設定（Beta）
  - [ ] `NEXT_PUBLIC_API_URL`
  - [ ] `NEXT_PUBLIC_USER_POOL_ID`
  - [ ] `NEXT_PUBLIC_USER_POOL_WEB_CLIENT_ID`
  - [ ] `NEXT_PUBLIC_IDENTITY_POOL_ID`
  - [ ] `NEXT_PUBLIC_STAGE=beta`
- [ ] カスタムドメイン設定（`beta.yourdomain.com`）
- [ ] デプロイ実行・確認

### Phase 3: Production環境構築

#### バックエンド
- [ ] SST Secrets設定（Production）
  - [ ] `LANDING_PASSWORD_HASH`
  - [ ] `SENTRY_DSN`（オプション）
- [ ] `sst deploy --stage production` 実行
- [ ] API Gateway URL確認
- [ ] DynamoDBテーブル確認
- [ ] CloudWatch Logs確認
- [ ] Lambda Aliasesの設定（オプション）

#### フロントエンド
- [ ] Vercel環境変数設定（Production）
  - [ ] `NEXT_PUBLIC_API_URL`
  - [ ] `NEXT_PUBLIC_USER_POOL_ID`
  - [ ] `NEXT_PUBLIC_USER_POOL_WEB_CLIENT_ID`
  - [ ] `NEXT_PUBLIC_IDENTITY_POOL_ID`
  - [ ] `NEXT_PUBLIC_STAGE=production`
- [ ] カスタムドメイン設定（`yourdomain.com`）
- [ ] プロダクションデプロイ実行
- [ ] 本番動作確認

### Phase 4: CI/CD設定

- [ ] GitHub Secrets設定
  - [ ] `AWS_ACCESS_KEY_ID`
  - [ ] `AWS_SECRET_ACCESS_KEY`
- [ ] Beta環境CI/CD（`.github/workflows/deploy-beta.yml`）
- [ ] Production環境CI/CD（`.github/workflows/deploy-production.yml`）
- [ ] デプロイ通知設定（Slack等、オプション）

---

## セキュリティベストプラクティス

### 機密情報の管理

1. **絶対にGitにコミットしない**
   - `.env.local`
   - `.env.production`
   - AWS認証情報
   - パスワードハッシュ

2. **SST Secretsを使用**
   ```bash
   # ❌ 悪い例
   LANDING_PASSWORD="password123"
   
   # ✅ 良い例
   sst secret set LANDING_PASSWORD_HASH "bcrypt-hash"
   ```

3. **環境変数の階層化**
   - **Public**: `NEXT_PUBLIC_*`（クライアントに公開OK）
   - **Server-only**: Lambda環境変数
   - **Secret**: SST Secrets

4. **IAM権限の最小化**
   - Lambda実行ロールは必要最小限
   - DynamoDB: 特定テーブルのみアクセス許可

### 環境分離

1. **AWS Account分離（推奨）**
   - Beta: 開発用AWSアカウント
   - Production: 本番用AWSアカウント

2. **最低限の分離（低予算）**
   - Beta/Production: 同一アカウント、異なるステージ
   - リソース名にステージプレフィックス

---

## トラブルシューティング

### よくある問題

#### 1. CORS エラー

**症状**: `Access-Control-Allow-Origin` エラー

**解決策**:
```typescript
// Lambda環境変数確認
CORS_ORIGINS=https://beta.yourdomain.com,https://yourdomain.com

// API Gatewayレスポンスヘッダー確認
{
  "Access-Control-Allow-Origin": "https://beta.yourdomain.com",
  "Access-Control-Allow-Credentials": "true"
}
```

#### 2. Cognito認証エラー

**症状**: `UserNotFoundException` or `NotAuthorizedException`

**解決策**:
```bash
# User Pool ID確認
aws cognito-idp describe-user-pool --user-pool-id 

# App Client ID確認
aws cognito-idp describe-user-pool-client \
  --user-pool-id  \
  --client-id 
```

#### 3. DynamoDB アクセスエラー

**症状**: `AccessDeniedException`

**解決策**:
```typescript
// Lambda実行ロールにDynamoDB権限追加
{
  "Effect": "Allow",
  "Action": [
    "dynamodb:GetItem",
    "dynamodb:PutItem",
    "dynamodb:UpdateItem",
    "dynamodb:DeleteItem",
    "dynamodb:Query",
    "dynamodb:Scan"
  ],
  "Resource": "arn:aws:dynamodb:ap-northeast-1:*:table/nextwave-platform-*"
}
```

#### 4. 環境変数が反映されない

**症状**: `process.env.NEXT_PUBLIC_API_URL` が `undefined`

**解決策**:
```bash
# 1. Vercel Dashboard確認
# 2. ビルド環境変数確認
# 3. 再デプロイ

# Next.js: NEXT_PUBLIC_ プレフィックス必須
NEXT_PUBLIC_API_URL=... # ✅ OK
API_URL=...              # ❌ クライアントで使用不可
```

---

## まとめ

### 主要な変更点

1. **認証**: Cookie-based Session → JWT Token (Cognito)
2. **データベース**: MongoDB URI → DynamoDB Table Name + IAM
3. **シークレット**: ハードコード → SST Secrets
4. **環境分離**: NODE_ENV → Stage (beta/production)