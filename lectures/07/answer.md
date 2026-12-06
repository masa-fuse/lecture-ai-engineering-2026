# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：E9WQWSX933UOH
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行。画面から送った質問の 1 回分）：

```text
2026-12-06T02:49:32.585000+00:00 2026/12/06/[$LATEST]3fed6c659e304dd9b0afedae14e03b51 Using model: us.amazon.nova-lite-v1:0
2026-12-06T02:49:33.259000+00:00 2026/12/06/[$LATEST]3fed6c659e304dd9b0afedae14e03b51 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じて共有されるコンピューターリソースやサービスを指す言葉です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 25, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T02:49:33.267000+00:00 2026/12/06/[$LATEST]3fed6c659e304dd9b0afedae14e03b51 REPORT RequestId: 7ffefa25-68d0-4799-8e68-c503125c194e	Duration: 2640.05 ms	Billed Duration: 2915 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 274.33 ms
```

- 気づき・疑問：Codespaces ではなく手元の Raspberry Pi（arm64）に AWS CLI と Terraform を入れてやった。plan が問題文の期待値（36 add）とぴったり同じだったので、apply の前に安心できた。初回の呼び出しだけ Init Duration が付いて 2.6 秒かかり、2 回目は 0.6 秒だった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：基礎（初回デプロイと動作確認、公開範囲・構成・月額試算の整理）と、実装（モデルを Nova Lite → Nova Micro に変えて再デプロイし、元に戻した）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-06 02:49:32 UTC（11:49 JST）に画面からログインして「クラウドとは何か」を聞き、回答が返った。モデルは us.amazon.nova-lite-v1:0、10 入力／25 出力トークン、stopReason は end_turn、実行時間 2,640 ms（コールドスタートで Init 274 ms 込み）、メモリは 128 MB 中 90 MB。直後に CLI から同じ Lambda を呼んだ 2 回目は 16 入力／60 出力で 615 ms だった。
  - 公開範囲：画面（CloudFront の URL）は URL を知っていれば誰でも開けるが、チャットはログインしないと使えない。API はログインのトークンが無いと API Gateway が 401 を返し、Lambda まで届かない。サインアップは無効で、ログインできるのは `allowed_emails` に書いた自分のアドレスだけ。
  - 構成（`terraform state list` から）：画面の配信＝`aws_cloudfront_distribution.website`、画面ファイルの保存＝`aws_s3_bucket.website` と `aws_s3_object.*`、利用者の認証＝`aws_cognito_user_pool.chatbot`・`aws_cognito_user.allowed[0]`・`aws_api_gateway_authorizer.cognito`、API の入口＝`aws_api_gateway_rest_api.chatbot`・`aws_api_gateway_stage.prod` など、アプリの処理＝`aws_lambda_function.chat`、回答の生成（呼ぶ権限）＝`aws_iam_role_policy.chat_lambda_bedrock`、ログ＝`aws_cloudwatch_log_group.chat_lambda`。state は別に作った S3 バケットにある。
  - 月額試算（推論だけ）：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回と仮定。Nova Lite の単価は入力 $0.06／出力 $0.24（100 万トークンあたり、us-east-1、AWS Price List API で確認）。
    - ログの 1 回（16 入力／60 出力）のまま：20,000 ×（16 × 0.06 ＋ 60 × 0.24）÷ 1,000,000 ≒ $0.31
    - 会話が続いて入力が平均 200 トークンになる場合：20,000 ×（200 × 0.06 ＋ 60 × 0.24）÷ 1,000,000 ≒ $0.53
    - 毎回 maxTokens の 512 まで出力した場合（上限）：20,000 ×（16 × 0.06 ＋ 512 × 0.24）÷ 1,000,000 ≒ $2.48
    - 推論以外（無料利用枠を引く前、単価は AWS Price List API の us-east-1）：
      - Lambda：リクエスト 20,000 × $0.20/100万 ≒ $0.004、計算 20,000 × 1.5 秒（請求時間の目安）× 0.125 GB × $0.0000166667/GB秒 ≒ $0.06
      - API Gateway（REST）：POST と CORS の OPTIONS で 40,000 回 × $3.50/100万 ≒ $0.14
      - CloudFront：画面の読み込みを 1 人 1 日 1 回 = 2,000 回、1 回 4 ファイル・約 0.25 MB（gzip 後）と仮定。HTTPS リクエスト 8,000 × $0.01/1万 ≒ $0.008、転送 0.5 GB × $0.085 ≒ $0.04
      - CloudWatch Logs：1 回のログを約 2 KB として 0.04 GB × $0.50/GB ≒ $0.02
      - S3（画面ファイル）は CloudFront がキャッシュするのでほぼ 0。Cognito は 100 人なら無料の範囲に収まる想定（条件は未確認）
      - 合計で推論以外は約 $0.27、推論と合わせて月 $0.6 前後。この規模だと推論より API Gateway のほうが高い。
    - 無料利用枠：Lambda（月 100 万リクエスト・40 万 GB 秒）と CloudFront（月 1 TB・1,000 万リクエスト）は常時無料の枠があり、この規模なら収まる。API Gateway の無料枠は新規アカウントの 12 か月だけなので、条件はアカウントによって違う。
- AI ツールを使った箇所と、自分で確かめた範囲：AWS CLI・Terraform の操作と記録の整理に Claude Code を使った。apply の前には plan の件数（36 add・0 change・0 destroy）、作られるリソース、Lambda に付く権限（bedrock:InvokeModel 系と sts:AssumeRole だけ）を自分で読んでから適用した。実装の差分も plan で MODEL_ID だけが変わることを見てから当てた。画面でのログインと質問は自分でやった。
- 気づき・疑問：Lambda は届いたリクエストの本文しか見ていないので、AWS CLI から直接 invoke すればログインなしでも同じ処理を試せる。ただしこの経路は IAM の権限がある人だけで、外の利用者は API Gateway と Cognito の柵を通るしかない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0` に変えた。短い質問なら安いモデルで足りるか、単価の差に見合うかを見たかった（Micro は入力 $0.035／出力 $0.14 で、Lite の約 6 割）。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID` だけ（update in-place）。
- 変更の前後の結果（同じ質問での違い）：「クラウドのスケーリングとは何か、2文で説明して」を Lambda に直接 invoke して比べた。
  - Lite：16 入力／60 出力、615 ms。「需要に応じて、自動的に計算リソースやストレージ容量を増減させる技術」と、コストと性能の両立の 2 文。
  - Micro：16 入力／69 出力、2,713 ms（更新直後でコールドスタート、Init 341 ms）。「オンデマンドで計算能力やストレージ、ネットワークリソースを動的に拡大または縮小するプロセス」と、柔軟な調整とコスト効率の 2 文。
  - 中身はどちらも十分で差は感じなかった。速さは Micro が更新直後で 1 回目だったので比べられていない。短い質問の用途なら Micro で足りそう。
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`model_id` を手で `us.amazon.nova-lite-v1:0` に書き戻した。plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（`MODEL_ID` が micro → lite）で、apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。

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

- 片付けの状況：済（2026-12-06。`terraform plan -destroy` で 36 件の削除だけと確かめてから実行）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（S3・Lambda・CloudFront・API Gateway・Cognito・CloudWatch Logs に残りが無いことを AWS CLI で確認）
