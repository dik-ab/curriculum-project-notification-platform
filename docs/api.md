# API設計書 — Lumina Notify

レスポンスはすべてJSONです。パスの `:id` は数値IDです。日時はISO 8601(UTC、例: `2026-07-06T09:00:00Z`)で統一します。

## 認証

### 利用者向けAPI(`/v1/*`)

すべて **`Authorization: Bearer <APIキー>`** で認証します。

- APIキーの形式は `ln_` + 英数字32文字(例: `ln_a1b2c3d4e5f6...`)。発行時のレスポンスに一度だけ平文が含まれます。
- サーバーはキーをSHA-256でハッシュ化し、`api_keys.key_hash` と突合してテナントを特定します。`revoked_at` が入っているキーは `401` です。
- `/v1/*` のすべてのリソースは認証されたテナントのものに限定されます。他テナントのIDを指定した場合は `403` ではなく **`404`** を返します(存在自体を漏らさないため)。

### 管理者向けAPI(`/admin/*`)

テナント登録・APIキー発行は基盤運用者用のため、テナントのAPIキーでは呼べません。**別の管理者認証**を用意しますが、学習用途では簡易な方式で構いません(例: 環境変数 `ADMIN_TOKEN` と `X-Admin-Token` ヘッダの一致確認)。本番ならIAMや社内SSOに置き換える前提であることをREADMEに書けば十分です。

## エンドポイント一覧

### メッセージ

| メソッド | パス | 認証 | Milestone | 役割 |
|---|---|---|---|---|
| `POST` | `/v1/messages` | APIキー | M1(同期)→M2(キュー) | 単発送信。idempotency_key必須 |
| `GET` | `/v1/messages/:id` | APIキー | M1 | メッセージ詳細(イベント履歴含む) |
| `GET` | `/v1/messages` | APIキー | M1 | 検索(`status` / `campaign_id` / `to` / `date_from`・`date_to`日付で絞り込み、ページネーション) |

### テンプレート

| メソッド | パス | 認証 | Milestone | 役割 |
|---|---|---|---|---|
| `POST` | `/v1/templates` | APIキー | M1 | 作成 |
| `GET` | `/v1/templates` | APIキー | M1 | 一覧 |
| `GET` | `/v1/templates/:id` | APIキー | M1 | 取得 |
| `PATCH` | `/v1/templates/:id` | APIキー | M1 | 更新 |
| `DELETE` | `/v1/templates/:id` | APIキー | M1 | 削除(messagesから参照済みなら `409`) |
| `POST` | `/v1/templates/:id/preview` | APIキー | M1 | 変数を展開した件名・本文を返す |

### キャンペーン

| メソッド | パス | 認証 | Milestone | 役割 |
|---|---|---|---|---|
| `POST` | `/v1/campaigns` | APIキー | M3 | 作成(`draft`) |
| `GET` | `/v1/campaigns` | APIキー | M3 | 一覧 |
| `GET` | `/v1/campaigns/:id` | APIキー | M3 | 詳細+進捗(total/sent/failed) |
| `POST` | `/v1/campaigns/:id/recipients` | APIキー | M3 | 宛先取込(JSON配列 or CSV(`multipart/form-data`)。`draft` 中のみ) |
| `POST` | `/v1/campaigns/:id/start` | APIキー | M3 | 配信開始(`draft → queuing`)。`scheduled_at` があれば予約扱い |

### Webhook

| メソッド | パス | 認証 | Milestone | 役割 |
|---|---|---|---|---|
| `POST` | `/v1/webhooks` | APIキー | M4 | 登録(レスポンスに `secret` を一度だけ含む) |
| `GET` | `/v1/webhooks` | APIキー | M4 | 一覧(secretは返さない) |
| `PATCH` | `/v1/webhooks/:id` | APIキー | M4 | URL・activeの更新 |
| `DELETE` | `/v1/webhooks/:id` | APIキー | M4 | 削除 |

### 統計

| メソッド | パス | 認証 | Milestone | 役割 |
|---|---|---|---|---|
| `GET` | `/v1/stats/daily?from&to` | APIキー | M3 | 自テナントの日別送信数・成功率 |

### 管理者

| メソッド | パス | 認証 | Milestone | 役割 |
|---|---|---|---|---|
| `POST` | `/admin/tenants` | 管理者 | M1 | テナント登録 |
| `GET` | `/admin/tenants` | 管理者 | M1 | テナント一覧(統計サマリ付き可) |
| `POST` | `/admin/tenants/:id/api-keys` | 管理者 | M1 | APIキー発行(平文はこのレスポンスのみ) |
| `GET` | `/admin/tenants/:id/api-keys` | 管理者 | M1 | キー一覧(`key_prefix` のみ表示) |
| `DELETE` | `/admin/api-keys/:id` | 管理者 | M1 | キー無効化(`revoked_at` を記録) |

## 主要APIの入出力例

### POST /v1/messages(単発送信)

リクエスト:

```json
{
  "to": "tanaka@example.com",
  "template_id": 3,
  "variables": { "name": "田中", "date": "2026-07-07 15:00" },
  "idempotency_key": "reserve-reminder-42-2026-07-06",
  "scheduled_at": null
}
```

レスポンス(新規受付。M2以降は `202 Accepted`、M1の同期版は `201 Created` でも可):

