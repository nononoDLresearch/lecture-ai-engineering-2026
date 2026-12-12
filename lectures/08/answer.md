# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：1. 合格 2. 不合格 3. 合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：runではcitation_rateとpass_rateが1→0へ変更されていた。
トレースには根拠ページが出力されていたことから回答を作る側に問題がある。
- 気づき・疑問：一つの指示を消去するだけで合否が変わった。自分が意図する合否判定になるように適切な評価軸を設定することも大事であろう。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装 
- やったこと：ゲートにルールを 1 つ足した。回答に書いた「第N回・PDF p.N」のページが、その質問で検索したページに本当に含まれているか（検索していないページを出典にしていないか）を確かめるルールです
- 結果：（第2回・PDF p.52）：{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}
（第2回・PDF p.99）：{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}
- 気づき・疑問：新たなルールを加えて実装することができた。検索していないページをcheck_answerに入れた場合は'cited_pages_retrieved': Falseとなり、適切にルールが導入された。
