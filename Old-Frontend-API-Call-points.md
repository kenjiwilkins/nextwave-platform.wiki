# フロントエンドAPI呼び出しパターン分析

## ドキュメント概要

このドキュメントは、既存のReact + Express + MongoDBアプリケーション（wagaya-staff）のフロントエンドAPI呼び出しパターンを分析し、Next.js + Lambda + DynamoDBへの移行に必要な情報をまとめています。

**分析対象リポジトリ**: [kenjiwilkins/wagaya-staff](https://github.com/kenjiwilkins/wagaya-staff)

---

## 目次

1. [アーキテクチャ概要](#アーキテクチャ概要)
2. [認証パターン](#認証パターン)
3. [APIエンドポイント一覧](#apiエンドポイント一覧)
4. [状態管理パターン](#状態管理パターン)
5. [Next.js移行マッピング](#nextjs移行マッピング)

---

## アーキテクチャ概要

### 現行システム

```
React (Class Components)
  ↓ axios
Express API (Node.js < 16)
  ↓
MongoDB Atlas
```

### 技術スタック
- **フロントエンド**: React 17以下（Class Component中心）
- **HTTP クライアント**: axios
- **状態管理**: Redux
- **UIライブラリ**: Material-UI v4
- **認証**: Cookie-based Session

### アプリケーション構造

```
client/src/
├── App.js                    # メインアプリケーション（認証状態管理）
├── pages/
│   ├── LandingPage.js       # メインダッシュボード
│   ├── LandingLogin.js      # ランディング認証
│   └── ManagementPage.js    # 管理者ページ
└── components/
    ├── UserList.js          # ユーザーリスト
    ├── StartWork.js         # 勤務開始
    ├── FinishWork.js        # 勤務終了
    ├── ShiftsTab.js         # シフト管理タブ
    ├── UsersTab.js          # ユーザー管理タブ
    └── ManageTab.js         # システム管理タブ
```

---

## 認証パターン

### 2段階認証システム

既存システムは**2段階の認証**を実装しています：

#### 1. ランディングページ認証（App.js）

```javascript
// POST /api/landingPage
axios.post(`${URL()}/api/landingPage`, {password: password})
  .then(res => {
    if(res.data._id) {
      this.props.accessGranted()  // Redux action
    }
  })
```

**特徴:**
- 全ユーザー共通のパスワード
- 認証成功時、Reduxの`access_state`を更新
- ローカルストレージでexpired_at（有効期限12時間）を管理
- Cookie-basedセッション

#### 2. 管理者認証（ManagementPage.js）

```javascript
// POST /api/auth
axios.post(`${URL()}/api/auth`, 
  {id: userId, password: password}, 
  {withCredentials: true}
)
  .then(res => {
    if(res.status === 201) {
      this.setState({loginStatus: true})
    }
  })
```

**特徴:**
- 管理者ユーザー専用
- ユーザーIDとパスワードで認証
- Cookie-based セッション（`withCredentials: true`）
- セッションチェック: `GET /api/auth`

#### セッションチェック

```javascript
// GET /api/auth (withCredentials: true)
axios.get(`${URL()}/api/auth`, {withCredentials: true})
  .then(res => {
    if(res.data.message === "logged in") {
      // 認証済み
    }
  })
```

### Next.js + Cognitoへの移行戦略

```typescript
// 新システム: AWS Cognito統合

// 1. ランディング認証 → Cognito User Pool（パスワードのみ）
//    ユーザー名は固定値（例: "landing-user"）

// 2. 管理者認証 → Cognito User Pool（個別ユーザー）
//    各管理者が独自のユーザー名・パスワードを持つ

// 3. セッション管理 → JWT Token（Cognito ID Token）
//    Cookie-based → Token-based（localStorage or sessionStorage）
```

---

## APIエンドポイント一覧

### 1. 認証関連

| メソッド | エンドポイント | リクエスト | レスポンス | 使用箇所 |
|---------|---------------|-----------|----------|---------|
| POST | `/api/landingPage` | `{password: string}` | `{_id: string}` | App.js |
| POST | `/api/auth` | `{id: string, password: string}` | 201 / 401 | ManagementPage.js |
| GET | `/api/auth` | - | `{message: "logged in"}` | ManagementPage.js |
| GET | `/api/auth/logout` | - | - | LandingPage.js |

### 2. ユーザー管理

| メソッド | エンドポイント | リクエスト | レスポンス | 使用箇所 |
|---------|---------------|-----------|----------|---------|
| GET | `/api/users/all` | - | `{users: User[], sortedUsers: User[]}` | LandingPage.js, UsersTab.js |
| GET | `/api/users/shift/:userId` | - | `{shifts: Shift[], totalHours: number, ...}` | LandingPage.js, UsersTab.js |
| POST | `/api/manage/createUser` | `{newUser: User}` | 201 | UsersTab.js |
| POST | `/api/manage/updateUser/:userId` | `{newUser: User}` | 200 | UsersTab.js |
| POST | `/api/manage/deleteUser/:userId` | - | 200 | UsersTab.js |

**User型:**
```typescript
interface User {
  _id: string          // → DynamoDB: userId (PK)
  firstName: string
  isManager: boolean
  isWorking: boolean
  password?: string    // 管理者のみ
  priority: number     // 表示順序
}
```

### 3. シフト管理

| メソッド | エンドポイント | リクエスト | レスポンス | 使用箇所 |
|---------|---------------|-----------|----------|---------|
| POST | `/api/startShift/:userId` | - | `{message: "successful", id: string}` | LandingPage.js |
| POST | `/api/finishShift/:shiftId` | `{startTime: Date, finishTime: Date}` | `{message: "successful", id: string}` | LandingPage.js |
| GET | `/api/manage/shifts/all` | - | `{shifts: Shift[]}` | ShiftsTab.js |
| GET | `/api/manage/shifts/date/:date` | - | `{shifts: Shift[]}` | ShiftsTab.js |
| POST | `/api/manage/approve/:shiftId` | - | `{message: string}` | ShiftsTab.js |
| POST | `/api/manage/approveall` | - | - | ShiftsTab.js |
| POST | `/api/manage/updateShift/:shiftId` | `{newShift: {startTime: Date, endTime: Date}}` | 200 | ShiftsTab.js |
| POST | `/api/manage/deleteShift/:shiftId` | - | 200 | ShiftsTab.js |

**Shift型:**
```typescript
interface Shift {
  id: string             // → DynamoDB: shiftId (PK)
  userId: string         // → GSI
  firstName: string
  startTime: Date
  endTime: Date
  totalHours: number
  approved: boolean
}

interface UserShiftInfo {
  shifts: Shift[]
  totalHours: number
  totalOverworkHours: number
  totalSaturdayHours: number
  totalSundayHours: number
  totalWeeklyHours: number
}
```

### 4. レポート・管理

| メソッド | エンドポイント | リクエスト | レスポンス | 使用箇所 |
|---------|---------------|-----------|----------|---------|
| GET | `/api/manage/download/totalperuser/:date` | - | `{csvObjects: Array}` | ManageTab.js |
| POST | `/api/manage/landingPage` | `{currentPassword: string, newPassword: string}` | 200 | ManageTab.js |

---

## 状態管理パターン

### Redux State

```javascript
// Reduxストアの構造
{
  access_state: {
    access: boolean,        // ランディング認証状態
    expired_at: Date        // 有効期限（12時間）
  },
  login_state: {
    // 管理者ログイン状態
  }
}
```

### Component State（主要なもの）

#### LandingPage.js
```javascript
state = {
  users: [],                   // 全ユーザー
  selectedUserId: "0",         // 選択中のユーザーID
  selectedUser: undefined,     // 選択中のユーザーオブジェクト
  selectedUserShifts: [],      // 選択ユーザーのシフト
  selectedUserInfos: undefined // 選択ユーザーの集計情報
}
```

#### ShiftsTab.js
```javascript
state = {
  shifts: [],             // シフトリスト
  newStartTime: Date,     // 編集用開始時刻
  newEndTime: Date,       // 編集用終了時刻
  shiftDate: Date,        // フィルタ用日付
  selectedShift: Shift    // 編集中のシフト
}
```

#### UsersTab.js
```javascript
state = {
  users: [],              // 全ユーザー
  selectedUser: number,   // 展開中のユーザーインデックス
  selectedUserInfo: {},   // 選択ユーザーの詳細
  dialogUser: User,       // ダイアログ表示中のユーザー
  updateUserInfo: User    // 更新用ユーザー情報
}
```

---

## Next.js移行マッピング

### ページ構造の変換

| 既存 | Next.js App Router | 役割 |
|-----|-------------------|-----|
| `App.js` + `LandingLogin.js` | `app/page.tsx` | ランディング認証 |
| `LandingPage.js` | `app/dashboard/page.tsx` | メインダッシュボード |
| `ManagementPage.js` + `LoginForm.js` | `app/admin/page.tsx` | 管理者ログイン |
| `ShiftsTab.js` | `app/admin/shifts/page.tsx` | シフト管理 |
| `UsersTab.js` | `app/admin/users/page.tsx` | ユーザー管理 |
| `ManageTab.js` | `app/admin/settings/page.tsx` | システム設定 |

### APIクライアントの実装例

```typescript
// lib/api-client.ts
import { fetchAuthSession } from "aws-amplify/auth";

const API_URL = process.env.NEXT_PUBLIC_API_URL;

export class ApiClient {
  private async getAuthHeader(): Promise<Record> {
    try {
      const session = await fetchAuthSession();
      const token = session.tokens?.idToken?.toString();
      return token ? { Authorization: `Bearer ${token}` } : {};
    } catch {
      return {};
    }
  }

  async request(
    endpoint: string,
    options?: RequestInit
  ): Promise {
    const authHeader = await this.getAuthHeader();
    
    const response = await fetch(`${API_URL}${endpoint}`, {
      ...options,
      headers: {
        "Content-Type": "application/json",
        ...authHeader,
        ...options?.headers,
      },
    });

    if (!response.ok) {
      throw new Error(`API Error: ${response.status}`);
    }

    return response.json();
  }

  // ユーザー管理
  async getAllUsers() {
    return this.request('/users/all');
  }

  async getUserShifts(userId: string) {
    return this.request(`/users/shift/${userId}`);
  }

  // シフト管理
  async startShift(userId: string) {
    return this.request(
      `/startShift/${userId}`,
      { method: 'POST' }
    );
  }

  async finishShift(shiftId: string, startTime: Date, finishTime: Date) {
    return this.request(
      `/finishShift/${shiftId}`,
      {
        method: 'POST',
        body: JSON.stringify({ startTime, finishTime }),
      }
    );
  }

  // 管理者機能
  async getAllShifts() {
    return this.request('/manage/shifts/all');
  }

  async approveShift(shiftId: string) {
    return this.request(
      `/manage/approve/${shiftId}`,
      { method: 'POST' }
    );
  }

  async updateShift(shiftId: string, newShift: {startTime: Date, endTime: Date}) {
    return this.request(
      `/manage/updateShift/${shiftId}`,
      {
        method: 'POST',
        body: JSON.stringify({ newShift }),
      }
    );
  }

  async deleteShift(shiftId: string) {
    return this.request(
      `/manage/deleteShift/${shiftId}`,
      { method: 'POST' }
    );
  }

  async createUser(newUser: User) {
    return this.request(
      '/manage/createUser',
      {
        method: 'POST',
        body: JSON.stringify({ newUser }),
      }
    );
  }

  async updateUser(userId: string, newUser: User) {
    return this.request(
      `/manage/updateUser/${userId}`,
      {
        method: 'POST',
        body: JSON.stringify({ newUser }),
      }
    );
  }

  async deleteUser(userId: string) {
    return this.request(
      `/manage/deleteUser/${userId}`,
      { method: 'POST' }
    );
  }
}

export const apiClient = new ApiClient();
```

### React HooksでのAPI呼び出し例

```typescript
// hooks/useUsers.ts
'use client';

import { useState, useEffect } from 'react';
import { apiClient } from '@/lib/api-client';

export function useUsers() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const fetchUsers = async () => {
    try {
      setLoading(true);
      const data = await apiClient.getAllUsers();
      setUsers(data.sortedUsers);
    } catch (err) {
      setError(err as Error);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchUsers();
  }, []);

  return { users, loading, error, refetch: fetchUsers };
}

// hooks/useUserShifts.ts
export function useUserShifts(userId: string | null) {
  const [shifts, setShifts] = useState([]);
  const [userInfo, setUserInfo] = useState(null);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (!userId || userId === "0") return;

    const fetchShifts = async () => {
      setLoading(true);
      try {
        const data = await apiClient.getUserShifts(userId);
        setShifts(data.shifts);
        setUserInfo(data);
      } catch (error) {
        console.error(error);
      } finally {
        setLoading(false);
      }
    };

    fetchShifts();
  }, [userId]);

  return { shifts, userInfo, loading };
}
```

### Server Components でのAPI呼び出し例

```typescript
// app/admin/shifts/page.tsx (Server Component)
import { apiClient } from '@/lib/api-client';
import ShiftsList from '@/components/ShiftsList';

export default async function ShiftsPage() {
  // Server Componentでの直接データ取得
  const { shifts } = await apiClient.getAllShifts();

  return (
    
      Shifts Management
      
    
  );
}
```

---

## DynamoDBテーブル設計への変換

### アクセスパターン分析

#### 既存のMongoDBクエリパターン

```javascript
// 1. ユーザー全取得（ソート付き）
db.users.find().sort({priority: 1, firstName: 1})

// 2. ユーザーIDでシフト取得
db.shifts.find({userId: userId}).sort({startTime: -1})

// 3. 日付でシフト取得
db.shifts.find({startTime: {$gte: date, $lt: nextDate}})

// 4. 未承認シフト取得
db.shifts.find({approved: false})

// 5. ユーザーの集計情報取得
db.shifts.aggregate([
  {$match: {userId: userId}},
  {$group: {_id: "$userId", totalHours: {$sum: "$totalHours"}}}
])
```

### DynamoDB設計案

#### Single-Table Design

```typescript
// テーブル名: nextwave-platform-{stage}

// Primary Key
PK: string  // Partition Key
SK: string  // Sort Key

// GSI (Global Secondary Index)
GSI1PK: string
GSI1SK: string

// データ型パターン

// 1. User
{
  PK: "USER#${userId}",
  SK: "METADATA",
  GSI1PK: "USERS",
  GSI1SK: "PRIORITY#${priority}#${firstName}",
  entityType: "User",
  userId: string,
  firstName: string,
  isManager: boolean,
  isWorking: boolean,
  priority: number,
  passwordHash?: string,  // 管理者のみ
  createdAt: string,
  updatedAt: string,
}

// 2. Shift
{
  PK: "USER#${userId}",
  SK: "SHIFT#${startTime}#${shiftId}",
  GSI1PK: "SHIFT#${YYYY-MM-DD}",
  GSI1SK: "USER#${userId}",
  entityType: "Shift",
  shiftId: string,
  userId: string,
  firstName: string,
  startTime: string,  // ISO 8601
  endTime: string,    // ISO 8601
  totalHours: number,
  approved: boolean,
  createdAt: string,
  updatedAt: string,
}

// 3. Landing Password (システム設定)
{
  PK: "CONFIG#LANDING",
  SK: "PASSWORD",
  entityType: "Config",
  passwordHash: string,
  updatedAt: string,
}
```

#### アクセスパターンとクエリ

| アクセスパターン | DynamoDB クエリ | インデックス |
|----------------|-----------------|------------|
| 全ユーザー取得（ソート付き） | Query: GSI1PK="USERS", sort by GSI1SK | GSI1 |
| ユーザーのシフト取得 | Query: PK="USER#${userId}", SK begins_with "SHIFT#" | Primary |
| 日付でシフト取得 | Query: GSI1PK="SHIFT#${date}" | GSI1 |
| ユーザー詳細取得 | GetItem: PK="USER#${userId}", SK="METADATA" | Primary |
| シフト詳細取得 | GetItem: PK="USER#${userId}", SK="SHIFT#${startTime}#${shiftId}" | Primary |

---

## 移行時の注意点

### 1. 認証の変更

**既存**: Cookie-based Session
```javascript
axios.post(url, data, {withCredentials: true})
```

**新規**: JWT Token-based
```typescript
// Cognito IDトークンを使用
const session = await fetchAuthSession();
const token = session.tokens?.idToken?.toString();

fetch(url, {
  headers: {
    'Authorization': `Bearer ${token}`
  }
})
```

### 2. 日付処理

**既存**: moment.js
```javascript
moment().format("YYYY-MM-DD")
moment(date).diff(moment(), "milliseconds")
```

**新規**: date-fns または dayjs
```typescript
import { format, differenceInMilliseconds } from 'date-fns';

format(new Date(), "yyyy-MM-dd")
differenceInMilliseconds(date, new Date())
```

### 3. 状態管理

**既存**: Redux（App.jsのaccess_state）
```javascript
this.props.accessGranted()
this.props.accessExpired()
```

**新規**: React Context または Zustand
```typescript
// Context API
const { isAuthenticated, login, logout } = useAuth();

// または Zustand
const { isAuthenticated, login, logout } = useAuthStore();
```

### 4. Class Component → Function Component

**既存**:
```javascript
class LandingPage extends React.Component {
  componentDidMount() {
    this.getUserData()
  }
  
  getUserData() {
    axios.get(url).then(res => {
      this.setState({users: res.data})
    })
  }
}
```

**新規**:
```typescript
function LandingPage() {
  const [users, setUsers] = useState([]);
  
  useEffect(() => {
    getUserData();
  }, []);
  
  const getUserData = async () => {
    const data = await apiClient.getAllUsers();
    setUsers(data.sortedUsers);
  };
}
```

### 5. Material-UI v4 → v5/v6 or shadcn/ui

**既存**: Material-UI v4
```javascript
import { Button, Grid } from '@material-ui/core';
import { makeStyles } from '@material-ui/styles';
```

**新規**: Material-UI v6 または shadcn/ui
```typescript
// Material-UI v6
import { Button, Grid } from '@mui/material';
import { styled } from '@mui/material/styles';

// または shadcn/ui + Tailwind
import { Button } from '@/components/ui/button';
```

### 6. ページリロードの削除

**既存**: `window.location.reload()`を多用
```javascript
window.location.reload()
```

**新規**: 状態更新でリアクティブに対応
```typescript
// リロード不要
await apiClient.startShift(userId);
refetchUsers();  // データ再取得
```

---

## 移行優先順位

### Phase 1: 基本機能（Week 8-9）
1. ✅ ランディング認証（Cognito統合）
2. ✅ ユーザーリスト表示
3. ✅ シフト開始/終了

### Phase 2: 管理機能（Week 9-10）
4. ✅ 管理者認証
5. ✅ シフト一覧・編集
6. ✅ ユーザー管理（CRUD）

### Phase 3: 高度な機能（Week 10）
7. ✅ 日付フィルタ
8. ✅ CSV エクスポート
9. ✅ 承認フロー
10. ✅ パスワード変更

---

## まとめ

### 主要なAPI呼び出しパターン

1. **認証**: 2段階認証（ランディング + 管理者）
2. **ユーザー管理**: CRUD + シフト情報取得
3. **シフト管理**: 開始/終了、承認、編集、削除
4. **レポート**: CSV エクスポート

### Next.js移行のポイント

- **認証**: Cookie → JWT Token（Cognito）
- **状態管理**: Redux → Context API or Zustand
- **コンポーネント**: Class → Function with Hooks
- **UIライブラリ**: Material-UI v4 → v6 or shadcn/ui
- **日付処理**: moment.js → date-fns
- **API呼び出し**: axios → fetch (APIクライアントラッパー)

### DynamoDB設計の要点

- **Single-Table Design**: USER + SHIFT を1テーブルに
- **GSI活用**: ソート順序、日付フィルタに対応
- **アクセスパターン**: 既存のMongoDBクエリを完全カバー

---