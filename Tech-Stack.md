# 技術スタック

このページでは、NextWave Platformで使用する技術スタックとその選定理由を説明します。

## フロントエンド

### Next.js 15+ (App Router)

**選定理由:**
- ✅ Reactのモダンなフレームワーク
- ✅ App Routerによる柔軟なルーティング
- ✅ サーバーコンポーネントによるパフォーマンス最適化
- ✅ Vercelとの親和性が高い
- ✅ チームの実務経験あり

**主な機能:**
- Server Components
- Server Actions
- Route Handlers
- Middleware
- Image Optimization

**バージョン:** `^15.0.0`

### TypeScript

**選定理由:**
- ✅ 型安全性による品質向上
- ✅ IDEサポートによる開発効率化
- ✅ リファクタリングの容易さ
- ✅ チーム全員が使用経験あり

**設定:**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "esnext"],
    "jsx": "preserve",
    "module": "esnext",
    "strict": true
  }
}
```

**バージョン:** `^5.3.0`

### Tailwind CSS

**選定理由:**
- ✅ ユーティリティファーストで高速開発
- ✅ カスタマイズが容易
- ✅ Next.jsとの統合が簡単
- ✅ プロダクションビルド時の最適化

**設定:**
- Prettier plugin for Tailwind
- カスタムカラーパレット
- レスポンシブデザイン対応

**バージョン:** `^3.4.0`

### 状態管理: Zustand / Jotai

**選定理由:**
- ✅ 軽量でシンプルなAPI
- ✅ TypeScriptサポート
- ✅ Reduxより簡単
- ✅ React 18+対応

**使い分け:**
- **Zustand**: グローバルな状態管理
- **Jotai**: Atomic state management
- **React Context**: 軽量な状態共有

**バージョン:** 
- Zustand: `^4.4.0`
- Jotai: `^2.6.0`

### AWS Amplify (Cognito統合)

**選定理由:**
- ✅ Cognitoとの統合が簡単
- ✅ 認証UIコンポーネント提供
- ✅ トークン管理の自動化
- ✅ TypeScriptサポート

**機能:**
- Sign Up / Sign In
- Password Reset
- MFA
- Social Sign-In (将来対応)

**バージョン:** `^6.0.0`

---

## バックエンド

### AWS Lambda (Node.js 20+)

**選定理由:**
- ✅ サーバーレスで運用コスト最小化
- ✅ 自動スケーリング
- ✅ 従量課金 (100万リクエスト/月無料)
- ✅ AWS他サービスとの統合が容易

**設定:**
- **Runtime**: Node.js 20.x
- **Memory**: 512MB-1024MB (パフォーマンステスト後調整)
- **Timeout**: 30秒
- **Architecture**: arm64 (Graviton2 - コスト削減)

### API Gateway (HTTP API)

**選定理由:**
- ✅ REST APIより低コスト (約70%削減)
- ✅ Lambda統合が簡単
- ✅ 自動スケーリング
- ✅ JWT Authorizerサポート

**特徴:**
- HTTP API (REST APIではない - コスト重視)
- CORS設定
- JWT Authorizer (Cognito統合)
- カスタムドメイン対応

### DynamoDB

**選定理由:**
- ✅ サーバーレスデータベース
- ✅ 低コスト (25GB、25 RCU/WCU無料)
- ✅ 自動スケーリング
- ✅ 高可用性 (Multi-AZ)
- ✅ バックアップ機能

**設定:**
- **容量モード**: オンデマンド (予測不可能なトラフィック対応)
- **バックアップ**: PITR有効化
- **暗号化**: AWS管理キー (デフォルト)

**テーブル設計方針:**
- Single-table design検討中
- GSI活用によるクエリ最適化

### AWS Cognito User Pools

**選定理由:**
- ✅ AWSネイティブ認証サービス
- ✅ 50,000 MAU無料
- ✅ JWT発行
- ✅ MFA対応
- ✅ Lambda Triggers

**設定:**
- **属性**: email, name, custom attributes
- **パスワードポリシー**: 最小8文字、大小英数字+記号
- **MFA**: オプション (必要に応じて有効化)
- **トークン有効期限**: Access Token 1時間、Refresh Token 30日

---

## インフラ管理

### SST v3

**選定理由:**
- ✅ TypeScriptでインフラ定義
- ✅ `sst dev` による高速ローカル開発
- ✅ AWS CDK上に構築
- ✅ チームの実務経験あり

**機能:**
- Live Lambda Development
- Resource Binding
- Secret Management
- Environment Management

**バージョン:** `^3.0.0`

### pnpm Workspaces

**選定理由:**
- ✅ モノレポ管理に最適
- ✅ ディスク容量節約
- ✅ npm/yarnより高速
- ✅ 厳密な依存関係管理

**構成:**
```yaml
packages:
  - 'packages/*'
  - 'infra'
