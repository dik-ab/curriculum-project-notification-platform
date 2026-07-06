# 開発の進め方 — Lumina Notify

実務プロジェクト応用編の共通ルール(issue駆動 + AI駆動)に、このプロジェクト特有の「2プロセス構成」「負荷テスト」の進め方を加えたガイドです。

## 共通ルール

- **マイルストーン順**(M1 → M2 → M3 → M4)に、各マイルストーン内はissue番号順に進めます。M2以降はM1の成果物の上に積み上がるため、飛ばすと後で詰まります。
- **1 issue = 1 branch = 1 PR**。ブランチ名は `feature/<issue番号>-<slug>`(例: `feature/12-worker-consume`)。
- PRは `.github/PULL_REQUEST_TEMPLATE.md` に従い、本文に `Closes #<issue番号>` を書きます。
- **Definition of Done(全issue共通)**:
  1. issueのタスク・受入条件をすべて満たしている
  2. テストを書き、ローカルで通っている(`docker compose up` した状態で)
  3. `docs/` の仕様(テーブル名・エンドポイント・ステータス値・エラー形式)と一致している(`.claude/skills/spec-compliance` でチェック)
  4. セルフレビュー(自分のPRのdiffを他人のつもりで読む)を済ませている
- **AI駆動の型**: 着手時は `.claude/skills/issue-workflow`、PR前は `.claude/skills/spec-compliance` を使います。初回は `.claude/skills/project-onboarding` から。キュー・冪等性の設計判断では `.claude/skills/async-messaging` を参照します。

## このプロジェクト特有: api と worker の2プロセス構成

Lumina Notifyは**同一リポジトリ内の2プロセス**(api / worker)として開発します。別リポジトリには分けません。

推奨構成(スタックにより読み替え):

```text
src/
  api/            — HTTPサーバーのエントリポイント(ルーティング、認証middleware)
  worker/         — consumerのエントリポイント(long pollingループ、graceful shutdown)
  core/           — 両者から使う共有コード(モデル、テンプレート展開、送信クライアント、キュー クライアント)
  cli/            — 運用コマンド(DLQ一覧・再処理・破棄、負荷テスト投入)
tests/
docker-compose.yml
elasticmq.conf
```

- **DBスキーマ・モデル・ビジネスロジックはcoreに1つだけ**置き、apiとworkerで重複させないこと。エントリポイントだけを分けます。
- docker composeでは同一イメージを `command` 違いで `api` / `worker` の2サービスとして起動します(infra.md参照)。
- 開発中は `docker compose up api worker` で両方を起動し、workerだけ止める・2個に増やす、といった実験を意図的に行ってください(非機能要件「ワーカー停止中もAPIは受付継続」「二重consumeでも1通」の体感がこのプロジェクトの核心です)。

  ```bash
  docker compose stop worker      # ワーカー停止(APIは受付継続、キューに滞留)
  docker compose up -d --scale worker=2 worker   # ワーカー2並列(冪等性の実地確認)
  ```

## 負荷テストissueの進め方(M4-05)

1万件キャンペーンの完走確認は、次の手順で進めます。

1. **投入スクリプトを書く**(`src/cli/` または `scripts/`)。1万件の宛先(`load-0001@example.com` 〜)を生成してキャンペーン作成 → 宛先取込 → 配信開始までをAPI経由で行います。宛先取込はバルク(1リクエスト1000件 × 10回など)にします。
2. **計測する**: `queuing → processing → completed` の所要時間、MailHogの受信数(=10000通)、`sent_count` の一致を確認します。レート制御(10通/秒)を外したテナントで流す場合は `rate_limit_per_sec` を一時的に上げます。
3. **ボトルネックを1つ直す**: 典型は「宛先取込が1件ずつINSERT」「エンキューが1件ずつ送信(SQSはバッチ10件まで可)」「進捗加算が読み取り→書き戻しでlost update」。直した前後の時間をPRに書きます。
4. MailHogは1万通で重くなることがあります。件数確認はUIではなく `curl http://localhost:8025/api/v2/messages?limit=1 | jq .total` で行うと確実です。

> 負荷テストは「速くする」ことより「**設計が1万件で破綻しないと確かめる**」ことが目的です。所要時間の目標値はissueの受入条件に書いてあります。

## つまずいたら

- キュー・リトライ・冪等性の設計原則: `.claude/skills/async-messaging/SKILL.md`
- 仕様の矛盾を見つけたら: 実装を仕様に合わせるのが原則ですが、仕様書側の誤りだと考えた場合は、issueコメントに根拠を書いてから自分のリポジトリの `docs/` を直して構いません(実務のADRと同じ習慣です)。
