# MongoDB コレクション構造詳細

**元システム**: wagaya-staff  
**データベース**: MongoDB Atlas  
**分析対象ファイル**:
- `src/models.ts` (スキーマ定義)
- `src/index.ts` (データ操作パターン)
- `src/timeHelper.ts` (ビジネスロジック)

**分析日**: 2025-11-16

---

## 📊 データベース概要

### 接続情報
```typescript
// 開発・テスト環境
mongodb+srv://development:jGOnjNvjpMhxWcnI@domo.djl3v.mongodb.net/test-for-wagaya-shift-app

// 本番環境
mongodb+srv://development:jGOnjNvjpMhxWcnI@domo.djl3v.mongodb.net/development
```

⚠️ **セキュリティ課題**: 認証情報がソースコードにハードコード

### データベース統計

| 項目 | 値 |
|------|-----|
| コレクション数 | 3 |
| 推定ユーザー数 | 10-50人 |
| 推定シフト数 | 1,000-5,000件/年 |
| 総データサイズ | 1-5MB (推定) |

---

## 📁 コレクション一覧

| # | コレクション名 | MongoDB Collection | 用途 | レコード数推定 |
|---|--------------|-------------------|------|--------------|
| 1 | User | `wagaya-shift` | ユーザー情報 | 10-50 |
| 2 | Shift | `user-shift` | シフト記録 | 1,000-5,000/年 |
| 3 | LandingPage | `landing-page` | ランディング認証 | 1 |

---

## 👤 User Collection

### コレクション情報
- **MongoDB Collection名**: `wagaya-shift`
- **Mongoose Model名**: `users`
- **用途**: スタッフ・管理者情報の管理

### スキーマ定義

#### TypeScript Interface
```typescript
export interface UserDoc extends mongoose.Document {
  firstName: string,       // 必須: 下の名前
  isWorking: boolean,     // 必須: 現在勤務中フラグ
  isManager: boolean,     // 必須: 管理者フラグ
  password?: string,      // オプション: 管理者パスワード (SHA-512)
  priority?: number,      // オプション: 表示順序
}
```

#### Mongoose Schema
```typescript
const userSchema = new mongoose.Schema({
  firstName: {
    type: String,
    required: [true, '下の名前を入力してください']
  },
  isWorking: {
    type: Boolean,
    required: [true, 'isWorking undefined']
  },
  isManager: {
    type: Boolean,
    required: [true, 'isManager undefined']
  },
  password: {
    type: String,
    // 管理者のみ設定
  },
  priority: {
    type: Number,
    // 表示順序 (数値が小さいほど優先)
  }
})
```

### フィールド詳細

| フィールド | 型 | 必須 | デフォルト | 説明 |
|-----------|-----|------|-----------|------|
| `_id` | ObjectId | ✅ | 自動生成 | MongoDB自動生成ID |
| `firstName` | String | ✅ | - | 下の名前 (例: "Kenji") |
| `isWorking` | Boolean | ✅ | false | 現在勤務中かどうか |
| `isManager` | Boolean | ✅ | - | 管理者権限フラグ |
| `password` | String | ❌ | - | 管理者パスワード (SHA-512ハッシュ) |
| `priority` | Number | ❌ | - | 表示順序 (小さいほど優先) |

### ビジネスルール

1. **管理者判定**
   - `isManager: true` の場合のみ `password` フィールドが存在
   - 管理者は管理画面にログイン可能

2. **勤務状態管理**
   - `isWorking: true`: シフト開始時に設定
   - `isWorking: false`: シフト終了時に設定
   - UI上で勤務中ユーザーを優先表示

3. **表示順序**
   - `priority` 値が小さいほど上位表示
   - スタッフ一覧で使用

### アクセスパターン

#### 1. 全ユーザー取得 (優先度順)
```typescript
userModel.find({})
  .sort({"priority": "1"})
  .exec()
```

#### 2. ID指定取得
```typescript
userModel.findById(userId)
```

#### 3. 管理者以外取得
```typescript
userModel.find({isManager: false})
  .sort({"priority": "1"})
  .exec()
```

#### 4. ユーザー作成
```typescript
userModel.create({
  firstName: "Kenji",
  isWorking: false,
  isManager: false,
  priority: 100
})
```

#### 5. 勤務状態更新
```typescript
userModel.findByIdAndUpdate(
  userId, 
  {isWorking: true}, 
  {new: true}
)
```

### インデックス

#### 必要なインデックス (推奨)

