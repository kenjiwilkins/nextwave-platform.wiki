# 移行フェーズ

プロジェクト全体を6つのフェーズに分割し、段階的に移行を進めます。

## フェーズ概要

| フェーズ | 期間 | 主要成果物 | 状態 |
|---------|------|-----------|------|
| **Phase 1: 調査・設計** | Week 1-2 | 設計ドキュメント、DynamoDBスキーマ | 🔵 準備中 |
| **Phase 2: 基盤構築** | Week 3-4 | SST構成、DynamoDB、Cognito | ⚪ 未着手 |
| **Phase 3: バックエンド移行** | Week 5-7 | Lambda関数、データ移行完了 | ⚪ 未着手 |
| **Phase 4: フロントエンド移行** | Week 8-10 | Next.jsアプリ、Vercelデプロイ | ⚪ 未着手 |
| **Phase 5: テスト・最適化** | Week 11-12 | E2Eテスト、パフォーマンス最適化 | ⚪ 未着手 |
| **Phase 6: 本番移行** | Week 13-14 | 本番稼働開始 | ⚪ 未着手 |

凡例: 🔵 進行中 | ✅ 完了 | ⚪ 未着手 | 🔴 ブロック中

---

## Phase 1: 調査・設計 (Week 1-2)

**目的**: 既存システムを理解し、新システムの詳細設計を行う

### 1.1 既存システムの分析

#### タスク
- [ ] Express.jsのルート定義を全て洗い出し
  - `routes/` ディレクトリ内の全ファイル確認
  - エンドポイント一覧表作成
  - HTTP メソッド、パラメータ、レスポンス形式の記録

- [ ] 認証フローの詳細を確認
  - JWT使用の有無
  - Session管理の有無
  - OAuth統合の有無
  - パスワードハッシュ方式
  - トークンリフレッシュロジック

- [ ] MongoDBのコレクション構造とリレーションを文書化
  - 全コレクション一覧
  - 各コレクションのスキーマ定義
  - リレーションシップ (embedded vs referenced)
  - インデックス設定
  - データサイズ推定

- [ ] フロントエンドのAPI呼び出しパターンを整理
  - API呼び出し箇所の特定
  - 認証ヘッダーの管理方法
  - エラーハンドリング方法
  - キャッシュ戦略

- [ ] 環境変数・設定項目のリスト化
  - `.env` ファイルの全項目
  - Heroku Config Varsの確認
  - MongoDB接続文字列の形式
  - 外部サービスの統合 (Stripe, SendGridなど)

#### 成果物
- `docs/existing-system-analysis.md`
- `docs/api-endpoints.md`
- `docs/mongodb-schema.md`
- `docs/authentication-flow.md`

### 1.2 DynamoDBテーブル設計

#### タスク
- [ ] アクセスパターンの洗い出し
  - 全APIエンドポイントからクエリパターンを抽出
  - 読み取り vs 書き込みの比率
  - 高頻度アクセスパターンの特定

- [ ] Single-table vs Multi-table設計の決定
  - アクセスパターンの複雑度評価
  - データモデルの分析
  - コスト vs 柔軟性のトレードオフ

- [ ] Primary Key / Sort Key / GSIの設計
  - Partition Keyの選択 (均等分散を考慮)
  - Sort Keyの設計 (範囲クエリ最適化)
  - Global Secondary Index (GSI) の設計
  - Local Secondary Index (LSI) の必要性検討

- [ ] MongoDBからのマッピング戦略策定
  - ObjectIdの扱い
  - 配列・ネストオブジェクトの変換
  - リレーションシップの実装方法

#### 成果物
- `docs/dynamodb-design.md`
- `docs/access-patterns.md`
- `infra/stacks/database.ts` (初期バージョン)

### 1.3 アーキテクチャ詳細設計

#### タスク
- [ ] Lambda関数の分割方針決定
  - モノリス vs マイクロサービス
  - 関数サイズの方針
  - 共通ロジックの配置

- [ ] API Gatewayのルート設計
  - RESTful設計の確認
  - バージョニング戦略
  - CORS設定

- [ ] Cognito User Poolの設計
  - ユーザー属性 (email, name, etc.)
  - MFA要否
  - パスワードポリシー
  - Lambda Triggers (Pre-signup, Post-confirmationなど)

