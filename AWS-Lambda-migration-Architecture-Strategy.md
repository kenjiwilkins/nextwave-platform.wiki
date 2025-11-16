# AWS Lambda移行アーキテクチャ戦略

## ドキュメント概要

このドキュメントは、Heroku + Express.jsのモノリシックAPIをAWS Lambdaに移行する際のアーキテクチャ方針を定義します。**小規模チーム（5人）のメンテナンス性を最重要視**した実践的な戦略を提示します。

---

## 目次

1. [現状分析](#現状分析)
2. [アーキテクチャ選択肢の比較](#アーキテクチャ選択肢の比較)
3. [推奨アーキテクチャ: ハイブリッドモノリス](#推奨アーキテクチャハイブリッドモノリス)
4. [関数分割方針](#関数分割方針)
5. [共通ロジックの配置](#共通ロジックの配置)
6. [実装ガイドライン](#実装ガイドライン)
7. [メンテナンス戦略](#メンテナンス戦略)

---

## 現状分析

### 既存システムの構造

```
Express.js (単一プロセス)
├── 28個のエンドポイント
├── 共通ミドルウェア（認証、CORS、エラーハンドリング）
├── Passport認証
├── Mongoose ODM
└── timeHelper（ビジネスロジック）
```

### エンドポイント分類（28個）

| カテゴリ | エンドポイント数 | 特徴 |
|---------|----------------|------|
| 認証 | 4 | Cookie-based Session、頻繁なアクセス |
| ユーザー管理 | 5 | CRUD操作、低頻度 |
| シフト管理 | 10 | CRUD操作、中頻度 |
| レポート/CSV | 2 | 重い処理、低頻度 |
| ヘルスチェック | 1 | 軽量、高頻度 |
| テスト用 | 1 | 開発環境のみ |

### 既存の課題

1. **モノリシックな依存関係**: 全エンドポイントがMongoose、Passport、timeHelperに依存
2. **共通ミドルウェアの多用**: CORS、Session、認証チェックが全てに適用
3. **Cold Start**: 現在は不要だが、Lambda化で懸念事項に
4. **デプロイの不安**: 1つの変更で全体に影響

---

## アーキテクチャ選択肢の比較

### 選択肢1: 完全マイクロサービス（❌ 非推奨）

**概要**: エンドポイントごとに独立したLambda関数

```
API Gateway
├── /api/users/all → Lambda: users-list
├── /api/users/shift/:id → Lambda: user-shifts
├── /api/startShift/:id → Lambda: shift-start
├── /api/finishShift/:id → Lambda: shift-finish
├── ... (28個の関数)
```

#### メリット
- ✅ 完全な独立性
- ✅ デプロイリスクの分散
- ✅ 関数ごとの最適化

#### デメリット（致命的）
- ❌ **関数数が28個**: 管理コストが高すぎる
- ❌ **共通ロジックの重複**: DynamoDBクライアント、認証、エラーハンドリングを各関数に実装
- ❌ **型定義の分散**: 共通の型を28箇所で管理
- ❌ **デプロイ時間の増加**: 28関数の個別デプロイ
- ❌ **小規模チームには過剰**: 5人チームで28関数は負担

#### 結論
**小規模チームには不適切。管理コストがメリットを上回る。**

---

### 選択肢2: 単一モノリス（⚠️ 条件付き推奨）

**概要**: Express.js全体を1つのLambda関数にラップ

```
API Gateway
└── /{proxy+} → Lambda: express-monolith
                 └── Express App (全28エンドポイント)
```

#### メリット
- ✅ **最小限の変更**: Expressをそのまま使用
- ✅ **既存コードの再利用**: ミドルウェア、ルーティングがそのまま動作
- ✅ **開発速度**: 移行が最速
- ✅ **メンテナンス性**: 既存チームの知識がそのまま活かせる

#### デメリット
- ❌ **Cold Start**: 全依存関係のロードで初回レスポンス遅延（500ms-2s）
- ❌ **デプロイリスク**: 1つの変更で全体に影響
- ❌ **関数サイズ**: 50MB超の可能性（Lambda制限: 250MB unzipped）
- ❌ **リソース効率**: 軽量なエンドポイントも重い関数を起動

#### 改善策
```typescript
// aws-serverless-express を使用
import serverlessExpress from '@codegenie/serverless-express';
import app from './express-app';

export const handler = serverlessExpress({ app });
```

#### 結論
**移行初期フェーズには有効。段階的な分割を前提とする。**

---

### 選択肢3: ハイブリッドモノリス（✅ 推奨）

**概要**: 機能ドメインごとに適切にグループ化

```
API Gateway
├── /api/auth/* → Lambda: auth-handler (4エンドポイント)
├── /api/users/* → Lambda: users-handler (5エンドポイント)
├── /api/manage/shifts/* → Lambda: shifts-handler (8エンドポイント)
├── /api/manage/users/* → Lambda: user-management-handler (3エンドポイント)
├── /api/manage/download/* → Lambda: reports-handler (2エンドポイント)
├── /api/startShift/:id → Lambda: shift-operations (2エンドポイント)
├── /api/finishShift/:id → ↑ 同じ関数
└── /api/landingPage → Lambda: landing-auth (1エンドポイント)
```

**関数数: 7個**（管理可能な規模）

#### メリット
- ✅ **適切な粒度**: 関連機能をまとめ、管理可能な数に抑制
- ✅ **共通ロジックの共有**: パッケージ化により重複を削減
- ✅ **選択的最適化**: 重い処理（reports）だけ独立
- ✅ **段階的移行**: ドメインごとに移行可能
- ✅ **Cold Start対策**: 軽量な関数は高速起動
- ✅ **小規模チームに最適**: 7関数なら5人チームで管理可能

#### デメリット
- ⚠️ 初期設計が必要（ただし本ドキュメントで提供）
- ⚠️ ドメイン境界の判断

#### 結論
**小規模チームに最適。メンテナンス性とパフォーマンスのバランスが取れている。**

---

## 推奨アーキテクチャ: ハイブリッドモノリス

### 全体構成

```
nextwave-platform/
├── packages/
│   ├── core/                    # 共通ロジック
│   │   ├── src/
│   │   │   ├── auth/           # 認証関連
│   │   │   │   ├── cognito.ts
│   │   │   │   ├── jwt-verifier.ts
│   │   │   │   └── middleware.ts
│   │   │   ├── database/       # DynamoDB操作
│   │   │   │   ├── client.ts
│   │   │   │   ├── users.ts
│   │   │   │   └── shifts.ts
│   │   │   ├── utils/          # ユーティリティ
│   │   │   │   ├── time-helper.ts
│   │   │   │   ├── error-handler.ts
│   │   │   │   └── response.ts
│   │   │   └── types/          # 型定義
│   │   │       ├── user.ts
│   │   │       ├── shift.ts
│   │   │       └── api.ts
│   │   └── package.json
│   │
│   └── functions/               # Lambda関数
│       ├── src/
│       │   ├── auth.ts          # 認証ハンドラー（4エンドポイント）
│       │   ├── users.ts         # ユーザーハンドラー（5エンドポイント）
│       │   ├── shifts.ts        # シフト管理（8エンドポイント）
│       │   ├── user-management.ts  # ユーザー管理（3エンドポイント）
│       │   ├── reports.ts       # レポート生成（2エンドポイント）
│       │   ├── shift-operations.ts # シフト操作（2エンドポイント）
│       │   └── landing.ts       # ランディング認証（1エンドポイント）
│       └── package.json
│
└── infra/                       # SST Infrastructure
    └── functions.ts
```

### 関数グループの詳細

#### 1. auth-handler（認証）

**エンドポイント:**
- `POST /api/auth` - 管理者ログイン
- `GET /api/auth` - 認証状態確認
- `GET /api/auth/logout` - ログアウト
- `POST /api/manage/landingPage` - パスワード変更

**理由:**
- 認証関連を1箇所に集約
- 頻繁にアクセスされるためCold Start最小化
- セキュリティロジックの一元管理

**関数サイズ:** 小（< 5MB）
**期待Cold Start:** < 500ms

#### 2. users-handler（ユーザー情報）

**エンドポイント:**
- `GET /api/users/all` - 全ユーザー取得
- `GET /api/users/shift/:id` - ユーザーのシフト取得

**理由:**
- 読み取り専用操作（軽量）
- 認証不要のパブリックエンドポイント
- 高頻度アクセス

**関数サイズ:** 小（< 5MB）
**期待Cold Start:** < 500ms

#### 3. shifts-handler（シフト管理）

**エンドポイント:**
- `GET /api/manage/shifts/all` - 全シフト取得
- `GET /api/manage/shifts/date/:date` - 日付別シフト
- `POST /api/manage/approve/:shiftId` - 承認
- `POST /api/manage/approveall` - 一括承認
- `POST /api/manage/updateShift/:shiftId` - 更新
- `POST /api/manage/deleteShift/:shiftId` - 削除
- `POST /api/manage/createShift/:userId` - 作成

**理由:**
- シフト管理の全操作を集約
- 管理者専用（低頻度）
- 複雑なビジネスロジック

**関数サイズ:** 中（< 10MB）
**期待Cold Start:** < 1s

#### 4. user-management-handler（ユーザー管理）

**エンドポイント:**
- `POST /api/manage/createUser` - ユーザー作成
- `POST /api/manage/updateUser/:userId` - ユーザー更新
- `POST /api/manage/deleteUser/:userId` - ユーザー削除

**理由:**
- CRUD操作を集約
- 管理者専用（低頻度）
- ユーザー管理ロジック

**関数サイズ:** 小（< 5MB）
**期待Cold Start:** < 700ms

#### 5. reports-handler（レポート生成）

**エンドポイント:**
- `GET /api/manage/download/totalperuser/:date` - ユーザー別集計CSV
- `GET /api/manage/download/allShifts/:date` - 全シフトCSV

**理由:**
- **重い処理を分離**（CSVデータ生成）
- 低頻度（週1回程度）
- Cold Startを許容

**関数サイズ:** 大（< 20MB）
**タイムアウト:** 30秒
**期待Cold Start:** 1-2s（許容）

#### 6. shift-operations-handler（シフト操作）

**エンドポイント:**
- `POST /api/startShift/:id` - 勤務開始
- `POST /api/finishShift/:shiftId` - 勤務終了

**理由:**
- **高頻度アクセス**（日常業務）
- トランザクション的操作（複数DB更新）
- 低レイテンシ必須

**関数サイズ:** 小（< 5MB）
**期待Cold Start:** < 500ms
**最適化:** Provisioned Concurrency検討

#### 7. landing-handler（ランディング認証）

**エンドポイント:**
- `POST /api/landingPage` - ランディング認証

**理由:**
- **最高頻度アクセス**（全ユーザーの入口）
- 極めて軽量
- 独立した認証フロー

**関数サイズ:** 極小（< 3MB）
**期待Cold Start:** < 300ms
**最適化:** Provisioned Concurrency必須

---

## 関数分割方針

### 分割の原則

#### 1. ドメイン駆動分割
```
✅ 良い例: 関連する操作をまとめる
/api/manage/shifts/* → shifts-handler

❌ 悪い例: エンドポイントごとに分割
/api/manage/shifts/all → shifts-list
/api/manage/shifts/date/:date → shifts-by-date
```

#### 2. アクセス頻度による分割
```
高頻度（毎日複数回）
  → 独立関数 + Provisioned Concurrency
  例: shift-operations, landing

中頻度（週数回）
  → グループ化
  例: users, shifts

低頻度（月数回）
  → グループ化 or 独立（処理が重い場合）
  例: reports（重いので独立）
```

#### 3. 処理の重さによる分割
```
軽量（< 100ms）
  → 他の軽量処理とグループ化
  例: users-handler

重量（> 1s）
  → 独立
  例: reports-handler（CSV生成）
```

#### 4. セキュリティ境界による分割
```
認証不要
  → users-handler

認証必須（管理者）
  → shifts-handler, user-management-handler

特殊認証
  → landing-handler（独自パスワード）
```

### 関数サイズの方針

#### 目標サイズ

| カテゴリ | サイズ目標 | Cold Start目標 | 例 |
|---------|-----------|---------------|---|
| 極小 | < 3MB | < 300ms | landing |
| 小 | < 5MB | < 500ms | auth, users, user-management, shift-operations |
| 中 | < 10MB | < 1s | shifts |
| 大 | < 20MB | < 2s | reports |

#### サイズ最適化テクニック

1. **依存関係の最小化**
   ```typescript
   // ❌ 悪い例: 全てインポート
   import * as AWS from 'aws-sdk';
   
   // ✅ 良い例: 必要な部分のみ
   import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
   import { DynamoDBDocumentClient, GetCommand } from '@aws-sdk/lib-dynamodb';
   ```

2. **Tree Shaking対応**
   ```json
   // package.json
   {
     "sideEffects": false,
     "exports": {
       "./auth": "./dist/auth/index.js",
       "./database": "./dist/database/index.js"
     }
   }
   ```

3. **Bundle分析**
   ```bash
   # webpack-bundle-analyzer使用
   pnpm add -D webpack-bundle-analyzer
   ```

4. **Lambda Layers活用（共通依存）**
   ```
   Layer 1: AWS SDK v3 (全関数共通)
   Layer 2: date-fns (timeHelper用)
   
   関数サイズ削減: 20MB → 5MB
   ```

---

## 共通ロジックの配置

### パッケージ構造

```
packages/core/
├── src/
│   ├── auth/              # 認証関連
│   ├── database/          # DynamoDB操作
│   ├── utils/             # ユーティリティ
│   └── types/             # 型定義
└── package.json

packages/functions/
├── src/
│   ├── auth.ts
│   ├── users.ts
│   └── ...
└── package.json (依存: @nextwave/core)
```

### 共通ロジックの種類

#### 1. 認証ミドルウェア（@nextwave/core/auth）

```typescript
// packages/core/src/auth/middleware.ts
import { APIGatewayProxyEventV2 } from 'aws-lambda';
import { verifyJWT } from './jwt-verifier';

export async function requireAuth(event: APIGatewayProxyEventV2) {
  const token = event.headers.authorization?.replace('Bearer ', '');
  
  if (!token) {
    throw new UnauthorizedError('No token provided');
  }
  
  const user = await verifyJWT(token);
  return user;
}

export async function requireAdmin(event: APIGatewayProxyEventV2) {
  const user = await requireAuth(event);
  
  if (!user.isManager) {
    throw new ForbiddenError('Admin access required');
  }
  
  return user;
}
```

**使用例:**
```typescript
// packages/functions/src/shifts.ts
import { requireAdmin } from '@nextwave/core/auth';

export const handler = async (event: APIGatewayProxyEventV2) => {
  const user = await requireAdmin(event); // 認証チェック
  
  // ビジネスロジック
};
```

#### 2. DynamoDBクライント（@nextwave/core/database）

```typescript
// packages/core/src/database/client.ts
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient } from '@aws-sdk/lib-dynamodb';

// シングルトンクライアント（Lambda内で再利用）
let client: DynamoDBDocumentClient;

export function getDBClient() {
  if (!client) {
    const ddbClient = new DynamoDBClient({});
    client = DynamoDBDocumentClient.from(ddbClient, {
      marshallOptions: {
        removeUndefinedValues: true,
      },
    });
  }
  return client;
}
```

**リポジトリパターン:**
```typescript
// packages/core/src/database/users.ts
import { GetCommand, PutCommand, QueryCommand } from '@aws-sdk/lib-dynamodb';
import { getDBClient } from './client';
import { User } from '../types/user';

export class UserRepository {
  private tableName = process.env.DYNAMODB_TABLE_NAME!;
  private client = getDBClient();
  
  async getUser(userId: string): Promise {
    const result = await this.client.send(new GetCommand({
      TableName: this.tableName,
      Key: {
        PK: `USER#${userId}`,
        SK: 'METADATA',
      },
    }));
    
    return result.Item as User | null;
  }
  
  async listUsers(): Promise {
    const result = await this.client.send(new QueryCommand({
      TableName: this.tableName,
      IndexName: 'GSI1',
      KeyConditionExpression: 'GSI1PK = :pk',
      ExpressionAttributeValues: {
        ':pk': 'USERS',
      },
    }));
    
    return result.Items as User[];
  }
  
  // その他CRUD操作...
}
```

#### 3. Time Helper（@nextwave/core/utils）

```typescript
// packages/core/src/utils/time-helper.ts
import { format, differenceInHours, startOfWeek } from 'date-fns';

export class TimeHelper {
  // 既存のtimeHelper.tsのロジックを移植
  
  static getDuration(start: Date, end: Date): number {
    return differenceInHours(end, start);
  }
  
  static sumAllHours(shifts: Shift[]): number {
    return shifts.reduce((sum, shift) => {
      return sum + this.getDuration(shift.startTime, shift.endTime);
    }, 0);
  }
  
  static getWeeklyHours(shifts: Shift[]): number {
    // 平日のみの合計
    return shifts
      .filter(shift => {
        const day = shift.startTime.getDay();
        return day >= 1 && day <= 5; // 月〜金
      })
      .reduce((sum, shift) => sum + shift.totalHours, 0);
  }
  
  // その他既存メソッド...
}
```

#### 4. エラーハンドリング（@nextwave/core/utils）

```typescript
// packages/core/src/utils/error-handler.ts
export class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public isOperational = true
  ) {
    super(message);
    Object.setPrototypeOf(this, AppError.prototype);
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super(401, message);
  }
}

