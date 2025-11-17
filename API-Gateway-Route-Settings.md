# Lambda + API Gateway RESTful設計ガイド

## 目次
1. [RESTful API設計原則](#restful-api設計原則)
2. [バージョニング戦略](#バージョニング戦略)
3. [CORS設定](#cors設定)
4. [実装例](#実装例)
5. [セキュリティベストプラクティス](#セキュリティベストプラクティス)

---

## RESTful API設計原則

### リソース指向設計

#### エンドポイント命名規則
```
✅ 推奨
GET    /users              # ユーザー一覧取得
GET    /users/{id}         # 特定ユーザー取得
POST   /users              # ユーザー作成
PUT    /users/{id}         # ユーザー更新（全体）
PATCH  /users/{id}         # ユーザー更新（部分）
DELETE /users/{id}         # ユーザー削除

GET    /users/{id}/posts   # 特定ユーザーの投稿一覧
POST   /users/{id}/posts   # ユーザーの新規投稿作成

❌ 非推奨
GET    /getUsers           # 動詞を使わない
POST   /users/create       # 動詞を使わない
GET    /user-list          # スネークケース避ける
```

#### HTTPメソッドの使い分け
| メソッド | 用途 | 冪等性 | 安全性 |
|---------|------|--------|--------|
| GET | リソース取得 | ✅ | ✅ |
| POST | リソース作成、複雑な操作 | ❌ | ❌ |
| PUT | リソース置換 | ✅ | ❌ |
| PATCH | リソース部分更新 | ❌ | ❌ |
| DELETE | リソース削除 | ✅ | ❌ |

### ステータスコード設計

```typescript
// 成功レスポンス
200 OK              // GET、PUT、PATCH成功
201 Created         // POST成功（リソース作成）
204 No Content      // DELETE成功、またはレスポンスボディなし

// クライアントエラー
400 Bad Request     // バリデーションエラー
401 Unauthorized    // 認証失敗
403 Forbidden       // 認可失敗
404 Not Found       // リソースが存在しない
409 Conflict        // リソース競合
422 Unprocessable Entity  // セマンティックエラー
429 Too Many Requests     // レート制限

// サーバーエラー
500 Internal Server Error // 予期しないエラー
502 Bad Gateway          // 外部サービスエラー
503 Service Unavailable  // 一時的な過負荷
```

### レスポンス設計

#### 成功レスポンス
```typescript
// 単一リソース
{
  "data": {
    "id": "user-123",
    "name": "John Doe",
    "email": "john@example.com",
    "createdAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-01-15T10:00:00Z"
  }
}

// コレクション（ページネーション付き）
{
  "data": [
    { "id": "user-123", "name": "John Doe" },
    { "id": "user-456", "name": "Jane Smith" }
  ],
  "pagination": {
    "total": 150,
    "count": 2,
    "limit": 20,
    "offset": 0,
    "nextToken": "eyJ..."  // DynamoDB用
  }
}
```

#### エラーレスポンス
```typescript
// 標準エラーフォーマット
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input parameters",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ],
    "requestId": "req-abc123",  // デバッグ用
    "timestamp": "2025-01-15T10:00:00Z"
  }
}

// エラーコード体系
enum ErrorCode {
  // クライアントエラー (4xx)
  VALIDATION_ERROR = "VALIDATION_ERROR",
  AUTHENTICATION_FAILED = "AUTHENTICATION_FAILED",
  AUTHORIZATION_FAILED = "AUTHORIZATION_FAILED",
  RESOURCE_NOT_FOUND = "RESOURCE_NOT_FOUND",
  RESOURCE_CONFLICT = "RESOURCE_CONFLICT",
  RATE_LIMIT_EXCEEDED = "RATE_LIMIT_EXCEEDED",
  
  // サーバーエラー (5xx)
  INTERNAL_ERROR = "INTERNAL_ERROR",
  DATABASE_ERROR = "DATABASE_ERROR",
  EXTERNAL_SERVICE_ERROR = "EXTERNAL_SERVICE_ERROR"
}
```

### クエリパラメータ設計

```typescript
// フィルタリング
GET /users?status=active&role=admin

// ソート
GET /users?sort=createdAt:desc,name:asc

// ページネーション
GET /users?limit=20&offset=0
GET /users?limit=20&nextToken=eyJ...  // DynamoDB用

// フィールド選択（Sparse Fieldsets）
GET /users?fields=id,name,email

// 検索
GET /users?q=john&search_fields=name,email

// 日付範囲
GET /posts?createdAfter=2025-01-01&createdBefore=2025-01-31
```

---

## バージョニング戦略

### 推奨: URLパスバージョニング

```
✅ メリット
- 明示的でわかりやすい
- ブラウザでテストしやすい
- キャッシュが効きやすい
- API Gatewayのステージと組み合わせやすい

❌ デメリット
- URLが変わるため、クライアント側の更新が必要
```

#### 実装パターン

```typescript
// SST v3 でのバージョン管理
// sst.config.ts
export default {
  stacks(app) {
    app.stack(function API({ stack }) {
      const api = new Api(stack, "Api", {
        routes: {
          // v1 エンドポイント
          "GET /v1/users": "packages/functions/src/v1/users/list.handler",
          "GET /v1/users/{id}": "packages/functions/src/v1/users/get.handler",
          "POST /v1/users": "packages/functions/src/v1/users/create.handler",
          
          // v2 エンドポイント（新機能追加）
          "GET /v2/users": "packages/functions/src/v2/users/list.handler",
          "GET /v2/users/{id}": "packages/functions/src/v2/users/get.handler",
          "POST /v2/users": "packages/functions/src/v2/users/create.handler",
          
          // v2で追加された新エンドポイント
          "GET /v2/users/{id}/activity": "packages/functions/src/v2/users/activity.handler",
        },
      });
      
      return { api };
    });
  },
};
```

#### ディレクトリ構造
```
packages/functions/src/
├── v1/
│   ├── users/
│   │   ├── list.ts
│   │   ├── get.ts
│   │   ├── create.ts
│   │   └── update.ts
│   └── posts/
│       ├── list.ts
│       └── get.ts
├── v2/
│   ├── users/
│   │   ├── list.ts          # v1から改善版
│   │   ├── get.ts
│   │   ├── create.ts
│   │   ├── update.ts
│   │   └── activity.ts      # 新機能
│   └── posts/
│       └── list.ts
└── shared/                   # バージョン間で共通のコード
    ├── middleware/
    ├── utils/
    └── types/
```

### 共通コードの再利用

```typescript
// packages/functions/src/shared/base-handler.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";

export interface ApiResponse {
  statusCode: number;
  body: string;
  headers?: Record;
}

export function createSuccessResponse(data: any, statusCode = 200): ApiResponse {
  return {
    statusCode,
    body: JSON.stringify({ data }),
    headers: {
      "Content-Type": "application/json",
    },
  };
}

export function createErrorResponse(
  error: Error,
  code: string,
  statusCode = 500
): ApiResponse {
  return {
    statusCode,
    body: JSON.stringify({
      error: {
        code,
        message: error.message,
        timestamp: new Date().toISOString(),
      },
    }),
    headers: {
      "Content-Type": "application/json",
    },
  };
}

// バージョン固有のハンドラーで使用
// packages/functions/src/v1/users/list.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { createSuccessResponse, createErrorResponse } from "../../shared/base-handler";

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    // v1のビジネスロジック
    const users = await fetchUsersV1();
    return createSuccessResponse(users);
  } catch (error) {
    return createErrorResponse(error as Error, "INTERNAL_ERROR", 500);
  }
};

// packages/functions/src/v2/users/list.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { createSuccessResponse, createErrorResponse } from "../../shared/base-handler";

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    // v2の改善されたビジネスロジック（ページネーション追加など）
    const users = await fetchUsersV2(event.queryStringParameters);
    return createSuccessResponse(users);
  } catch (error) {
    return createErrorResponse(error as Error, "INTERNAL_ERROR", 500);
  }
};
```

### バージョン廃止戦略

```typescript
// v1 廃止のアナウンス（Deprecation Header）
export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  const response = createSuccessResponse(data);
  
  return {
    ...response,
    headers: {
      ...response.headers,
      "Deprecation": "true",
      "Sunset": "2026-01-01T00:00:00Z",  // RFC 8594
      "Link": '<https://api.example.com/v2/users>; rel="successor-version"',
    },
  };
};
```

#### 廃止タイムライン例
1. **アナウンス期間（3ヶ月）**: Deprecationヘッダー追加
2. **移行期間（6ヶ月）**: v1とv2を並行運用
3. **廃止前警告（1ヶ月）**: v1アクセス時に警告ログ
4. **廃止**: v1エンドポイントを410 Goneに変更
5. **完全削除（3ヶ月後）**: Lambda関数削除

---

## CORS設定

### SST v3でのCORS設定

```typescript
// sst.config.ts
export default {
  stacks(app) {
    app.stack(function API({ stack }) {
      const api = new Api(stack, "Api", {
        cors: {
          // 開発環境とプロダクション環境で分岐
          allowOrigins: 
            app.stage === "production"
              ? ["https://yourdomain.com"]
              : ["http://localhost:3000", "https://beta.yourdomain.com"],
          
          allowMethods: ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
          
          allowHeaders: [
            "Content-Type",
            "Authorization",
            "X-Amz-Date",
            "X-Api-Key",
            "X-Amz-Security-Token",
            "X-Request-Id",  // カスタムヘッダー
          ],
          
          exposeHeaders: [
            "X-Request-Id",
            "X-RateLimit-Limit",
            "X-RateLimit-Remaining",
            "X-RateLimit-Reset",
          ],
          
          allowCredentials: true,
          maxAge: "1 day",  // プリフライトキャッシュ
        },
        routes: {
          "GET /v1/users": "packages/functions/src/v1/users/list.handler",
          // ...
        },
      });
      
      return { api };
    });
  },
};
```

### 環境別CORS設定の詳細

```typescript
// packages/functions/src/shared/cors-config.ts
export function getCorsHeaders(stage: string) {
  const origins = {
    production: ["https://yourdomain.com"],
    beta: ["https://beta.yourdomain.com"],
    dev: [
      "http://localhost:3000",
      "http://localhost:3001",
      "http://127.0.0.1:3000",
    ],
  };

  return {
    "Access-Control-Allow-Origin": origins[stage as keyof typeof origins].join(","),
    "Access-Control-Allow-Methods": "GET,POST,PUT,PATCH,DELETE,OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type,Authorization,X-Request-Id",
    "Access-Control-Expose-Headers": "X-Request-Id,X-RateLimit-Limit",
    "Access-Control-Allow-Credentials": "true",
    "Access-Control-Max-Age": "86400",  // 24時間
  };
}

// Lambda関数で使用
import { getCorsHeaders } from "../shared/cors-config";

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  const corsHeaders = getCorsHeaders(process.env.SST_STAGE || "dev");
  
  try {
    const result = await processRequest(event);
    
    return {
      statusCode: 200,
      headers: {
        ...corsHeaders,
        "Content-Type": "application/json",
      },
      body: JSON.stringify(result),
    };
  } catch (error) {
    return {
      statusCode: 500,
      headers: {
        ...corsHeaders,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ error: "Internal Server Error" }),
    };
  }
};
```

### プリフライトリクエスト対応

SST v3のAPIコンストラクトは自動的にOPTIONSリクエストを処理しますが、手動で制御する場合:

```typescript
// packages/functions/src/shared/preflight-handler.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  // OPTIONSリクエストの場合
  if (event.requestContext.http.method === "OPTIONS") {
    return {
      statusCode: 204,
      headers: {
        "Access-Control-Allow-Origin": "*",  // または特定のオリジン
        "Access-Control-Allow-Methods": "GET,POST,PUT,DELETE,OPTIONS",
        "Access-Control-Allow-Headers": "Content-Type,Authorization",
        "Access-Control-Max-Age": "86400",
      },
      body: "",
    };
  }
  
  // 通常のリクエスト処理
  // ...
};
```

### セキュリティ考慮事項

```typescript
// ❌ 避けるべき設定
cors: {
  allowOrigins: ["*"],  // 全てのオリジンを許可するのは危険
  allowCredentials: true,  // *と組み合わせると動作しない
}

// ✅ 推奨設定
cors: {
  // 明示的にホワイトリストを指定
  allowOrigins: ["https://yourdomain.com", "https://app.yourdomain.com"],
  allowCredentials: true,
}

// ✅ 動的オリジン検証
export function validateOrigin(origin: string, allowedOrigins: string[]) {
  if (allowedOrigins.includes(origin)) {
    return origin;
  }
  
  // サブドメインワイルドカードをサポート
  const domainPattern = /^https:\/\/[\w-]+\.yourdomain\.com$/;
  if (domainPattern.test(origin)) {
    return origin;
  }
  
  // デフォルトは最初の許可されたオリジンを返す
  return allowedOrigins[0];
}
```

---

## 実装例

### 完全なCRUDエンドポイント実装

```typescript
// packages/functions/src/v1/users/types.ts
export interface User {
  userId: string;
  email: string;
  name: string;
  role: "admin" | "user";
  createdAt: string;
  updatedAt: string;
}

export interface CreateUserInput {
  email: string;
  name: string;
  role?: "admin" | "user";
}

export interface UpdateUserInput {
  name?: string;
  role?: "admin" | "user";
}
```

```typescript
// packages/functions/src/v1/users/list.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, ScanCommand } from "@aws-sdk/lib-dynamodb";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    // クエリパラメータ解析
    const limit = parseInt(event.queryStringParameters?.limit || "20");
    const lastKey = event.queryStringParameters?.nextToken
      ? JSON.parse(Buffer.from(event.queryStringParameters.nextToken, "base64").toString())
      : undefined;

    // DynamoDB Scan（本番ではGSIを使用推奨）
    const result = await client.send(
      new ScanCommand({
        TableName: process.env.TABLE_NAME,
        Limit: limit,
        ExclusiveStartKey: lastKey,
      })
    );

    return {
      statusCode: 200,
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        data: result.Items,
        pagination: {
          count: result.Items?.length || 0,
          limit,
          nextToken: result.LastEvaluatedKey
            ? Buffer.from(JSON.stringify(result.LastEvaluatedKey)).toString("base64")
            : null,
        },
      }),
    };
  } catch (error) {
    console.error("Error listing users:", error);
    return {
      statusCode: 500,
      body: JSON.stringify({
        error: {
          code: "INTERNAL_ERROR",
          message: "Failed to list users",
        },
      }),
    };
  }
};
```

```typescript
// packages/functions/src/v1/users/get.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    const userId = event.pathParameters?.id;
    
    if (!userId) {
      return {
        statusCode: 400,
        body: JSON.stringify({
          error: {
            code: "VALIDATION_ERROR",
            message: "User ID is required",
          },
        }),
      };
    }

    const result = await client.send(
      new GetCommand({
        TableName: process.env.TABLE_NAME,
        Key: { userId },
      })
    );

    if (!result.Item) {
      return {
        statusCode: 404,
        body: JSON.stringify({
          error: {
            code: "RESOURCE_NOT_FOUND",
            message: `User with ID ${userId} not found`,
          },
        }),
      };
    }

    return {
      statusCode: 200,
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ data: result.Item }),
    };
  } catch (error) {
    console.error("Error getting user:", error);
    return {
      statusCode: 500,
      body: JSON.stringify({
        error: {
          code: "INTERNAL_ERROR",
          message: "Failed to get user",
        },
      }),
    };
  }
};
```

```typescript
// packages/functions/src/v1/users/create.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { ulid } from "ulid";
import { CreateUserInput } from "./types";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

function validateEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    // リクエストボディのパース
    const input: CreateUserInput = JSON.parse(event.body || "{}");

    // バリデーション
    const errors: Array = [];
    
    if (!input.email) {
      errors.push({ field: "email", message: "Email is required" });
    } else if (!validateEmail(input.email)) {
      errors.push({ field: "email", message: "Invalid email format" });
    }
    
    if (!input.name || input.name.trim().length === 0) {
      errors.push({ field: "name", message: "Name is required" });
    }

    if (errors.length > 0) {
      return {
        statusCode: 400,
        body: JSON.stringify({
          error: {
            code: "VALIDATION_ERROR",
            message: "Invalid input parameters",
            details: errors,
          },
        }),
      };
    }

    // ユーザー作成
    const now = new Date().toISOString();
    const user = {
      userId: ulid(),
      email: input.email,
      name: input.name.trim(),
      role: input.role || "user",
      createdAt: now,
      updatedAt: now,
    };

    await client.send(
      new PutCommand({
        TableName: process.env.TABLE_NAME,
        Item: user,
        ConditionExpression: "attribute_not_exists(userId)",
      })
    );

    return {
      statusCode: 201,
      headers: {
        "Content-Type": "application/json",
        "Location": `/v1/users/${user.userId}`,
      },
      body: JSON.stringify({ data: user }),
    };
  } catch (error: any) {
    console.error("Error creating user:", error);
    
    // DynamoDB条件エラー（既に存在）
    if (error.name === "ConditionalCheckFailedException") {
      return {
        statusCode: 409,
        body: JSON.stringify({
          error: {
            code: "RESOURCE_CONFLICT",
            message: "User already exists",
          },
        }),
      };
    }

    return {
      statusCode: 500,
      body: JSON.stringify({
        error: {
          code: "INTERNAL_ERROR",
          message: "Failed to create user",
        },
      }),
    };
  }
};
```

```typescript
// packages/functions/src/v1/users/update.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { DynamoDBDocumentClient, UpdateCommand } from "@aws-sdk/lib-dynamodb";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { UpdateUserInput } from "./types";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    const userId = event.pathParameters?.id;
    const input: UpdateUserInput = JSON.parse(event.body || "{}");

    if (!userId) {
      return {
        statusCode: 400,
        body: JSON.stringify({
          error: {
            code: "VALIDATION_ERROR",
            message: "User ID is required",
          },
        }),
      };
    }

    // 更新対象のフィールドを動的に構築
    const updateExpressions: string[] = [];
    const expressionAttributeNames: Record = {};
    const expressionAttributeValues: Record = {};

    if (input.name !== undefined) {
      updateExpressions.push("#name = :name");
      expressionAttributeNames["#name"] = "name";
      expressionAttributeValues[":name"] = input.name;
    }

    if (input.role !== undefined) {
      updateExpressions.push("#role = :role");
      expressionAttributeNames["#role"] = "role";
      expressionAttributeValues[":role"] = input.role;
    }

    // 常にupdatedAtを更新
    updateExpressions.push("#updatedAt = :updatedAt");
    expressionAttributeNames["#updatedAt"] = "updatedAt";
    expressionAttributeValues[":updatedAt"] = new Date().toISOString();

    if (updateExpressions.length === 1) {
      // updatedAtのみの場合、更新対象がない
      return {
        statusCode: 400,
        body: JSON.stringify({
          error: {
            code: "VALIDATION_ERROR",
            message: "No fields to update",
          },
        }),
      };
    }

    const result = await client.send(
      new UpdateCommand({
        TableName: process.env.TABLE_NAME,
        Key: { userId },
        UpdateExpression: `SET ${updateExpressions.join(", ")}`,
        ExpressionAttributeNames: expressionAttributeNames,
        ExpressionAttributeValues: expressionAttributeValues,
        ConditionExpression: "attribute_exists(userId)",
        ReturnValues: "ALL_NEW",
      })
    );

    return {
      statusCode: 200,
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ data: result.Attributes }),
    };
  } catch (error: any) {
    console.error("Error updating user:", error);

    if (error.name === "ConditionalCheckFailedException") {
      return {
        statusCode: 404,
        body: JSON.stringify({
          error: {
            code: "RESOURCE_NOT_FOUND",
            message: "User not found",
          },
        }),
      };
    }

    return {
      statusCode: 500,
      body: JSON.stringify({
        error: {
          code: "INTERNAL_ERROR",
          message: "Failed to update user",
        },
      }),
    };
  }
};
```

```typescript
// packages/functions/src/v1/users/delete.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { DynamoDBDocumentClient, DeleteCommand } from "@aws-sdk/lib-dynamodb";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const client = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    const userId = event.pathParameters?.id;

    if (!userId) {
      return {
        statusCode: 400,
        body: JSON.stringify({
          error: {
            code: "VALIDATION_ERROR",
            message: "User ID is required",
          },
        }),
      };
    }

    await client.send(
      new DeleteCommand({
        TableName: process.env.TABLE_NAME,
        Key: { userId },
        ConditionExpression: "attribute_exists(userId)",
      })
    );

    return {
      statusCode: 204,
      body: "",
    };
  } catch (error: any) {
    console.error("Error deleting user:", error);

    if (error.name === "ConditionalCheckFailedException") {
      return {
        statusCode: 404,
        body: JSON.stringify({
          error: {
            code: "RESOURCE_NOT_FOUND",
            message: "User not found",
          },
        }),
      };
    }

    return {
      statusCode: 500,
      body: JSON.stringify({
        error: {
          code: "INTERNAL_ERROR",
          message: "Failed to delete user",
        },
      }),
    };
  }
};
```

### フロントエンドからのAPI呼び出し

```typescript
// lib/api-client.ts
import { fetchAuthSession } from "aws-amplify/auth";

interface ApiClientOptions extends RequestInit {
  requireAuth?: boolean;
}

export class ApiClient {
  private baseUrl: string;

  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
  }

  private async getAuthToken(): Promise {
    try {
      const session = await fetchAuthSession();
      return session.tokens?.idToken?.toString() || null;
    } catch {
      return null;
    }
  }

  async request(
    endpoint: string,
    options: ApiClientOptions = {}
  ): Promise {
    const { requireAuth = true, ...fetchOptions } = options;

    const headers: HeadersInit = {
      "Content-Type": "application/json",
      ...fetchOptions.headers,
    };

    if (requireAuth) {
      const token = await this.getAuthToken();
      if (!token) {
        throw new Error("Authentication required");
      }
      headers["Authorization"] = `Bearer ${token}`;
    }

    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      ...fetchOptions,
      headers,
    });

    if (!response.ok) {
      const error = await response.json();
      throw new ApiError(
        error.error?.message || "API request failed",
        response.status,
        error.error?.code
      );
    }

    if (response.status === 204) {
      return {} as T;
    }

    return response.json();
  }

  // ヘルパーメソッド
  get(endpoint: string, options?: ApiClientOptions) {
    return this.request(endpoint, { ...options, method: "GET" });
  }

  post(endpoint: string, data: any, options?: ApiClientOptions) {
    return this.request(endpoint, {
      ...options,
      method: "POST",
      body: JSON.stringify(data),
    });
  }

  put(endpoint: string, data: any, options?: ApiClientOptions) {
    return this.request(endpoint, {
      ...options,
      method: "PUT",
      body: JSON.stringify(data),
    });
  }

  patch(endpoint: string, data: any, options?: ApiClientOptions) {
    return this.request(endpoint, {
      ...options,
      method: "PATCH",
      body: JSON.stringify(data),
    });
  }

  delete(endpoint: string, options?: ApiClientOptions) {
    return this.request(endpoint, { ...options, method: "DELETE" });
  }
}

export class ApiError extends Error {
  constructor(
    message: string,
    public statusCode: number,
    public code?: string
  ) {
    super(message);
    this.name = "ApiError";
  }
}

// シングルトンインスタンス
export const apiClient = new ApiClient(
  process.env.NEXT_PUBLIC_API_URL || "http://localhost:3000"
);
```

```typescript
// app/users/page.tsx
"use client";

import { useEffect, useState } from "react";
import { apiClient } from "@/lib/api-client";
import { User } from "@/types/user";

export default function UsersPage() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await apiClient.get("/v1/users");
        setUsers(response.data);
      } catch (err) {
        setError(err instanceof Error ? err.message : "Failed to fetch users");
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) return Loading...;
  if (error) return Error: {error};

  return (
    
      Users
      
        {users.map((user) => (
          
            {user.name} ({user.email})
          
        ))}
      
    
  );
}
```

---

## セキュリティベストプラクティス

### 1. 認証・認可

```typescript
// packages/functions/src/shared/auth-middleware.ts
import { APIGatewayProxyEventV2 } from "aws-lambda";

export interface AuthContext {
  userId: string;
  email: string;
  role: string;
}

export function extractAuthContext(event: APIGatewayProxyEventV2): AuthContext {
  // Cognito JWTから情報を取得
  const claims = event.requestContext.authorizer?.jwt.claims;
  
  if (!claims) {
    throw new Error("Unauthorized");
  }

  return {
    userId: claims.sub as string,
    email: claims.email as string,
    role: claims["custom:role"] as string || "user",
  };
}

export function requireRole(requiredRole: string, userRole: string) {
  const roleHierarchy = ["user", "admin", "superadmin"];
  const userRoleIndex = roleHierarchy.indexOf(userRole);
  const requiredRoleIndex = roleHierarchy.indexOf(requiredRole);

  if (userRoleIndex < requiredRoleIndex) {
    throw new Error("Forbidden: Insufficient permissions");
  }
}

// 使用例
export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  try {
    const auth = extractAuthContext(event);
    requireRole("admin", auth.role);  // admin以上が必要

    // 管理者用の処理
    // ...
  } catch (error) {
    if (error.message === "Forbidden: Insufficient permissions") {
      return {
        statusCode: 403,
        body: JSON.stringify({
          error: {
            code: "AUTHORIZATION_FAILED",
            message: error.message,
          },
        }),
      };
    }
    throw error;
  }
};
```

### 2. 入力バリデーション

```typescript
// packages/functions/src/shared/validation.ts
import { z } from "zod";

export const CreateUserSchema = z.object({
  email: z.string().email("Invalid email format"),
  name: z.string().min(1, "Name is required").max(100, "Name too long"),
  role: z.enum(["user", "admin"]).optional(),
});

export const UpdateUserSchema = z.object({
  name: z.string().min(1).max(100).optional(),
  role: z.enum(["user", "admin"]).optional(),
});

export function validateInput(
  schema: z.ZodSchema,
  data: unknown
): { success: true; data: T } | { success: false; errors: any[] } {
  const result = schema.safeParse(data);
  
  if (!result.success) {
    return {
      success: false,
      errors: result.error.errors.map((err) => ({
        field: err.path.join("."),
        message: err.message,
      })),
    };
  }
  
  return { success: true, data: result.data };
}

// 使用例
import { validateInput, CreateUserSchema } from "../shared/validation";

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  const input = JSON.parse(event.body || "{}");
  const validation = validateInput(CreateUserSchema, input);

  if (!validation.success) {
    return {
      statusCode: 400,
      body: JSON.stringify({
        error: {
          code: "VALIDATION_ERROR",
          message: "Invalid input parameters",
          details: validation.errors,
        },
      }),
    };
  }

  // 検証済みデータを使用
  const validatedData = validation.data;
  // ...
};
```

### 3. レート制限

```typescript
// packages/functions/src/shared/rate-limit.ts
import { DynamoDBDocumentClient, GetCommand, PutCommand } from "@aws-sdk/lib-dynamodb";

interface RateLimitConfig {
  requests: number;
  window: number; // 秒
}

export async function checkRateLimit(
  client: DynamoDBDocumentClient,
  userId: string,
  config: RateLimitConfig
): Promise {
  const now = Math.floor(Date.now() / 1000);
  const windowStart = now - config.window;
  const key = `ratelimit:${userId}:${Math.floor(now / config.window)}`;

  try {
    const result = await client.send(
      new GetCommand({
        TableName: process.env.RATE_LIMIT_TABLE,
        Key: { key },
      })
    );

    const current = result.Item?.count || 0;
    const remaining = Math.max(0, config.requests - current - 1);

    if (current >= config.requests) {
      return {
        allowed: false,
        remaining: 0,
        resetAt: windowStart + config.window,
      };
    }

    await client.send(
      new PutCommand({
        TableName: process.env.RATE_LIMIT_TABLE,
        Item: {
          key,
          count: current + 1,
          ttl: windowStart + config.window + 3600, // 1時間後に削除
        },
      })
    );

    return {
      allowed: true,
      remaining,
      resetAt: windowStart + config.window,
    };
  } catch (error) {
    console.error("Rate limit check failed:", error);
    // エラー時はリクエストを許可（fail-open）
    return {
      allowed: true,
      remaining: config.requests - 1,
      resetAt: windowStart + config.window,
    };
  }
}

// 使用例
export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  const auth = extractAuthContext(event);
  
  const rateLimit = await checkRateLimit(client, auth.userId, {
    requests: 100,
    window: 3600, // 1時間あたり100リクエスト
  });

  if (!rateLimit.allowed) {
    return {
      statusCode: 429,
      headers: {
        "X-RateLimit-Limit": "100",
        "X-RateLimit-Remaining": "0",
        "X-RateLimit-Reset": rateLimit.resetAt.toString(),
        "Retry-After": (rateLimit.resetAt - Math.floor(Date.now() / 1000)).toString(),
      },
      body: JSON.stringify({
        error: {
          code: "RATE_LIMIT_EXCEEDED",
          message: "Too many requests",
        },
      }),
    };
  }

  // 通常の処理
  const response = await processRequest(event);

  return {
    ...response,
    headers: {
      ...response.headers,
      "X-RateLimit-Limit": "100",
      "X-RateLimit-Remaining": rateLimit.remaining.toString(),
      "X-RateLimit-Reset": rateLimit.resetAt.toString(),
    },
  };
};
```

### 4. セキュリティヘッダー

```typescript
// packages/functions/src/shared/security-headers.ts
export const SECURITY_HEADERS = {
  "Strict-Transport-Security": "max-age=63072000; includeSubDomains; preload",
  "X-Content-Type-Options": "nosniff",
  "X-Frame-Options": "DENY",
  "X-XSS-Protection": "1; mode=block",
  "Referrer-Policy": "strict-origin-when-cross-origin",
  "Permissions-Policy": "geolocation=(), microphone=(), camera=()",
};

// 全てのレスポンスに追加
export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  const response = await processRequest(event);
  
  return {
    ...response,
    headers: {
      ...response.headers,
      ...SECURITY_HEADERS,
    },
  };
};
```

---

## まとめ

### チェックリスト

#### RESTful設計
- [ ] リソース名は複数形、小文字、ハイフン区切り
- [ ] HTTPメソッドを正しく使い分け
- [ ] ステータスコードを適切に設定
- [ ] エラーレスポンスの統一フォーマット
- [ ] ページネーション実装

#### バージョニング
- [ ] URLパスバージョニング採用 (`/v1/`, `/v2/`)
- [ ] 共通コードを`shared/`に配置
- [ ] 廃止ヘッダー（Deprecation、Sunset）の実装
- [ ] バージョン間の移行期間設定

#### CORS
- [ ] 本番環境は特定オリジンのみ許可
- [ ] 開発環境はlocalhostも許可
- [ ] `allowCredentials`使用時は`*`を避ける
- [ ] プリフライトキャッシュ設定（max-age）

#### セキュリティ
- [ ] Cognito JWTによる認証
- [ ] ロールベース認可
- [ ] 入力バリデーション（Zod使用）
- [ ] レート制限実装
- [ ] セキュリティヘッダー設定
- [ ] 機密情報のログ出力防止