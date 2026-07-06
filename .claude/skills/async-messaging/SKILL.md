---
name: async-messaging
description: キュー・リトライ・冪等性・DLQの設計原則(Lumina Notify固有)。ワーカー実装、二重送信バグ、リトライ設計、visibility timeout、graceful shutdown、二重consumeテストの相談を受けたときに使う。
---

# 非同期メッセージングの設計原則

Lumina NotifyはSQS(ローカルはElasticMQ)の **at-least-once** 配信を前提にします。「同じメッセージが2回届くことがある」「ワーカーはいつ殺されてもよい」の2つを設計の公理として扱います。仕様の正はdocs(database.md / api.md / infra.md)です。

## 1. at-least-onceでアプリが守るべき原則

- **キューは配達を保証するが、1回だけとは保証しない。** 重複排除はアプリ(DB)の責任。
- **キューに載せるのは `message_id` のみ。** 本文・宛先はDBから読み直す(キューとDBの二重管理を避ける)。
- **メッセージの削除は処理完了後。** 「先に削除してから処理」は失敗時にメッセージを失う(at-most-onceに堕ちる)。
- **順序に依存しない。** SQS標準キューは順序保証なし。ステータス遷移の正しさで守る。
- ワーカーの各行で「ここでプロセスが死んだら、再配達で何が起きるか」を自問する。答えが「2通送られる」なら設計が誤り。

## 2. 冪等実装パターン(このプロジェクトでは両方使う)

### パターンA: DB UNIQUE制約 + INSERT ... ON CONFLICT(API側)

`POST /v1/messages` の二重リクエスト対策。`UNIQUE(tenant_id, idempotency_key)` を土台に:

```sql
INSERT INTO messages (tenant_id, idempotency_key, ...)
VALUES ($1, $2, ...)
ON CONFLICT (tenant_id, idempotency_key) DO NOTHING
RETURNING id;
-- 行が返らなければ既存をSELECTして200で返す(新規は202)
```

事前SELECTでの存在確認**だけ**では同時リクエストに負けます(check-then-act競合)。制約が最後の砦です。

### パターンB: 状態機械 + 条件付きUPDATE(ワーカー側)

二重consume対策。ステータス遷移(queued → processing → sent / failed。docs/database.md参照)を**遷移元を条件に含むUPDATE**で行います:

```sql
UPDATE messages SET status = 'processing', attempts = attempts + 1
WHERE id = $1 AND status = 'queued';
-- 更新行数0なら他ワーカーが処理中/処理済み → 送信せずスキップ(キューからは削除)
```

2つのワーカーが同じメッセージをconsumeしても、このUPDATEに勝つのは1つだけです。SMTP送信は必ずこのUPDATE成功の**後**に行います。

> 厳密には「UPDATE成功→送信→sent記録」の間に死ぬと再送の余地が残ります(送信自体は外部作用なので完全なexactly-onceは不可能)。このプロジェクトでは「processingのまま滞留したものは運用(DLQ/再処理)で救う」割り切りまで含めて設計と呼びます。PRにこのトレードオフを書けたら合格です。

## 3. 指数バックオフとjitter

- 間隔: 2秒 → 4秒 → 8秒(`2^attempts` 秒)+ jitter(0〜1秒の乱数)。最大3回リトライ(初回含め4試行)。
- jitterの目的: SMTP障害復旧の瞬間に全リトライが同時到着する「thundering herd」を崩すこと。
- 実現方法: consume済みメッセージをその場でリトライせず、`ChangeMessageVisibility`(またはDelaySeconds付き再送)で**キューに任せて**遅延再配達する。ワーカー内でsleepするとスループットが死にます。
- 失敗の分類を先に書く: 一時的(接続タイムアウト、5xx系SMTP応答)→リトライ / 恒久的(宛先形式不正、テンプレート変数欠落)→即 `failed` + DLQ。分類できないものは一時的扱いに倒す。

## 4. DLQ運用(再処理コマンドの設計)

`maxReceiveCount = 4` 到達でSQSが自動的にDLQへ移します(elasticmq.conf)。運用コマンド(`src/cli/` に実装)は3つ:

| コマンド | 動作 |
|---|---|
| `dlq:list` | DLQのメッセージと対応する `messages.last_error` を一覧表示(削除しない) |
| `dlq:redrive [--id N]` | メッセージを `queued` に戻し、メインキューへ再投入し、DLQから削除。`retried` イベントを記録 |
| `dlq:purge --id N` | 再処理しないと判断したものを削除(`failed` のまま確定) |

再処理も冪等に: redriveを2回実行しても、条件付きUPDATE(`WHERE status = 'failed'`)が2回目を空振りさせるので二重送信になりません。

## 5. visibility timeoutとgraceful shutdownの関係

- visibility timeout(30秒。elasticmq.conf)は「ワーカーの黙秘をクラッシュとみなすまでの時間」。処理がこれ(30秒) を超えると**生きているのに再配達**され、二重consumeの主因になります。1件の処理は数秒で終わる設計にし、超えそうなら延長(ChangeMessageVisibility)か timeout値の見直しを。
- graceful shutdown(SIGTERM受信時)の正しい手順:
  1. 新規のReceiveMessageを止める
  2. 処理中のメッセージを完了させ、削除まで終える(目安: timeout内)
  3. 間に合わないものは**そのまま放置してよい** — visibility timeoutが切れれば再配達され、冪等性が守ってくれる
- つまり「gracefulに止まれなくても壊れない」のが正しい状態で、graceful shutdownは再配達の**無駄を減らす**最適化です。この順に理解すること(逆ではない)。
- `docker compose stop worker`(SIGTERM→10秒後SIGKILL)が手軽な試験方法です。

## 6. 二重consumeテストの書き方(M2-04)

キュー本体をテストに含めると不安定になるため、**consumer関数を直接2回呼ぶ**のが基本形です:

1. Arrange: `queued` のメッセージを1件作る。SMTP送信はテストダブル(送信回数を数えるfake)に差し替える。
2. Act: 同じ `message_id` で consumer の処理関数を**2回**呼ぶ(直列でよい。並行版はさらに良い)。
3. Assert: 送信回数 == 1 / `status == 'sent'` / `message_events` に `sent` が1件 / 2回目はエラーにならず正常にスキップ。

追加で書くべき近接テスト:

- 二重**リクエスト**試験(パターンAの検証): 同一 `idempotency_key` で `POST /v1/messages` を2回 → レコード1件、2回目は `200` で既存が返る。
- 途中死亡試験: `processing` のまま放置されたメッセージを再consumeしたときの挙動(スキップされること)。
- 実キュー結合試験(任意): compose環境で `--scale worker=2` にして1万件投入(M4-05の負荷テストと兼ねる)。MailHogの受信数が投入数と一致すれば冪等性の実地証明になります。
