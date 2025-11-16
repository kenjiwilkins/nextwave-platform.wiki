# Next.js ↔ Lambda 型安全API通信戦略

## ドキュメント概要

このドキュメントは、Next.jsフロントエンドからLambda APIを**型安全**に呼び出すための実装戦略を定義します。モノレポ構成を活かし、フロントエンド・バックエンド間で型定義を共有する最適なアプローチを提示します。

---

## 目次

1. [型安全性の重要性](#型安全性の重要性)
2. [アプローチの比較](#アプローチの比較)
3. [推奨アプローチ: 共有型定義 + Zod](#推奨アプローチ共有型定義--zod)
4. [実装ガイド](#実装ガイド)
5. [APIクライアント実装](#apiクライアント実装)
6. [React Hooks統合](#react-hooks統合)
7. [エラーハンドリング](#エラーハンドリング)

---

## 型安全性の重要性

### 既存システムの問題点

```typescript
// ❌ 現行: 型なしaxios呼び出し
axios.get(`${URL()}/api/users/all`).then(res => {
  // res.data.users の型が不明
  // res.data.sortedUsers の型が不明
  // タイポしてもコンパイルエラーにならない
  this.setState({users: res.data.sortedUsers})
})
```

**問題:**
- レスポンス型が不明（any型）
- APIの変更を検知できない
- ランタイムエラーのリスク
- リファクタリングが困難

### 理想的な型安全性

```typescript
// ✅ 理想: 完全な型推論
const { data, error } = await api.users.getAll();
//     ^? { users: User[], sortedUsers: User[] }

if (data) {
  data.users.forEach(user => {
    console.log(user.firstName); // ✅ 型チェック
    // console.log(user.fullName); // ❌ コンパイルエラー
  });
}
```

**メリット:**
- コンパイル時エラー検出
- 自動補完・IntelliSense
- 安全なリファクタリング
- ドキュメント不要（型が自己文書化）

---

## アプローチの比較

### 選択肢1: tRPC（⚠️ 条件付き推奨）

**概要:** エンドツーエンドの型安全RPCフレームワーク

```typescript
// バックエンド
const appRouter = router({
  users: {
    getAll: publicProcedure.query(async () => {
      return await userRepo.listAll();
    }),
    getShifts: publicProcedure
      .input(z.object({ userId: z.string() }))
      .query(async ({ input }) => {
        return await shiftRepo.getByUserId(input.userId);
      }),
  },
});

export type AppRouter = typeof appRouter;

// フロントエンド
const users = trpc.users.getAll.useQuery();
//    ^? { data: User[] | undefined, isLoading: boolean, error: ... }
```

#### メリット
- ✅ **完全な型安全性**: バックエンド→フロントエンド自動推論
- ✅ **自動生成**: 型定義の手動メンテナンス不要
- ✅ **React Query統合**: useQueryフック標準装備
- ✅ **開発体験**: 最高レベルのDX

#### デメリット
- ❌ **学習コスト**: tRPC独自の概念
- ❌ **Lambda統合**: API Gatewayとの相性が悪い
- ❌ **既存エンドポイント**: 28個全てをtRPCに書き換え必須
- ❌ **REST API放棄**: tRPC専用プロトコル

#### 適用シナリオ
```
✅ 新規プロジェクト（ゼロから）
✅ Next.js API Routes使用
❌ 既存Express/Lambda移行（本プロジェクト）
❌ API Gatewayとの統合
```

#### 結論
**本プロジェクトには不適切。既存28エンドポイントの完全書き換えが必要。**

---

### 選択肢2: OpenAPI + 自動生成（⚠️ 条件付き推奨）

**概要:** OpenAPIスキーマからTypeScript型を自動生成

```yaml
# openapi.yaml
paths:
  /api/users/all:
    get:
      responses:
        200:
          content:
            application/json:
              schema:
                type: object
                properties:
                  users:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
```

```bash
# 型生成
npx openapi-typescript openapi.yaml --output src/types/api.ts
```

#### メリット
- ✅ **業界標準**: OpenAPI仕様に準拠
- ✅ **自動生成**: スキーマから型を生成
- ✅ **ドキュメント**: Swagger UIで可視化
- ✅ **他言語対応**: 将来的な多言語展開に有利

#### デメリット
- ❌ **メンテナンス**: OpenAPIスキーマの手動管理
- ❌ **同期負担**: コード変更時にスキーマ更新必須
- ❌ **二重管理**: TypeScript型 + OpenAPIスキーマ
- ❌ **複雑性**: 小規模プロジェクトには過剰

#### 結論
**大規模プロジェクトには有効だが、1000人未満の本プロジェクトには過剰。**

---

### 選択肢3: 共有型定義 + Zod（✅ 推奨）

**概要:** モノレポ内で型定義を共有、Zodでランタイム検証

```typescript
// packages/core/src/types/user.ts
export interface User {
  userId: string;
  firstName: string;
  isManager: boolean;
  isWorking: boolean;
  priority: number;
}

// packages/core/src/schemas/user.ts
import { z } from 'zod';

export const UserSchema = z.object({
  userId: z.string(),
  firstName: z.string(),
  isManager: z.boolean(),
  isWorking: z.boolean(),
  priority: z.number(),
});

export type User = z.infer;

// Lambda関数
import { UserSchema } from '@nextwave/core/schemas';

const users = await userRepo.listAll();
const validatedUsers = users.map(u => UserSchema.parse(u)); // ランタイム検証

// Next.js
import { User } from '@nextwave/core/types';
import { UserSchema } from '@nextwave/core/schemas';

const response = await fetch('/api/users/all');
const data = await response.json();
const users: User[] = data.users; // コンパイル時型チェック
```

#### メリット
- ✅ **シンプル**: 既存TypeScriptの知識で実装可能
- ✅ **モノレポ活用**: 型定義を`@nextwave/core`で共有
- ✅ **ランタイム検証**: Zodでデータ整合性担保
- ✅ **段階的導入**: 既存コードに少しずつ適用可能
- ✅ **既存エンドポイント**: 28個全てそのまま使用
- ✅ **小規模チーム最適**: 学習コスト最小

#### デメリット
- ⚠️ 型の手動管理（ただしZodで型推論可能）
- ⚠️ エンドポイント定義は別途必要

#### 結論
**小規模チーム・既存Express移行に最適。本プロジェクトの推奨アプローチ。**

---

### 選択肢4: GraphQL + Code Generator（❌ 非推奨）

**概要:** GraphQL APIを構築し、型を自動生成

#### デメリット（致命的）
- ❌ **完全書き換え**: REST API → GraphQL
- ❌ **学習コスト**: GraphQLスキーマ、Resolver
- ❌ **過剰**: 1000人未満には不要
- ❌ **Lambda統合**: 複雑化

#### 結論
**本プロジェクトには完全に不適切。**

---

## 推奨アプローチ: 共有型定義 + Zod

### アーキテクチャ

```
nextwave-platform/
├── packages/
│   ├── core/                      # 共有パッケージ
│   │   ├── src/
│   │   │   ├── types/             # TypeScript型定義
│   │   │   │   ├── user.ts
│   │   │   │   ├── shift.ts
│   │   │   │   └── api.ts         # APIレスポンス型
│   │   │   ├── schemas/           # Zodスキーマ（ランタイム検証）
│   │   │   │   ├── user.ts
│   │   │   │   ├── shift.ts
│   │   │   │   └── api.ts
│   │   │   └── contracts/         # APIコントラクト（エンドポイント定義）
│   │   │       └── index.ts
│   │   └── package.json
│   │
│   ├── functions/                 # Lambda関数（バックエンド）
│   │   ├── src/
│   │   │   └── users.ts
│   │   └── package.json
│   │       dependencies:
│   │         - "@nextwave/core"
│   │
│   └── web/                       # Next.js（フロントエンド）
│       ├── src/
│       │   ├── lib/
│       │   │   └── api-client.ts  # 型安全APIクライアント
│       │   └── hooks/
│       │       └── use-users.ts   # React Query Hooks
│       └── package.json
│           dependencies:
│             - "@nextwave/core"
```

### 型定義の階層

```
1. Zodスキーマ（packages/core/src/schemas）
   ↓ z.infer で型推論
2. TypeScript型（packages/core/src/types）
   ↓ export
3. Lambda関数（packages/functions）
   ← import
4. Next.js（packages/web）
   ← import
```

---

## 実装ガイド

### Step 1: 共有型定義（@nextwave/core）

#### 基本型定義

```typescript
// packages/core/src/types/user.ts
export interface User {
  userId: string;
  firstName: string;
  lastName?: string;
  isManager: boolean;
  isWorking: boolean;
  priority: number;
  password?: string; // 管理者のみ
  createdAt: string;
  updatedAt: string;
}

export interface CreateUserInput {
  firstName: string;
  lastName?: string;
  isManager: boolean;
  priority: number;
  password?: string;
}

export interface UpdateUserInput extends Partial {
  userId: string;
}
```

```typescript
// packages/core/src/types/shift.ts
export interface Shift {
  shiftId: string;
  userId: string;
  firstName: string;
  startTime: string; // ISO 8601
  endTime?: string;  // ISO 8601
  totalHours?: number;
  approved: boolean;
  createdAt: string;
  updatedAt: string;
}

export interface CreateShiftInput {
  userId: string;
  startTime: string;
}

export interface UpdateShiftInput {
  shiftId: string;
  startTime?: string;
  endTime?: string;
}
```

#### APIレスポンス型

```typescript
// packages/core/src/types/api.ts
import { User } from './user';
import { Shift } from './shift';

// ユーザー関連
export interface GetAllUsersResponse {
  users: User[];
  sortedUsers: User[];
}

export interface GetUserShiftsResponse {
  shifts: Shift[];
  totalHours: number;
  totalWeeklyHours: number;
  totalOverworkHours: number;
  totalSaturdayHours: number;
  totalSundayHours: number;
}

// シフト関連
export interface GetAllShiftsResponse {
  shifts: Shift[];
}

export interface CreateShiftResponse {
  message: string;
  shift?: Shift;
}

// 認証関連
export interface LoginResponse {
  message: string;
  user?: User;
  auth: boolean;
}

export interface AuthCheckResponse {
  message: string;
  auth: boolean;
}

// 汎用レスポンス
export interface SuccessResponse {
  message: string;
  successful?: boolean;
}

export interface ErrorResponse {
  error: string;
  message?: string;
}
```

### Step 2: Zodスキーマ（ランタイム検証）

```typescript
// packages/core/src/schemas/user.ts
import { z } from 'zod';

export const UserSchema = z.object({
  userId: z.string(),
  firstName: z.string().min(1),
  lastName: z.string().optional(),
  isManager: z.boolean(),
  isWorking: z.boolean(),
  priority: z.number().int().min(0),
  password: z.string().optional(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

export const CreateUserInputSchema = z.object({
  firstName: z.string().min(1, 'First name is required'),
  lastName: z.string().optional(),
  isManager: z.boolean(),
  priority: z.number().int().min(0).default(100),
  password: z.string().min(8, 'Password must be at least 8 characters').optional(),
}).refine(
  data => !data.isManager || data.password,
  { message: 'Password is required for managers', path: ['password'] }
);

export const UpdateUserInputSchema = CreateUserInputSchema
  .partial()
  .extend({
    userId: z.string(),
  });

// 型推論
export type User = z.infer;
export type CreateUserInput = z.infer;
export type UpdateUserInput = z.infer;
```

```typescript
// packages/core/src/schemas/shift.ts
import { z } from 'zod';

export const ShiftSchema = z.object({
  shiftId: z.string(),
  userId: z.string(),
  firstName: z.string(),
  startTime: z.string().datetime(),
  endTime: z.string().datetime().optional(),
  totalHours: z.number().optional(),
  approved: z.boolean(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

export const CreateShiftInputSchema = z.object({
  userId: z.string(),
  startTime: z.string().datetime().default(() => new Date().toISOString()),
});

export const UpdateShiftInputSchema = z.object({
  shiftId: z.string(),
  startTime: z.string().datetime().optional(),
  endTime: z.string().datetime().optional(),
});

export type Shift = z.infer;
export type CreateShiftInput = z.infer;
export type UpdateShiftInput = z.infer;
```

```typescript
// packages/core/src/schemas/api.ts
import { z } from 'zod';
import { UserSchema } from './user';
import { ShiftSchema } from './shift';

export const GetAllUsersResponseSchema = z.object({
  users: z.array(UserSchema),
  sortedUsers: z.array(UserSchema),
});

export const GetUserShiftsResponseSchema = z.object({
  shifts: z.array(ShiftSchema),
  totalHours: z.number(),
  totalWeeklyHours: z.number(),
  totalOverworkHours: z.number(),
  totalSaturdayHours: z.number(),
  totalSundayHours: z.number(),
});

export const GetAllShiftsResponseSchema = z.object({
  shifts: z.array(ShiftSchema),
});

export const LoginResponseSchema = z.object({
  message: z.string(),
  user: UserSchema.optional(),
  auth: z.boolean(),
});

export const ErrorResponseSchema = z.object({
  error: z.string(),
  message: z.string().optional(),
});

// 型推論
export type GetAllUsersResponse = z.infer;
export type GetUserShiftsResponse = z.infer;
export type GetAllShiftsResponse = z.infer;
export type LoginResponse = z.infer;
export type ErrorResponse = z.infer;
```

### Step 3: APIコントラクト（エンドポイント定義）

```typescript
// packages/core/src/contracts/index.ts
import { z } from 'zod';
import * as schemas from '../schemas/api';
import * as inputs from '../schemas/user';
import * as shiftInputs from '../schemas/shift';

/**
 * APIコントラクト定義
 * エンドポイントごとのリクエスト/レスポンス型を定義
 */
export const apiContract = {
  // 認証
  auth: {
    login: {
      method: 'POST' as const,
      path: '/api/auth',
      body: z.object({
        id: z.string(),
        password: z.string(),
      }),
      response: schemas.LoginResponseSchema,
    },
    check: {
      method: 'GET' as const,
      path: '/api/auth',
      response: schemas.LoginResponseSchema,
    },
    logout: {
      method: 'GET' as const,
      path: '/api/auth/logout',
      response: schemas.LoginResponseSchema,
    },
  },
  
  // ユーザー
  users: {
    getAll: {
      method: 'GET' as const,
      path: '/api/users/all',
      response: schemas.GetAllUsersResponseSchema,
    },
    getShifts: {
      method: 'GET' as const,
      path: '/api/users/shift/:userId',
      params: z.object({ userId: z.string() }),
      response: schemas.GetUserShiftsResponseSchema,
    },
  },
  
  // シフト操作
  shifts: {
    start: {
      method: 'POST' as const,
      path: '/api/startShift/:userId',
      params: z.object({ userId: z.string() }),
      response: z.object({ message: z.string() }),
    },
    finish: {
      method: 'POST' as const,
      path: '/api/finishShift/:shiftId',
      params: z.object({ shiftId: z.string() }),
      body: z.object({
        startTime: z.string().datetime(),
        finishTime: z.string().datetime(),
      }),
      response: z.object({ message: z.string(), user: inputs.UserSchema.optional() }),
    },
  },
  
  // シフト管理
  manage: {
    shifts: {
      getAll: {
        method: 'GET' as const,
        path: '/api/manage/shifts/all',
        response: schemas.GetAllShiftsResponseSchema,
      },
      getByDate: {
        method: 'GET' as const,
        path: '/api/manage/shifts/date/:date',
        params: z.object({ date: z.string() }),
        response: schemas.GetAllShiftsResponseSchema,
      },
      approve: {
        method: 'POST' as const,
        path: '/api/manage/approve/:shiftId',
        params: z.object({ shiftId: z.string() }),
        response: z.object({ message: z.string(), shift: shiftInputs.ShiftSchema.optional() }),
      },
      approveAll: {
        method: 'POST' as const,
        path: '/api/manage/approveall',
        response: z.object({ message: z.string() }),
      },
      update: {
        method: 'POST' as const,
        path: '/api/manage/updateShift/:shiftId',
        params: z.object({ shiftId: z.string() }),
        body: z.object({
          newShift: shiftInputs.UpdateShiftInputSchema,
        }),
        response: z.object({ message: z.string(), shift: shiftInputs.ShiftSchema.optional() }),
      },
      delete: {
        method: 'POST' as const,
        path: '/api/manage/deleteShift/:shiftId',
        params: z.object({ shiftId: z.string() }),
        response: z.object({ message: z.string() }),
      },
    },
    users: {
      create: {
        method: 'POST' as const,
        path: '/api/manage/createUser',
        body: z.object({
          newUser: inputs.CreateUserInputSchema,
        }),
        response: z.object({ message: z.string(), newUser: inputs.UserSchema.optional() }),
      },
      update: {
        method: 'POST' as const,
        path: '/api/manage/updateUser/:userId',
        params: z.object({ userId: z.string() }),
        body: z.object({
          newUser: inputs.UpdateUserInputSchema,
        }),
        response: z.object({ message: z.string(), newUser: inputs.UserSchema.optional() }),
      },
      delete: {
        method: 'POST' as const,
        path: '/api/manage/deleteUser/:userId',
        params: z.object({ userId: z.string() }),
        response: z.object({ message: z.string() }),
      },
    },
  },
  
  // ランディング
  landing: {
    auth: {
      method: 'POST' as const,
      path: '/api/landingPage',
      body: z.object({
        password: z.string(),
      }),
      response: z.object({
        _id: z.string().optional(),
      }),
    },
  },
} as const;

export type ApiContract = typeof apiContract;
```

---

## APIクライアント実装

### 型安全APIクライアント

```typescript
// packages/web/src/lib/api-client.ts
import { fetchAuthSession } from 'aws-amplify/auth';
import { apiContract } from '@nextwave/core/contracts';
import type { z } from 'zod';

const API_URL = process.env.NEXT_PUBLIC_API_URL!;

/**
 * APIエラークラス
 */
export class ApiError extends Error {
  constructor(
    public statusCode: number,
    message: string,
    public response?: any
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

/**
 * パスパラメータを置換
 * /api/users/shift/:userId → /api/users/shift/123
 */
function replacePath(path: string, params?: Record): string {
  if (!params) return path;
  
  return Object.entries(params).reduce(
    (acc, [key, value]) => acc.replace(`:${key}`, value),
    path
  );
}

/**
 * 型安全なfetchラッパー
 */
async function typedFetch(
  endpoint: {
    method: string;
    path: string;
    response: z.ZodType;
    body?: z.ZodType;
    params?: z.ZodType;
  },
  options?: {
    params?: Record;
    body?: any;
    requireAuth?: boolean;
  }
): Promise {
  // 認証トークン取得
  let headers: Record = {
    'Content-Type': 'application/json',
  };
  
  if (options?.requireAuth !== false) {
    try {
      const session = await fetchAuthSession();
      const token = session.tokens?.idToken?.toString();
      if (token) {
        headers['Authorization'] = `Bearer ${token}`;
      }
    } catch {
      // 認証なしで続行
    }
  }
  
  // パスパラメータ置換
  const path = replacePath(endpoint.path, options?.params);
  const url = `${API_URL}${path}`;
  
  // リクエスト
  const response = await fetch(url, {
    method: endpoint.method,
    headers,
    body: options?.body ? JSON.stringify(options.body) : undefined,
  });
  
  // エラーハンドリング
  if (!response.ok) {
    const errorData = await response.json().catch(() => ({}));
    throw new ApiError(
      response.status,
      errorData.error || errorData.message || 'API request failed',
      errorData
    );
  }
  
  // レスポンス検証
  const data = await response.json();
  const validated = endpoint.response.parse(data);
  
  return validated;
}

/**
 * 型安全APIクライアント
 */
export const api = {
  // 認証
  auth: {
    login: (id: string, password: string) =>
      typedFetch(apiContract.auth.login, {
        body: { id, password },
        requireAuth: false,
      }),
    
    check: () =>
      typedFetch(apiContract.auth.check, { requireAuth: true }),
    
    logout: () =>
      typedFetch(apiContract.auth.logout, { requireAuth: true }),
  },
  
  // ユーザー
  users: {
    getAll: () =>
      typedFetch(apiContract.users.getAll, { requireAuth: false }),
    
    getShifts: (userId: string) =>
      typedFetch(apiContract.users.getShifts, {
        params: { userId },
        requireAuth: false,
      }),
  },
  
  // シフト操作
  shifts: {
    start: (userId: string) =>
      typedFetch(apiContract.shifts.start, {
        params: { userId },
        requireAuth: false,
      }),
    
    finish: (shiftId: string, startTime: string, finishTime: string) =>
      typedFetch(apiContract.shifts.finish, {
        params: { shiftId },
        body: { startTime, finishTime },
        requireAuth: false,
      }),
  },
  
  // シフト管理
  manage: {
    shifts: {
      getAll: () =>
        typedFetch(apiContract.manage.shifts.getAll, { requireAuth: true }),
      
      getByDate: (date: string) =>
        typedFetch(apiContract.manage.shifts.getByDate, {
          params: { date },
          requireAuth: true,
        }),
      
      approve: (shiftId: string) =>
        typedFetch(apiContract.manage.shifts.approve, {
          params: { shiftId },
          requireAuth: true,
        }),
      
      approveAll: () =>
        typedFetch(apiContract.manage.shifts.approveAll, { requireAuth: true }),
      
      update: (shiftId: string, newShift: { startTime?: string; endTime?: string }) =>
        typedFetch(apiContract.manage.shifts.update, {
          params: { shiftId },
          body: { newShift },
          requireAuth: true,
        }),
      
      delete: (shiftId: string) =>
        typedFetch(apiContract.manage.shifts.delete, {
          params: { shiftId },
          requireAuth: true,
        }),
    },
    
    users: {
      create: (newUser: any) =>
        typedFetch(apiContract.manage.users.create, {
          body: { newUser },
          requireAuth: true,
        }),
      
      update: (userId: string, newUser: any) =>
        typedFetch(apiContract.manage.users.update, {
          params: { userId },
          body: { newUser },
          requireAuth: true,
        }),
      
      delete: (userId: string) =>
        typedFetch(apiContract.manage.users.delete, {
          params: { userId },
          requireAuth: true,
        }),
    },
  },
  
  // ランディング
  landing: {
    auth: (password: string) =>
      typedFetch(apiContract.landing.auth, {
        body: { password },
        requireAuth: false,
      }),
  },
} as const;

/**
 * 使用例:
 * 
 * const { users, sortedUsers } = await api.users.getAll();
 * //     ^? GetAllUsersResponse
 * 
 * users.forEach(user => {
 *   console.log(user.firstName); // ✅ 型チェック
 * });
 */
```

---

## React Hooks統合

### TanStack Query (React Query) 統合

```typescript
// packages/web/src/hooks/use-users.ts
'use client';

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { api } from '@/lib/api-client';
import type { User, CreateUserInput, UpdateUserInput } from '@nextwave/core/types';

/**
 * 全ユーザー取得
 */
export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: () => api.users.getAll(),
    staleTime: 1000 * 60 * 5, // 5分
  });
}

/**
 * ユーザーのシフト取得
 */
export function useUserShifts(userId: string | null) {
  return useQuery({
    queryKey: ['users', userId, 'shifts'],
    queryFn: () => {
      if (!userId) throw new Error('userId is required');
      return api.users.getShifts(userId);
    },
    enabled: !!userId && userId !== '0',
    staleTime: 1000 * 60, // 1分
  });
}

/**
 * ユーザー作成
 */
export function useCreateUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (newUser: CreateUserInput) =>
      api.manage.users.create(newUser),
    onSuccess: () => {
      // ユーザーリストを再取得
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}

/**
 * ユーザー更新
 */
export function useUpdateUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: ({ userId, newUser }: { userId: string; newUser: UpdateUserInput }) =>
      api.manage.users.update(userId, newUser),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}

/**
 * ユーザー削除
 */
export function useDeleteUser() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (userId: string) =>
      api.manage.users.delete(userId),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}
```

```typescript
// packages/web/src/hooks/use-shifts.ts
'use client';

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { api } from '@/lib/api-client';

/**
 * 全シフト取得
 */
export function useShifts() {
  return useQuery({
    queryKey: ['shifts'],
    queryFn: () => api.manage.shifts.getAll(),
    staleTime: 1000 * 30, // 30秒
  });
}

/**
 * 日付別シフト取得
 */
export function useShiftsByDate(date: string | null) {
  return useQuery({
    queryKey: ['shifts', 'date', date],
    queryFn: () => {
      if (!date) throw new Error('date is required');
      return api.manage.shifts.getByDate(date);
    },
    enabled: !!date,
  });
}

/**
 * シフト開始
 */
export function useStartShift() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (userId: string) =>
      api.shifts.start(userId),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
      queryClient.invalidateQueries({ queryKey: ['shifts'] });
    },
  });
}

/**
 * シフト終了
 */
export function useFinishShift() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: ({
      shiftId,
      startTime,
      finishTime,
    }: {
      shiftId: string;
      startTime: string;
      finishTime: string;
    }) => api.shifts.finish(shiftId, startTime, finishTime),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
      queryClient.invalidateQueries({ queryKey: ['shifts'] });
    },
  });
}

/**
 * シフト承認
 */
export function useApproveShift() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (shiftId: string) =>
      api.manage.shifts.approve(shiftId),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['shifts'] });
    },
  });
}

/**
 * 全シフト一括承認
 */
export function useApproveAllShifts() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: () => api.manage.shifts.approveAll(),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['shifts'] });
    },
  });
}
```

### コンポーネントでの使用例

```typescript
// packages/web/src/components/UserList.tsx
'use client';

import { useUsers } from '@/hooks/use-users';
import { useStartShift } from '@/hooks/use-shifts';

export function UserList() {
  const { data, isLoading, error } = useUsers();
  const startShift = useStartShift();
  
  if (isLoading) return Loading...;
  if (error) return Error: {error.message};
  
  const handleStartShift = async (userId: string) => {
    try {
      await startShift.mutateAsync(userId);
    } catch (error) {
      console.error('Failed to start shift:', error);
    }
  };
  
  return (
    
      Users
      
        {data?.sortedUsers.map(user => (
          
            {user.firstName}
            {user.isWorking ? ' (Working)' : ''}
            {!user.isWorking && (
              <button onClick={() => handleStartShift(user.userId)}>
                Start Shift
              
            )}
          
        ))}
      
    
  );
}
```

```typescript
// packages/web/src/app/admin/shifts/page.tsx
'use client';

import { useState } from 'react';
import { useShifts, useShiftsByDate, useApproveShift } from '@/hooks/use-shifts';
import { format } from 'date-fns';

export default function ShiftsPage() {
  const [selectedDate, setSelectedDate] = useState(null);
  
  const { data: allShifts } = useShifts();
  const { data: dateShifts } = useShiftsByDate(selectedDate);
  const approveShift = useApproveShift();
  
  const shifts = selectedDate ? dateShifts?.shifts : allShifts?.shifts;
  
  const handleApprove = async (shiftId: string) => {
    await approveShift.mutateAsync(shiftId);
  };
  
  return (
    
      Shift Management
      
      <input
        type="date"
        onChange={(e) => setSelectedDate(e.target.value)}
      />
      
      
        
          
            Staff Name
            Start Time
            End Time
            Total Hours
            Approved
            Actions
          
        
        
          {shifts?.map(shift => (
            
              {shift.firstName}
              {format(new Date(shift.startTime), 'MM/dd/yyyy HH:mm')}
              {shift.endTime ? format(new Date(shift.endTime), 'MM/dd/yyyy HH:mm') : '-'}
              {shift.totalHours ?? '-'}h
              {shift.approved ? '✓' : '-'}
              
                {!shift.approved && (
                  <button onClick={() => handleApprove(shift.shiftId)}>
                    Approve
                  
                )}
              
            
          ))}
        
      
    
  );
}
```

---

## エラーハンドリング

### グローバルエラーハンドラー

```typescript
// packages/web/src/lib/error-handler.ts
import { ApiError } from './api-client';
import { toast } from 'sonner'; // または react-hot-toast

export function handleApiError(error: unknown) {
  if (error instanceof ApiError) {
    switch (error.statusCode) {
      case 401:
        toast.error('認証が必要です。ログインしてください。');
        // ログインページへリダイレクト
        window.location.href = '/login';
        break;
      
      case 403:
        toast.error('アクセス権限がありません。');
        break;
      
      case 404:
        toast.error('データが見つかりませんでした。');
        break;
      
      case 500:
        toast.error('サーバーエラーが発生しました。');
        break;
      
      default:
        toast.error(error.message || '予期しないエラーが発生しました。');
    }
  } else if (error instanceof Error) {
    toast.error(error.message);
  } else {
    toast.error('予期しないエラーが発生しました。');
  }
}
```

### React Query エラーバウンダリ

```typescript
// packages/web/src/providers/query-provider.tsx
'use client';

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { useState } from 'react';
import { handleApiError } from '@/lib/error-handler';

export function QueryProvider({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 1000 * 60, // 1分
            retry: (failureCount, error) => {
              // 401, 403は再試行しない
              if (error instanceof Error && [401, 403].includes((error as any).statusCode)) {
                return false;
              }
              return failureCount < 3;
            },
          },
          mutations: {
            onError: (error) => {
              handleApiError(error);
            },
          },
        },
      })
  );
  
  return (
    
      {children}
      
    
  );
}
```

---

## まとめ

### 採用アプローチ: 共有型定義 + Zod

**理由:**
1. ✅ **既存コード活用**: 28エンドポイントそのまま使用
2. ✅ **学習コスト最小**: TypeScript + Zodのみ
3. ✅ **モノレポ最適**: `@nextwave/core`で型共有
4. ✅ **ランタイム安全**: Zodでデータ検証
5. ✅ **段階的導入**: 既存axiosから徐々に移行可能

### 実装ステップ

1. **Week 3-4**: `@nextwave/core`に型定義・Zodスキーマ作成
2. **Week 5**: APIクライアント実装
3. **Week 6**: React Hooks作成
4. **Week 7-8**: 既存axiosからの移行

### 型安全性のレベル

| 項目 | tRPC | OpenAPI | 共有型+Zod | 既存 |
|------|------|---------|-----------|------|
| コンパイル時型チェック | ✅✅✅ | ✅✅ | ✅✅ | ❌ |
| ランタイム検証 | ✅✅✅ | ✅ | ✅✅ | ❌ |
| 自動補完 | ✅✅✅ | ✅✅ | ✅✅ | ❌ |
| リファクタリング安全性 | ✅✅✅ | ✅✅ | ✅✅ | ❌ |
| 既存コード互換性 | ❌ | ⚠️ | ✅✅✅ | ✅ |
| 学習コスト | 高 | 中 | 低 | - |