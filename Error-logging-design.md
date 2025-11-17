# エラーログ設計方針

## 目次
1. [基本方針](#基本方針)
2. [無料で使えるログソリューション](#無料で使えるログソリューション)
3. [CloudWatch Logsの最適化](#cloudwatch-logsの最適化)
4. [Lambda関数でのログ実装](#lambda関数でのログ実装)
5. [フロントエンドエラー監視](#フロントエンドエラー監視)
6. [アラート設計](#アラート設計)
7. [コスト見積もり](#コスト見積もり)

---

## 基本方針

### コスト最優先の原則

1. **AWS無料枠を最大活用**: CloudWatch Logs無料枠（5GB/月）
2. **短期保持**: ログは30日間のみ保持、長期保存不要
3. **エラーのみ記録**: 通常ログは最小限、エラー・警告のみ詳細記録
4. **サンプリング**: 同一エラーは1分間に1回のみ記録
5. **構造化ログ**: JSON形式で検索効率化

### 想定コスト

| サービス | 無料枠 | 想定使用量 | コスト |
|---------|--------|-----------|--------|
| CloudWatch Logs | 5GB/月 | 1GB/月 | **$0** |
| CloudWatch Alarms | 10アラーム | 5アラーム | **$0** |
| SNS (Email) | 1000通/月 | 50通/月 | **$0** |
| Vercel Analytics | 無制限 | 無制限 | **$0** |
| **合計** | | | **$0** |

---

## 無料で使えるログソリューション

### 1. CloudWatch Logs（AWS標準）

**無料枠**:
- データ取り込み: 5GB/月
- データ保存: 5GB
- クエリ実行: 5GB/月

**メリット**:
- Lambda自動連携
- 追加設定不要
- AWSコンソールで確認可能

**デメリット**:
- UIが使いにくい
- 高度な分析機能なし

**推奨用途**: Lambda、API Gatewayのエラーログ

### 2. Vercel Analytics（フロントエンド）

**無料枠**:
- Web Analytics: 無制限
- Web Vitals: 無制限
- Runtime Logs: 無制限

**メリット**:
- 完全無料
- Next.js統合済み
- リアルタイム監視

**推奨用途**: Next.jsアプリケーションのエラー監視

### 3. Console.log + CloudWatch Insights

**無料枠**:
- CloudWatch Logsに含まれる
- クエリ実行5GB/月まで無料

**メリット**:
- コスト$0
- SQLライクなクエリ
- 集計・分析可能

**推奨用途**: エラー傾向分析、デバッグ

---

## CloudWatch Logsの最適化

### ログ保持期間の設定

```typescript
// sst.config.ts
import { LogGroup, RetentionDays } from "aws-cdk-lib/aws-logs";

export default {
  stacks(app) {
    app.stack(function Logging({ stack }) {
      // Lambda関数のログ保持期間を30日に設定
      const logGroup = new LogGroup(stack, "ApiLogGroup", {
        logGroupName: `/aws/lambda/${app.stage}-api`,
        retention: RetentionDays.ONE_MONTH,  // 30日間
        removalPolicy: RemovalPolicy.DESTROY,
      });
    });
  },
};
```

**保持期間の選択**:
- **30日間**: 推奨（無料枠内で十分）
- 7日間: さらに節約したい場合
- 永久保存: 絶対に避ける（コスト増大）

### ログレベル設計

```typescript
// エラーログのみ詳細、それ以外は最小限
enum LogLevel {
  ERROR = "ERROR",    // 必ず記録
  WARN = "WARN",      // 記録推奨
  INFO = "INFO",      // 本番では記録しない
  DEBUG = "DEBUG",    // 開発環境のみ
}

// 環境変数でログレベル制御
const LOG_LEVEL = process.env.LOG_LEVEL || "ERROR";
```

### ログのサンプリング

同一エラーの重複記録を防ぐ:

```typescript
// packages/functions/src/shared/logger.ts
const errorCache = new Map();
const SAMPLING_WINDOW = 60000; // 1分間

export function shouldLogError(errorKey: string): boolean {
  const now = Date.now();
  const lastLogged = errorCache.get(errorKey);
  
  if (!lastLogged || now - lastLogged > SAMPLING_WINDOW) {
    errorCache.set(errorKey, now);
    return true;
  }
  
  return false;
}
```

---

## Lambda関数でのログ実装

### 構造化ログの実装

```typescript
// packages/functions/src/shared/logger.ts
interface LogContext {
  requestId?: string;
  userId?: string;
  path?: string;
  method?: string;
}

interface ErrorLog {
  level: "ERROR" | "WARN";
  message: string;
  error?: {
    name: string;
    message: string;
    stack?: string;
  };
  context: LogContext;
  timestamp: string;
}

export function logError(
  message: string,
  error: Error,
  context: LogContext
): void {
  const errorKey = `${error.name}:${error.message}`;
  
  // サンプリング: 1分間に同じエラーは1回のみ
  if (!shouldLogError(errorKey)) {
    return;
  }
  
  const log: ErrorLog = {
    level: "ERROR",
    message,
    error: {
      name: error.name,
      message: error.message,
      stack: process.env.NODE_ENV === "development" ? error.stack : undefined,
    },
    context,
    timestamp: new Date().toISOString(),
  };
  
  // JSON形式で出力（CloudWatch Logsに自動送信）
  console.error(JSON.stringify(log));
}

export function logWarning(message: string, context: LogContext): void {
  const log = {
    level: "WARN",
    message,
    context,
    timestamp: new Date().toISOString(),
  };
  
  console.warn(JSON.stringify(log));
}
```

### Lambda関数での使用例

```typescript
// packages/functions/src/v1/users/create.ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { logError, logWarning } from "../../shared/logger";

export const handler: APIGatewayProxyHandlerV2 = async (event) => {
  const context = {
    requestId: event.requestContext.requestId,
    userId: event.requestContext.authorizer?.jwt.claims.sub,
    path: event.rawPath,
    method: event.requestContext.http.method,
  };
  
  try {
    // ビジネスロジック
    const result = await createUser(input);
    
    return {
      statusCode: 201,
      body: JSON.stringify({ data: result }),
    };
  } catch (error) {
    // バリデーションエラー（警告レベル）
    if (error instanceof ValidationError) {
      logWarning(`Validation failed: ${error.message}`, context);
      
      return {
        statusCode: 400,
        body: JSON.stringify({
          error: {
            code: "VALIDATION_ERROR",
            message: error.message,
          },
        }),
      };
    }
    
    // システムエラー（エラーレベル）
    logError("Failed to create user", error as Error, context);
    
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

### CloudWatch Logsでの検索

```bash
# エラーログのみ抽出
fields @timestamp, message, error.message, context.path
| filter level = "ERROR"
| sort @timestamp desc
| limit 100

# 特定パスのエラー
fields @timestamp, error.message, context.userId
| filter level = "ERROR" and context.path like "/v1/users"
| sort @timestamp desc

# エラー集計
fields error.name as errorType, count(*) as count
| filter level = "ERROR"
| stats count() by errorType
```

---

## フロントエンドエラー監視

### Vercel Analytics（完全無料）

```typescript
// app/layout.tsx
import { Analytics } from "@vercel/analytics/react";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    
      
        {children}
        
      
    
  );
}
```

**自動収集データ**:
- ページビュー
- Web Vitals (LCP, FID, CLS)
- デバイス情報
- 地域情報

### カスタムエラー追跡（Console.log + Vercel）

```typescript
// lib/error-tracker.ts
interface ErrorContext {
  userId?: string;
  page: string;
  action?: string;
}

export function trackError(
  error: Error,
  context: ErrorContext
): void {
  // コンソールに出力（Vercel Runtime Logsに記録）
  console.error("Frontend Error", {
    message: error.message,
    name: error.name,
    stack: error.stack,
    context,
    timestamp: new Date().toISOString(),
    userAgent: navigator.userAgent,
  });
  
  // 本番環境でもユーザーに優しいメッセージ
  if (process.env.NODE_ENV === "production") {
    // トースト通知などでユーザーに通知
  }
}

// React Error Boundaryでの使用
export class ErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean }
> {
  constructor(props: any) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    trackError(error, {
      page: window.location.pathname,
      action: "component_render",
    });
  }

  render() {
    if (this.state.hasError) {
      return エラーが発生しました。ページを再読み込みしてください。;
    }

    return this.props.children;
  }
}
```

### API呼び出しエラーの記録

```typescript
// lib/api-client.ts
export class ApiClient {
  async request(endpoint: string, options?: RequestInit): Promise {
    try {
      const response = await fetch(`${this.baseUrl}${endpoint}`, options);
      
      if (!response.ok) {
        const error = await response.json();
        
        // APIエラーを記録
        console.error("API Error", {
          endpoint,
          status: response.status,
          error: error.error,
          timestamp: new Date().toISOString(),
        });
        
        throw new ApiError(
          error.error?.message || "API request failed",
          response.status,
          error.error?.code
        );
      }
      
      return response.json();
    } catch (error) {
      // ネットワークエラーを記録
      if (error instanceof TypeError) {
        console.error("Network Error", {
          endpoint,
          message: error.message,
          timestamp: new Date().toISOString(),
        });
      }
      
      throw error;
    }
  }
}
```

---

## アラート設計

### CloudWatch Alarmsの活用

**無料枠**: 10アラーム/月まで無料

#### 1. Lambda関数エラー率アラート

```typescript
// sst.config.ts
import { Alarm, ComparisonOperator } from "aws-cdk-lib/aws-cloudwatch";
import { SnsAction } from "aws-cdk-lib/aws-cloudwatch-actions";
import { Topic } from "aws-cdk-lib/aws-sns";
import { EmailSubscription } from "aws-cdk-lib/aws-sns-subscriptions";

export default {
  stacks(app) {
    app.stack(function Monitoring({ stack }) {
      // SNSトピック作成（Email通知用）
      const alertTopic = new Topic(stack, "AlertTopic", {
        displayName: "Error Alerts",
      });
      
      // メールサブスクリプション
      alertTopic.addSubscription(
        new EmailSubscription("admin@yourdomain.com")
      );
      
      // Lambda関数エラー率アラート
      const errorAlarm = new Alarm(stack, "LambdaErrorAlarm", {
        metric: lambda.metricErrors({
          period: Duration.minutes(5),
        }),
        threshold: 5,  // 5分間に5エラー以上
        evaluationPeriods: 1,
        comparisonOperator: ComparisonOperator.GREATER_THAN_THRESHOLD,
        alarmDescription: "Lambda function error rate is high",
      });
      
      errorAlarm.addAlarmAction(new SnsAction(alertTopic));
    });
  },
};
```

#### 2. API Gateway 5xxエラーアラート

```typescript
// API Gatewayの5xxエラー監視
const api5xxAlarm = new Alarm(stack, "Api5xxAlarm", {
  metric: api.metricServerError({
    period: Duration.minutes(5),
  }),
  threshold: 10,  // 5分間に10回以上
  evaluationPeriods: 1,
  comparisonOperator: ComparisonOperator.GREATER_THAN_THRESHOLD,
  alarmDescription: "API Gateway 5xx errors detected",
});

api5xxAlarm.addAlarmAction(new SnsAction(alertTopic));
```

#### 3. DynamoDB スロットリングアラート

```typescript
// DynamoDBのスロットリング監視
const throttleAlarm = new Alarm(stack, "DynamoThrottleAlarm", {
  metric: table.metricUserErrors({
    period: Duration.minutes(5),
  }),
  threshold: 5,
  evaluationPeriods: 1,
  comparisonOperator: ComparisonOperator.GREATER_THAN_THRESHOLD,
  alarmDescription: "DynamoDB throttling detected",
});

throttleAlarm.addAlarmAction(new SnsAction(alertTopic));
```

### アラート優先度設計

| アラート | 閾値 | 優先度 | 通知先 |
|---------|------|--------|--------|
| Lambda 5xxエラー | 5回/5分 | 高 | Email即時 |
| API Gateway 5xx | 10回/5分 | 高 | Email即時 |
| DynamoDB スロットル | 5回/5分 | 中 | Email |
| Lambda実行時間 | >3秒 | 低 | 記録のみ |

### SNS Email通知の最適化

**無料枠**: 1000通/月

**削減策**:
- アラームの重複期間（5分）を設定
- 同じアラートは5分間に1回のみ通知
- 復旧通知は無効化（コスト削減）

```typescript
const errorAlarm = new Alarm(stack, "LambdaErrorAlarm", {
  // ... 前述の設定 ...
  
  // アラーム設定
  actionsEnabled: true,
  treatMissingData: TreatMissingData.NOT_BREACHING,
  
  // 復旧アクションは無効（コスト削減）
  // errorAlarm.addOkAction() は使わない
});
```

---

## コスト見積もり

### 想定使用量（月間）

- リクエスト数: 100,000
- Lambda実行: 100,000回
- エラー率: 0.1%（100エラー/月）
- ログデータ: 1GB/月

### 詳細コスト

#### CloudWatch Logs
```
データ取り込み: 1GB < 5GB（無料枠） → $0
データ保存: 1GB < 5GB（無料枠） → $0
クエリ実行: 0.5GB < 5GB（無料枠） → $0
```

#### CloudWatch Alarms
```
アラーム数: 5 < 10（無料枠） → $0
```

#### SNS Email
```
通知数: 50通/月 < 1000通（無料枠） → $0
```

#### Vercel Analytics
```
全機能無料 → $0
```

### 合計: **$0/月**

### 無料枠を超えた場合のコスト

もし無料枠を超えた場合:

| サービス | 超過料金 | 備考 |
|---------|---------|------|
| CloudWatch Logs | $0.50/GB | 5GB超過後 |
| CloudWatch Alarms | $0.10/アラーム | 10アラーム超過後 |
| SNS Email | $2.00/100,000通 | 1000通超過後 |

**想定**: 5GB超過しても月$2.50以内

---

## 実装チェックリスト

### Phase 1: 基本実装
- [ ] 構造化ログの実装（logger.ts）
- [ ] Lambda関数へのログ統合
- [ ] CloudWatch Logs保持期間設定（30日）
- [ ] エラーサンプリング機能

### Phase 2: フロントエンド
- [ ] Vercel Analytics有効化
- [ ] Error Boundary実装
- [ ] APIエラー記録

### Phase 3: アラート
- [ ] SNSトピック作成
- [ ] Email購読設定
- [ ] CloudWatch Alarms作成（5つ）
- [ ] アラート動作テスト

### Phase 4: 運用
- [ ] CloudWatch Insightsクエリ作成
- [ ] エラーダッシュボード作成（コンソール）
- [ ] 週次エラーレビュープロセス

---

## 運用Tips

### 1. CloudWatch Logsの効率的な使い方

**定期的なクエリ保存**:
```bash
# よく使うクエリを保存
# 1. 過去24時間のエラー
fields @timestamp, message, error.message
| filter level = "ERROR"
| sort @timestamp desc

# 2. エラー種別ごとの集計
stats count() by error.name

# 3. ユーザーごとのエラー
stats count() by context.userId
| filter level = "ERROR"
```

### 2. ログの定期クリーンアップ

**自動削除設定**:
- 30日後に自動削除（設定済み）
- 手動削除は不要

### 3. エラー分析の定期レビュー

**週次タスク**:
1. CloudWatch Logsで過去1週間のエラー確認
2. 頻発エラーを特定
3. 必要に応じて修正

**月次タスク**:
1. ログ使用量確認（5GB以内か）
2. アラート通知数確認（1000通以内か）
3. エラー傾向分析