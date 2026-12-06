# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
Plan: 36 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "<ACCOUNT_ID>"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-354d49442bf866364af95eba0d"
- STEP 4 の `cloudfront_distribution_id`："E3CP2GP8OKVMVA"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
@kosukem ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \ction_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-06T13:25:27.985000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:25:31.885000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日はどんなことをして過ごしていますか？何か質問や話したいことがありましたら、いつでもどうぞ。お手伝いができれば幸いです！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 41, "totalTokens": 47, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:25:31.906000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c REPORT RequestId: 2fe6b87d-6a55-446d-9665-f1bea89641e7 Duration: 5655.38 ms    Billed Duration: 5998 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 341.69 ms
2026-12-06T13:25:45.407000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:25:46.964000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Bedrock response: {"output": {"message": {"content": [{"text": "チャットについてお話ししましょうか。チャットはコミュニケーションのツールとして、様々な場面で使われています。例えば、ビジネスのコミュニケーション、友人とのやり取り、サポートの受け付けなど、チャットは便利なコミュニケーション手段として広く利用されています。\n\nチャットの種類も多様で、テキストベースのチャット、ボイスチャット、ビデオチャットなどがあります。それぞれの特徴や用途があるので、状況に合わせて選ぶと良いでしょう。\n\nビジネス用途では、チャットツールを使ったチームワークやプロジェクト管理が効率的です。リアルタイムでのやり取りが求められる場面では、チャットの活用が欠かせません。\n\nプライベートでは、友人とのコミュニケーションを深めるために、チャットアプリを使って楽しい時間を過ごすことができます。\n\nもし、チャットツールの選び方や使い方について何か質問があれば、ぜひ教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 54, "outputTokens": 198, "totalTokens": 252, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:25:46.966000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c REPORT RequestId: b1e2a005-1fdf-4521-bc62-66da95abb290 Duration: 1559.27 ms    Billed Duration: 1560 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-06T13:26:18.695000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:26:22.457000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Bedrock response: {"output": {"message": {"content": [{"text": "チャットのバックエンドシステムは、チャットアプリケーションを動作させるための重要な部分です。バックエンドは、チャットのメッセージを保存・管理し、ユーザー間のリアルタイム通信を可能にします。以下に、チャットのバックエンドシステムの一般的な構成と機能について説明します。\n\n### 1. **サーバー**\nバックエンドシステムの基盤となるサーバーです。チャットアプリケーションの要求を処理し、データを保存・取得します。よく使われるサーバーには、Node.js、Django、Ruby on Rails、ASP.NETなどがあります。\n\n### 2. **データベース**\nチャットメッセージ、ユーザー情報、会話履歴などのデータを保存します。よく使われるデータベースには、MySQL、PostgreSQL、MongoDBなどがあります。\n\n### 3. **リアルタイム通信**\nチャットアプリケーションでは、ユーザー間のメッセージをリアルタイムで送受信する機能が必要です。これには、WebSocketやServer-Sent Events（SSE）などの技術が利用されます。また、Firebase Realtime DatabaseやPusherなどのサードパーティサービスもよく使われます。\n\n### 4. **認証と認可**\nユーザーの認証（ログイン）と認可（権限の管理）を行う機能です。OAuthやJWT（JSON Web Token）などの技術がよく使われます。\n\n### 5. **メッセージキュー**\nメッセージを一時的に保存し、後で処理する機能です。これは、負荷分散やメッセージ処理の遅延に役立ちます。よく使われるメッセージキューサービスには、RabbitMQやApache Kafkaがあります。\n\n### 6. **ストレージ**\nチャット内で送受信される画像やファイルの保存場所です。Amazon S3やGoogle Cloud Storageなどのクラウドストレージサービスがよく使われます。\n\n### 7. **API**\nバックエンドシステムは通常、フロントエンドアプリケーションと対話するためにAPIを提供します。REST APIやGraphQLなどのAPIスタイルがよく使われます。\n\n### 8. **スケジューリング**\n定期的なタスク（例えば、未読メッセージの通知）をスケジュールする機能です。Cron JobsやQuartzなどのスケジューリングライブラリがよく使われます。\n\n### 9. **ログと監視**\nシステムの動作を監視し、問題をトラブルシューティングするためのログと監視機能です。PrometheusやELK Stack（Elasticsearch, Logstash"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 267, "outputTokens": 512, "totalTokens": 779, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:26:22.465000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c REPORT RequestId: d85d472e-59dc-45c8-962a-a8fb5376a495 Duration: 3764.18 ms    Billed Duration: 3765 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-06T13:27:07.505000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:27:10.619000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Bedrock response: {"output": {"message": {"content": [{"text": "AWS（Amazon Web Services）を使用してチャットアプリケーションのバックエンドシステムを構築する場合、以下のようなサービスを利用してシステムを構築することができます。以下に、具体的なサービスとその使用方法を紹介します。\n\n### 1. **サーバー**\nサーバーとして、Amazon EC2（Elastic Compute Cloud）やAWS Lambda（サーバーレスコンピューティング）を利用できます。\n\n- **Amazon EC2**: 仮想サーバーを起動し、チャットアプリケーションを実行します。必要に応じてインスタンスをスケールアップまたはダウンできます。\n- **AWS Lambda**: 関数をデプロイし、特定のイベントに応じて実行します。サーバーレスな開発スタイルが可能です。\n\n### 2. **データベース**\nチャットメッセージやユーザー情報を保存するために、Amazon RDS（Relational Database Service）やAmazon DynamoDBを利用できます。\n\n- **Amazon RDS**: MySQL、PostgreSQL、MariaDB、Oracle、SQL Serverなどのリレーショナルデータベースを管理します。\n- **Amazon DynamoDB**: NoSQLデータベースで、スケーラブルなキーバリューストアです。\n\n### 3. **リアルタイム通信**\nリアルタイム通信には、Amazon API GatewayとAmazon WebSocket APIを利用できます。\n\n- **Amazon API Gateway**: RESTful APIやWebSocket APIを作成し、バックエンドサービスに接続します。\n- **Amazon WebSocket API**: WebSocketプロトコルを使用して、クライアントとサーバー間のリアルタイム通信を可能にします。\n\n### 4. **認証と認可**\n認証と認可には、Amazon Cognitoを利用できます。\n\n- **Amazon Cognito**: ユーザープールとアイデンティティプールを使用して、ユーザー認証、管理、アクセス制御を行います。\n\n### 5. **メッセージキュー**\nメッセージキューには、Amazon SQS（Simple Queue Service）やAmazon SNS（Simple Notification Service）を利用できます。\n\n- **Amazon SQS**: メッセージキューを作成し、メッセージを一時的に保存します。\n- **Amazon SNS**: メッセージをブロードキャストし、複数の受信者に通知します。\n\n### 6. **ストレージ**\nファイルや画像の保存には、Amazon S3を利用できます。\n\n- **Amazon S3**: オブジェクトストレージで、大量のデータを保存し、ウェブに公開できます。\n\n### 7. **API**\nバックエンドAPIは、Amazon API Gatewayで"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 796, "outputTokens": 512, "totalTokens": 1308, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:27:10.626000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c REPORT RequestId: b02afac0-9f4b-4faf-bc06-d3b5ad5c8e29 Duration: 3120.88 ms    Billed Duration: 3121 ms        Memory Size: 128 MB     Max Memory Used: 92 MB

```

- 気づき・疑問：terraformにより、作業が迅速に進み、間違い（作業ミス）が軽減できることを確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎（演習）
- やったこと：テキストに従いコマンドと出力を確認し、AWSコンソールも確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
（時刻および使ったモデル）：2026-12-06T13:27:07.505000+00:00 2026/12/06/[$LATEST]4282c31674c846198d95a221fe8dcc3c Using model: us.amazon.nova-lite-v1:0
（利用状況、トークン数など）："usage": {"inputTokens": 796, "outputTokens": 512, "totalTokens": 1308, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
（実行時間）：Duration: 3120.88 ms    Billed Duration: 3121 ms
公開範囲：URLは知っていればアクセスは可能。APIも同じ。WEB画面へのアクセスは認証がかかり、事前に登録したメールアドレスでしかログインでいない。メールアドレスは仮パスワードを発行し自分でその仮パスワードを変更しなければならない。ログインしないとチャット画面が表示されない。認証不可の場合は、Curlコマンドの結果のようにhttpの401エラー(Unauthorized)が返却される。

構成：以下のコマンドで確認できた
@kosukem ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ terraform state list
data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html

月額費用資産：ログから一番最初のやりとりではなく、2回程度のやりとりをしたトークン数合計1400（input:800,output:600）として、１ヶ月の利用回数は、離床者100人x１日20回x30日=60,000（回）。
これより、トークン数は、input:48M, ouput:36M
モデルID=us.amazon.nova-lite-v1:0から、AWSの料金ページ、
Amazon Nova 2 Lite(us-east1)	USD 0.30(Price per 1M input)	USD 2.50(Price per 1M output)
を参考にする。
従って、0.3x48 + 2.50x36 = USD 104.4 となる。この他に、AWSの同時に利用しているAPI Gateway等の料金が乗ってくる。

- AI ツールを使った箇所と、自分で確かめた範囲：planのapply後には共有してはいけない情報とももあるので、適宜sedなどで必要な箇所の抽出するのは良いアイデアと感じた。
- 気づき・疑問：共有してはいけない情報の出力に際しては、OSコマンドの知識が必要となるが、AIツールを使えば比較的速くできると感じた。料金の試算はBedrock上でもリージョンによって料金が変わるので注意が必要。また、ログの「model: us.amazon.nova-lite-v1:0」からはリージョンをどうやって特定するかがわからなかった。(コンソールからus-east-1と判断)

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
削除するには、バケット名を入力してください: simplechat-tfstate-<ACCOUNT ID>-us-east-1
Versions: 8 件を削除しました。
DeleteMarkers: 3 件を削除しました。
バケット simplechat-tfstate-<ACCOUNT ID>-us-east-1 を削除しました。