export class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super(403, message);
  }
}

export class NotFoundError extends AppError {
  constructor(message = 'Not found') {
    super(404, message);
  }
}

export class ValidationError extends AppError {
  constructor(message: string) {
    super(400, message);
  }
}

// グローバルエラーハンドラー
export function handleError(error: unknown) {
  if (error instanceof AppError) {
    return {
      statusCode: error.statusCode,
      body: JSON.stringify({
        error: error.message,
      }),
    };
  }
  
  // 予期しないエラー
  console.error('Unexpected error:', error);
  return {
    statusCode: 500,
    body: JSON.stringify({
      error: 'Internal server error',
    }),
  };
}
```

#### 5. レスポンスヘルパー（@nextwave/core/utils）

```typescript
// packages/core/src/utils/response.ts
export function successResponse(data: T, statusCode = 200) {
  return {
    statusCode,
    headers: {
      'Content-Type': 'application/json',
      'Access-Control-Allow-Origin': process.env.CORS_ORIGINS || '*',
      'Access-Control-Allow-Credentials': 'true',
    },
    body: JSON.stringify(data),
  };
}

export function errorResponse(message: string, statusCode = 400) {
  return {
    statusCode,
    headers: {
      'Content-Type': 'application/json',
      'Access-Control-Allow-Origin': process.env.CORS_ORIGINS || '*',
    },
    body: JSON.stringify({ error: message }),
  };
}
```

### 共通ロジック利用例

```typescript
// packages/functions/src/shifts.ts
import { APIGatewayProxyEventV2, APIGatewayProxyResultV2 } from 'aws-lambda';
import { requireAdmin } from '@nextwave/core/auth';
import { ShiftRepository } from '@nextwave/core/database/shifts';
import { TimeHelper } from '@nextwave/core/utils/time-helper';
import { handleError } from '@nextwave/core/utils/error-handler';
import { successResponse } from '@nextwave/core/utils/response';

