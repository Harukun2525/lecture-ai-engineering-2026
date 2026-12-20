# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（手元のパソコン / Codespaces）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：gemini-3.5-flash-lite

## 質問と判定

<!-- 必要なだけ行を足します。 -->
[question]    day7の宿題の受付開始 受付終了はいつ？
[tool call]   keyword_search(query="day7 宿題 受付")
[tool return] 5件
              1abea443 第3回 文字起こし資料 keyword 1.00  多分プルリクとかで、困ってる方だったりとか、どういう風にコミットとかプッシュすれ …
              ec888167 第一回　事務アナウンス keyword 1.00  【重要】出席アンケート・宿題の提出（修了要件に含む） **Figure: Omn …
              fd159452 第一回　事務アナウンス keyword 1.00  【重要】出席アンケート・宿題の提出（修了要件に含む） **Figure: Omn …
              6db0b003 受講の手引き Student Guide keyword 1.00  ご了承ください。 - 受付期間は、全回2027年2月1日(月)17:00です。  …
              12473347 第8回　宿題          keyword 1.00  宿題の提出 演習と同じ lectures/08/answer.md の「宿題」欄 …
[tool call]   vector_search(query="day7 宿題 受付開始 受付終了 日時")
[tool return] 5件
              1fced825 第4回 文字起こし資料 vector 0.76  ちょうどさっき確認したところ結構記事増えていたので、いい感じで色々と内容増えてる …
              1abea443 第3回 文字起こし資料 vector 0.75  多分プルリクとかで、困ってる方だったりとか、どういう風にコミットとかプッシュすれ …
              2b117688 第一回 音声書き起こし vector 0.75  で、利用いただける機能だったりとか、主に四つありまして、AIチャット機能だったり …
              6e35be97 受講の手引き Student Guide vector 0.75  ### 【重要】提出物（出欠アンケート・宿題）締切[Important] Dea …
              6db0b003 受講の手引き Student Guide vector 0.75  ご了承ください。 - 受付期間は、全回2027年2月1日(月)17:00です。  …
[tool call]   keyword_search(query="Day7")
[tool return] 0件
[answer basis] grounded  申告 1 / 採用 1 / 外した 0
[citations]   受講の手引き Student Guide
[answer]      257字  7.0秒  入力 16,468 / 出力 283 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc

[question]    Gemini API Keyはどうやったら取得できる？
[tool call]   vector_search(query="Gemini API Key")
[tool return] 5件
              39779cbc 第7回 講義・演習資料 vector 0.78  発展1：Gemini APIへ接続してみる 取得済みのAPIキーで、Gemini …
              2278059e 第一回 音声書き起こし vector 0.77  Google AI StudioのAPIキーというページに行きます。 で、えっと …
              7aa409f5 第一回 　演習資料    vector 0.76  手順2 Gemini API キーを発行する Google AI Studio  …
              71b31a93 第一回 音声書き起こし vector 0.76  GoogleのAI Studioの人すいません、利用可能なモデルはどこで確認でき …
              7289c277 第3回宿題資料        vector 0.75  宿題の進め方（発展 b）Pi を Codespaces で動かす Pi は確認を …
[answer basis] grounded  申告 2 / 採用 1 / 外した 1
              2278059e-9117-40f1-82b2-e83c3367fdde  表示可（visible）でない ID
[citations]   第一回 　演習資料
[answer]      373字  5.5秒  入力 6,816 / 出力 284 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc

[question]    第四回についてもっと詳しく知りたい
[tool call]   keyword_search(query="第四回")
[tool return] 1件
              15d450ad 第一回 音声書き起こし keyword 1.00  修了要件等については、全十三回中八回以上の出欠アンケート、宿題の提出となります。 …
[tool call]   keyword_search(query="第4回")
[tool return] 5件
              6cc45b0e 第8回_講義資料       keyword 1.00  監視で見つけた失敗を評価セットに足し、ループを閉じる - 本番で見つけた失敗を評 …
              1a831209 第8回_講義資料       keyword 1.00  ゲートの限界：評価セットにないものは守れない ゲートが守れるのは、評価セットが表 …
              b77ae849 第8回_講義資料       keyword 1.00  閾値:退行は1件で止め、平均は揺れを超えたかで判定する 3/4 変更を、どう自動 …
              9c17ff41 第8回_講義資料       keyword 1.00  費用は2か所でかかる：回答を作る費用と、判定する費用 - 3/4 変更を、どう自 …
              16b799a2 第8回_講義資料       keyword 1.00  2/4 何を記録すれば、再現し、比べられるか？ 評価セットにも採点役にも版がある …
