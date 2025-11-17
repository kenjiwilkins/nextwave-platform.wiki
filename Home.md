Welcome to the nextwave-platform wiki!
# NextWave Platform - プロジェクト計画

レガシーアプリケーション (React + Express + MongoDB) をAWSサーバーレスアーキテクチャ (Next.js + Lambda + DynamoDB) に移行するプロジェクトの計画と進捗を管理します。

## 📚 ドキュメント構成

### [プロジェクト概要]()
- **[プロジェクト概要](https://github.com/kenjiwilkins/nextwave-platform/wiki/Project-Overview)** - プロジェクトの目的、背景、ゴール
- **[[アーキテクチャ設計]()](./Architecture-Design)** - 現行システムと目標システムの構成
- **[[技術スタック](https://github.com/kenjiwilkins/nextwave-platform/wiki/Tech-Stack)](./Tech-Stack)** - 使用する技術とその選定理由

### 移行計画
- **[[移行フェーズ](https://github.com/kenjiwilkins/nextwave-platform/wiki/Migration-Phase)](./Migration-Phases)** - 全体のフェーズとタイムライン
- **[[Phase 1: 調査・設計](https://github.com/kenjiwilkins/nextwave-platform/issues/2)](./Phase-1-Investigation)** - 既存システム分析とDynamoDB設計
- **[[Phase 2: 基盤構築](https://github.com/kenjiwilkins/nextwave-platform/issues/3)](./Phase-2-Infrastructure)** - SST、DynamoDB、Cognitoのセットアップ
- **[[Phase 3: バックエンド移行](https://github.com/kenjiwilkins/nextwave-platform/issues/4)](./Phase-3-Backend)** - Lambda関数実装とデータ移行
- **[[Phase 4: フロントエンド移行](https://github.com/kenjiwilkins/nextwave-platform/issues/5)](./Phase-4-Frontend)** - Next.js移行とVercelデプロイ
- **[[Phase 5: テスト・最適化](https://github.com/kenjiwilkins/nextwave-platform/issues/6)](./Phase-5-Testing)** - E2Eテストとパフォーマンス最適化
- **[[Phase 6: 本番移行](https://github.com/kenjiwilkins/nextwave-platform/issues/7)](./Phase-6-Production)** - カットオーバー戦略と本番デプロイ

### 技術ドキュメント
- **[[DynamoDB設計]()](./DynamoDB-Design)** - テーブル設計、アクセスパターン、GSI設計
- [Cognito設計](https://github.com/kenjiwilkins/nextwave-platform/wiki/Cognito-User-Definition)
  - [旧システムDB設計](https://github.com/kenjiwilkins/nextwave-platform/wiki/Old-MongoDB-Schema)
- **[[API仕様](https://github.com/kenjiwilkins/nextwave-platform/wiki/API-Architecture)](./API-Specification)** - エンドポイント一覧とリクエスト/レスポンス定義
- [API Gateway 設定](https://github.com/kenjiwilkins/nextwave-platform/wiki/API-Gateway-Route-Settings)
  - [旧システムAPI](https://github.com/kenjiwilkins/nextwave-platform/wiki/Express-API-Route-Analysis)
- **[[認証フロー]()](./Authentication-Flow)** - Cognito認証の実装詳細
  - [旧システム認証フロー](https://github.com/kenjiwilkins/nextwave-platform/wiki/Old-Authentication-Flow)
- **[[環境戦略]()](./Environment-Strategy)** - Beta/Production環境の運用方法
  - [旧システム環境設定](https://github.com/kenjiwilkins/nextwave-platform/wiki/Old-Env-variables)
- **[[Frontend Sitemap]]() - Front end ページ構成
  - [旧システムFE](https://github.com/kenjiwilkins/nextwave-platform/wiki/Old-Frontend-API-Call-points)

### 運用・開発
- **[[開発ワークフロー](https://github.com/kenjiwilkins/nextwave-platform/wiki/Development-Workflow)](./Development-Workflow)** - ブランチ戦略、PR、デプロイフロー
- [環境分離戦略](https://github.com/kenjiwilkins/nextwave-platform/wiki/Env-separation-strategy)
- **[[ローカル開発環境]()](./Local-Development)** - セットアップ手順と開発Tips
- **[[CI/CD]()](./CI-CD)** - GitHub Actionsの設定とデプロイ自動化
- [エラーハンドリング](https://github.com/kenjiwilkins/nextwave-platform/wiki/Error-logging-design)
- **[[トラブルシューティング]()](./Troubleshooting)** - よくある問題と解決方法

### 進捗管理
- **[[進捗トラッキング](https://github.com/kenjiwilkins/nextwave-platform/wiki/Progress-Tracking)](./Progress-Tracking)** - タスクの完了状況
- **[[既知の課題]()](./Known-Issues)** - 課題リストと対応状況
- **[[決定事項]()](./Decisions)** - 重要な技術的決定の記録

## 🎯 プロジェクトゴール

1. **セキュリティリスクの解消** - 古いNode.js、未更新ライブラリの刷新
2. **運用コストの削減** - Heroku + MongoDB Atlas → AWS サーバーレス (月$0-10目標)
3. **保守性・拡張性の向上** - モダンな技術スタックへの移行
4. **開発体験の向上** - TypeScript、Next.js、SSTによる快適な開発環境

## 📊 現在のステータス

**現在のフェーズ**: Phase 0 - プロジェクトセットアップ

### 完了済み
- ✅ 新規リポジトリ作成 (nextwave-platform)
- ✅ モノレポ構造セットアップ (pnpm workspaces)
- ✅ ディレクトリ構造作成
- ✅ GitHub Actions CI/CD設定
- ✅ ブランチ戦略確立 (main/develop)
- ✅ Wiki初期化

### 次のステップ
- [ ] 既存システム (wagaya-staff) の詳細分析
- [ ] Express.jsルートの洗い出し
- [ ] MongoDBスキーマのドキュメント化
- [ ] DynamoDBテーブル設計開始

## 🔗 リンク

- **リポジトリ**: https://github.com/kenjiwilkins/nextwave-platform
- **元システム**: https://github.com/kenjiwilkins/wagaya-staff

## 📝 更新履歴

- 2025-11-16: Wiki初期化、プロジェクト計画ドキュメント作成開始