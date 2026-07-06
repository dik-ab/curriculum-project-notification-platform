# DB設計書 — Lumina Notify

PostgreSQLを前提とした論理設計です。カラム名はスネークケースで統一し、ORMの命名規則に合わせて読み替えても構いません(その場合もテーブル・カラムの対応は保つこと)。

## ER図

```mermaid
erDiagram
    tenants ||--o{ api_keys : "has"
    tenants ||--o{ templates : "owns"
    tenants ||--o{ messages : "sends"
    tenants ||--o{ campaigns : "runs"
    tenants ||--o{ webhooks : "registers"
    templates ||--o{ messages : "renders"
    templates ||--o{ campaigns : "renders"
    campaigns ||--o{ campaign_recipients : "targets"
    campaigns ||--o{ messages : "generates"
    campaign_recipients |o--o| messages : "materialized_as"
    messages ||--o{ message_events : "records"
    webhooks ||--o{ webhook_deliveries : "delivers"
    messages ||--o{ webhook_deliveries : "notified_by"

    tenants {
        bigint id PK
        string name
        int rate_limit_per_sec
        datetime created_at
    }

    api_keys {
        bigint id PK
        bigint tenant_id FK
        string key_hash UK
        string key_prefix
        string name
        datetime revoked_at
        datetime created_at
    }

    templates {
        bigint id PK
        bigint tenant_id FK
        string channel
        string name
        string subject
        text body
        jsonb variables
        datetime created_at
        datetime updated_at
    }

    messages {
        bigint id PK
        bigint tenant_id FK
        bigint template_id FK
        bigint campaign_id FK "NULL"
        string channel
        string to_address
        jsonb variables
        string status
        string idempotency_key
        int attempts
        text last_error
        datetime scheduled_at "NULL"
        datetime sent_at "NULL"
        datetime created_at
    }

    message_events {
        bigint id PK
        bigint message_id FK
        string type
        text detail
        datetime created_at
    }

    campaigns {
        bigint id PK
        bigint tenant_id FK
        bigint template_id FK
        string name
        string status
        int total_count
        int sent_count
        int failed_count
        datetime scheduled_at "NULL"
        datetime created_at
    }

    campaign_recipients {
        bigint id PK
        bigint campaign_id FK
        string to_address
        jsonb variables
        bigint message_id FK "NULL"
    }

    webhooks {
        bigint id PK
        bigint tenant_id FK
        string url
        string secret
        boolean active
    }

    webhook_deliveries {
        bigint id PK
        bigint webhook_id FK
        bigint message_id FK
        int status_code "NULL"
        int attempts
        datetime delivered_at "NULL"
        datetime created_at
    }
```

## テーブル定義

### tenants — テナント

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| name | varchar(100) | NO | — | テナント名(例: `reserve`, `marketing`) |
| rate_limit_per_sec | int | NO | 10 | 秒間送信上限(Must-8のレート制御で使用) |
| created_at | timestamptz | NO | now() | 作成日時 |

### api_keys — APIキー

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| tenant_id | bigint FK→tenants | NO | — | 所属テナント |
| key_hash | varchar(64) | NO | — | キー平文のSHA-256(hex)。平文は保存しない |
| key_prefix | varchar(16) | NO | — | 表示用の先頭8文字(例: `ln_a1b2c`) |
| name | varchar(100) | NO | — | キーの用途メモ(例: `reserve-production`) |
| revoked_at | timestamptz | YES | NULL | 無効化日時。NULL以外のキーは認証で `401` |
| created_at | timestamptz | NO | now() | 作成日時 |

### templates — テンプレート

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| tenant_id | bigint FK→tenants | NO | — | 所属テナント |
| channel | varchar(20) | NO | 'email' | チャネル。本実装では `email` のみ |
| name | varchar(100) | NO | — | テンプレート名 |
| subject | varchar(255) | NO | — | 件名。`{{name}}` 形式の変数を使用可 |
| body | text | NO | — | 本文。`{{name}}` 形式の変数を使用可 |
| variables | jsonb | NO | '[]' | 使用する変数名の配列(例: `["name","date"]`)。プレビュー・送信時の検証に使う |
| created_at | timestamptz | NO | now() | 作成日時 |
| updated_at | timestamptz | NO | now() | 更新日時 |

### messages — メッセージ(送信1件 = 1行)

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| tenant_id | bigint FK→tenants | NO | — | 所属テナント |
| template_id | bigint FK→templates | NO | — | 使用テンプレート |
| campaign_id | bigint FK→campaigns | YES | NULL | キャンペーン起源の場合のみ |
| channel | varchar(20) | NO | 'email' | チャネル(テンプレートから複写) |
| to_address | varchar(255) | NO | — | 宛先メールアドレス |
| variables | jsonb | NO | '{}' | 変数の値(例: `{"name":"田中"}`) |
| status | varchar(20) | NO | 'queued' | `queued` / `processing` / `sent` / `failed` |
| idempotency_key | varchar(255) | NO | — | 冪等キー。キャンペーン生成分はシステムが `campaign-<id>-<recipient_id>` 形式で自動採番 |
| attempts | int | NO | 0 | 送信試行回数(初回含む。最大4) |
| last_error | text | YES | NULL | 直近の失敗理由 |
| scheduled_at | timestamptz | YES | NULL | 送信予約時刻。NULLは即時 |
| sent_at | timestamptz | YES | NULL | 送信成功時刻 |
| created_at | timestamptz | NO | now() | 作成日時 |

