# Express.js API ルート定義

**元システム**: wagaya-staff  
**ファイル**: `src/index.ts`  
**分析日**: 2025-11-16

---

## 📊 概要

### API統計
- **総エンドポイント数**: 26
- **認証不要**: 5
- **認証必要**: 21
- **メソッド**: GET (12), POST (14)

### 認証方式
- **戦略**: Passport.js (Local Strategy)
- **セッション**: Express Session
- **Cookie**: `wagaya-session` (signed cookie)
- **最大セッション時間**: 5分 (300000ms)

---

## 🔐 認証エンドポイント

### POST `/api/auth`
**目的**: ユーザーログイン

**認証**: 不要 (Passport認証実行)

**リクエスト**:
```json
{
  "id": "user_id",
  "password": "password"
}
```

**レスポンス** (成功):
```json
{
  "message": "auth success",
  "user": { /* User object */ },
  "auth": true
}
```

**実装詳細**:
- Passport Strategy: `id+password`
- パスワードハッシュ検証
- セッション確立

---

### GET `/api/auth`
**目的**: 認証状態確認

**認証**: 不要

**レスポンス** (ログイン中):
```json
{
  "message": "logged in",
  "auth": true
}
```

**レスポンス** (未ログイン):
```json
{
  "message": "not logged in",
  "auth": false
}
```

---

### GET `/api/auth/logout`
**目的**: ログアウト

**認証**: 不要

**実装**:
```typescript
req.session.passport = undefined
```

**レスポンス**:
```json
{
  "message": "logged out",
  "auth": false,
  "user": { /* User object or null */ }
}
```

---

## 👥 ユーザー管理エンドポイント (公開)

### GET `/api/users/all`
**目的**: 全ユーザー取得

**認証**: 不要 ⚠️ (セキュリティ課題)

**クエリ**: なし

**レスポンス**:
```json
{
  "users": [ /* User array */ ],
  "sortedUsers": [ /* Working users first */ ]
}
```

**実装詳細**:
- ソート: `priority` 昇順
- 追加ソート: `isWorking` ユーザーを先頭に

---

### GET `/api/users/shift/:id`
**目的**: 特定ユーザーの今週のシフト取得

**認証**: 不要 ⚠️ (セキュリティ課題)

**パラメータ**:
- `id`: ユーザーID

**レスポンス**:
```json
{
  "shifts": [ /* Shift array */ ],
  "totalHours": 40.5,
  "totalWeeklyHours": 40.0,
  "totalOverworkHours": 0.5,
  "totalSaturdayHours": 8.0,
  "totalSundayHours": 0.0
}
```

**実装詳細**:
- 期間: 今週 (月曜日〜日曜日)
- 日曜始まりの週の場合、1週間前を参照

---

## 🏢 管理者エンドポイント (認証必要)

### ランディングページ管理

#### POST `/api/manage/landingPage`
**目的**: ランディングページパスワード変更

**認証**: 必要 (`req.user`)

**リクエスト**:
```json
{
  "currentPassword": "current",
  "newPassword": "new"
}
```

**レスポンス** (成功):
```json
{
  "successful": true
}
```

**実装詳細**:
- 現在のパスワードでドキュメント検索
- 新しいパスワードでハッシュ化して更新

---

### シフト管理

#### POST `/api/manage/approve/:shiftId`
**目的**: 特定シフトの承認

**認証**: 必要

**パラメータ**:
- `shiftId`: シフトID

**レスポンス**:
```json
{
  "message": "shift has been approved",
  "shift": { /* Updated shift */ }
}
```

---

#### POST `/api/manage/approveall`
**目的**: 全ての未承認シフトを一括承認

**認証**: 必要

**レスポンス**:
```json
{
  "message": "all shifts have been approved",
  "result": { /* Update result */ }
}
```

**実装**:
```typescript
shiftModel.updateMany({approved: false}, {approved: true})
```

---

#### POST `/api/manage/deleteShift/:shiftId`
**目的**: シフト削除

**認証**: 必要

**パラメータ**:
- `shiftId`: シフトID

**レスポンス**:
```json
{
  "message": "shift has been deleted",
  "shift": { /* Deleted shift */ }
}
```

---

#### POST `/api/manage/updateShift/:shiftId`
**目的**: シフト更新

**認証**: 必要

**パラメータ**:
- `shiftId`: シフトID

**リクエスト**:
```json
{
  "newShift": {
    "startTime": "2024-01-01T09:00:00Z",
    "endTime": "2024-01-01T17:00:00Z",
    "approved": true
  }
}
```

**レスポンス**:
```json
{
  "message": "shift has been updated",
  "shift": { /* Updated shift */ }
}
```

---

#### POST `/api/manage/createShift/:userId`
**目的**: 管理者によるシフト作成

**認証**: 必要

**パラメータ**:
- `userId`: ユーザーID

**リクエスト**:
```json
{
  "shift": {
    "startTime": "2024-01-01T09:00:00",
    "endTime": "2024-01-01T17:00:00"
  }
}
```