```

**バージョン:** `^8.15.0`

---

## 開発ツール

### GitHub Actions

**選定理由:**
- ✅ GitHubとの統合
- ✅ 無料枠が大きい (2000分/月)
- ✅ シンプルなYAML設定
- ✅ マトリックスビルド対応

**ワークフロー:**
- Beta自動デプロイ (develop → Beta)
- Production手動承認デプロイ (main → Production)
- テスト自動実行

### Vitest

**選定理由:**
- ✅ Viteベースで高速
- ✅ Jest互換API
- ✅ TypeScriptネイティブ
- ✅ Next.jsとの相性良好

**用途:**
- ユニットテスト
- 統合テスト
- Lambda関数テスト

**バージョン:** `^1.0.0`

### Playwright

**選定理由:**
- ✅ クロスブラウザE2Eテスト
- ✅ TypeScriptサポート
- ✅ 並列実行
- ✅ ヘッドレス/ヘッドフルモード

**対応ブラウザ:**
- Chromium
- Firefox
- WebKit (Safari)

**バージョン:** `^1.40.0`

---

## モニタリング・ロギング

### CloudWatch Logs

**選定理由:**
- ✅ Lambda標準ログ出力先
- ✅ 無料枠が大きい (5GB/月)
- ✅ ログインサイト機能
- ✅ 追加コスト不要

**設定:**
- 構造化ログ (JSON)
- ログ保持期間: 30日
- ログレベル: INFO, WARN, ERROR

### Sentry (エラートラッキング)

**選定理由:**
- ✅ 無料枠 (5,000 events/月)
- ✅ リアルタイムエラー通知
- ✅ スタックトレース
- ✅ Next.js公式統合

**機能:**
- エラー集約
- パフォーマンス監視
- リリーストラッキング

**バージョン:** `^7.0.0`

### Vercel Analytics (オプション)

**選定理由:**
- ✅ Vercelネイティブ
- ✅ Web Vitals測定
- ✅ プライバシー重視
- ✅ 無料枠あり

**メトリクス:**
- Core Web Vitals (LCP, FID, CLS)
- ページビュー
- リアルユーザーモニタリング

---

## ホスティング

### Vercel (フロントエンド)

**選定理由:**
- ✅ Next.js開発元のホスティング
- ✅ 100GB帯域無料
- ✅ エッジネットワーク (CDN)
- ✅ プレビューデプロイ
- ✅ 自動HTTPS

**プラン:** Hobby (無料)

**機能:**
- Automatic deployments
- Preview deployments
- Custom domains
- Analytics (オプション)

### AWS (バックエンド)

**サービス構成:**
- Lambda: Compute
- API Gateway: APIエンドポイント
- DynamoDB: データベース
- Cognito: 認証
- CloudWatch: ロギング
- Route 53: DNS (オプション)
- CloudFront: CDN (必要に応じて)

**リージョン:** `ap-northeast-1` (東京)

---

## バージョン管理・CI/CD

### Git / GitHub

**ブランチ戦略:**
- `main`: Production
- `develop`: Beta
- `feature/*`: 機能開発
- `fix/*`: バグ修正
- `chore/*`: メンテナンス

### GitHub Actions

**ワークフロー:**

#### Beta Deploy
```yaml
on:
  push:
    branches: [develop]
steps:
  - checkout
  - setup pnpm
  - install dependencies
  - deploy to Beta (SST)
  - deploy to Vercel (preview)
```

#### Production Deploy
```yaml
on:
  push:
    branches: [main]
environment: production  # 手動承認
steps:
  - checkout
  - run tests
  - type check
  - deploy to Production (SST)
  - deploy to Vercel (prod)
```

---

## セキュリティ

### 認証・認可
- **認証**: AWS Cognito (JWT)
- **認可**: Lambda Authorizer
- **トークン**: Bearer token in Authorization header

### シークレット管理
- **SST Secret**: バックエンド環境変数
- **Vercel Environment Variables**: フロントエンド環境変数
- **GitHub Secrets**: CI/CD認証情報

### HTTPS
- **フロントエンド**: Vercel自動HTTPS
- **バックエンド**: API Gateway自動HTTPS
- **カスタムドメイン**: ACM証明書

---

## コスト見積もり

### 月額コスト (USD)

| サービス | 無料枠 | 想定使用量 | 想定コスト |
|---------|--------|-----------|-----------|
| Vercel | 100GB帯域 | ~10GB | $0 |
| Lambda | 100万リクエスト | ~100,000 | $0 |
| API Gateway | 100万リクエスト | ~100,000 | $0-3 |
| DynamoDB | 25GB, 25 RCU/WCU | ~5GB, 軽負荷 | $0-2 |
| Cognito | 50,000 MAU | ~1,000 | $0 |
| CloudWatch | 5GB/月 | ~2GB | $0 |
| Sentry | 5,000 events/月 | ~1,000 | $0 |
| **合計** | | | **$0-10** |

### 現行システムとの比較

| 項目 | 現行 | 新システム | 削減額 |
|------|------|-----------|--------|
| Compute | Heroku $7 | Lambda $0-1 | $6-7 |
| Database | MongoDB $9 | DynamoDB $0-2 | $7-9 |
| Frontend | - | Vercel $0 | $0 |
| **合計** | **$16** | **$0-10** | **$6-16** |

**年間削減額**: $72-192

---

## 依存関係一覧

### 主要パッケージ

```json
{
  "dependencies": {
    // Frontend
    "next": "^15.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    
    // State Management
    "zustand": "^4.4.0",
    "jotai": "^2.6.0",
    
    // Auth
    "aws-amplify": "^6.0.0",
    
    // AWS SDK
    "@aws-sdk/client-dynamodb": "^3.460.0",
    "@aws-sdk/lib-dynamodb": "^3.460.0",
    
    // Validation
    "zod": "^3.22.0",
    
    // Styling
    "tailwindcss": "^3.4.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "sst": "^3.0.0",
    "vitest": "^1.0.0",
    "@playwright/test": "^1.40.0"
  }
}
```

---

## 技術選定の原則

### 優先順位
1. **コスト効率** - 無料枠の最大活用
2. **開発生産性** - TypeScript、モノレポ、自動化
3. **保守性** - シンプルなアーキテクチャ、ドキュメント
4. **スケーラビリティ** - サーバーレス、自動スケーリング
5. **セキュリティ** - AWSマネージドサービス、ベストプラクティス

### 避けるもの
- ❌ 過度に複雑なアーキテクチャ
- ❌ 有料サービスの安易な採用
- ❌ チームが経験のない技術
- ❌ メンテナンスされていないライブラリ

---

## 参考資料

- [Next.js Documentation](https://nextjs.org/docs)
- [SST Documentation](https://docs.sst.dev/)
- [AWS Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- [Vercel Documentation](https://vercel.com/docs)
