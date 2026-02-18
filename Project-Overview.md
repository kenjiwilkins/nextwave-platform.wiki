# プロジェクト概要

## 背景

現在、React + Express + MongoDB構成のアプリケーション ([wagaya-staff](https://github.com/kenjiwilkins/wagaya-staff)) を運用していますが、以下の課題が発生しています:

### 現在の課題

1. **セキュリティリスク**
   - Node.js 16以前の古いランタイム使用
   - 未更新のnpmパッケージによる脆弱性
   - セキュリティパッチの適用困難

2. **運用コスト**
   - Heroku Hobby dyno: $7/月
   - MongoDB Atlas M2: $9/月
   - 合計: $16/月 (小規模アプリにしては高コスト)

3. **保守性の問題**
   - レガシーなコード構造
   - 型安全性の欠如
   - テストの不足
   - ドキュメント不足

4. **スケーラビリティ**
   - ユーザー増加への対応が困難
   - パフォーマンスのボトルネック
   - リソース管理の複雑さ

## プロジェクトの目的

### 主要目標

1. **セキュリティの向上**
   - 最新のNode.js 20+への移行
   - 定期的なセキュリティアップデートが容易な構成
   - AWSのマネージドサービス活用

2. **運用コストの削減**
   - 目標: 月額 $0-10
   - AWS無料枠の最大活用
   - 従量課金による最適化

3. **開発生産性の向上**
   - TypeScriptによる型安全性
   - Next.js App Routerによるモダンな開発体験
   - SSTによるインフラ管理の簡素化

4. **保守性・拡張性の確保**
   - モノレポによるコード管理
   - 明確なアーキテクチャ
   - 充実したドキュメント

## 現行システム構成

### フロントエンド
- **フレームワーク**: React
- **言語**: JavaScript
- **ホスティング**: Heroku
- **状態管理**: Context API / Redux (要確認)
- **スタイリング**: CSS 

### バックエンド
- **フレームワーク**: Express.js
- **言語**: JavaScript (Node.js 16以前)
- **ホスティング**: Heroku
- **認証**: JWT / Session (要確認)
- **API設計**: REST API

### データベース
- **種類**: MongoDB Atlas
- **プラン**: M2 (Shared)
- **データ量**: 推定 5GB未満
- **コレクション**: 要調査

### ユーザー規模
- **アクティブユーザー**: 1000人未満
- **月間リクエスト数**: 推定 100,000
- **データ転送量**: 推定 10GB/月

## 目標システム構成

### フロントエンド
- **フレームワーク**: Next.js 15+ (App Router)
- **言語**: TypeScript
- **ホスティング**: cloudfront + open next https://sst.dev/docs/component/aws/nextjs/ 
- **状態管理**: React Context / Zustand
- **スタイリング**: Tailwind CSS + shadcn/ui
- **認証**: AWS Amplify (Cognito統合)

### バックエンド
- **ランタイム**: AWS Lambda (Node.js 20+)
- **言語**: TypeScript
- **API Gateway**: HTTP API
- **認証**: AWS Cognito User Pools
- **API設計**: RESTful API

### データベース
- **種類**: DynamoDB
- **容量モード**: オンデマンド
- **バックアップ**: Point-in-time recovery (PITR)
- **テーブル設計**: Single-table design (検討中)

### インフラ管理
- **IaC**: SST v3
- **CI/CD**: GitHub Actions
- **モニタリング**: CloudWatch Logs
- **エラートラッキング**: Sentry (無料枠)

### 環境
- **Beta**: 統合テスト・E2Eテスト環境
- **Production**: 本番環境

## 期待される効果

### コスト削減
| 項目 | 現行 | 目標 | 削減額 |
|------|------|------|--------|
| Compute | Heroku $7 | Lambda $0-1 | $6-7 |
| Database | MongoDB $9 | DynamoDB $0-2 | $7-9 |
| Frontend | - | Vercel $0 | $0 |
| その他 | - | Cognito $0-5 | -$0-5 |
| **合計** | **$16** | **$0-10** | **$6-16** |

年間削減額: **$72-192**

### 技術的改善
- ✅ 最新のセキュリティパッチ適用
- ✅ 型安全性による品質向上
- ✅ 自動スケーリング
- ✅ 高可用性 (AWS Multi-AZ)
- ✅ バックアップ・リカバリの簡素化

### 開発体験の向上
- ✅ TypeScriptによる開発効率化
- ✅ SST devによる高速なローカル開発
- ✅ モノレポによるコード共有
- ✅ GitHub Actionsによる自動デプロイ

## 成功基準

### 技術的KPI
- [ ] 全既存機能が新システムで動作
- [ ] API応答時間 < 500ms (p95)
- [ ] エラー率 < 0.1%
- [ ] デプロイ時間 < 10分
- [ ] セキュリティ脆弱性 0件

### ビジネスKPI
- [ ] 月額運用コスト $15以下
- [ ] ユーザー離脱率 < 5%（移行時）
- [ ] システム稼働率 > 99.5%

### プロジェクト管理KPI
- [ ] 計画通りのスケジュール達成
- [ ] チーム全員がデプロイ可能
- [ ] ドキュメント完成率 100%

## リスクと対策

### 技術的リスク

| リスク | 影響度 | 発生確率 | 対策 |
|--------|--------|----------|------|
| DynamoDB設計ミス | 高 | 中 | 事前にアクセスパターン徹底分析 |
| データ移行失敗 | 高 | 低 | 段階的移行、ロールバック準備 |
| Lambda Cold Start | 中 | 中 | バンドル最適化、必要時Provisioned Concurrency |
| Cognito移行の複雑性 | 中 | 中 | 既存認証フローの詳細分析 |

### スケジュールリスク

| リスク | 対策 |
|--------|------|
| 既存コードの複雑度が想定より高い | バッファ期間2週間確保 |
| MongoDB→DynamoDB移行の工数増 | DocumentDB検討 (代替案) |
| チームメンバーの習熟度 | 事前学習期間確保 |

## タイムライン

**総期間**: 14週間 (約3.5ヶ月)

- **Week 1-2**: Phase 1 - 調査・設計
- **Week 3-4**: Phase 2 - 基盤構築
- **Week 5-7**: Phase 3 - バックエンド移行
- **Week 8-10**: Phase 4 - フロントエンド移行
- **Week 11-12**: Phase 5 - テスト・最適化
- **Week 13-14**: Phase 6 - 本番移行

## ステークホルダー

### 開発チーム
- **規模**: 5人
- **役割**: フロントエンドエンジニア
- **経験**: Next.js, AWS (SST, Cognito), TypeScript

### 責任者
- **プロジェクトオーナー**: (TBD)
- **技術リード**: (TBD)

## 参考資料

- [元システムリポジトリ](https://github.com/kenjiwilkins/wagaya-staff)
- [新システムリポジトリ](https://github.com/kenjiwilkins/nextwave-platform)
- [SST Documentation](https://docs.sst.dev/)
- [Next.js App Router](https://nextjs.org/docs/app)
- [DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
