# インフラ設計書 — Lumina Notify

## ローカル開発構成(これだけで全課題が完結します)

docker composeで5サービスを起動します。AWSアカウントは不要です。

| サービス | 役割 | ポート(ホスト側) |
|---|---|---|
| db | PostgreSQL 16 | 5432 |
| queue | ElasticMQ(SQS互換。メインキュー + DLQ) | 9324(API) / 9325(管理UI) |
| mail | MailHog(SMTPキャッチャー) | 1025(SMTP) / 8025(Web UI) |
| api | 自作。HTTP APIプロセス | 3000 |
| worker | 自作。キューconsumerプロセス(apiと同一イメージ、起動コマンド違い) | — |

composeファイルのスケルトン(言語非依存。`api` / `worker` のbuild部分を自分のスタックに合わせます):

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: notify
      POSTGRES_PASSWORD: notify
      POSTGRES_DB: notify
    ports: ["5432:5432"]
    volumes: [db-data:/var/lib/postgresql/data]

  queue:
    image: softwaremill/elasticmq-native:latest
    ports: ["9324:9324", "9325:9325"]
    volumes: [./elasticmq.conf:/opt/elasticmq.conf]

  mail:
    image: mailhog/mailhog:latest
    ports: ["1025:1025", "8025:8025"]

  api:
    build: .
    command: <apiサーバー起動コマンド>
    environment: &app-env
      DATABASE_URL: postgres://notify:notify@db:5432/notify
      SQS_ENDPOINT: http://queue:9324
      QUEUE_NAME: lumina-notify-send
      DLQ_NAME: lumina-notify-send-dlq
      SMTP_HOST: mail
      SMTP_PORT: 1025
      ADMIN_TOKEN: local-admin-token
    ports: ["3000:3000"]
    depends_on: [db, queue, mail]

  worker:
    build: .
    command: <worker起動コマンド>
    environment: *app-env
    depends_on: [db, queue, mail]

volumes:
  db-data:
```

ポート重複対策: Lumina Reserve(Project 01)をローカルで同時起動する場合は、Notify APIのホスト側ポートを3002などに変更してください(composeの `ports` で調整します)。

`elasticmq.conf` でキューを2本定義し、redrive policy(4回受信 = 初回+リトライ3回 でDLQへ)を設定します:

```hocon
queues {
  lumina-notify-send {
    defaultVisibilityTimeout = 30 seconds
    deadLettersQueue { name = "lumina-notify-send-dlq", maxReceiveCount = 4 }
  }
  lumina-notify-send-dlq {}
}
```

> `maxReceiveCount = 4` は「初回 + リトライ3回」に対応します(requirements.md Must-5)。メールの受信確認は http://localhost:8025 (MailHog UI)で行います。

## 本番想定AWS構成(設計のみ。デプロイは任意)

### 全体図

```mermaid
flowchart LR
    subgraph clients["社内サービス"]
        R["Lumina Reserve 等"]
    end

    subgraph aws["AWS"]
        ALB["ALB"]
        subgraph ecs_api["ECS Fargate service: api"]
            API1["api task ×2"]
        end
        SQS["SQS: lumina-notify-send"]
        DLQ["SQS: lumina-notify-send-dlq"]
        subgraph consumer["ワーカー(2案から選択)"]
            W1["案1: ECS Fargate service: worker(常駐・オートスケール)"]
            W2["案2: Lambda(SQSイベントソース)"]
        end
        RDS[("RDS PostgreSQL")]
        SES["Amazon SES"]
        CW["CloudWatch アラーム"]
    end
    T["テナントの Webhook URL"]

    R -->|HTTPS + APIキー| ALB --> API1
    API1 --> RDS
    API1 -->|エンキュー| SQS
    SQS -->|redrive maxReceiveCount=4| DLQ
    SQS --> W1
    SQS --> W2
    W1 --> RDS
    W1 --> SES
    W1 --> T
    SQS -.->|ApproximateNumberOfMessagesVisible| CW
    DLQ -.->|メッセージ数 > 0| CW
```

図では簡略化のため案2(Lambda)の出力矢印を省略していますが、案1のワーカーと同様に RDS・SES・Webhook先へアクセスします。

### ワーカー2案の比較

| 観点 | 案1: Fargate常駐worker | 案2: Lambda consumer |
|---|---|---|
| スケール | タスク数をキュー深度メトリクスでオートスケール(設定は自作) | SQSイベントソースが自動で並列化(同時実行数だけ制御) |
| コスト | 常駐分が**キューが空でも**かかる(0.25vCPUでも月$10前後〜) | 完全従量。低トラフィックならほぼ無料枠内 |
| コールドスタート | なし(常駐) | あり(数百ms〜)。メール送信ではほぼ問題にならない |
| 実装差 | ループでlong polling、visibility timeout管理、graceful shutdownを**自分で書く**(本プロジェクトのローカル実装と同型) | ハンドラ関数を書くだけ。ただしバッチ失敗の部分再試行(`ReportBatchItemFailures`)、15分制限、レート制御の共有状態に工夫が要る |
| レート制御 | プロセス内token bucketで実装しやすい | 同時実行数上限 + キュー側での平準化に寄せるなど設計変更が必要 |
| 向いている状況 | 常時流量がある、送信レートを厳密に制御したい | 流量が波打つ、運用を減らしたい |

本プロジェクトのローカル実装(常駐workerプロセス)は**案1と同型**です。M4-03(Terraform)ではSQS + DLQを定義し、どちらの案を選ぶかの検討メモを書きます(applyは任意)。

### 監視(CloudWatchアラーム)

| メトリクス | しきい値の例 | 意味 |
|---|---|---|
| メインキューの `ApproximateNumberOfMessagesVisible` | 1000超が10分継続 | ワーカーが処理しきれていない(スケールアウトor障害調査) |
| メインキューの `ApproximateAgeOfOldestMessage` | 300秒超 | 滞留。ワーカー全停止の検知に有効 |
| DLQのメッセージ数 | 1以上 | 恒久失敗が発生。内容確認と再処理判断 |

### コスト注意(実際にapplyする場合)

- SQS・Lambdaはほぼ無料枠内ですが、**RDS・ALB・Fargateは無料枠を超えやすい**代表格です。試すなら最小構成 + 短期間にしてください。
- SESはsandboxでは検証済みアドレスにしか送れません。**sandbox解除申請はスコープ外**です(requirements.md参照)。
- 学習が終わったら `terraform destroy` で必ず削除し、マネジメントコンソールで消し忘れ(特にRDSスナップショット、ALB)を確認してください。
