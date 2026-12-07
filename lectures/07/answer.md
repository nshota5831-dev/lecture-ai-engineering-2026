# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

<details>
<summary>Lambda の作成計画を表示</summary>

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

</details>

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3PGLATCSAAOQJ`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

<details>
<summary>Lambda の実行ログを表示（3行）</summary>

```text
2026-12-07T03:04:10.569000+00:00 2026/12/07/[$LATEST]c267aaf24ba74cd4bbcad8e77c70d0a9 Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:04:11.258000+00:00 2026/12/07/[$LATEST]c267aaf24ba74cd4bbcad8e77c70d0a9 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformの`plan`はインフラストラクチャの変更をシミュレートし、`apply`は変更を実行する操作です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 31, "totalTokens": 50, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:04:11.269000+00:00 2026/12/07/[$LATEST]c267aaf24ba74cd4bbcad8e77c70d0a9 REPORT RequestId: 90b39b25-e256-43cb-a732-e10eada0d593	Duration: 2429.47 ms	Billed Duration: 2784 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 353.90 ms
```

</details>

- 気づき・疑問：画面に出た回答が、CloudWatchのログにも全文残っていた。今回の設定では7日間、ログを読める人にも同じ回答が見える。応答の遅さを調べるだけなら、本文まで残さず、実行時間とトークン数を記録すればよさそうだ。

## 宿題

- どこまで進んだか：基礎
- やったこと：演習で送った質問1件をもとに、誰がチャットを使えるのか、回答が返るまでにどのサービスを通るのか、同じ使い方を続けるといくらかかるのかを調べた。

### 基礎の記録

**動作**　12月7日12時04分（日本時間）、Terraform の `plan` と `apply` の違いを一文で尋ねると、前者は変更を事前に確認する操作、後者はその変更を実行する操作という回答が返った。CloudWatch にも画面と同じ回答が残っていた。入力は19トークン、出力は31トークン。Lambda の実行時間は2,429.47ミリ秒だった。モデルIDと単価は下の「使用モデルと計算式」にまとめた。

**公開範囲**　画面のURLを知っていれば、誰でもログイン画面までは開ける。そこで新しいアカウントを作ることはできず、使えるのは管理者が登録した利用者だけ。ログインせずに質問用の `POST /chat` を直接呼ぶと `HTTP/2 401` が返った。画面を経由しなくても、質問には認証が必要だった。

**構成**

| 役割 | このアプリで使うリソース |
| --- | --- |
| 画面を届ける | S3（`aws_s3_bucket.website`）に画面ファイルを置き、CloudFront（`aws_cloudfront_distribution.website`）が配信する。S3 のファイルは直接公開しない。 |
| ログインと質問の受付 | Cognito（`aws_cognito_user_pool.chatbot`）がログインを扱う。API Gateway（`aws_api_gateway_rest_api.chatbot`）は質問を受けると認証トークンを検証し、通ったものを Lambda に渡す。 |
| 回答の生成 | Lambda（`aws_lambda_function.chat`）が質問とそれまでの会話を Amazon Bedrock に送り、モデルが生成した回答を画面に返す。 |
| 実行の記録 | CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）にモデルの応答や Lambda の実行時間が残る。保存期間は7日間。 |

Terraform が管理するリソースの状態（state）も S3 に保存する。画面ファイルとは別のバケットを使う。

**月額試算**　100人が1日10回、月20日質問すると仮定した。月2万回すべてが今回と同じ長さの単発のやり取りなら、入力は月38万トークン、出力は月62万トークン。推論料は合わせて **月0.1716米ドル** になる。会話を続ける場合は前の発言も入力に加わるので、別に見積もる必要がある。

<details>
<summary>使用モデルと計算式</summary>

実行ログのモデルIDは `us.amazon.nova-lite-v1:0`（Amazon Nova Lite）。米国東部・バージニア北部のオンデマンド料金は、1,000トークンあたり入力0.00006米ドル、出力0.00024米ドルだった。[Amazon Bedrock の料金](https://aws.amazon.com/bedrock/pricing/)・[AWS の地域別単価表](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json)

- 入力：20,000回 × 19 ÷ 1,000 × 0.00006ドル ＝ 0.0228ドル
- 出力：20,000回 × 31 ÷ 1,000 × 0.00024ドル ＝ 0.1488ドル
- 合計：0.0228 ＋ 0.1488 ＝ 0.1716ドル

</details>

この金額は無料枠やクレジットを差し引く前の推論料。画面の配信、API の呼び出し、Lambda の実行、ログの保存などの料金は別にかかる。無料枠の適用条件は契約プランやサービスによって異なるため、講座用アカウントでの割引は試算に含めていない。[AWS 無料利用枠](https://aws.amazon.com/free/)

- AIツールの利用と本人確認の範囲：AWSとチャットには自分でログインし、質問の入力欄を確認した。デプロイ、質問の送信、ログ・構成・模擬会話の確認、料金計算、解答の作成・見直しにはAIツールを使った。
- 気づき・疑問：最初に「月の予算は5万円」と伝え、その条件を言い直さずに相談を続けたらどうなるか。実際のチャットで送ったのは1問。別に、手元でモデルの応答を固定し、教材のコードに架空の会話を12往復分渡して調べた。11問目までは予算がモデルへの入力に含まれたが、12問目で外れた。画面には最初の発言が見えていても、モデルに渡す履歴は直近20発言までだからだ。仮にその後で予算を超える案が返ったら、まず、その回答を作った時点で予算がモデルに届いていたかを確かめたい。料金も、短い回答1回の安さより、予算内の案にたどり着くまでの聞き直しを含めて比べる方が、実際の使い方に合う。

  もう一つ気になったのは、過去の発言がモデルへの入力から外れた後も、運用ログには残り得ることだ。手元の模擬会話でも、2問目を処理したときのログに最初の予算がもう一度出てきた。「会話をクリア」は画面の履歴を空にする操作なので、AWSにすでに書かれたログは、クリア後も保存期限（記録から7日）まで残る。相談に使うなら、予算のように最後まで守る条件は利用者が画面で確認・修正できるようにしたい。一方、応答時間や料金を調べるだけなら、利用者が書いた予算の額までログに残す理由はない。

## 片付け

- 片付けの状況：後で行う（宿題の提出直後を予定）。