```javascript
// 1. Primary Key (自動作成)
db.users.createIndex({ "_id": 1 })

// 2. 優先度ソート用
db.users.createIndex({ "priority": 1 })

// 3. 管理者検索用
db.users.createIndex({ "isManager": 1 })

// 4. 勤務中ユーザー検索用
db.users.createIndex({ "isWorking": 1 })

// 5. 複合インデックス (管理者以外 + 優先度)
db.users.createIndex({ "isManager": 1, "priority": 1 })
```

**現状**: インデックス未設定の可能性が高い (パフォーマンス課題)

### データサイズ推定

#### 1レコードあたりのサイズ
```json
{
  "_id": "507f1f77bcf86cd799439011",     // 12 bytes
  "firstName": "Kenji",                  // ~10 bytes
  "isWorking": false,                    // 1 byte
  "isManager": false,                    // 1 byte
  "password": "abc123...",               // ~128 bytes (SHA-512)
  "priority": 100                        // 8 bytes
}
```

- **スタッフ**: 約32 bytes
- **管理者**: 約160 bytes (password含む)

#### 総容量推定
- ユーザー数: 50人 (想定)
- 平均サイズ: 約50 bytes (管理者比率20%想定)
- **総容量**: 約2.5 KB

---

## 📅 Shift Collection

### コレクション情報
- **MongoDB Collection名**: `user-shift`
- **Mongoose Model名**: `shift`
- **用途**: シフト勤怠記録の管理

### スキーマ定義

#### TypeScript Interface
```typescript
export interface ShiftDoc extends mongoose.Document {
  userId: string,         // 必須: ユーザーID
  startTime: Date,       // シフト開始時刻
  userName?: string,     // オプション: ユーザー名 (未使用?)
  endTime?: Date,        // シフト終了時刻
  dayOfWeek?: number,    // オプション: 曜日 (未使用?)
  totalHours?: number,   // オプション: 合計時間 (未使用?)
  approved: boolean      // 承認済みフラグ
}
```

#### Mongoose Schema
```typescript
const shiftSchema = new mongoose.Schema({
  userId: {
    type: String,
    required: [true, 'userID missing']
  },
  startTime: Date,
  endTime: Date,
  totalHours: Number,
  approved: Boolean
})
```

### フィールド詳細

| フィールド | 型 | 必須 | デフォルト | 説明 |
|-----------|-----|------|-----------|------|
| `_id` | ObjectId | ✅ | 自動生成 | MongoDB自動生成ID |
| `userId` | String | ✅ | - | User._id (参照) |
| `startTime` | Date | ✅ | - | シフト開始時刻 (15分単位) |
| `endTime` | Date | ❌ | - | シフト終了時刻 (15分単位) |
| `userName` | String | ❌ | - | **未使用** (Interface定義のみ) |
| `dayOfWeek` | Number | ❌ | - | **未使用** (Interface定義のみ) |
| `totalHours` | Number | ❌ | - | **未使用** (計算で算出) |
| `approved` | Boolean | ✅ | false | 管理者承認フラグ |

### ビジネスルール

1. **シフト開始**
   - `startTime` を15分単位に丸める
   - `endTime` は未設定 (null)
   - `approved: false` で作成

2. **シフト終了**
   - `endTime` を15分単位に丸める
   - `approved` は変更なし

3. **承認フロー**
   - スタッフがシフト終了 → 管理者が承認
   - 管理者が作成したシフトは `approved: true` で作成

4. **時刻丸め処理** (15分単位)

**開始時刻の丸め**:
```typescript
// 例: 09:12 → 09:15
// 例: 09:18 → 09:30
// 例: 09:47 → 10:00

const formatStartTime = (time: Moment): Date => {
  const minute = time.minute()
  if (minute <= 15) {
    return startOf("hour").add(15, "minute")
  } else if (minute <= 30) {
    return startOf("hour").add(30, "minute")
  } else if (minute <= 45) {
    return startOf("hour").add(45, "minute")
  } else {
    return startOf("hour").add(1, "hour")
  }
}
```

**終了時刻の丸め**:
```typescript
// 例: 17:12 → 17:00
// 例: 17:18 → 17:15
// 例: 17:47 → 17:45

const formatEndTime = (time: Moment): Date => {
  const minute = time.minute()
  if (minute <= 15) {
    return startOf("hour")
  } else if (minute <= 30) {
    return startOf("hour").add(15, "minute")
  } else if (minute <= 45) {
    return startOf("hour").add(30, "minute")
  } else {
    return startOf("hour").add(45, "minute")
  }
}
```

### 時間計算ロジック

#### 1. 勤務時間計算
```typescript
// 時間単位で返す (例: 8.5時間)
const getDuration = (start: Moment, finish: Moment): number => {
  return finish.diff(start, "minute") / 60
}
```