const shiftRepo = new ShiftRepository();

export const handler = async (
  event: APIGatewayProxyEventV2
): Promise => {
  try {
    // 1. 認証チェック（共通）
    const user = await requireAdmin(event);
    
    // 2. ルーティング
    const path = event.requestContext.http.path;
    const method = event.requestContext.http.method;
    
    if (method === 'GET' && path === '/api/manage/shifts/all') {
      return await handleGetAllShifts();
    }
    
    if (method === 'POST' && path.match(/\/api\/manage\/approve\/\w+/)) {
      const shiftId = path.split('/').pop()!;
      return await handleApproveShift(shiftId);
    }
    
    // その他ルート...
    
    return errorResponse('Route not found', 404);
    
  } catch (error) {
    return handleError(error);
  }
};

async function handleGetAllShifts() {
  // 3. データ取得（共通リポジトリ）
  const shifts = await shiftRepo.listAll();
  
  // 4. ビジネスロジック（共通ヘルパー）
  const formattedShifts = shifts.map(shift => ({
    ...shift,
    totalHours: TimeHelper.getDuration(shift.startTime, shift.endTime),
  }));
  
  // 5. レスポンス（共通ヘルパー）
  return successResponse({ shifts: formattedShifts });
}

async function handleApproveShift(shiftId: string) {
  await shiftRepo.approve(shiftId);
  return successResponse({ message: 'Shift approved' });
}
```

---

## 実装ガイドライン

### Lambda関数の標準テンプレート

```typescript
// packages/functions/src/[handler-name].ts
import { APIGatewayProxyEventV2, APIGatewayProxyResultV2 } from 'aws-lambda';
import { requireAuth, requireAdmin } from '@nextwave/core/auth';
import { handleError } from '@nextwave/core/utils/error-handler';
import { successResponse, errorResponse } from '@nextwave/core/utils/response';