- [ ] エラーハンドリング・ログ戦略
  - エラーレスポンスの統一形式
  - ログレベル定義
  - CloudWatch Logsの構造化ログ
  - アラート設定

- [ ] 環境分離戦略（Beta/Production）
  - リソース命名規則
  - 環境ごとの設定管理
  - シークレット管理 (SST Secret)

#### 成果物
- `docs/architecture.md`
- `docs/lambda-functions.md`
- `docs/api-gateway-routes.md`
- `docs/cognito-design.md`
- `docs/logging-strategy.md`

---

## Phase 2: 基盤構築 (Week 3-4)

**目的**: インフラの基盤を構築し、開発環境をセットアップ

### 2.1 開発環境セットアップ

#### タスク
- [ ] Next.jsプロジェクト作成
  ```bash
  cd packages/web
  pnpm create next-app@latest . --typescript --app --tailwind
  ```

- [ ] SSTプロジェクト初期化
  ```bash
  pnpm add sst@latest aws-sdk
  ```

- [ ] AWS SDK v3導入
  ```bash
  pnpm add @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
  ```

- [ ] 共通パッケージ (core) セットアップ
  ```bash
  cd packages/core
  pnpm init
  ```

#### 成果物
- `packages/web/package.json`
- `packages/functions/package.json`
- `packages/core/package.json`
- `infra/package.json`

### 2.2 SST構成

#### タスク
- [ ] `sst.config.ts` 作成
- [ ] DynamoDBテーブル定義 (Beta/Production環境別)
- [ ] API Gateway + Lambda関数の雛形作成
- [ ] 環境変数管理 (SST Secret)

#### 成果物
- `sst.config.ts`
- `infra/stacks/database.ts`
- `infra/stacks/api.ts`
- `infra/stacks/auth.ts`

### 2.3 認証実装

#### タスク
- [ ] Cognito User Pool作成
- [ ] サインアップ/サインインフロー実装
- [ ] AWS Amplifyライブラリ統合 (フロントエンド)
- [ ] Lambda Authorizer実装
- [ ] 既存ユーザー移行戦略の策定

#### 成果物
- Cognito User Pool (Beta/Production)
- `packages/web/lib/auth.ts`
- `packages/functions/api/auth/`

---

## Phase 3: バックエンド移行 (Week 5-7)

**目的**: ExpressルートをLambda関数に移行し、データ移行を実施

### 3.1 API実装

#### タスク
- [ ] CRUD操作の実装
  - GET, POST, PUT, DELETE エンドポイント
  - DynamoDB操作 (Query, Scan, PutItem, UpdateItem, DeleteItem)

- [ ] バリデーション層
  - Zodスキーマ定義
  - リクエストバリデーション
  - レスポンス型定義

- [ ] エラーハンドリング
  - 統一エラーレスポンス
  - HTTPステータスコード
  - ログ出力

- [ ] ユニットテスト作成
  - Vitest導入
  - Lambda関数のテスト
  - DynamoDB Mockを使用

#### 成果物
- `packages/functions/api/` (全エンドポイント)
- `packages/core/schemas/` (Zodスキーマ)
- `packages/functions/**/*.test.ts`

### 3.2 データ移行

#### タスク
- [ ] MongoDBエクスポートスクリプト
  ```bash
  mongoexport --uri="..." --collection=users --out=users.json
  ```

- [ ] データ変換スクリプト
  - ObjectIdの処理
  - 日付フォーマット変換
  - スキーママッピング

- [ ] DynamoDBインポートスクリプト
  - Batch Write操作
  - エラーハンドリング
  - 進捗表示

- [ ] データ整合性検証
  - レコード数の確認
  - サンプルデータの比較

#### 成果物
- `scripts/export-mongodb.ts`
- `scripts/transform-data.ts`
- `scripts/import-dynamodb.ts`
- `scripts/verify-migration.ts`

---

## Phase 4: フロントエンド移行 (Week 8-10)

**目的**: ReactコンポーネントをNext.jsに移行し、Vercelにデプロイ

### 4.1 Next.js移行

#### タスク
- [ ] Reactコンポーネントの段階的移行
- [ ] App Routerへのルーティング再設計
- [ ] 状態管理の整理 (Zustand/Jotai検討)
- [ ] APIクライアントの実装