### message_events — メッセージイベント(遷移の監査ログ)

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| message_id | bigint FK→messages | NO | — | 対象メッセージ |
| type | varchar(20) | NO | — | `queued` / `processing` / `sent` / `failed` / `retried` |
| detail | text | YES | NULL | 補足(エラー内容、リトライ回数など) |
| created_at | timestamptz | NO | now() | 発生日時 |

### campaigns — キャンペーン

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| tenant_id | bigint FK→tenants | NO | — | 所属テナント |
| template_id | bigint FK→templates | NO | — | 使用テンプレート |
| name | varchar(100) | NO | — | キャンペーン名 |
| status | varchar(20) | NO | 'draft' | `draft` / `queuing` / `processing` / `completed` |
| total_count | int | NO | 0 | 宛先総数(取込完了時に確定) |
| sent_count | int | NO | 0 | 送信成功数 |
| failed_count | int | NO | 0 | 送信失敗数(リトライ尽きた確定失敗のみ) |
| scheduled_at | timestamptz | YES | NULL | 配信予約時刻。NULLは手動開始 |
| created_at | timestamptz | NO | now() | 作成日時 |

### campaign_recipients — キャンペーン宛先

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| campaign_id | bigint FK→campaigns | NO | — | 所属キャンペーン |
| to_address | varchar(255) | NO | — | 宛先メールアドレス |
| variables | jsonb | NO | '{}' | 宛先ごとの変数値(CSVの列から取り込む) |
| message_id | bigint FK→messages | YES | NULL | エンキュー時に生成されたメッセージ。NULLなら未エンキュー |

### webhooks — Webhook登録

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| tenant_id | bigint FK→tenants | NO | — | 所属テナント |
| url | varchar(500) | NO | — | 通知先URL(https推奨) |
| secret | varchar(64) | NO | — | HMAC-SHA256署名用シークレット。作成時にサーバーが生成 |
| active | boolean | NO | true | falseなら通知しない |

### webhook_deliveries — Webhook配信記録

| カラム | 型 | NULL | デフォルト | 説明 |
|---|---|---|---|---|
| id | bigint | NO | 自動採番 | 主キー |
| webhook_id | bigint FK→webhooks | NO | — | 対象Webhook |
| message_id | bigint FK→messages | NO | — | 通知対象のメッセージ |
| status_code | int | YES | NULL | 相手先の応答コード。接続失敗はNULL |
| attempts | int | NO | 0 | 試行回数(最大4 = 初回 + リトライ3回) |
| delivered_at | timestamptz | YES | NULL | 2xx応答を得た日時 |
| created_at | timestamptz | NO | now() | 作成日時 |

## インデックス・制約方針

| テーブル | インデックス / 制約 | 目的 |
|---|---|---|
| messages | **UNIQUE(tenant_id, idempotency_key)** | 冪等性の土台。二重リクエストをDBレベルで1件に潰す(最重要) |
| messages | INDEX(tenant_id, status, created_at) | メッセージ検索・統計API |
| messages | INDEX(campaign_id) | キャンペーン別の失敗一覧 |
| messages | INDEX(status, scheduled_at) | スケジューラが送信予約分を拾う |
| api_keys | UNIQUE(key_hash) | 認証時のO(1)ルックアップ(キー平文→ハッシュ化→一致検索) |
| templates | UNIQUE(tenant_id, name) | テナント内でテンプレート名の重複を防ぐ |
| message_events | INDEX(message_id, created_at) | メッセージ詳細の履歴表示 |
| campaign_recipients | INDEX(campaign_id, id) | チャンク分割時のキーセットページング(OFFSET不可。1万件対応) |
| webhook_deliveries | INDEX(webhook_id, created_at) | 配信記録の一覧 |
| 各FK | ON DELETE RESTRICT(templates→messages参照時は削除拒否) | 送信履歴の整合性を守る。テンプレート削除は未参照時のみ許可 |

> `sent_count` / `failed_count` の加算は複数ワーカーから同時に走ります。`UPDATE campaigns SET sent_count = sent_count + 1 WHERE id = ?` のような**相対更新**にし、アプリで読み取ってから書き戻す方式(lost updateの原因)は避けてください。

## ステータス遷移

### messages.status

```mermaid
stateDiagram-v2
    [*] --> queued : API受付(レコード作成+エンキュー)
    queued --> processing : ワーカーがconsume
    processing --> sent : SMTP送信成功(sent_at記録)
    processing --> queued : 一時失敗+リトライ余地あり(retriedイベント、バックオフ後に再配達)
    processing --> failed : 恒久失敗 or リトライ上限(DLQへ)
    sent --> [*]
    failed --> [*] : DLQ再処理時はqueuedに戻す
```

- `processing → queued` の戻り遷移がリトライです。`message_events` には `retried` を記録します(`status` に `retried` という値はありません)。
- `failed` は終端ですが、運用者がDLQ再処理コマンドを実行した場合のみ `queued` へ戻せます。
- 遷移はすべて「現在のステータスを条件に含むUPDATE」(例: `WHERE id = ? AND status = 'queued'`)で行い、二重consume時に片方が空振りするようにします(詳細は `.claude/skills/async-messaging/SKILL.md`)。

### campaigns.status

```mermaid
stateDiagram-v2
    [*] --> draft : 作成(宛先取込はdraft中のみ可)
    draft --> queuing : 配信開始(手動 or scheduled_at到来)
    queuing --> processing : 全宛先のエンキュー完了
    processing --> completed : sent_count + failed_count == total_count
    completed --> [*]
```

- `queuing` 中にプロセスが落ちても、`campaign_recipients.message_id IS NULL` の宛先だけを再エンキューすれば重複なく再開できます(これも冪等設計の一部です)。
