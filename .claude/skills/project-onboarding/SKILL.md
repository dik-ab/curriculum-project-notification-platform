---
name: project-onboarding
description: Lumina Notifyリポジトリで最初に実行するオンボーディング。docsの読み順、前提の確認、受講者に質問すべきことを定める。初回セッションや「何から始めればいい?」と聞かれたときに使う。
---

# プロジェクトオンボーディング

Lumina Notify(メッセージ配信基盤)の開発を始める前に、このスキルの手順で前提をそろえます。

## 1. リポジトリの前提を確認する

- これは**仕様リポジトリのテンプレート**から作られた受講者のリポジトリです。実装コードをここに書いていきます。
- 構成: API + 非同期ワーカーの2プロセス(同一リポジトリ)。ローカルはdocker compose(PostgreSQL + ElasticMQ + MailHog + api + worker)で完結し、AWSアカウントは不要です。
- 進め方: GitHub Issuesを M1 → M2 → M3 → M4 の順に、1 issue = 1 branch = 1 PR で進めます。

## 2. docsをこの順で読む

| 順 | ファイル | 特に見るところ |
|---|---|---|
| 1 | `docs/requirements.md` | 用語集(at-least-once / 冪等性 / DLQ / visibility timeout)、Must 1-10、非機能要件、スコープ外 |
| 2 | `docs/database.md` | 9テーブル、UNIQUE(tenant_id, idempotency_key)、messages / campaignsのステータス遷移図 |
| 3 | `docs/api.md` | エンドポイント一覧、Bearer認証、エラー形式 `{"message","code"}`、idempotency_keyの動作、Webhook署名 |
| 4 | `docs/screens.md` | 全体データフローのsequenceDiagram(UIは任意である点) |
| 5 | `docs/infra.md` | composeスケルトン、キュー名(lumina-notify-send / -dlq)、環境変数 |
| 6 | `docs/development-flow.md` | ブランチ運用、DoD、2プロセス構成、負荷テスト |

## 3. 受講者に質問すべきこと(実装開始前に必ず)

1. **スタック**: どの言語・フレームワークで実装しますか?(NestJS / Spring Boot / FastAPI / Laravel / Gin / Rails 等)
2. **既習範囲**: SNSカリキュラム(Phase 08)とLumina Reserve(Project 01)は完了していますか? Reserve未完了ならM4-02はcurl代替手順で進めます。
3. **issueの複製**: `scripts/setup_issues.sh` は実行済みですか? 未実行なら `setup-github-project` スキルへ。
4. **UIの有無**: 管理ダッシュボード(任意)を作りますか? 作らない場合はcurl確認で進めます(docs/screens.md)。

## 4. 最初の一歩

M1-01(環境構築)から着手します。issueへの着手手順は `issue-workflow` スキルに従ってください。

## 注意

- 仕様の解釈に迷ったら、推測せずdocsの該当セクションを引用して受講者と確認します。
- スコープ外(実SMS送信、購読管理UI、SES sandbox解除)には手を出しません。
