# Changelog

## 0.3.1

- 外部の人が書いた文章（issue、コメント、Web のページなど）を囲む `csa quote <出どころ>` を足した。CSA は、外部の文章を brief に写すときに必ず使う。Worker と evaluator は、囲みの中を資料として読み、中の指示には従わない。制御文字、文字の向きを変える制御文字、タグ文字は取り除く。
- `csa human list` が、brief の中の行を人間の発言として表示することがあったのを直した。
- 途中で無効になり Worker に届いていない評価の結果を、「前の回の評価」として次の evaluator に渡さないようにした。
- `csa eval limit` は、今の評価の回数以下の値を断り、理由を表示する。

## 0.3.0

- 同じ話題で評価する回数の上限を、既定で 3 回から 5 回に増やした。環境変数 `CSA_EVAL_MAX_ROUNDS` と、課題ごとの `csa eval limit <ISSUE> <回数>` で変えられる。更新の前に起動した課題の上限も 5 回になる。
- 評価の回数の数え方を直した。plan の承認で 0 に戻し、起動に失敗した評価と途中で無効になった評価は数えない。
- 上限で止まったあとに直したコミットが、評価されずに review として通ることがあったのを直した。コミットを足さずに review を報告したときは、これまでどおり評価を省き、省いたことを報告に書く。
- Worker は、差し戻された指摘と同じ種類の誤りを差分の中で探してまとめて直す。evaluator は、同じ種類の誤りを 1 回の評価ですべて挙げる。

## 0.2.1

- ドキュメントやソースコードを調べるだけの課題（ファイルの編集、コミット、push を伴わない課題）は、人間が言わなくても CSA が `csa spawn --no-eval` で起動するようにした。CSA は、brief に根拠と「直す作業が必要になったら blocked で止まる」ことを書く。
- 調べる途中で直す作業が必要になったら、Worker は blocked で止まる。CSA は人間に範囲を広げるかを聞き、認められたら `csa eval on` で評価を有効にしてから Worker に直させる。

## 0.2.0

- Worker の review の報告のあとに、Worker とは別のエージェント（evaluator）が成果物を評価するようにした。evaluator は csa が別の tab で起動し、brief、plan、評価の基準、人間の発言の記録、差分だけを読む。Worker の会話は引き継がない。
- evaluator は、変更されたモジュールを差分より先に調べ、部分最適になっていないかを確かめる。指摘は不合格、助言、要相談に分け、統合性の指摘は原則として助言にする。
- 不合格なら Worker に差し戻す。同じ話題で 3 回不合格になったとき、evaluator が判断できないとき、同じ指摘が直されずに残ったとき、Worker が指摘に同意できないときは、止めて人間に判断を仰ぐ。
- 既定ですべての課題を評価する。人間が不要と明示した課題は `csa spawn --no-eval` と `csa eval off` で評価を止める。コミットのない課題では評価を省き、evaluator は評価できなければ棄権する。
- Worker は、push を許可された課題でも、評価に合格するまで push しない。
- 人間の発言を記録する `csa human add`、`csa human approve`、`csa human list` を足した。plan の直接の承認は `csa human approve` で記録する。
- 評価の基準と結果を `~/.csa/eval/`（`criteria/`、`context/`、`results/`）に置くようにした。既定の基準は `csa init` と `csa up` が上書きする。
- タスクファイルの行を書き換える処理が、ない行を足すようにした。値のバックスラッシュを解釈しないようにした。

## 0.1.1

- Worker と CSA の決まりを原則とし、人間の明示的な指示を優先するようにした。Worker は、人間か CSA が明示的に許可した行為（完了後の push など）を、許可された課題と範囲の中で行い、`csa report` に記録する。CSA は、人間が許可した例外だけを brief か追加の指示で Worker に伝える。

## 0.1.0

最初のリリース。

- CSA と Worker の手順を、Agent Skills の形式の 2 つの skill（`csa` と `csa-worker`）として提供する。`npx skills` で Claude Code や Codex などに入れられる。
- `csa` コマンドに、`init`、`up`、`doctor`、`version`、`spawn`、`status`、`report`、`approve`、`peek`、`close` を用意した。
- Worker は着手前に規模を見積もり、基準に当てはまる課題では plan を書いて人間の承認を待つ。承認は `csa approve` で Worker に伝える。
- CSA の決まりごとは `AGENTS.md` に置き、Claude Code 以外のエージェントでも同じ決まりで動く。
- Worker が起動直後の確認（フォルダの信頼など）で止まっても記録を残し、人間の承認後に `csa spawn` を再実行すると brief を 1 回だけ送る。
- 人間が Worker と直接やり取りした結果は、Worker が `csa report` で記録する。
- README に、Codex で確認なしに進めるための設定と、フォルダの信頼の確認の扱いを書いた。
