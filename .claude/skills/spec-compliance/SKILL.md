---
name: spec-compliance
description: PR作成前の仕様適合チェック。実装をdocs/requirements.md・database.md・api.mdと突合し、チェックリストを出力する。「PRを出す前に確認して」「仕様に合っているか見て」と言われたときに使う。
---

# 仕様適合チェック(PR前)

実装diffを `docs/` と突き合わせ、結果をチェックリストとしてPR本文に貼れる形で出力します。

## 手順

1. `git diff main...HEAD` で変更範囲を把握します。
2. 変更が触れる領域ごとに、下の突合項目を**docsの該当箇所を開きながら**確認します。記憶で判定しないこと。
3. 結果を「チェックリスト出力形式」でまとめ、NGがあれば修正してから再チェックします。

## 突合項目

### DB(docs/database.md)

- [ ] テーブル名・カラム名が定義表と一致(9テーブル: tenants / api_keys / templates / messages / message_events / campaigns / campaign_recipients / webhooks / webhook_deliveries)
- [ ] `UNIQUE(tenant_id, idempotency_key)` がmigrationに存在する(M1-04以降)
- [ ] ステータス値が遷移図と一致: messages = `queued / processing / sent / failed`、campaigns = `draft / queuing / processing / completed`。`message_events.type` のみ `retried` を含む
- [ ] 遷移図にない遷移(例: `sent → failed`)を作っていない
- [ ] カウンタ更新が相対UPDATEになっている

### API(docs/api.md)

- [ ] パス・メソッドがエンドポイント一覧と一致(`/v1/...` / `/admin/...`)
- [ ] `/v1/*` は `Authorization: Bearer <APIキー>`、revoke済みキーは `401`、他テナントのリソースは `404`
- [ ] エラーが `{"message","code"}` 形式で、codeが表(invalid_request / unauthorized / forbidden / not_found / conflict / rate_limited / internal_error)にある値
- [ ] idempotency_key再送時: 新規作成せず既存メッセージを `200` で返す
- [ ] Webhookは `X-Lumina-Signature: sha256=<hex>`(HMAC-SHA256、生ボディ対象)

### 要件(docs/requirements.md)

- [ ] 対象issueの受入条件をすべて満たす(1つずつ引用して判定)
- [ ] 冪等性が絡む変更に二重実行テスト(二重リクエスト or 二重consume)がある
- [ ] リトライは指数バックオフ + jitter、最大3回(初回含め4試行)、上限で `failed` + DLQ
- [ ] スコープ外(実SMS送信、購読管理UI等)に踏み込んでいない

## チェックリスト出力形式

```markdown
## 仕様適合チェック(spec-compliance)
- 対象issue: #N
- 参照した仕様: docs/api.md「...」, docs/database.md「...」
- [x] 合格した項目(根拠: 仕様の引用 or テスト名)
- [ ] NG項目(何がどう違うか、修正方針)
```

NGが1つでも残っている状態でPRを出してはいけません。仕様側の誤りだと考える場合は、issueコメントで根拠を示してからdocsを修正します。
