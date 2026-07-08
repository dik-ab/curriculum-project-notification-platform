# Lumina Notify — メッセージ配信基盤(実務プロジェクト応用編 Project 03)

架空のビューティーテック企業「株式会社Lumina」の社内向けメッセージ配信基盤を、issue駆動 + AI駆動(Claude Code / Codex)で開発する実務演習プロジェクトです。

このリポジトリは**仕様リポジトリ**です。要件定義書・DB設計書・API設計書・インフラ設計書と、実装を進めるためのGitHub Issues一式(複製スクリプト付き)が入っています。実装コードは、受講者自身がこのテンプレートから作った自分のリポジトリに書きます。

## ストーリー

Lumina Reserve(美容室予約管理システム)の運用が始まり、予約リマインダーメールの送信数が月を追うごとに増えています。さらにマーケティングチームからは「キャンペーンのお知らせを顧客全員に一斉配信したい」という要望も出てきました。

リマインダーの送信処理はいまReserve本体に埋め込まれており、このままキャンペーン配信まで抱え込むと、予約システムの障害がメール配信を止め、メール配信の負荷が予約システムを遅くします。そこで配信処理をプロダクト本体から切り出し、社内の複数サービスから使える配信基盤「**Lumina Notify**」を作ることになりました。

題材はメール配信ですが、将来のLINE / SMS拡張を見据えた**チャネル設計**にします。API + 非同期ワーカーの2プロセス構成で、キュー(SQS)、リトライとDLQ、冪等性、1万件規模のキャンペーン一斉配信、Webhookコールバックが主なテーマです。

## 学べること

- キューによる非同期処理(SQS。ローカルはElasticMQで代替)
- APIとワーカーのプロセス分離と、graceful shutdown
- at-least-once配信を前提とした冪等性(idempotency key)の設計
- リトライ(指数バックオフ + jitter)とDLQの運用
- 大量配信のチャンク分割・レート制御・進捗集計
- マルチテナントのAPIキー認証と、HMAC署名付きWebhook

## 使い方

1. このリポジトリ右上の **Use this template** から自分のリポジトリを作成します(リポジトリ名は自由です。例: `lumina-notify`)。Publicにするとポートフォリオとして公開できます。
2. 自分のリポジトリをcloneします。以降の手順で `gh` CLIと `jq` を使います。未導入の場合、macOSは `brew install gh jq`、Windowsは `winget install GitHub.cli jqlang.jq`(またはWSLで `sudo apt install gh jq`)で入ります。初回は `gh auth login`(GitHub.com / HTTPS / ブラウザ認証でOK)を済ませてください。
3. リポジトリ直下で `claude` を起動し、`project-onboarding` スキルでオンボーディングします(docsの読み順は `CLAUDE.md` にもあります)。
4. `setup-github-project` スキルの手順に従い、issue複製スクリプトを実行します。

   ```bash
   ./scripts/setup_issues.sh <your-account>/<your-repo>
   ```

   ラベル・マイルストーン(M1〜M4)・22件のissueが複製されます。スクリプトは冪等なので、途中で失敗しても再実行できます。
5. **M1-01から順に** 1 issue = 1 branch = 1 PR で実装を進めます。言語・フレームワークは自由です(カリキュラムで学んだ NestJS / Spring Boot / FastAPI / Laravel / Gin / Rails を推奨)。仕様はスタック非依存で書かれています。

## AWSアカウントは不要です

このプロジェクトは**ローカル環境だけで完結**します。

| 本番想定 | ローカル代替 |
|---|---|
| Amazon SQS | ElasticMQ(docker compose) |
| Amazon SES | MailHog(docker compose、Web UIで受信確認) |
| RDS(PostgreSQL) | PostgreSQL(docker compose) |

唯一の例外はM4のTerraform課題(M4-03)で、実際にAWSへ適用する部分は**任意**です(`terraform plan` まででも完了扱い)。適用する場合はコストと消し忘れに注意してください(`docs/infra.md` 参照)。

## ドキュメント一覧

| ドキュメント | 内容 |
|---|---|
| [docs/requirements.md](docs/requirements.md) | 要件定義書(用語集、機能要件Must/Should/Could、非機能要件、ユースケース) |
| [docs/database.md](docs/database.md) | DB設計書(ER図、9テーブルの定義表、インデックス方針、ステータス遷移図) |
| [docs/api.md](docs/api.md) | API設計書(エンドポイント一覧、認証、JSON例、エラーコード、Webhook署名仕様) |
| [docs/screens.md](docs/screens.md) | 画面定義書(管理ダッシュボード。UIは任意でcurl確認でも可) |
| [docs/infra.md](docs/infra.md) | インフラ設計書(docker compose構成、本番想定AWS構成2案の比較) |
| [docs/development-flow.md](docs/development-flow.md) | 開発の進め方(issue駆動、ブランチ、PR、DoD、AI活用、負荷テスト) |

## 進め方の目安

全体で**5〜7週間**を想定しています。

| マイルストーン | テーマ | 目安 |
|---|---|---|
| M1: 同期API基盤 | テナント・APIキー認証・テンプレート・同期送信 | 1〜1.5週 |
| M2: 非同期化 | ElasticMQ・ワーカー・リトライ/DLQ・冪等性 | 1.5〜2週 |
| M3: キャンペーン配信 | 宛先取込・チャンク分割・予約送信・レート制御・統計 | 1.5〜2週 |
| M4: 連携と運用 | Webhook・Reserve連携・Terraform・CI・負荷テスト | 1〜1.5週 |

## 前提と関連リンク

- 前提: SNS開発カリキュラム(Phase 08)修了。実務プロジェクト応用編のProject 01 → 02 → 03の順を推奨しますが、02と03は独立しているので入れ替え可能です。
- M4-02(Reserve連携)は [Lumina Reserve](https://github.com/dik-ab/curriculum-project-salon-reservation) の完成物を使いますが、**未完了でもcurlでの代替確認手順**を用意しています(issue本文参照)。
- AI駆動開発の型: `CLAUDE.md` / `AGENTS.md` と `.claude/skills/` を参照してください。

## ライセンス

MIT License([LICENSE](LICENSE))
