# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
```text
# aws_lambda_function.chat will be created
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
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EYJHVGQCDYSHV
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
Using model: us.amazon.nova-lite-v1:0
"usage": Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！クラウドとデプロイは、現代のITやソフトウェア開発でよく使われる用語です。それぞれについて説明しますね。\n\n### クラウド（Cloud）\n\nクラウドとは、インターネットを通じて共有されるコンピューターリソースやサービスを指します。クラウドコンピューティングは、ユーザーがオンデマンドで、必要な時に必要な分だけリソースを利用できるようにします。これにより、ユーザーは自前のハードウェアやソフトウェアを購入・管理する必要がなくなります。\n\nクラウドサービスは大きく分けて3つのタイプに分けられます：\n\n1. **IaaS（Infrastructure as a Service）**: 仮想マシン、ストレージ、ネットワークなど、基本的なハードウェアリソースを提供します。ユーザーはこれらのリソースをレンタルし、オペレーティングシステムやアプリケーションをインストールして管理します。\n\n2. **PaaS（Platform as a Service）**: 開発やデプロイメントのためのプラットフォームを提供します。これには、開発ツール、データベース管理システム、ミドルウェアなどが含まれます。ユーザーはアプリケーションを開発・デプロイ・管理できますが、基盤となるハードウェアやオペレーティングシステムはプロバイダーが管理します。\n\n3. **SaaS（Software as a Service）**: アプリケーションソフトウェアをサブスクリプション形式で提供します。ユーザーはインターネットを通じてアプリケーションを使用でき、提供元がすべての基盤となるインフラストラクチャーやプラットフォームを管理します。\n\nクラウドは、柔軟性、スケーラビリティ、コストの削減、そして柔軟なアクセスを提供することで、ビジネスや個人のニーズに合わせてリソースを調整できるようにします。\n\n### デプロイ（Deploy）\n\nデプロイとは、ソフトウェアアプリケーションやシステムを本番環境にリリースし、ユーザーが使用できるようにすることです。デプロイは開発プロセスの最後のステップで、コードのテストとビルドが完了した後に行われます。\n\nデプロイのプロセスは、次のようなステップで構成されることが一般的です：\n\n1. **ビルド**: ソースコードをコンパイルまたはビルドして、実行可能なバイナリやパッケージを作成します。\n   \n2. **テスト**: ビルドされたアプリケーションをテスト環境で動作確認や品質検証を行います。\n\n3. **リリース準備**: テストが完了したら、リリース準備を行います"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 13, "outputTokens": 512, "totalTokens": 525, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: 62e18e2d-27c0-436a-a8fa-477e423d42f0    Duration: 4341.33 ms    Billed Duration: 4594 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 252.11 ms
```

- 気づき・疑問：- stopReason が max_tokensだったため、512トークンの上限に達して生成が終了していた。
  回答にはビルド、テスト、リリース準備まで記載されていたが、
  リリース準備の説明に続く内容は生成されていなかった。
  一見すると文章がひとつの説明としてまとまって見えるが、
  モデル側では出力上限によって後続の生成が打ち切られていた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  
**使ったモデル**→us.amazon.nova-lite-v1:0　トークン数(入力・出力)：12, 512　実行時間：4341 ms  
**公開範囲**:→画面自体はURLを知っていれば表示可能、チャットの利用にはログインが必要、terraformでemailを登録したユーザーのみがログイン可能  
**構成**：

| 役割 | 対応するリソース |
|---|---|
| 画面の配信（CloudFront） | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存（S3） | `aws_s3_bucket.website`、`aws_s3_object.config_js`、`aws_s3_object.index_html`、`aws_s3_object.frontend[...]` |
| 利用者の認証（Cognito） | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口（API Gateway） | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
| アプリの処理（Lambda） | `aws_lambda_function.chat` |
| 回答の生成（Bedrock） | Lambda から Bedrock を呼び出す。Bedrock 自体は Terraform state に作成リソースとして出ず、呼び出し権限は `aws_iam_role_policy.chat_lambda_bedrock` で設定される |
| ログ（CloudWatch Logs） | `aws_cloudwatch_log_group.chat_lambda` |  

**月額試算**：利用者1000人、１日５回、×20日  
1回あたりの入力トークン：30　出力トークン512  
100万入力単価：$0.072　100万出力単価：$0.288  
**推論料金の月額合計：$0.216 + $14.7456 = $14.9616（約$14.96）**
- AI ツールを使った箇所と、自分で確かめた範囲：構成についてはcopilotに調べてもらい、結果を自分で照らし合わせて確かめた
- 気づき・疑問：月額試算は1回のlogから想定したため、正確な値ではない。今回は出力トークンが512までに限定されていたため、上限を上げればさらに月額の合計は高くなるであろう。また、入力トークンについても会話を続けるほど増えていくため、この月額試算はかなり低く見積もった結果をいえる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：index.pyの"maxTokens"を512から1024へ変更、初めの処理で出力が512トークンでは回答が途中で止まってしまったため。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.　
```
Terraform will perform the following actions:
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-03T04:35:48.289+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }
```
- 変更の前後の結果（同じ質問での違い）：先ほどは途中で回答が止まっていたが今回は最後まで出力できていた 
出力トークンが増えた分、時間も長くなった、使用したメモリは同じ     
"inputTokens": 13, "outputTokens": 602, "totalTokens": 615,  Duration: 5955.84 ms    Billed Duration: 6329 ms        Memory Size: 128 MB     Max Memory Used: 90 MBInit Duration: 372.44 ms

- 戻し方と、戻した結果：git diff -- simplechat/lambda/index.py　→　git restore -- simplechat/lambda/index.py  
"maxTokens"=512へ変更された

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：GeminiAPI, gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`。`x-goog-api-key` ヘッダーで認証する。リクエストは `contents` の `role`（`user` / `model`）と `parts` 内のテキスト、`generationConfig`（`maxOutputTokens`、`temperature`、`topP`）で構成する。回答は `candidates[0].content.parts[0].text`、トークン情報は `usageMetadata` から取得する。
- API キーの渡し方：キーはSecrets Managerの `simplechat/gemini-api-key` に保存する設計。TerraformからシークレットのARNをLambda環境変数 `GEMINI_API_KEY_SECRET_ARN` に渡し、Lambdaが `GetSecretValue` で取得して `x-goog-api-key` ヘッダーに設定する。キーの値はコードやTerraform変数に書かない。
- 観測した失敗と、その原因・修正の根拠：エラーが発生しました: Request failed with status code 500  
terraform.tfvarsのmodel_idがBedrockのままであったため、model_id = "gemini-3.5-flash-lite"へ変更した。
- 動作の結果（Lambda のログなど）："usageMetadata": {"promptTokenCount": 10, "candidatesTokenCount": 508, "totalTokenCount": 518, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 10}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite"  
Duration: 4512.83 ms    Billed Duration: 4806 ms        Memory Size: 128 MB    Max Memory Used: 91 MB   Init Duration: 292.70 ms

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-908364081193-us-east-1 を削除しました。