// ルートハンドラーのマップ
type RouteHandler = (
  event: APIGatewayProxyEventV2
) => Promise;

interface Route {
  method: string;
  pattern: RegExp;
  handler: RouteHandler;
  requiresAuth?: boolean;
  requiresAdmin?: boolean;
}

const routes: Route[] = [
  {
    method: 'GET',
    pattern: /^\/api\/users\/all$/,
    handler: handleGetAllUsers,
    requiresAuth: false,
  },
  {
    method: 'GET',
    pattern: /^\/api\/users\/shift\/(\w+)$/,
    handler: handleGetUserShifts,
    requiresAuth: false,
  },
  // その他ルート...
];

export const handler = async (
  event: APIGatewayProxyEventV2
): Promise => {
  try {
    const path = event.requestContext.http.path;
    const method = event.requestContext.http.method;
    
    // ルートマッチング
    const route = routes.find(r => 
      r.method === method && r.pattern.test(path)
    );
    
    if (!route) {
      return errorResponse('Route not found', 404);
    }
    
    // 認証チェック
    if (route.requiresAdmin) {
      await requireAdmin(event);
    } else if (route.requiresAuth) {
      await requireAuth(event);
    }
    
    // ハンドラー実行
    return await route.handler(event);
    
  } catch (error) {
    return handleError(error);
  }
};