**実装詳細**:
- `approved: true` で自動承認
- momentを使用して日付をDateオブジェクトに変換

**レスポンス**:
```json
{
  "message": "shift has been created",
  "shift": { /* New shift */ }
}
```

---

#### GET `/api/manage/shifts/date/:date`
**目的**: 特定日のシフト取得

**認証**: 必要

**パラメータ**:
- `date`: 日付 (ISO 8601形式)

**レスポンス**:
```json
{
  "shifts": [
    {
      "id": "shift_id",
      "firstName": "Kenji",
      "startTime": "2024-01-01T09:00:00Z",
      "endTime": "2024-01-01T17:00:00Z",
      "approved": true,
      "totalHours": 8.0
    }
  ]
}
```

**実装詳細**:
- 指定日の前日のシフトを取得 ⚠️ (1日ずれている可能性)
- 最大50件取得
- ユーザー情報と結合
- 時間計算 (`timeHelper.getDuration`)

---

#### GET `/api/manage/shifts/all`
**目的**: 全シフト取得 (最新50件)

**認証**: 必要

**レスポンス**:
```json
{
  "shifts": [ /* Latest 50 shifts */ ]
}
```

**実装詳細**:
- ソート: `startTime` 降順
- 最大50件
- ユーザー情報と結合

---

### ユーザー管理

#### POST `/api/manage/createUser`
**目的**: 新規ユーザー作成

**認証**: 必要

**リクエスト**:
```json
{
  "newUser": {
    "firstName": "Kenji",
    "isManager": false,
    "priority": 100,
    "password": "password" // isManager=true の場合のみ
  }
}
```

**実装詳細**:
- `isWorking: false` で初期化
- 管理者の場合のみパスワードをハッシュ化して保存

**レスポンス**:
```json
{
  "message": "staff user has been created",
  "newUser": { /* Created user */ }
}
```

---

#### POST `/api/manage/updateUser/:userId`
**目的**: ユーザー情報更新

**認証**: 必要

**パラメータ**:
- `userId`: ユーザーID

**リクエスト**:
```json
{
  "newUser": {
    "firstName": "Kenji",
    "lastName": "Wilkins",
    "priority": 100,
    "isManager": false,
    "password": "new_password" // オプション
  }
}
```

**レスポンス**:
```json
{
  "message": "user has been updated",
  "newUser": { /* Updated user */ }
}
```

---

#### POST `/api/manage/deleteUser/:userId`
**目的**: ユーザー削除

**認証**: 必要

**パラメータ**:
- `userId`: ユーザーID

**レスポンス**:
```json
{
  "message": "user has been deleted"
}
```

---

### データエクスポート

#### GET `/api/manage/download/totalperuser/:date`
**目的**: ユーザー別週間集計データ取得 (CSV用)

**認証**: 必要

**パラメータ**:
- `date`: 週の開始日

**レスポンス**:
```json
{
  "csvObjects": [
    {
      "firstName": "Kenji",
      "totalHours": 40.5,
      "totalWeeklyHours": 40.0,
      "totalOverworkHours": 0.5,
      "totalMondayHours": 8.0,
      "totalTuesdayHours": 8.0,
      "totalWednesdayHours": 8.0,
      "totalThursdayHours": 8.0,
      "totalFridayHours": 8.5,
      "totalSaturdayHours": 0.0,
      "totalSundayHours": 0.0
    }
  ]
}
```

**実装詳細**:
- 期間: 指定日から7日間
- 管理者以外のユーザーのみ (`isManager: false`)
- ソート: `priority` 昇順

---

#### GET `/api/manage/download/allShifts/:date`
**目的**: 全シフト詳細データ取得 (CSV用)

**認証**: 必要

**パラメータ**:
- `date`: 週の開始日

**レスポンス**:
```json
{
  "data": [
    {
      "firstName": "Kenji",
      "startTime": "01/01/2024 09:00:00",
      "endTime": "01/01/2024 17:00:00",
      "hours": 8.0
    }
  ]
}
```

**実装詳細**:
- 期間: 指定日から7日間
- 全ユーザー対象
- ソート: `startTime` 降順

⚠️ **バグ**: `data` が初期化されていない (`data: eachShift[]` → `data = []`)

---

## 👤 スタッフエンドポイント (認証不要)

### POST `/api/landingPage`
**目的**: ランディングページ認証確認

**認証**: 不要

**リクエスト**:
```json
{
  "password": "landing_password"
}
```

**レスポンス**: LandingPage document (存在する場合)

**実装詳細**:
- パスワードをハッシュ化して検索
- 一致するドキュメントを返す

---

### POST `/api/startShift/:id`
**目的**: シフト開始

**認証**: 不要 ⚠️ (セキュリティ課題)

**パラメータ**:
- `id`: ユーザーID

**実装**:
1. 現在時刻を開始時刻として記録
2. シフトドキュメント作成 (`approved: false`)
3. ユーザーの `isWorking` を `true` に更新

**レスポンス**:
```json
{
  "message": "successful"
}
```

---

### POST `/api/finishShift/:shiftId`
**目的**: シフト終了

