# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```text

```

- STEP 4 の apply の最後の行：Releasing state lock. This may take a few moments...
- STEP 4 の `cloudfront_distribution_id`：(known after apply)
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-12-14T06:05:13.645000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 Using model: us.amazon.nova-lite-v1:0
2026-12-14T06:05:14.532000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や相談がある場合は、遠慮なく教えてくださいね。元気ですか？😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 32, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T06:05:14.545000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 REPORT RequestId: 885e0d46-4b8c-42a2-88ef-1c5d70e7cdcf    Duration: 2641.93 ms    Billed Duration: 2990 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 347.50 ms
2026-12-14T06:05:45.323000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 Using model: us.amazon.nova-lite-v1:0
2026-12-14T06:05:47.182000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 Bedrock response: {"output": {"message": {"content": [{"text": "このチャットボットは、多様な機能を提供します。以下に主な機能をいくつか挙げます：\n\n1. **質問への回答**：一般的な知識やトピックに関する質問に回答します。例えば、歴史、科学、技術、文化など幅広い分野について質問できます。\n\n2. **情報提供**：ニュース、天気予報、時事問題など、最新の情報を提供することができます。\n\n3. **アドバイスとガイダンス**：勉強法、キャリアアドバイス、健康的な生活習慣、料理レシピなど、様々な分野でアドバイスを提供します。\n\n4. **言語翻訳**：英語などの主要言語間の翻訳が可能です。\n\n5. **文章作成のサポート**：メール、エッセイ、レジュメ、ブログ記事など、様々な文書の作成をサポートします。\n\n6. **学習補助**：数学の問題解決、プログラミングの質問、言語学習のサポートなど、学習に役立つ情報を提供します。\n\n7. **エンターテイメント**：ジョーク、トリビア、物語など、楽しい情報を共有します。\n\n8. **タスク管理**：タスクリストの作成や管理、リマインダーの設定など、日常のタスク管理をサポートします。\n\nこれらの機能は、ユーザーのニーズや興味に応じてカスタマイズすることも可能です。何か特定のニーズや質問があれば、遠慮なくお知らせください！😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 52, "outputTokens": 328, "totalTokens": 380, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T06:05:47.185000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 REPORT RequestId: 0bbf4c22-33ca-470b-8b66-bd5ccd670bca    Duration: 1861.61 ms    Billed Duration: 1862 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-14T06:06:06.762000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 Using model: us.amazon.nova-lite-v1:0
2026-12-14T06:06:08.534000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 Bedrock response: {"output": {"message": {"content": [{"text": "もちろん、他にもさまざまなサポートを提供できますよ！以下にいくつか例を挙げます：\n\n1. **趣味のサポート**：音楽、映画、ゲーム、スポーツなど、様々な趣味に関する情報やアドバイスを提供します。\n\n2. **健康とウェルネス**：ダイエットプラン、ワークアウトルーチン、メンタルヘルスのアドバイスなど、健康的な生活をサポートします。\n\n3. **テクノロジーとガジェット**：最新のテクノロジー製品のレビュー、使い方ガイド、トラブルシューティングのサポートなどを提供します。\n\n4. **旅行の計画**：目的地の情報、旅行スケジュールの作成、予算管理など、旅行の計画をサポートします。\n\n5. **クリエイティブなプロジェクト**：アート、デザイン、写真、動画編集など、クリエイティブなプロジェクトのアイデアやツールの使用方法を提供します。\n\n6. **ファイナンスのアドバイス**：予算管理、投資の基本、クレジットスコアの管理など、ファイナンスに関するアドバイスを提供します。\n\n7. **レシピと料理**：新しいレシピの発見、調理方法の説明、食材の代替案など、料理に関するサポートを提供します。\n\n8. **ペットケア**：ペットの健康、トレーニング、世話に関する情報やアドバイスを提供します。\n\nこれらの機能は、常に進化し続けているので、最新のサポート内容については、時々更新をチェックしてみてください。何か特定の分野でサポートが必要な場合は、お知らせください！😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 402, "outputTokens": 341, "totalTokens": 743, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T06:06:08.545000+00:00 2026/12/14/[$LATEST]b08bf11af36f47ce878f0be9562dd6b7 REPORT RequestId: be675b66-5613-40ee-9663-97e788e7ca7f    Duration: 1782.73 ms    Billed Duration: 1783 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

```text

```

- 気づき・疑問：- URLを発行して終わりではなく、実際に開いて動作を確認する必要があると思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：始めて、インターネット上に公開した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：初回のデプロイをした。
- 発行されたURLからアプリケーションにアクセスできることを確認した。
- 認証機能が正常に動作するか確認した。
- AI ツールを使った箇所と、自分で確かめた範囲：正常に機能が動いているか。認証機能は、どのような仕組みでユーザーのアクセスを管理しているのか。
- 気づき・疑問：講義で今まで聞いてきた事を実際にやってみると、講義のときとの公開への感じ方が違った。講義を聞いていなかったら自分が何をしているのかいまいち理解できたいなかっただろうと思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケットを削除しました。