// 個別ハンドラー
async function handleGetAllUsers(event: APIGatewayProxyEventV2) {
  // 実装...
}

async function handleGetUserShifts(event: APIGatewayProxyEventV2) {
  // 実装...
}
```

### SST Function定義

```typescript
// infra/functions.ts
import { Function } from 'sst/constructs';

export function createLambdaFunctions(stack: Stack) {
  const commonEnvironment = {
    DYNAMODB_TABLE_NAME: table.tableName,
    USER_POOL_ID: userPool.id,
    STAGE: stack.stage,
  };
  
  const commonConfig = {
    runtime: 'nodejs20.x',
    timeout: '10 seconds',
    memorySize: '512 MB',
  };
  
  return {
    // 高頻度・軽量（Provisioned Concurrency）
    landing: new Function(stack, 'LandingHandler', {
      ...commonConfig,
      handler: 'packages/functions/src/landing.handler',
      environment: commonEnvironment,
      reserved: 1, // Provisioned Concurrency
    }),
    
    shiftOps: new Function(stack, 'ShiftOpsHandler', {
      ...commonConfig,
      handler: 'packages/functions/src/shift-operations.handler',
      environment: commonEnvironment,
      reserved: 1,
    }),
    
    // 中頻度
    auth: new Function(stack, 'AuthHandler', {
      ...commonConfig,
      handler: 'packages/functions/src/auth.handler',
      environment: commonEnvironment,
    }),
    
    users: new Function(stack, 'UsersHandler', {
      ...commonConfig,
      handler: 'packages/functions/src/users.handler',
      environment: commonEnvironment,
    }),
    
    shifts: new Function(stack, 'ShiftsHandler', {
      ...commonConfig,
      handler: 'packages/functions/src/shifts.handler',
      environment: commonEnvironment,
      timeout: '15 seconds',
    }),
    
    userMgmt: new Function(stack, 'UserMgmtHandler', {
      ...commonConfig,
      handler: 'packages/functions/src/user-management.handler',
      environment: commonEnvironment,
    }),
    
    // 低頻度・重い処理
    reports: new Function(stack, 'ReportsHandler', {
      ...commonConfig,
      handler: 'packages/functions/src/reports.handler',
      environment: commonEnvironment,
      timeout: '30 seconds',
      memorySize: '1024 MB',
    }),
  };
}
```

### API Gateway統合

```typescript
// infra/api.ts
export function createApiGateway(stack: Stack, functions: any) {
  const api = new Api(stack, 'Api', {
    routes: {
      // Landing認証
      'POST /api/landingPage': functions.landing,
      
      // 認証
      'POST /api/auth': functions.auth,
      'GET /api/auth': functions.auth,
      'GET /api/auth/logout': functions.auth,
      'POST /api/manage/landingPage': functions.auth,
      
      // ユーザー情報（認証不要）
      'GET /api/users/all': functions.users,
      'GET /api/users/shift/{id}': functions.users,
      
      // シフト操作
      'POST /api/startShift/{id}': functions.shiftOps,
      'POST /api/finishShift/{shiftId}': functions.shiftOps,
      
      // シフト管理
      'GET /api/manage/shifts/all': functions.shifts,
      'GET /api/manage/shifts/date/{date}': functions.shifts,
      'POST /api/manage/approve/{shiftId}': functions.shifts,
      'POST /api/manage/approveall': functions.shifts,
      'POST /api/manage/updateShift/{shiftId}': functions.shifts,
      'POST /api/manage/deleteShift/{shiftId}': functions.shifts,
      'POST /api/manage/createShift/{userId}': functions.shifts,
      
      // ユーザー管理
      'POST /api/manage/createUser': functions.userMgmt,
      'POST /api/manage/updateUser/{userId}': functions.userMgmt,
      'POST /api/manage/deleteUser/{userId}': functions.userMgmt,
      
      // レポート
      'GET /api/manage/download/totalperuser/{date}': functions.reports,
      'GET /api/manage/download/allShifts/{date}': functions.reports,
    },
    cors: {
      allowOrigins: [
        'https://beta.yourdomain.com',
        'https://yourdomain.com',
      ],
      allowMethods: ['GET', 'POST', 'PUT', 'DELETE'],
      allowCredentials: true,
    },
  });
  
  return api;
}
```

---

## メンテナンス戦略

### 1. モニタリング

#### CloudWatch Metricsで監視

```typescript
// 各Lambda関数で自動取得
- Duration: 実行時間
- ConcurrentExecutions: 同時実行数
- Errors: エラー数
- Throttles: スロットル数
```

#### カスタムメトリクス

```typescript
// packages/core/src/utils/metrics.ts
import { CloudWatch } from '@aws-sdk/client-cloudwatch';

