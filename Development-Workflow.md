# 開発ワークフロー

このページでは、NextWave Platformの開発フロー、ブランチ戦略、PR プロセス、デプロイフローを説明します。

## ブランチ戦略

### ブランチ構成

```
main (Production)
  ↑
  └─ develop (Beta)
      ↑
      ├─ feature/user-authentication
      ├─ feature/api-endpoints
      ├─ fix/login-bug
      └─ chore/update-dependencies
```

### ブランチの役割

#### `main` ブランチ
- **環境**: Production
- **保護**: 必須
- **マージ**: `develop` からのみ
- **デプロイ**: 自動 (GitHub Actions)
- **承認**: 必須 (Production environment)

#### `develop` ブランチ
- **環境**: Beta
- **保護**: 推奨
- **マージ**: `feature/*`, `fix/*`, `chore/*` から
- **デプロイ**: 自動 (GitHub Actions)
- **承認**: 不要 (自動デプロイ)

#### `feature/*` ブランチ
- **用途**: 新機能開発
- **命名**: `feature/短い説明` (例: `feature/user-profile`)
- **ベース**: `develop`
- **マージ先**: `develop`

#### `fix/*` ブランチ
- **用途**: バグ修正
- **命名**: `fix/短い説明` (例: `fix/login-error`)
- **ベース**: `develop` (通常) または `main` (緊急)
- **マージ先**: `develop` (通常) または `main` (緊急)

#### `chore/*` ブランチ
- **用途**: メンテナンス作業
- **命名**: `chore/短い説明` (例: `chore/update-deps`)
- **ベース**: `develop`
- **マージ先**: `develop`

---

## 開発フロー

### 1. タスクの開始

```bash
# develop ブランチを最新化
git checkout develop
git pull origin develop

# 新しいブランチを作成
git checkout -b feature/your-feature-name
```

### 2. 開発

```bash
# ローカル開発環境起動
pnpm dev

# コード変更
# ...

# テスト実行
pnpm test

# 型チェック
pnpm typecheck

# Lint
pnpm lint
```

### 3. コミット

**Conventional Commits** に従う:

```bash
git add .
git commit -m "feat: ユーザープロフィール機能を追加"
```

#### コミットメッセージの種類

| プレフィックス | 用途 | 例 |
|--------------|------|-----|
| `feat:` | 新機能 | `feat: add user authentication` |
| `fix:` | バグ修正 | `fix: resolve login timeout issue` |
| `docs:` | ドキュメント | `docs: update API documentation` |
| `style:` | コードスタイル | `style: format with prettier` |
| `refactor:` | リファクタリング | `refactor: simplify auth logic` |
| `test:` | テスト追加・修正 | `test: add unit tests for user API` |
| `chore:` | ビルド・ツール | `chore: update dependencies` |
| `ci:` | CI/CD変更 | `ci: add deployment workflow` |
| `perf:` | パフォーマンス改善 | `perf: optimize DynamoDB queries` |

### 4. プッシュ

```bash
git push origin feature/your-feature-name
```

### 5. Pull Request作成

#### PRテンプレート

```markdown
## 概要
この変更の目的を簡潔に説明

## 変更内容
- [ ] 実装した機能・修正したバグ
- [ ] 追加したテスト
- [ ] 更新したドキュメント

## テスト
- [ ] ユニットテスト: ✅ Pass
- [ ] 統合テスト: ✅ Pass
- [ ] 手動テスト: ✅ 確認済み

## スクリーンショット (UI変更の場合)
...

## 関連Issue
Closes #123

## チェックリスト
- [ ] コードレビュー準備完了
- [ ] テストが全て通過
- [ ] ドキュメント更新済み
- [ ] Breaking changeなし (またはマイグレーション手順記載)
```

### 6. コードレビュー

#### レビュアーの確認項目
- [ ] コードの可読性
- [ ] テストカバレッジ
- [ ] パフォーマンスへの影響
- [ ] セキュリティ考慮
- [ ] ドキュメント更新

#### フィードバック対応
```bash
# フィードバックに基づき修正
git add .
git commit -m "fix: address review comments"
git push origin feature/your-feature-name
```

### 7. マージ

**承認後:**
- レビュアーが承認
- CI/CDチェックが全て通過
- コンフリクトなし

→ **Squash and Merge** (推奨)

---

## デプロイフロー

### Beta環境へのデプロイ

```mermaid
graph LR
    A[feature/* PR作成] --> B[develop にマージ]
    B --> C[GitHub Actions トリガー]
    C --> D[テスト実行]
    D --> E[Beta環境デプロイ]
    E --> F[Beta環境で動作確認]
```

**自動実行:**
1. `develop` ブランチへのpush
2. GitHub Actions起動
3. 依存関係インストール
4. SST Beta環境デプロイ
5. Vercel Beta環境デプロイ

**確認URL:**
- Frontend: `https://beta-nextwave.vercel.app`
- API: `https://api-beta.your-domain.com`

### Production環境へのデプロイ

```mermaid
graph LR
    A[develop から main へPR] --> B[レビュー・承認]
    B --> C[main にマージ]
    C --> D[GitHub Actions トリガー]
    D --> E[テスト実行]
    E --> F{手動承認}
    F -->|承認| G[Production デプロイ]
    F -->|却下| H[デプロイ中止]
```

**手動承認フロー:**
1. `main` ブランチへのマージ
2. GitHub Actions起動
3. テスト・型チェック実行
4. **手動承認待機** (Production environment)
5. 承認後、本番デプロイ実行

**確認URL:**
- Frontend: `https://nextwave.vercel.app`
- API: `https://api.your-domain.com`