#### 2. 残業時間計算
```typescript
// 22時以降の時間を残業とする
const getOverworked = (start: Moment, finish: Moment): number => {
  const tenOclock = start.clone().startOf("day").add(22, "hour")
  const result = finish.diff(tenOclock, "minute") / 60
  return result < 0 ? 0 : result
}
```

#### 3. 週間勤務時間 (平日のみ)
```typescript
// 土日を除く合計時間
const getWeeklyHours = (shifts: ShiftDoc[]): number => {
  let totalTime = 0
  for (const shift of shifts) {
    const dayOfWeek = moment(shift.startTime).day()
    if (dayOfWeek === 6 || dayOfWeek === 0) continue  // 土日除外
    if (!shift.endTime) continue
    totalTime += getDuration(
      moment(shift.startTime), 
      moment(shift.endTime)
    )
  }
  return totalTime
}
```

#### 4. 曜日別勤務時間
```typescript
// 月曜日の合計時間
const getMondayHours = (shifts: ShiftDoc[]): number => {
  let totalTime = 0
  for (const shift of shifts) {
    if (!shift.endTime) continue
    if (moment(shift.endTime).day() === 1) {  // 1 = Monday
      totalTime += getDuration(
        moment(shift.startTime), 
        moment(shift.endTime)
      )
    }
  }
  return totalTime
}
// 火曜〜日曜も同様
```

### アクセスパターン

#### 1. ユーザーの今週シフト取得
```typescript
shiftModel.find({
  userId: userId,
  startTime: {
    $gte: startOfWeek,
    $lte: endOfWeek
  }
}).sort("-startTime").exec()
```

#### 2. 特定日のシフト取得
```typescript
shiftModel.find({
  startTime: {
    $gte: moment(date).subtract(1, 'day').startOf('date').toDate(),
    $lte: moment(date).subtract(1, 'day').endOf('date').toDate()
  }
}).sort("-startTime").limit(50).exec()
```

#### 3. 最新シフト取得
```typescript
shiftModel.find({})
  .sort("-startTime")
  .limit(50)
  .exec()
```

#### 4. 未承認シフト取得
```typescript
shiftModel.find({approved: false})
```

#### 5. シフト作成
```typescript
shiftModel.create({
  userId: userId,
  startTime: formatStartTime(moment()),
  approved: false
})
```

#### 6. シフト終了
```typescript
shiftModel.findByIdAndUpdate(
  shiftId,
  { endTime: formatEndTime(moment()) },
  { new: true }
)
```

#### 7. 承認
```typescript
shiftModel.findByIdAndUpdate(
  shiftId,
  { approved: true },
  { new: true }
)
```

### インデックス

#### 必要なインデックス (推奨)

```javascript
// 1. Primary Key (自動作成)
db.shift.createIndex({ "_id": 1 })

// 2. ユーザー別シフト検索用 (最重要)
db.shift.createIndex({ "userId": 1, "startTime": -1 })

// 3. 日付範囲検索用
db.shift.createIndex({ "startTime": -1 })

// 4. 未承認シフト検索用
db.shift.createIndex({ "approved": 1, "startTime": -1 })

// 5. 複合インデックス (ユーザー + 承認状態)
db.shift.createIndex({ "userId": 1, "approved": 1, "startTime": -1 })
```

**現状**: インデックス未設定の可能性が高い (パフォーマンス課題)

### データサイズ推定

#### 1レコードあたりのサイズ
```json
{
  "_id": "507f1f77bcf86cd799439011",     // 12 bytes
  "userId": "507f1f77bcf86cd799439011",  // 24 bytes (文字列)
  "startTime": ISODate("2024-01-01T09:00:00Z"),  // 8 bytes
  "endTime": ISODate("2024-01-01T17:00:00Z"),    // 8 bytes
  "approved": false                      // 1 byte
}
```

- **1レコード**: 約53 bytes

#### 総容量推定

**シナリオA: 10ユーザー、週5日勤務**
- 1週間: 50シフト
- 1年間: 2,600シフト
- 総容量: 約138 KB

**シナリオB: 50ユーザー、週5日勤務**
- 1週間: 250シフト
- 1年間: 13,000シフト
- 総容量: 約689 KB

**3年間データ保持想定**: 約2 MB (50ユーザー)

---

## 🔑 LandingPage Collection

### コレクション情報
- **MongoDB Collection名**: `landing-page`
- **Mongoose Model名**: `landing`
- **用途**: ランディングページ認証パスワード保存

### スキーマ定義

#### TypeScript Interface
```typescript
export interface LandingPageDoc extends mongoose.Document {
  password: string  // SHA-512ハッシュ
}
```