const cloudwatch = new CloudWatch({});

export async function recordMetric(
  metricName: string,
  value: number,
  unit: 'Count' | 'Milliseconds' = 'Count'
) {
  await cloudwatch.putMetricData({
    Namespace: 'NextwavePlatform',
    MetricData: [
      {
        MetricName: metricName,
        Value: value,
        Unit: unit,
        Timestamp: new Date(),
      },
    ],
  });
}
```

#### アラート設定

```typescript
// infra/alarms.ts
export function createAlarms(stack: Stack, functions: any) {
  // Cold Start時間監視
  new Alarm(stack, 'LandingColdStartAlarm', {
    metric: functions.landing.metricDuration({
      statistic: 'Maximum',
    }),
    threshold: 500, // 500ms
    evaluationPeriods: 2,
  });
  
  // エラー率監視
  new Alarm(stack, 'ShiftsErrorAlarm', {
    metric: functions.shifts.metricErrors(),
    threshold: 5,
    evaluationPeriods: 1,
  });
}
```

### 2. ロギング

#### 構造化ログ

```typescript
// packages/core/src/utils/logger.ts
import { createLogger, format, transports } from 'winston';

export const logger = createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: format.combine(
    format.timestamp(),
    format.errors({ stack: true }),
    format.json()
  ),
  defaultMeta: {
    service: 'nextwave-platform',
    stage: process.env.STAGE,
  },
  transports: [new transports.Console()],
});

