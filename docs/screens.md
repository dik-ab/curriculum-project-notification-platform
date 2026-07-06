# 画面定義書 — Lumina Notify

Lumina Notifyは**APIが主役の基盤サービス**であり、エンドユーザー向けの画面はありません。唯一の画面は運用者向けの管理ダッシュボード(ミニUI)ですが、これは**任意**です。

> **UIは任意です。** すべてのissueは、curlやHTTPクライアント(Postman、`http` コマンド等)でAPIを叩いて確認できれば完了条件を満たします。フロントエンドを作る時間をキュー・冪等性・ワーカーの学習に充ててください。UIを作る場合も、ログイン画面等は不要で、管理者トークンを直接入力する簡易な作りで構いません。

## 画面一覧(任意のミニUI)

| ID | 画面 | 対象 | 概要 |
|---|---|---|---|
| S-01 | テナント統計 | 運用者 | テナント一覧と、`GET /v1/stats/daily` 相当の日別送信数・成功率のグラフまたは表 |
| S-02 | メッセージ検索 | 運用者 | `GET /v1/messages` の検索フォーム(status / campaign_id / 宛先 / 期間)+ 詳細でイベント履歴(`message_events`)表示 |
| S-03 | キャンペーン進捗 | 運用者 | キャンペーン一覧と `sent_count / total_count` のプログレスバー(ポーリング更新) |

主要画面の構成要素(作る場合の目安):

- S-02の詳細画面には、ステータス、attempts、last_error、イベント履歴(queued → processing → retried → processing → sent の時系列)を並べます。DLQ調査の代わりになる画面です。
- S-03は `GET /v1/campaigns/:id` を数秒間隔でポーリングし、`processing` 中の進捗が動いて見えることを確認します。

UIを作らない場合の代替確認例:

```bash
# メッセージ検索
curl -s -H "Authorization: Bearer $API_KEY" \
  "http://localhost:3000/v1/messages?status=failed&campaign_id=12" | jq .

# キャンペーン進捗のポーリング
watch -n 2 'curl -s -H "Authorization: Bearer $API_KEY" \
  http://localhost:3000/v1/campaigns/12 | jq "{status, total_count, sent_count, failed_count}"'
```

## システム全体のデータフロー

画面の代わりに、システムを流れるデータの全体像を固定します。実装中に迷子になったら、この図の「いまどこを作っているか」に戻ってください。

```mermaid
sequenceDiagram
    participant C as クライアント(Reserve等)
    participant A as API(api)
    participant DB as PostgreSQL
    participant Q as SQS(ローカル: ElasticMQ)
    participant W as ワーカー(worker)
    participant M as SES(ローカル: MailHog)
    participant T as テナントのWebhook URL

    C->>A: POST /v1/messages(Bearer APIキー, idempotency_key)
    A->>DB: messages INSERT(status=queued)※UNIQUE(tenant_id, idempotency_key)
    A->>Q: エンキュー(message_idのみ)
    A-->>C: 202 Accepted

    W->>Q: consume(long polling)
    W->>DB: status: queued→processing(条件付きUPDATE)
    W->>M: SMTP送信
    alt 送信成功
        W->>DB: status: processing→sent(sent_at記録)
        W->>Q: メッセージ削除
    else 一時失敗(最大3回リトライ)
        W->>DB: status: processing→queued(retriedイベント)
        W->>Q: バックオフ後に再配達
    else 恒久失敗 / リトライ上限
        W->>DB: status: processing→failed
        W->>Q: DLQへ移動
    end
    W->>T: POST 配信結果(X-Lumina-Signature付き)
    T-->>W: 200 OK(2xx以外はリトライ)
```

- キューに乗せるのは `message_id` だけにし、本文・宛先は必ずDBから読み直します(キューとDBの二重管理を避ける定石です)。
- `queued → processing` の条件付きUPDATEが空振りしたら、そのメッセージは処理済み・処理中なのでスキップします。これが二重consume対策の中心です(`.claude/skills/async-messaging/SKILL.md` 参照)。