#### Mongoose Schema
```typescript
const landingSchema = new mongoose.Schema({
  password: String
})
```

### フィールド詳細

| フィールド | 型 | 必須 | デフォルト | 説明 |
|-----------|-----|------|-----------|------|
| `_id` | ObjectId | ✅ | 自動生成 | MongoDB自動生成ID |
| `password` | String | ✅ | - | SHA-512ハッシュ化パスワード |

### ビジネスルール

1. **レコード数**
   - 常に1レコードのみ存在
   - 全スタッフ共通のパスワード

2. **用途**
   - スタッフがアプリにアクセスする際の初回認証
   - 管理者認証とは別

3. **パスワード変更**
   - 管理者が `/api/manage/landingPage` で変更可能
   - 現在のパスワードで検証 → 新しいパスワードで更新

### アクセスパターン

#### 1. パスワード認証
```typescript
landingModel.findOne({
  password: hashPassword(inputPassword)
})
```

#### 2. パスワード変更
```typescript
landingModel.findOneAndUpdate(
  { password: hashPassword(currentPassword) },
  { password: hashPassword(newPassword) }
)
```

### インデックス

```javascript
// 1. Primary Key (自動作成)
db.landing.createIndex({ "_id": 1 })

// 2. パスワード検索用 (推奨)
db.landing.createIndex({ "password": 1 })
```

### データサイズ推定

#### 1レコードあたりのサイズ
```json
{
  "_id": "507f1f77bcf86cd799439011",                                    // 12 bytes
  "password": "abc123...xyz"  // 128 bytes (SHA-512)
}
```

- **総容量**: 約140 bytes (1レコードのみ)

---

## 🔗 リレーションシップ

### Shift → User (Referenced)

```mermaid
erDiagram
    USER ||--o{ SHIFT : has
    USER {
        ObjectId _id PK
        string firstName
        boolean isWorking
        boolean isManager
        string password
        number priority
    }
    SHIFT {
        ObjectId _id PK
        string userId FK
        date startTime
        date endTime
        boolean approved
    }
```

**リレーション方式**: **Referenced** (参照型)

**理由**:
1. **データの独立性**: User と Shift は独立して更新可能
2. **データ重複回避**: ユーザー情報の冗長性排除
3. **柔軟性**: シフトデータの大量蓄積に対応

**結合方法** (アプリケーション側):
```typescript
const shifts = await shiftModel.find({...}).exec()
const users = await userModel.find({}).exec()

const formattedShifts = shifts.map(shift => {
  const user = users.find(u => u.id === shift.userId)
  return {
    id: shift.id,
    firstName: user.firstName,
    startTime: shift.startTime,
    endTime: shift.endTime,
    approved: shift.approved,
    totalHours: getDuration(...)
  }
})
```

### Embedded vs Referenced の比較

| 方式 | メリット | デメリット | 現行 |
|------|---------|-----------|------|
| **Embedded** | 1回のクエリで取得可能 | データ重複、更新複雑 | ❌ |
| **Referenced** | データ正規化、更新容易 | 複数クエリ必要 | ✅ |

**現行システムの課題**:
- N+1問題が発生 (shifts取得 → 各shiftごとにuserを検索)
- アプリケーション側で結合処理が必要

**DynamoDB移行時の改善案**:
- Single-table design で1回のQueryで取得
- GSI活用で効率的なアクセスパターン実現

---

## 📈 データサイズ総計

### コレクション別サイズ

| コレクション | レコード数 | 1レコード | 総容量 |
|------------|-----------|----------|--------|
| User | 50 | 50 bytes | 2.5 KB |
| Shift (1年) | 13,000 | 53 bytes | 689 KB |
| Shift (3年) | 39,000 | 53 bytes | 2 MB |
| LandingPage | 1 | 140 bytes | 140 bytes |
| **合計 (3年)** | **39,051** | - | **約2.7 MB** |

### MongoDB Atlas M2 プランとの比較

**MongoDB Atlas M2 (現行)**:
- ストレージ: 2GB
- RAM: 2GB
- 月額: $9

**使用率**: 約0.13% (2.7MB / 2GB)

**DynamoDB移行後のコスト比較**:
- DynamoDB: 25GB無料 → **$0**
- MongoDB Atlas M2: $9/月
- **年間削減額**: $108

---

## 🔍 パフォーマンス分析

### クエリパフォーマンス課題

#### 1. インデックス未設定
**影響**:
- 全コレクションスキャンが発生
- レコード数増加に伴いパフォーマンス劣化