// 使用例
logger.info('User login attempt', { userId, email });
logger.error('Database error', { error, query });
```

### 3. デプロイ戦略

#### Blue-Green Deployment（Lambda Aliases使用）

```typescript
// infra/deployment.ts
export function setupDeployment(stack: Stack, functions: any) {
  // 本番はAlias経由
  const prodAlias = new lambda.Alias(stack, 'ProdAlias', {
    aliasName: 'prod',
    version: functions.shifts.currentVersion,
  });
  
  // Canary Deployment（10%ずつ）
  new codedeploy.LambdaDeploymentGroup(stack, 'DeploymentGroup', {
    alias: prodAlias,
    deploymentConfig: codedeploy.LambdaDeploymentConfig.CANARY_10PERCENT_5MINUTES,
    autoRollback: {
      failedDeployment: true,
      deploymentInAlarm: true,
    },
  });
}
```

### 4. テスト戦略

#### ユニットテスト（共通ロジック）

```typescript
// packages/core/src/utils/__tests__/time-helper.test.ts
import { TimeHelper } from '../time-helper';

describe('TimeHelper', () => {
  it('should calculate duration correctly', () => {
    const start = new Date('2024-01-01T09:00:00Z');
    const end = new Date('2024-01-01T17:00:00Z');
    
    expect(TimeHelper.getDuration(start, end)).toBe(8);
  });
  
  it('should sum all hours', () => {
    const shifts = [
      { startTime: new Date('2024-01-01T09:00:00Z'), endTime: new Date('2024-01-01T17:00:00Z') },
      { startTime: new Date('2024-01-02T09:00:00Z'), endTime: new Date('2024-01-02T13:00:00Z') },
    ];
    
    expect(TimeHelper.sumAllHours(shifts)).toBe(12);
  });
});
```

#### 統合テスト（Lambda関数）

```typescript
// packages/functions/src/__tests__/users.test.ts
import { handler } from '../users';