---

## ローカル開発環境

### セットアップ

```bash
# リポジトリクローン
git clone https://github.com/kenjiwilkins/nextwave-platform.git
cd nextwave-platform

# 依存関係インストール
pnpm install

# 環境変数設定
cp .env.example .env.local
# .env.local を編集

# AWS認証情報設定
aws configure

# SST dev起動
pnpm dev
```

### SST Dev モード

**特徴:**
- ローカルでLambda関数を実行
- Hot reload対応
- AWS実リソースを使用
- 高速な開発サイクル

**起動:**
```bash
pnpm dev
```

**アクセス:**
- Next.js: `http://localhost:3000`
- Lambda: AWS実環境 (SST Live Lambda Development)

### パッケージごとの開発

#### Frontend (Next.js)
```bash
cd packages/web
pnpm dev
```

#### Functions (Lambda)
```bash
cd packages/functions
pnpm test:watch
```

#### Core (共通コード)
```bash
cd packages/core
pnpm build
```

---

## テスト戦略

### テストレベル

#### 1. ユニットテスト (Vitest)
```bash
# 全パッケージ
pnpm test

# Watch モード
pnpm test:watch

# カバレッジ
pnpm test:coverage
```

**対象:**
- Lambda関数のビジネスロジック
- ユーティリティ関数
- コンポーネントロジック

#### 2. 統合テスト
```bash
pnpm test:integration
```

**対象:**
- API エンドポイント
- DynamoDB操作
- 認証フロー

#### 3. E2Eテスト (Playwright)
```bash
cd packages/web
pnpm test:e2e
```

**対象:**
- ユーザーフロー
- 認証フロー
- 主要な画面遷移

### テスト作成ガイドライン

**ファイル配置:**
```
packages/functions/api/users/
├── get.ts
└── get.test.ts  # ユニットテスト
```

**テスト例:**
```typescript
import { describe, it, expect } from 'vitest';
import { handler } from './get';

describe('GET /users', () => {
  it('should return user list', async () => {
    const event = { /* mock event */ };
    const result = await handler(event);
    
    expect(result.statusCode).toBe(200);
    expect(JSON.parse(result.body)).toHaveLength(3);
  });
});
```

---

## コードレビューガイドライン

### レビュアーのチェックリスト

#### 機能
- [ ] 要件を満たしているか
- [ ] エッジケースを考慮しているか
- [ ] エラーハンドリングが適切か

#### コード品質
- [ ] 可読性が高いか
- [ ] DRY原則に従っているか
- [ ] 適切な命名か
- [ ] コメントは必要最小限か

#### パフォーマンス
- [ ] 不要なレンダリングはないか
- [ ] DynamoDBクエリは最適化されているか
- [ ] Lambda関数のバンドルサイズは適切か

#### セキュリティ
- [ ] 入力バリデーションがあるか
- [ ] 認証・認可が適切か
- [ ] シークレットが漏れていないか

#### テスト
- [ ] テストが追加されているか
- [ ] テストカバレッジは十分か
- [ ] テストが意味のあるものか

#### ドキュメント
- [ ] 必要なドキュメントが更新されているか
- [ ] コメントは適切か
- [ ] APIドキュメントは最新か

### レビューコメントの例

**Good:**
```
この関数は複雑なので、各ステップにコメントを追加すると
可読性が上がると思います。
```

**Bad:**
```
コメント追加して
```

---

## トラブルシューティング

### よくある問題

#### SST Dev が起動しない
```bash
# キャッシュクリア
rm -rf .sst

# 再インストール
pnpm install

# 再起動
pnpm dev
```

#### TypeScriptエラー
```bash
# 型定義の再生成
pnpm typecheck

# node_modules 再インストール
rm -rf node_modules
pnpm install
```

#### DynamoDB接続エラー
- AWS認証情報を確認
- IAMロールの権限を確認
- リージョンが正しいか確認

#### Vercel デプロイエラー
- 環境変数が設定されているか確認
- ビルドログを確認
- Next.js のビルドがローカルで通るか確認

---

## ベストプラクティス

### コミット
- ✅ 1コミット = 1つの論理的変更
- ✅ コミットメッセージは明確に
- ✅ 頻繁にコミット
- ❌ 大量の変更を1コミットに

### ブランチ
- ✅ 短命なブランチ (1-3日)
- ✅ 早めにマージ
- ✅ 定期的に develop をリベース
- ❌ 長期間放置されたブランチ

### PR
- ✅ 小さく頻繁なPR
- ✅ 説明を丁寧に記載
- ✅ スクリーンショット添付 (UI変更時)
- ❌ 1000行超えるPR

### コードレビュー
- ✅ 24時間以内にレビュー
- ✅ 建設的なフィードバック
- ✅ 承認後は速やかにマージ
- ❌ 完璧を求めすぎない

---

## チーム協業

### コミュニケーション
- **Slack/Discord**: 日常的なやり取り
- **GitHub Issues**: タスク管理
- **GitHub PR**: コードレビュー
- **Wiki**: ドキュメント

### 定期ミーティング
- **デイリースタンドアップ**: 15分 (進捗共有)
- **ウィークリーレビュー**: 1時間 (振り返り)
- **スプリントプランニング**: 2週間ごと

### ナレッジ共有
- **Tech Talk**: 新技術の共有
- **ペアプログラミング**: 難しい実装
- **コードレビュー**: 学びの機会

---

## 参考資料

- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [SST Live Lambda Development](https://docs.sst.dev/live-lambda-development)
- [Vercel Deployment](https://vercel.com/docs/deployments/overview)