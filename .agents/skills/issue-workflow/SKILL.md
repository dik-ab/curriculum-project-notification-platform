---
name: issue-workflow
description: issue着手からPR作成までの標準手順。issue読解、該当仕様の特定、実装計画のコメント化、実装、テスト、PR作成(Closes #N)まで。issueに着手するとき・「次のissueをやろう」と言われたときに使う。
---

# issueワークフロー

1 issue = 1 branch = 1 PR の型です。順番を飛ばさないでください。

## 1. issueを読解する

- issue本文の「概要 / 仕様参照 / タスク / 受入条件 / ヒント」を読み、**受入条件を自分の言葉で言い直せる**状態にします。
- マイルストーン順(M1→M4)・番号順に取ります。依存するissue(例: M2-02はM2-01のキュー投入が前提)が未完了なら先にそちらへ。

## 2. 該当仕様を特定する

issueの「仕様参照」リンク先に加え、関連セクションを必ず開きます。

| issueの種類 | 必ず確認する仕様 |
|---|---|
| API追加・変更 | `docs/api.md` のエンドポイント表・JSON例・エラーcode表 |
| テーブルを触る | `docs/database.md` の定義表・インデックス方針・ステータス遷移図 |
| ワーカー・キュー | `docs/screens.md` のsequenceDiagram、`async-messaging` スキル |
| 環境・compose | `docs/infra.md`(キュー名・ポート・環境変数はここが正) |

## 3. 実装計画をissueコメントに書く

着手前に、次の形式で計画をissueにコメントします(AIが下書きし、受講者が確認して投稿)。

```markdown
## 実装計画
- 方針: (1〜3文)
- 触るファイル: (一覧)
- テスト: (何をどう検証するか。冪等性が絡むissueでは二重実行ケースを必ず含める)
- 仕様参照: docs/xxx.md「セクション名」
```

仕様に書かれていない点に当たったら、軽微な実装判断(レスポンスの形、UIの細部、ライブラリ選定など)は自分で合理的に決め、issueコメントの実装計画に「仕様未定義のため暫定決定」として記録して先に進みます。人間の裁定を待って手を止めるのは、ドメインルールの解釈が複数あり得て後戻りコストが大きい場合のみです。

## 4. ブランチを切って実装する

```bash
git switch -c feature/<issue番号>-<slug>   # 例: feature/12-worker-consume
```

- 仕様の値(ステータス値、エンドポイント名、エラーcode)をdocsからコピーして使い、記憶で打たないこと。
- キュー処理を書くときは「この行で落ちたら再実行で何が起きるか」を各ステップで自問します(`async-messaging` 参照)。

## 5. テストする

- 受入条件を1つずつテストまたは手動確認(curl)に対応づけます。対応しない受入条件が残っていたら未完了です。
- `docker compose up` した実環境で最低1回は通しで確認します(MailHog http://localhost:8025 で受信確認)。

## 6. PRを作る

- PR前に `spec-compliance` スキルでチェックを実行します。
- `.github/PULL_REQUEST_TEMPLATE.md` に従い、本文に `Closes #<issue番号>`、動作確認のコマンドと出力を貼ります。

```bash
gh pr create --title "M2-02: workerプロセス(consume → SMTP送信)" --body-file pr_body.md
```

- マージ後にissueが自動で閉じることを確認してから次のissueへ進みます。