describe('UsersHandler', () => {
  it('should return all users', async () => {
    const event = {
      requestContext: {
        http: {
          method: 'GET',
          path: '/api/users/all',
        },
      },
    } as any;
    
    const result = await handler(event);
    
    expect(result.statusCode).toBe(200);
    const body = JSON.parse(result.body);
    expect(body.users).toBeDefined();
  });
});
```

#### E2Eテスト（Playwright）

```typescript
// tests/e2e/shifts.spec.ts
import { test, expect } from '@playwright/test';

test('shift workflow', async ({ page }) => {
  // ログイン
  await page.goto('/');
  await page.fill('[name="password"]', 'test-password');
  await page.click('button[type="submit"]');
  
  // ユーザー選択
  await page.click('[data-testid="user-1"]');
  
  // シフト開始
  await page.click('[data-testid="start-shift"]');
  await expect(page.locator('[data-testid="working-status"]')).toHaveText('Working');
  
  // シフト終了
  await page.click('[data-testid="finish-shift"]');
  await expect(page.locator('[data-testid="working-status"]')).toHaveText('Not Working');
});
```

### 5. ドキュメント管理

#### 関数ごとのREADME

```markdown
# packages/functions/src/shifts.ts

## 概要
シフト管理に関する全操作を処理するLambda関数

## エンドポイント
- GET /api/manage/shifts/all - 全シフト取得
- GET /api/manage/shifts/date/:date - 日付別シフト
- POST /api/manage/approve/:shiftId - 承認
- ... (全8エンドポイント)

## 依存関係
- @nextwave/core/auth: requireAdmin
- @nextwave/core/database: ShiftRepository
- @nextwave/core/utils: TimeHelper, errorHandler

## 環境変数
- DYNAMODB_TABLE_NAME: DynamoDBテーブル名
- USER_POOL_ID: Cognito User Pool ID

## メトリクス
- 平均実行時間: 150ms
- Cold Start: 800ms
- エラー率: < 0.1%

## 最終更新
2024-01-15
```

---

## まとめ

### 推奨アーキテクチャ: ハイブリッドモノリス

**7つのLambda関数で28エンドポイントを管理**

| 関数 | エンドポイント数 | サイズ | Cold Start | 最適化 |
|------|----------------|-------|-----------|-------|
| landing | 1 | 極小 | < 300ms | Provisioned |
| auth | 4 | 小 | < 500ms | - |
| users | 2 | 小 | < 500ms | - |
| shift-ops | 2 | 小 | < 500ms | Provisioned |
| shifts | 8 | 中 | < 1s | - |
| user-mgmt | 3 | 小 | < 700ms | - |
| reports | 2 | 大 | 1-2s | 許容 |

### 主要な設計決定

1. **関数数: 7個**
   - 小規模チーム（5人）で管理可能
   - ドメインごとにグループ化
   - 過度な分散を避ける

2. **共通ロジック: モノレポ内パッケージ**
   - `@nextwave/core`に集約
   - 型定義、認証、DB操作を共有
   - 重複を最小化

3. **最適化: 選択的Provisioned Concurrency**
   - 高頻度アクセス（landing, shift-ops）のみ
   - コスト効率を重視

4. **メンテナンス性: 標準化**
   - Lambda関数の標準テンプレート
   - 共通エラーハンドリング
   - 構造化ログ