```json
{
  "id": 1201,
  "status": "queued",
  "channel": "email",
  "to": "tanaka@example.com",
  "template_id": 3,
  "campaign_id": null,
  "idempotency_key": "reserve-reminder-42-2026-07-06",
  "attempts": 0,
  "scheduled_at": null,
  "sent_at": null,
  "created_at": "2026-07-06T09:00:00Z"
}
```

### idempotency_keyの動作仕様

| 状況 | 挙動 |
|---|---|
| 新規のキー | メッセージを作成し `202`(同期版は `201`)を返す |
| 同一テナント・同一キーで再送 | **新規作成せず、既存メッセージをそのまま `200` で返す**(bodyの内容が違っても既存を返す。ステータスは現在値: `sent` 済みなら `sent` のまま) |
| 別テナントの同一キー | 別物として扱う(UNIQUE制約は `(tenant_id, idempotency_key)`) |

実装はアプリ側の事前SELECTだけに頼らず、**DBのUNIQUE制約 + 競合時の既存行取得**(`INSERT ... ON CONFLICT` など)で担保します。同時に2リクエストが来てもレコードは1件です。

### POST /v1/campaigns(キャンペーン作成)

リクエスト:

```json
{
  "name": "7月キャンペーン",
  "template_id": 5,
  "scheduled_at": "2026-07-10T01:00:00Z"
}
```

レスポンス(`201`):

```json
{
  "id": 12,
  "name": "7月キャンペーン",
  "template_id": 5,
  "status": "draft",
  "total_count": 0,
  "sent_count": 0,
  "failed_count": 0,
  "scheduled_at": "2026-07-10T01:00:00Z",
  "created_at": "2026-07-06T09:00:00Z"
}
```

宛先取込(JSONの場合。CSVは `file` フィールドの `multipart/form-data` で、ヘッダ行 `to_address,name,...` の `to_address` 以外の列を `variables` に格納):

```json
POST /v1/campaigns/12/recipients
{
  "recipients": [
    { "to": "a@example.com", "variables": { "name": "佐藤" } },
    { "to": "b@example.com", "variables": { "name": "鈴木" } }
  ]
}
```

進捗確認(`GET /v1/campaigns/12`)のレスポンスは作成時と同形で、`status` / `total_count` / `sent_count` / `failed_count` が更新されていきます。

## エラー形式

エラーレスポンスは全エンドポイントで次の形に統一します。

```json
{
  "message": "同じテンプレート名がすでに存在します",
  "code": "conflict"
}
```

| code | HTTPステータス | 例 |
|---|---|---|
| `invalid_request` | 400 | 必須項目欠落、宛先形式不正、未定義テンプレート変数、draft以外への宛先取込 |
| `unauthorized` | 401 | APIキーなし・不正・revoke済み、管理者トークン不一致 |
| `forbidden` | 403 | 管理者APIをテナントキーで呼んだ |
| `not_found` | 404 | リソースが存在しない(**他テナントのリソースを含む**) |
| `conflict` | 409 | テンプレート名重複、参照中テンプレートの削除、開始済みキャンペーンの再start |
| `rate_limited` | 429 | (任意)API呼び出し自体を絞る場合。送信のレート制御はワーカー側で遅延吸収するため429にしない |
| `internal_error` | 500 | 想定外のサーバーエラー |

バリデーション詳細を返したい場合は、SNSカリキュラムと同様に `fields` を追加しても構いません。

## Webhook仕様

### ペイロード

メッセージが終端ステータス(`sent` / `failed`)に達したとき、テナントの `active` なWebhook URLへPOSTします。

```json
{
  "event": "message.sent",
  "message_id": 1201,
  "campaign_id": null,
  "to": "tanaka@example.com",
  "channel": "email",
  "status": "sent",
  "attempts": 1,
  "error": null,
  "occurred_at": "2026-07-06T09:00:05Z"
}
```

`message.failed` の場合は `status: "failed"`、`error` に `last_error` の内容が入ります。

### 署名(X-Lumina-Signature)

受信側がLumina Notify以外からの偽リクエストを拒否できるよう、HMAC署名を付けます。

| 項目 | 仕様 |
|---|---|
| ヘッダ | `X-Lumina-Signature: sha256=<hex>` |
| アルゴリズム | HMAC-SHA256 |
| 鍵 | Webhook作成時に発行した `secret` |
| 対象 | リクエストボディの**生バイト列**(JSONの再シリアライズはしない) |

擬似コード: `signature = "sha256=" + hex(hmac_sha256(secret, raw_body))`

受信側は同じ計算をして**定数時間比較**で照合します。検証用のサンプルコード(受信サーバー)をテストに含めてください。

### 配信とリトライ

- 2xx応答で成功(`webhook_deliveries.delivered_at` を記録)。それ以外・接続失敗は失敗。
- 失敗時は指数バックオフ(2秒→4秒→8秒 + jitter)で最大3回リトライします(初回含め最大4試行、`webhook_deliveries.attempts` に記録)。
- Webhook配信の失敗はメッセージ本体のステータスに影響しません(`sent` は `sent` のまま)。
- 受信側の処理が重複することがあるため(at-least-once)、受信側は `message_id` + `event` で冪等に処理すべきである旨をドキュメント化します。