#### 成果物
- `packages/web/app/` (全ページ)
- `packages/web/components/` (全コンポーネント)
- `packages/web/lib/api-client.ts`

### 4.2 認証UI

#### タスク
- [ ] AWS Amplify UIコンポーネント統合
- [ ] 認証状態管理
- [ ] 保護されたルートの実装
- [ ] ログイン/サインアップページ

#### 成果物
- `packages/web/app/(auth)/`
- `packages/web/components/auth/`

### 4.3 Vercelデプロイ設定

#### タスク
- [ ] Vercelプロジェクト作成
- [ ] 環境変数設定
- [ ] ドメイン設定
- [ ] プレビューデプロイ確認

#### 成果物
- `vercel.json`
- Beta環境URL
- Production環境URL

---

## Phase 5: テスト・最適化 (Week 11-12)

**目的**: 品質保証とパフォーマンス最適化

### 5.1 テスト

#### タスク
- [ ] E2Eテスト (Playwright)
- [ ] API統合テスト
- [ ] パフォーマンステスト
- [ ] セキュリティチェック

#### 成果物
- `packages/web/tests/e2e/`
- `packages/functions/tests/integration/`
- テストカバレッジレポート

### 5.2 モニタリング・ロギング

#### タスク
- [ ] CloudWatch Logs確認
- [ ] Sentry統合 (エラートラッキング)
- [ ] 基本メトリクス監視
- [ ] SNS Emailアラート設定

#### 成果物
- CloudWatch ダッシュボード
- Sentryプロジェクト
- アラート設定

### 5.3 最適化

#### タスク
- [ ] Lambda Cold Start対策
- [ ] DynamoDB RCU/WCU調整
- [ ] Next.jsバンドルサイズ最適化
- [ ] 画像最適化

#### 成果物
- パフォーマンスレポート
- 最適化ドキュメント

---

## Phase 6: 本番移行 (Week 13-14)

**目的**: 本番環境へのカットオーバー

### 6.1 段階的カットオーバー戦略

#### ステップ
1. 並行稼働期間 (3-5日)
2. ユーザー分離テスト (10%)
3. 段階的移行 (50% → 100%)
4. 旧システム停止

#### タスク
- [ ] 移行計画書作成
- [ ] ロールバック手順確認
- [ ] ユーザー通知準備
- [ ] データ同期スクリプト

#### 成果物
- `docs/cutover-plan.md`
- `docs/rollback-procedure.md`

### 6.2 本番デプロイ

#### タスク
- [ ] Beta環境で最終統合テスト
- [ ] Production環境構築
- [ ] DNS切り替え準備
- [ ] SSL証明書設定
- [ ] 本番データ移行実行
- [ ] 動作確認
- [ ] 旧システム停止

#### 成果物
- Production環境稼働
- 移行完了レポート

---

## マイルストーン

### M1: 設計完了 (Week 2終了時)
- ✅ 既存システム分析完了
- ✅ DynamoDB設計完了
- ✅ アーキテクチャ詳細設計完了

### M2: 基盤構築完了 (Week 4終了時)
- ✅ SST構成完了
- ✅ DynamoDB/Cognito構築完了
- ✅ 開発環境整備完了

### M3: バックエンド移行完了 (Week 7終了時)
- ✅ 全Lambda関数実装完了
- ✅ データ移行完了
- ✅ API統合テスト完了

### M4: フロントエンド移行完了 (Week 10終了時)
- ✅ Next.js移行完了
- ✅ Vercelデプロイ完了
- ✅ 認証フロー完了

### M5: テスト・最適化完了 (Week 12終了時)
- ✅ E2Eテスト完了
- ✅ パフォーマンス最適化完了
- ✅ モニタリング設定完了

### M6: 本番稼働開始 (Week 14終了時)
- ✅ 本番デプロイ完了
- ✅ 旧システム停止
- ✅ プロジェクト完了

---

## 次のアクション

現在: **Phase 1.1 - 既存システムの分析**

**今すぐ取り組むべきタスク:**
1. [ ] 既存リポジトリ (wagaya-staff) のクローン
2. [ ] Express.jsルートの洗い出し開始
3. [ ] MongoDBスキーマの確認
4. [ ] 認証方式の特定

**参照ページ:**
- [Phase 1: 調査・設計]()