[tool call]   keyword_search(query="第4回 講義資料")
[tool return] 5件
              3a7fcea1 第8回_演習資料       keyword 1.00  STEP 2：原因を run とトレースで切り分ける 何を変えたせいで、どこで落 …
              4bb716bd 第8回 演習資料_予習用 keyword 1.00  STEP 2：原因を run とトレースで切り分ける 何を変えたせいで、どこで落 …
              6cc45b0e 第8回_講義資料       keyword 1.00  監視で見つけた失敗を評価セットに足し、ループを閉じる - 本番で見つけた失敗を評 …
              1a831209 第8回_講義資料       keyword 1.00  ゲートの限界：評価セットにないものは守れない ゲートが守れるのは、評価セットが表 …
              b77ae849 第8回_講義資料       keyword 1.00  閾値:退行は1件で止め、平均は揺れを超えたかで判定する 3/4 変更を、どう自動 …
[answer basis] grounded  申告 5 / 採用 5 / 外した 0
[citations]   第8回_講義資料 / 第8回_講義資料 / 第8回_講義資料 / 第8回_演習資料 / 第8回 演習資料_予習用
[answer]      529字  7.7秒  入力 19,164 / 出力 548 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | day7の宿題の受付開始・受付終了はいつ？ | △ | 受講の手引きから受付終了日時を取得できている。ただし、受付開始日時は確認できていない。 |
| 2 | Gemini API Keyはどうやったら取得できる？ | ○ | Gemini APIキーの取得方法は回答できている |
| 3 | 第四回についてもっと詳しく知りたい | × | 第4回ではなく第8回の資料が多く検索されており、質問に合った情報を取得できていない。 |

- 原因がありそうなところ（一言）：検索キーワードが曖昧で、関連する別の回の資料を取得してしまうことや、検索結果の引用IDが正しく対応していないこと。
- 失敗の分類と件数：
○：1件
△：1件
×：1件

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所："If only partial or indirect evidence exists in the materials, hedge your answer " の次の行は、"and separate the material-grounded part from the general-knowledge supplement.\n"にEven when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.を足した（STEP 3）
- 比べた質問：第四回についてもっと詳しく知りたい
- 変更前の回答（要点）とトレースの `prompt=`：
第4回の内容を直接確認できる教材が見つからなかったため、第8回などの後続資料を参考に、関連する内容として以下の3点を説明していた。
- 評価セットの設計と育成
- LLMによる採点・判定
- 閾値や品質ゲートによる変更の自動停止
また、第4回の正確な内容は、Omnicampusなどの講義資料で確認するよう案内していた。
prompt=e8bc154203bc

- 変更後の回答（要点）とトレースの `prompt=`：
第8回の講義資料などを根拠として、第4回では以下の内容が扱われていると説明していた。
- 評価セットの作成と運用
- LLMによる回答作成・判定の費用構造や5系統の判定方法
- 退行を検知する品質ゲートや閾値の設定
最後に、具体的な宿題やカリキュラムは講義資料で確認するよう案内していた。
prompt=657aa0594389

- 違い（変わらなかった場合も、そのまま書く）：- どちらの回答も、最後に第4回の詳しい内容は実際の講義資料で確認するよう案内している。
変更後は説明が具体的になった一方で、第8回の資料に書かれている内容を第4回の内容として断定してしまっていた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：過去の講義について詳しい説明を求める質問では、関連する資料を十分に特定できず、回答が曖昧になることがあった。一方、知りたい内容に関する具体的なキーワードを質問に含めると、関連資料が検索され、比較的正確な回答が得られた。
- 気づき・疑問：資料に明確な記載がない情報については、AIが断定を避ける傾向があることが分かった。また、過去の講義について質問した際に、該当する回の資料ではなく、後の講義資料を参考に回答していた点が気になった。
なぜ質問した回とは異なる資料が検索され、回答の根拠として使われたのか疑問に感じた。