**推奨対策**:
```javascript
// User Collection
db.users.createIndex({ "priority": 1 })
db.users.createIndex({ "isManager": 1, "priority": 1 })

// Shift Collection
db.shift.createIndex({ "userId": 1, "startTime": -1 })
db.shift.createIndex({ "startTime": -1 })
db.shift.createIndex({ "approved": 1, "startTime": -1 })
```

#### 2. N+1 クエリ問題
**現状**:
```typescript
// 1. シフト取得
const shifts = await shiftModel.find({...}).exec()  // 1回

// 2. ユーザー取得
const users = await userModel.find({}).exec()  // 1回

// 3. アプリケーション側で結合 (O(n*m))
```

**改善案 (MongoDB $lookup)**:
```javascript
db.shift.aggregate([
  {
    $lookup: {
      from: "wagaya-shift",
      localField: "userId",
      foreignField: "_id",
      as: "user"
    }
  },
  { $unwind: "$user" }
])
```

#### 3. Limit未使用クエリ
**課題**:
```typescript
// 全ユーザー取得 (limitなし)
userModel.find({}).exec()
```

**影響**: データ量増加時のメモリ圧迫

---

## 🚀 DynamoDB移行計画

### テーブル設計案

#### Single-table Design

**Primary Key構成**:
- **PK**: `USER#{userId}` または `SHIFT#{shiftId}`
- **SK**: `PROFILE` または `DATE#{date}`

**GSI設計**:

**GSI1: ユーザー別シフト検索**
- PK: `userId`
- SK: `startTime`

**GSI2: 日付範囲検索**
- PK: `DATE#{date}`
- SK: `startTime`

**GSI3: 承認状態検索**
- PK: `approved`
- SK: `startTime`

### アクセスパターンマッピング

| MongoDB Query | DynamoDB Operation |
|--------------|-------------------|
| `find({userId, startTime: {$gte, $lte}})` | Query GSI1 |
| `find({startTime: {$gte, $lte}})` | Query GSI2 |
| `find({approved: false})` | Query GSI3 |
| `findById(userId)` | GetItem |
| `find({}).sort({priority})` | Query + Client-side sort |

### データ移行手順

#### 1. エクスポート
```bash
# User Collection
mongoexport --uri="mongodb+srv://..." \
  --collection=users \
  --db=wagaya-shift \
  --out=users.json

# Shift Collection
mongoexport --uri="mongodb+srv://..." \
  --collection=shift \
  --db=user-shift \
  --out=shifts.json
```

#### 2. 変換
```typescript
// User → DynamoDB Item
{
  PK: `USER#${_id}`,
  SK: `PROFILE`,
  type: "USER",
  userId: _id.toString(),
  firstName: firstName,
  isWorking: isWorking,
  isManager: isManager,
  priority: priority || 999,
  // password は Cognito 移行後不要
}

// Shift → DynamoDB Item
{
  PK: `SHIFT#${_id}`,
  SK: `DATE#${startTime.toISOString().split('T')[0]}`,
  type: "SHIFT",
  shiftId: _id.toString(),
  userId: userId,
  startTime: startTime.toISOString(),
  endTime: endTime?.toISOString(),
  approved: approved,
  GSI1PK: userId,
  GSI1SK: startTime.toISOString(),
  GSI2PK: `DATE#${startTime.toISOString().split('T')[0]}`,
  GSI2SK: startTime.toISOString(),
  GSI3PK: approved ? "APPROVED" : "PENDING",
  GSI3SK: startTime.toISOString()
}
```

#### 3. インポート
```typescript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, BatchWriteCommand } from "@aws-sdk/lib-dynamodb";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

// 25件ずつバッチ書き込み
const batchWrite = async (items: any[]) => {
  const chunks = [];
  for (let i = 0; i < items.length; i += 25) {
    chunks.push(items.slice(i, i + 25));
  }
  
  for (const chunk of chunks) {
    await client.send(new BatchWriteCommand({
      RequestItems: {
        [TABLE_NAME]: chunk.map(item => ({
          PutRequest: { Item: item }
        }))
      }
    }));
  }
};
```

### データ整合性検証

```typescript
// レコード数確認
const mongoUserCount = await userModel.countDocuments()
const mongoShiftCount = await shiftModel.countDocuments()

const dynamoUserCount = await dynamodb.scan({
  TableName: TABLE_NAME,
  FilterExpression: "#type = :type",
  ExpressionAttributeNames: { "#type": "type" },
  ExpressionAttributeValues: { ":type": "USER" }
}).then(res => res.Count)

console.log(`Users: MongoDB=${mongoUserCount}, DynamoDB=${dynamoUserCount}`)
```