**認証**: 不要 ⚠️ (セキュリティ課題)

**パラメータ**:
- `shiftId`: シフトID

**実装**:
1. 現在時刻を終了時刻として記録
2. シフトドキュメント更新
3. ユーザーの `isWorking` を `false` に更新

**レスポンス**:
```json
{
  "message": "successful",
  "user": { /* Updated user */ }
}
```

---

## 🧪 テスト・デバッグエンドポイント

### GET `/hello`
**目的**: ヘルスチェック

**認証**: 不要

**レスポンス**:
```json
{
  "message": "hello world"
}
```

---

### GET `/test`
**目的**: テストデータ初期化 (開発環境のみ)

**認証**: 不要

**実行条件**: `process.env.NODE_ENV === "development"`

**動作**:
1. 全シフト削除
2. 全ユーザー削除
3. ランディングページ作成 (password: `test`)
4. 管理者ユーザー作成 (firstName: `Yoshihiko`, password: `test`)
5. スタッフユーザー作成 (firstName: `Kenji`)

**レスポンス**: 作成されたユーザードキュメント

---

## 🎨 フロントエンドルート

### GET `/*`
**目的**: React SPAフォールバック

**認証**: 不要

**実装**:
```typescript
res.sendFile(path.resolve(__dirname, "../client/build", "index.html"))
```

**説明**: 全ての未定義ルートはReactアプリにルーティング

---

## 🔒 認証実装詳細

### Passport Strategy: `id+password`

```typescript
passport.use('id+password', new Strategy({
  usernameField: 'id',
  passwordField: 'password'
}, async (id, password, done) => {
  // ユーザー検索
  const user = await userModel.findById(id)
  if (!user) return done(null, false)
  
  // パスワード検証
  if (!passwordIsMatched(user.password, password)) {
    return done(null, false)
  }
  
  return done(null, user)
}))
```

### セッション管理

```typescript
passport.serializeUser((user, done) => {
  done(null, user)
})

passport.deserializeUser(async (id, done) => {
  const user = await userModel.findById(id)
  done(null, user)
})
```

### セッション設定

```typescript
session({
  name: "wagaya-session",
  secret: "Asuka is the most beautiful woman in the world",
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: false,
    maxAge: 300000 // 5分
  }
})
```

---

## ⚠️ セキュリティ上の課題

### 高優先度

1. **認証不要の重要エンドポイント**
   - `/api/users/all` - 全ユーザー情報が公開
   - `/api/users/shift/:id` - 任意ユーザーのシフト取得可能
   - `/api/startShift/:id` - 任意ユーザーのシフトを開始可能
   - `/api/finishShift/:shiftId` - 任意シフトを終了可能

2. **セッションタイムアウトが短すぎる**
   - 5分 (300000ms) で強制ログアウト
   - ユーザービリティ低下

3. **Cookie設定**
   - `secure: false` - HTTPS必須にすべき
   - `httpOnly: false` - XSS脆弱性

4. **CORS設定**
   - 開発環境: `http://localhost:3000` のみ許可
   - 本番環境: `https://wagaya-staff.herokuapp.com` のみ許可

### 中優先度

5. **パスワードハードコード**
   ```typescript
   secret: "Asuka is the most beautiful woman in the world"
   ```
   - 環境変数化すべき

6. **MongoDB接続文字列ハードコード**
   - 認証情報がコードに埋め込まれている
   - 環境変数化必須

7. **エラーハンドリング不足**
   - 多くのエンドポイントで適切なエラー処理なし
   - エラー時のレスポンスが不統一

### 低優先度

8. **バグ**
   - `/api/manage/download/allShifts/:date`: `data` 変数が未初期化
   - `/api/manage/shifts/date/:date`: 1日ずれている可能性

---

## 📊 データベーススキーマ推測

### User Collection
```typescript
{
  _id: ObjectId,
  firstName: string,
  lastName?: string,
  isWorking: boolean,
  isManager: boolean,
  priority?: number,
  password?: string  // 管理者のみ
}
```

### Shift Collection
```typescript
{
  _id: ObjectId,
  userId: string,
  userName?: string,
  startTime: Date,
  endTime?: Date,
  approved: boolean
}
```

### LandingPage Collection
```typescript
{
  _id: ObjectId,
  password: string  // ハッシュ化済み
}
```

---

## 🔄 DynamoDBへの移行計画

### 必要な変更

1. **認証の見直し**
   - Passport.js → AWS Cognito
   - Express Session → JWT
   - Cookie → Authorization Header (Bearer token)

2. **エンドポイント認証強化**
   - 全ての管理エンドポイントに Lambda Authorizer
   - スタッフエンドポイントにも認証追加検討

3. **データモデル設計**
   - Single-table design 検討
   - アクセスパターンに基づく GSI 設計

4. **日付処理**
   - moment → date-fns または Day.js
   - タイムゾーン処理の明確化

5. **エラーハンドリング統一**
   - 統一エラーレスポンス形式
   - HTTPステータスコードの適切な使用

