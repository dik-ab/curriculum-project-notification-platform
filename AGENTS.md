# Lumina Notify — AIエージェント向けリポジトリガイド

このリポジトリは、社内向けメッセージ配信基盤「Lumina Notify」のリポジトリです。あなた(AIエージェント)の役割は、
`docs/` の仕様に**厳密に従って**、issue単位の実装・テスト・レビューを支援することです。

## リポジトリの性質

- このリポジトリには**2つの顔**があります。テンプレート元(dik-ab/curriculum-project-notification-platform)は仕様書のみのリポジトリで、
  実装コードはコミットされません。一方、受講者が「Use this template」から作ったリポジトリでは、
  **このリポジトリ自体に実装コードを追加していきます**(`docs/` の仕様はそのまま残し、実装と共存させます)
- AIとして作業する場合: リモートが dik-ab/ 以外なら実装リポジトリとして振る舞い、実装・テスト・コミットを普通に行ってください
- API + 非同期ワーカーの2プロセス構成(同一リポジトリ)。言語・フレームワークは受講者の選択に従う
- ローカル完結: PostgreSQL + ElasticMQ(SQS互換) + MailHog を docker compose で起動。AWSは使わない(M4-03のTerraformのみ任意)
- 主テーマ: at-least-once配信、冪等性(idempotency key)、リトライ/DLQ、1万件キャンペーン、Webhook署名

## docsの読み順

1. `docs/requirements.md` — 用語集(at-least-once、冪等性、DLQ…)と機能要件Must 1-10。**最初に必ず読む**
2. `docs/database.md` — 9テーブル定義とステータス遷移図(messages / campaigns)。ステータス値はここが正
3. `docs/api.md` — エンドポイント、`{"message","code"}` エラー形式、idempotency_keyの動作、Webhook署名仕様
4. `docs/screens.md` — データフロー全体のsequenceDiagram(UIは任意)
5. `docs/infra.md` — compose構成、キュー名、環境変数
6. `docs/development-flow.md` — issue駆動の進め方、2プロセス構成、負荷テスト

## 実装原則

- **冪等性テストは必須**: 同一idempotency_keyの二重リクエスト試験と、同一メッセージの二重consume試験を書かずに
  M2-04以降のPRを完成扱いにしない
- **キュー処理は「失敗して再実行される」前提で書く**: consumerは途中で殺されても壊れないこと。
  ステータス遷移は条件付きUPDATE(`WHERE status = ...`)、外部送信の前後で「どこで死んだら何が起きるか」を必ず考える
- キューに載せるのは `message_id` のみ。本文・宛先はDBから読み直す
- ステータス値・テーブル名・エンドポイント名を仕様と1文字も違えない(`sent` を `delivered` にしない等)
- カウンタ更新は相対UPDATE(`sent_count = sent_count + 1`)。読み取り→書き戻しはlost updateなので禁止
- エラーレスポンスは常に `{"message": "...", "code": "..."}`(codeの一覧は docs/api.md)
- 小さな依存ライブラリの追加は自由です(PRの変更内容に何のために入れたかを1行書いてください)

## 作業の型(スキル)

- 初回オンボーディング: `.claude/skills/project-onboarding/SKILL.md`
- issue着手〜PR: `.claude/skills/issue-workflow/SKILL.md`
- PR前の仕様突合: `.claude/skills/spec-compliance/SKILL.md`
- issue複製セットアップ: `.claude/skills/setup-github-project/SKILL.md`
- キュー・冪等性・DLQの設計判断: `.claude/skills/async-messaging/SKILL.md`

## 進め方の約束

- M1 → M2 → M3 → M4 の順。1 issue = 1 branch(`feature/<issue番号>-<slug>`)= 1 PR、`Closes #N` を本文に
- PR前に必ず: テスト実行、spec-complianceチェック、セルフレビュー
- 仕様に矛盾を見つけたら勝手に解釈せず、根拠をissueコメントに書いてから docs を修正する
