# 環境分離戦略（Beta/Production）

## 目次
1. [環境設計の基本方針](#環境設計の基本方針)
2. [リソース命名規則](#リソース命名規則)
3. [環境ごとの設定管理](#環境ごとの設定管理)
4. [SSTでのシークレット管理](#sstでのシークレット管理)
5. [デプロイ戦略](#デプロイ戦略)
6. [環境切り替えフロー](#環境切り替えフロー)

---

## 環境設計の基本方針

### 環境の定義

#### Beta環境
- **目的**: 統合テスト、本番前検証、E2Eテスト
- **データ**: テストデータ、本番データのサブセット（匿名化）
- **アクセス**: 開発チームのみ
- **デプロイ**: 機能開発ごとに頻繁
- **コスト**: 最小限（無料枠優先）
- **可用性**: 低（障害許容）

#### Production環境
- **目的**: 本番運用
- **データ**: 実際のユーザーデータ
- **アクセス**: 全ユーザー
- **デプロイ**: 慎重、計画的
- **コスト**: 最適化済み
- **可用性**: 高（SLA遵守）

### 環境分離の原則

1. **完全分離**: 全AWSリソースを環境ごとに独立作成
2. **クロスコンタミネーション防止**: Beta環境からProduction環境への誤操作を防ぐ
3. **同一構成**: 環境間の差分は設定値のみ
4. **独立デプロイ**: 環境ごとに独立してデプロイ可能
5. **データ隔離**: 環境間でデータ共有しない

### 環境数の選択理由

**2環境のみ（Beta + Production）**:
- ✅ コスト最小化（無料枠活用）
- ✅ 管理シンプル
- ✅ 小規模チーム向け
- ❌ Dev環境なし（ローカル開発で代替）
- ❌ Staging環境なし（Betaで代替）

**将来的な拡張**:
- チーム拡大時: Dev環境追加
- 大規模化時: Staging環境追加

---

## リソース命名規則

### 命名規則の基本パターン

```
{project-name}-{stage}-{resource-type}-{resource-name}
```

**構成要素**:
- `project-name`: プロジェクト名（固定）
- `stage`: 環境名（beta / production）
- `resource-type`: リソースタイプ（optional）
- `resource-name`: リソース固有名

### AWSリソース別命名規則

#### DynamoDB テーブル

```
パターン: {project}-{stage}-{table-name}

Beta環境:
- nextwave-beta-staff
- nextwave-beta-timeclock
- nextwave-beta-managers
- nextwave-beta-invitations
- nextwave-beta-login-history

Production環境:
- nextwave-production-staff
- nextwave-production-timeclock
- nextwave-production-managers
- nextwave-production-invitations
- nextwave-production-login-history
```

**ポイント**:
- 小文字とハイフン
- 環境名を必ず含める
- 最大255文字以内

#### Lambda関数

```
パターン: {project}-{stage}-{function-name}

Beta環境:
- nextwave-beta-api-users-list
- nextwave-beta-api-users-create
- nextwave-beta-auth-pre-signup
- nextwave-beta-auth-post-confirmation

Production環境:
- nextwave-production-api-users-list
- nextwave-production-api-users-create
- nextwave-production-auth-pre-signup
- nextwave-production-auth-post-confirmation
```

**ポイント**:
- 機能別に細分化
- パスと対応させる

#### Cognito User Pool

```
パターン: {project}-{stage}-managers

Beta環境:
- nextwave-beta-managers

Production環境:
- nextwave-production-managers
```

**ポイント**:
- User Poolは1環境1つ
- Client IDは環境ごとに異なる

#### S3 バケット（将来的に使用する場合）

```
パターン: {project}-{stage}-{purpose}

Beta環境:
- nextwave-beta-uploads
- nextwave-beta-reports

Production環境:
- nextwave-production-uploads
- nextwave-production-reports
```

**ポイント**:
- 全世界で一意である必要がある
- リージョン名を含めない（グローバルリソース）

#### CloudWatch Log Group

```
パターン: /aws/lambda/{project}-{stage}-{function-name}

自動生成:
- /aws/lambda/nextwave-beta-api-users-list
- /aws/lambda/nextwave-production-api-users-list
```

**ポイント**:
- Lambda関数名と自動連携
- 手動設定不要

#### API Gateway

```
パターン: {project}-{stage}-api

Beta環境:
- nextwave-beta-api
- URL: https://xxxxx.execute-api.ap-northeast-1.amazonaws.com/beta

Production環境:
- nextwave-production-api
- URL: https://yyyyy.execute-api.ap-northeast-1.amazonaws.com/production
```

**ポイント**:
- カスタムドメイン使用推奨
- `api-beta.yourdomain.com`
- `api.yourdomain.com`

### タグ付け戦略

**必須タグ**:
- `Environment`: beta / production
- `Project`: nextwave-platform
- `ManagedBy`: sst

**オプショナルタグ**:
- `CostCenter`: engineering
- `Owner`: team-backend
- `Purpose`: timeclock-system

**利用目的**:
- コスト配分
- リソース検索
- 削除時の安全確認

---

## 環境ごとの設定管理

### 設定項目の分類

#### 1. 環境依存設定（Environment-specific）

**Beta環境とProduction環境で異なる値**:
- APIエンドポイントURL
- フロントエンドURL
- Cognito User Pool ID / Client ID
- DynamoDBテーブル名
- ログレベル
- メール送信元アドレス
- 外部サービスAPI Key

#### 2. 共通設定（Shared）

**全環境で同じ値**:
- AWSリージョン（ap-northeast-1）
- タイムゾーン（Asia/Tokyo）
- パスワードポリシー
- トークン有効期限

#### 3. シークレット（Secrets）

**機密情報（環境ごとに異なる）**:
- データベース認証情報
- 外部API Key
- OAuth Client Secret
- 暗号化キー

### 設定管理の方針

#### SST Config（sst.config.ts）

**用途**: インフラ構造の定義

**含めるもの**:
- リソース定義（Lambda、DynamoDB、Cognito）
- 環境判定ロジック（`app.stage`）
- リソース間の依存関係
- IAM権限

**含めないもの**:
- APIキー、パスワード
- 環境固有の設定値（別ファイルで管理）

#### 環境変数ファイル（.env形式）

**管理方法**:
```
.env.beta        # Beta環境用（Gitにコミット可）
.env.production  # Production環境用（Gitにコミット可）
.env.local       # ローカル開発用（Gitignore）
```

**含める設定**:
- フロントエンドURL
- ログレベル
- 機能フラグ

**含めない設定**:
- APIキー、シークレット

#### Parameter Store / SST Secrets

**用途**: 機密情報の管理

**特徴**:
- 暗号化保存
- IAMでアクセス制御
- 環境ごとに独立
- Git管理不要

### 設定の優先順位

```
1. SST Secrets（最優先） - 機密情報
   ↓
2. 環境変数（Lambda実行時）- 環境固有設定
   ↓
3. SST Config（デプロイ時）- インフラ構造
   ↓
4. デフォルト値（コード内）- フォールバック
```

### 設定値の例

#### Beta環境
- `FRONTEND_URL`: `https://beta.yourdomain.com`
- `API_URL`: `https://api-beta.yourdomain.com`
- `LOG_LEVEL`: `DEBUG`
- `COGNITO_USER_POOL_ID`: `ap-northeast-1_XXXXX`
- `ENABLE_FEATURE_X`: `true`（実験的機能有効）

#### Production環境
- `FRONTEND_URL`: `https://yourdomain.com`
- `API_URL`: `https://api.yourdomain.com`
- `LOG_LEVEL`: `ERROR`
- `COGNITO_USER_POOL_ID`: `ap-northeast-1_YYYYY`
- `ENABLE_FEATURE_X`: `false`（実験的機能無効）

---

## SSTでのシークレット管理

### シークレットの種類

#### 1. AWS管理シークレット

**Cognito関連**:
- User Pool ID（環境ごと）
- User Pool Client ID（環境ごと）
- User Pool ARN

**DynamoDB関連**:
- テーブルARN（SST自動管理）

**これらは手動管理不要**: SSTが自動的に環境変数として設定

#### 2. 外部サービスシークレット

**必要なシークレット**:
- SES SMTP認証情報（メール送信用）
- 外部API Key（将来的に使用する場合）
- OAuth Provider Secret（将来的に使用する場合）

**管理方法**: SST Secrets（Parameter Store連携）

### SST Secretsの設計方針

#### シークレット命名規則

```
パターン: {PROJECT}/{STAGE}/{SECRET_NAME}

Beta環境:
- NEXTWAVE/BETA/SES_SMTP_USERNAME
- NEXTWAVE/BETA/SES_SMTP_PASSWORD
- NEXTWAVE/BETA/EXTERNAL_API_KEY

Production環境:
- NEXTWAVE/PRODUCTION/SES_SMTP_USERNAME
- NEXTWAVE/PRODUCTION/SES_SMTP_PASSWORD
- NEXTWAVE/PRODUCTION/EXTERNAL_API_KEY
```

**ポイント**:
- 大文字とアンダースコア
- プロジェクト名で名前空間分離
- 環境名を含める

#### シークレットのスコープ

**環境ごとに独立**:
- Beta環境のシークレットはBeta環境のみアクセス可能
- Production環境のシークレットはProduction環境のみアクセス可能
- クロス環境アクセス不可

**IAMポリシーで制御**:
- Lambda実行ロールは自環境のシークレットのみ読み取り可能
- デプロイロールは両環境のシークレット管理可能

### シークレットの設定フロー

#### 初回セットアップ（環境構築時）

**Beta環境**:
1. SSTでインフラデプロイ（`sst deploy --stage beta`）
2. SST Secretsコマンドでシークレット設定
3. Lambda関数が自動的にシークレットにアクセス

**Production環境**:
1. Beta環境と同様の手順
2. 本番用のシークレット値を設定
3. 本番デプロイ

#### シークレットのローテーション

**方針**:
- 定期ローテーション不要（小規模システム）
- 漏洩疑いがある場合のみローテーション
- ローテーション時は全環境で実施

**手順**:
1. 新しいシークレット値を生成
2. SST Secretsコマンドで更新
3. Lambda関数は次回実行時に自動取得（再デプロイ不要）

### シークレットのバックアップ

**方針**:
- Parameter Storeが自動的に冗長化
- 追加バックアップ不要
- 重要なシークレットはパスワードマネージャーに手動保存（推奨）

**推奨ツール**:
- 1Password
- Bitwarden
- LastPass

---

## デプロイ戦略

### デプロイコマンドの分離

#### Beta環境へのデプロイ

**コマンド**: `sst deploy --stage beta`

**実行タイミング**:
- 機能開発完了時
- Pull Request作成時
- 統合テスト前

**自動化**: GitHub Actionsで自動デプロイ

#### Production環境へのデプロイ

**コマンド**: `sst deploy --stage production`

**実行タイミング**:
- Beta環境でテスト完了後
- リリース計画に基づく
- 手動承認プロセス経由

**自動化**: GitHub ActionsでManual Approvalワークフロー

### CI/CDパイプライン設計

#### Branch戦略

```
main (Production)
 ↑
 merge
 ↑
develop (Beta)
 ↑
 merge
 ↑
feature/* (Local開発)
```

**デプロイトリガー**:
- `develop`ブランチへのpush → Beta環境自動デプロイ
- `main`ブランチへのpush → Manual Approval → Production環境デプロイ

#### デプロイ前チェック

**Beta環境**:
- ✅ TypeScriptコンパイルエラーなし
- ✅ Lintエラーなし
- ✅ ユニットテスト合格

**Production環境**:
- ✅ Beta環境のチェック全て
- ✅ E2Eテスト合格（Beta環境で実行）
- ✅ 手動承認（レビュアー2名）
- ✅ デプロイ時間帯チェック（営業時間外推奨）

### ロールバック戦略

**方針**:
- 問題発生時は即座に前バージョンにロールバック
- SSTは自動的にCloudFormationスタック管理

**手順**:
1. 問題検知（アラート、エラーログ）
2. 前バージョンのGitタグを特定
3. `sst deploy --stage production`で前バージョンをデプロイ
4. 動作確認

**CloudFormationスタック保護**:
- スタック削除保護有効
- 本番環境リソースは誤削除防止

---

## 環境切り替えフロー

### 開発者のローカル環境

**推奨**: `sst dev --stage beta`

**動作**:
- ローカルでコード編集
- Lambda関数はBeta環境にホットリロード
- Beta環境のDynamoDB、Cognitoを使用
- フロントエンドはlocalhost:3000

**利点**:
- 高速フィードバックループ
- Beta環境リソース活用
- デプロイ不要

### テスト実行時の環境選択

#### ユニットテスト
- 環境: ローカル
- 外部リソース: モック

#### 統合テスト
- 環境: Beta
- 外部リソース: Beta環境の実リソース

#### E2Eテスト
- 環境: Beta
- フロントエンド: Beta環境URL
- API: Beta環境エンドポイント

### 環境間のデータ移行

**方針**: 環境間でデータ共有しない

**例外ケース**:
- 本番データをBeta環境でテストしたい場合
- データを匿名化してエクスポート/インポート
- 個人情報は削除

**手順**:
1. Production環境からDynamoDBエクスポート
2. データ匿名化スクリプト実行
3. Beta環境にインポート

---

## 環境分離のベストプラクティス

### 1. 環境識別の明確化

**AWSコンソール**:
- リソース名に必ず環境名を含める
- タグで環境を明示

**フロントエンド**:
- Beta環境は背景色を変える（視覚的識別）
- 画面右下に環境名表示

**デプロイログ**:
- デプロイ先環境を明示的にログ出力

### 2. 誤操作防止

**Production環境保護**:
- 削除保護有効
- IAMポリシーで制限（最小権限）
- デプロイ前の確認プロンプト

**コマンド例**:
```bash
# 危険: 環境指定なし
sst deploy  # ❌ 避ける

# 安全: 環境明示
sst deploy --stage beta  # ✅
sst deploy --stage production  # ✅
```

### 3. コスト管理

**Beta環境でのコスト削減**:
- Lambda予約同時実行数: 0（コールドスタート許容）
- DynamoDB: オンデマンドモード
- CloudWatch Logs: 7日保持（Production: 30日）
- 夜間・週末は削除（必要に応じて）

**Production環境**:
- Lambda: 適切な予約同時実行数
- DynamoDB: オンデマンドまたはプロビジョニング
- CloudWatch Logs: 30日保持

### 4. 設定ドリフトの防止

**Infrastructure as Code厳守**:
- 手動でのAWSコンソール変更禁止
- 全変更はSSTコードで管理
- 定期的なドリフト検出

**設定同期チェック**:
- Beta環境とProduction環境の構成差分を定期確認
- 設定値のみ異なることを確認

### 5. ドキュメント管理

**必須ドキュメント**:
- 環境ごとのURL一覧
- デプロイ手順書
- ロールバック手順書
- シークレット管理手順
- 環境構築手順

**更新タイミング**:
- 新環境追加時
- 設定変更時
- 四半期レビュー

---

## トラブルシューティング

### よくある問題と対処法

#### 問題1: 環境間でリソースが混在

**症状**: Beta環境からProduction環境のDynamoDBにアクセスしようとする

**原因**: 環境変数の設定ミス

**対処**:
- SST Configで環境判定を確認
- Lambda環境変数を確認
- IAMポリシーで環境分離を強制

#### 問題2: シークレットが見つからない

**症状**: Lambda実行時に"Secret not found"エラー

**原因**: SST Secretsが未設定

**対処**:
1. SST Secretsコマンドでシークレット存在確認
2. 環境名（stage）が正しいか確認
3. IAM権限を確認

#### 問題3: デプロイ先環境を間違えた

**症状**: 誤ってProduction環境にテストコードをデプロイ

**対処**:
1. 即座にロールバック（前バージョンをデプロイ）
2. エラーログ確認
3. ユーザー影響確認

**予防策**:
- デプロイコマンドに`--stage`を必須化
- GitHub Actionsでダブルチェック
- Production環境デプロイ前に手動承認