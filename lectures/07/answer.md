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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2K3VYDVN3H6ZE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
2026-11-30T12:08:34.111000+00:00 2026/11/30/[$LATEST]7e5ea7441446482ca0f990e649ec0c64 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、現在のリアルタイムデータにアクセスする機能がありません。東京の今日の気温を知りたい場合は、天気予報ウェブサイトやアプリをチェックすることをお勧めします。例えば、日本気象協会のウェブサイトやYahoo!天気、Weather.comなどのサービスがリアルタイムの気象情報を提供しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 74, "totalTokens": 83, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:08:34.127000+00:00 2026/11/30/[$LATEST]7e5ea7441446482ca0f990e649ec0c64 REPORT RequestId: f2c7951d-f2cf-48f0-8880-7b1432133632Duration: 2819.74 ms    Billed Duration: 3153 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 332.28 ms
2026-11-30T12:10:59.526000+00:00 2026/11/30/[$LATEST]7e5ea7441446482ca0f990e649ec0c64 Using model: us.amazon.nova-lite-v1:0
2026-11-30T12:11:02.043000+00:00 2026/11/30/[$LATEST]7e5ea7441446482ca0f990e649ec0c64 Bedrock response: {"output": {"message": {"content": [{"text": "AWS CloudFrontは、AWSが提供するコンテンツデリバリーネットワーク（CDN）サービスです。CDNは、世界中のエッジロケーションと呼ばれる分散されたデータセンターを通じて、ウェブサイトやアプリケーションのコンテンツをユーザーに迅速に配信するサービスです。CloudFrontは、低遅延で高速なコンテンツデリバリを可能にし、ユーザーの位置に応じて最適なエッジロケーションからコンテンツを提供します。\n\n### AWS CloudFrontの主な機能\n\n1. **グローバルなエッジロケーション**:\n   - 世界中のエッジロケーションが利用可能で、ユーザーに最も近い場所からコンテンツを提供します。これにより、コンテンツの読み込み時間を短縮できます。\n\n2. **コンテンツキャッシュ**:\n   - CloudFrontは、ユーザーリクエストに基づいてコンテンツをキャッシュします。これにより、人気のあるコンテンツのリクエストを頻繁に処理する際に、オリジンサーバーへの負荷を軽減できます。\n\n3. **オリジン保護**:\n   - CloudFrontは、オリジンサーバーに対する直接アクセスをブロックし、オリジンへのアクセスを制限できます。これにより、オリジンサーバーへの不正アクセスを防ぐことができます。\n\n4. **HTTPSサポート**:\n   - CloudFrontは、SSL/TLSを使用して、エンドユーザーとCloudFrontの間の通信を暗号化します。また、カスタムSSL証明書を使用することもできます。\n\n5. **HTTP/2サポート**:\n   - CloudFrontは、HTTP/2をサポートしており、複数のリクエストを単一の接続で処理できます。これにより、ページ読み込み速度が向上します。\n\n6. **Lambda@Edge**:\n   - CloudFrontは、AWS Lambdaと統合されており、Lambda@Edgeを使用して、エッジロケーションでカスタムロジックを実行できます。これにより、コンテンツを動的に変更したり、ユーザーのアクセスをフィルタリングしたりすることができます。\n\n7. **リアルタイムログ**:\n   - CloudFrontは、リアルタイムのアクセスログを提供し、コンテンツのアクセスパターンをリアルタイムで監視できます。\n\n8. **分散型冪効性攻撃（DDoS）保護**:\n   - AWS Shield Standardは、CloudFrontと統合されており、DDoS攻撃から保護します。\n\n### 使用方法\n\n1. **ディストリビューションの"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 97, "outputTokens": 512, "totalTokens": 609, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:11:02.047000+00:00 2026/11/30/[$LATEST]7e5ea7441446482ca0f990e649ec0c64 REPORT RequestId: b6dea7ef-cc07-4c45-baa1-369fee340dfaDuration: 2556.40 ms    Billed Duration: 2557 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
>よくAIに個人情報は入れないでと言われているが、このように全部出ていると思うと、より一層気を付けなければならないと思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：`Codexを利用して、自動でデプロイ/カナリアの確認/切り替えを実施
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  - **動作**

    > ログイン後に「AWS CloudFrontについて教えて」と質問すると、チャット画面に「AWS CloudFront は、コンテンツ配信ネットワーク（CDN）サービスで、ウェブサイトやアプリケーションのコンテンツをグローバルに高速かつ安全に配信するためのサービスです。」と回答が返った。送信ログの `messages` に、この質問と回答がそれぞれ `user` と `assistant` の履歴として記録されていた。  
    >STEP 5 の別の CloudFront に関する質問では、2026-11-30 12:11:02 UTC の Lambda ログに、モデル `us.amazon.nova-lite-v1:0` の応答として「AWS CloudFrontは、AWSが提供するコンテンツデリバリーネットワーク（CDN）サービスです。」と記録された。この呼び出しは入力 97・出力 512 トークン、実行時間 2,556.40 ms（課金時間 2,557 ms）で、出力上限 `max_tokens` に達した。

  - **公開範囲**

    > CloudFront の HTTPS URL からログイン画面を開ける。チャットを使えるのは、管理者が `allowed_emails` に登録して招待した利用者だけで、画面からの自己登録は無効。API Gateway の `POST /chat` は Cognito のトークンを要求し、トークンなしの `curl` では `HTTP/2 401` が返った。画面ファイルを保存する S3 バケットは非公開で、CloudFront がオリジンアクセスコントロール（OAC）経由で読み取る。

  - **構成**

    ```mermaid
    flowchart LR
        Browser["利用者のブラウザ"] -->|HTTPS で画面を取得| CloudFront["Amazon CloudFront"]
        CloudFront -->|OAC でファイルを取得| WebS3["Amazon S3<br/>React の静的ファイル"]
        Browser -->|ログイン| Cognito["Amazon Cognito<br/>ユーザープール"]
        Cognito -->|トークンを発行| Browser
        Browser -->|質問・会話履歴・トークン| API["Amazon API Gateway<br/>POST /chat"]
        API -.->|トークン検証に利用| Cognito
        API -->|認証後に呼び出し| Lambda["AWS Lambda<br/>チャット処理"]
        Lambda -->|推論リクエスト| Bedrock["Amazon Bedrock<br/>Amazon Nova Lite"]
        Bedrock -->|生成した回答| Lambda
        Lambda -->|回答| API
        API -->|回答を返す| Browser
        Lambda -->|実行ログ| Logs["Amazon CloudWatch Logs"]
        Terraform["Terraform<br/>構成管理"] -->|state を保存| StateS3["Amazon S3<br/>state 用バケット"]
    ```

  - **月額試算（30日、税別 USD）**

    >1人が毎日5回質問し、1質問につき推論1回として、月150回とした。STEP 5 の2件（入力9・出力74、入力97・出力512）の平均を使い、1回あたり入力53・出力293トークン、課金時間2.855秒、メモリ128 MBとした。月間の入力は7,950トークン、出力は43,950トークン。会話が続くと履歴も入力に含まれるため、費用は実際の会話の長さで変わる。  
    >AWS の公開従量単価を使い、無料枠・クレジットを差し引く前の金額を試算した。サーバー側は米国東部（バージニア北部）、CloudFront の閲覧者は日本を想定した。画面配信・ログ・S3 の使用量は試算用の仮定。

    | サービス | 使用量と公式単価による計算 | 30日分（USD） |
    | --- | --- | ---: |
    | Amazon Bedrock（Nova Lite オンデマンド） | 入力7,950 × $0.06 ÷ 100万 ＋ 出力43,950 × $0.24 ÷ 100万。[AWS 公式単価](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/) | $0.011025 |
    | AWS Lambda（x86） | 150回 × $0.20 ÷ 100万 ＋ 150回 × 2.855秒 × 0.125 GB × $0.0000166667/GB秒。[AWS 料金](https://aws.amazon.com/lambda/pricing/) | $0.000922 |
    | Amazon API Gateway（REST API） | 月150 POST ＋ 最大150 OPTIONS として、300件 × $3.50 ÷ 100万。[AWS 料金](https://aws.amazon.com/api-gateway/pricing/) | $0.001050 |
    | Amazon CloudWatch Logs | 取り込み・月平均保存量をそれぞれ0.0015 GBと仮定。0.0015 × $0.50/GB ＋ 0.0015 × $0.03/GB月。[AWS 料金](https://aws.amazon.com/cloudwatch/pricing/) | $0.000795 |
    | Amazon S3 Standard（画面・state） | 合計0.01 GB、GET 60件、PUT/LIST 4件を仮定。0.01 × $0.023/GB月 ＋ 60 × $0.0004 ÷ 1,000 ＋ 4 × $0.005 ÷ 1,000。[AWS 料金](https://aws.amazon.com/s3/pricing/) | $0.000274 |
    | Amazon CloudFront | 日本への転送0.1 GBとHTTPSリクエスト600件を仮定。無料枠超過時の単価で 0.1 × $0.114/GB ＋ 600 × $0.012 ÷ 10,000。[AWS 料金](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/) | $0.012120 |
    | Amazon Cognito | Essentials の直接ログインを想定し、月間アクティブユーザー1人 × 無料枠超過時の $0.015/人。[AWS 料金](https://aws.amazon.com/cognito/pricing/) | $0.015000 |
    | **合計** | **無料枠適用前の概算** | **$0.041186（約 $0.04）** |

    > このうち推論費は約 **$0.011/月**。CloudFront と Cognito の無料枠がアカウント内に残っていれば、この利用量で両サービスの請求は $0 となる。実際の請求額は、各無料枠の利用状況や、転送・ログ・state 操作の実績で変わる。

- AI ツールを使った箇所と、自分で確かめた範囲：  
AIツール：`月額試算の計算`  
自分：`動作の確認、ログの出力、月額試算の前提条件`
- 気づき・疑問：
> 個人で使う分にはチャット機能であればそこまで料金かからない。ただ、利用者が増えるととても大きな額がかかるので、サービスとして作るときには費用を気にする必要が出てくる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
> `simplechat/lambda/index.py` で、Amazon Nova Lite に送るリクエストの `system` に「ユーザーへの回答は、自然で読みやすい関西弁で書いてください。」を追加した。質問文に口調の指定を書かなくても、回答が関西弁になるようにするため。
- plan の差分（最後の行と、変わるリソース）：
> `Plan: 0 to add, 1 to change, 0 to destroy.` 保存済みの `day7.tfplan` では、`aws_lambda_function.chat` の `source_code_hash` が変わり、Lambda がインプレース更新される。AWS 上の `CodeSha256` が plan の更新後の値と一致したことを確認した。
- 変更の前後の結果（同じ質問での違い）：
>CloudFront について、変更前は「AWS CloudFrontについて教えて」、変更後は「AWS Cloudfrontについて教えて」と質問した。変更前は「AWS CloudFront は、コンテンツ配信ネットワーク（CDN）サービスで、…」と標準語で返った。変更後は CloudWatch Logs でリクエストに `system` が含まれ、回答が「え～、AWS Cloudfrontはな、Amazon Web Services（AWS）が提供しとるコンテンツデリバリーネットワーク（CDN）サービスやねん。」と関西弁になったことを確認した。
- 戻し方と、戻した結果：
>`index.py` の今回追加した `system` の行を削除し、`simplechat/terraform` で `terraform plan -out=day7.tfplan` を実行する。Lambda のコードだけが更新されることを確認して `terraform apply day7.tfplan` を実行し、同じ質問と CloudWatch Logs で戻した結果を確かめる。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
> Google Gemini API の `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent` に接続した。`terraform.tfvars` の `model_id` を `gemini-3.5-flash-lite` に変更し、Lambda の `MODEL_ID` に渡した。
- API の仕様（認証・リクエストとレスポンスの形）：
> `x-goog-api-key` ヘッダーで認証し、JSON の `contents[].parts[].text` に発言、`generationConfig` に出力上限と温度、`systemInstruction` に関西弁の指示を渡した。会話履歴の `assistant` は Gemini に送るときに `model` に変換した。回答は `candidates[0].content.parts` のテキストを取り出し、画面向けには従来どおり `assistant` の履歴を返す。トークン数と終了理由は `usageMetadata` と `finishReason` から記録した。[Google の API リファレンス](https://ai.google.dev/api/generate-content)
- API キーの渡し方：
> 登録済みの AWS Secrets Manager `simplechat/gemini-api-key` を使った。Terraform はシークレットの ARN を取得して Lambda の `GEMINI_API_KEY_SECRET_ARN` に設定し、実行ロールにはこの1件への `secretsmanager:GetSecretValue` だけを追加した。Lambda は実行時に `SecretString` を読み、実行環境内でキャッシュする。キーの値はコード・Terraform の state・ログに記録していない。
- 観測した失敗と、その原因・修正の根拠：
>チャット画面から「AWS Clouldfrontについて教えて」と送った1回目（2026-12-04 14:50:08 UTC）は Gemini API が HTTP 503 を返した。コードや設定を変えずに同じ質問を再送すると成功した。Google 側の詳細な原因は未確認。
- 動作の結果（Lambda のログなど）：
>Terraform は `Plan: 1 to add, 1 to change, 0 to destroy.` で、IAM ポリシーを1件追加し Lambda を更新した。チャット画面から再送した CloudFront の質問（2026-12-04 14:50:28 UTC）は `gemini-3.5-flash-lite` で正常終了した。CloudWatch Logs で `finishReason: STOP`、入力29・出力380・合計409トークン、Lambda 実行時間2,809.80 ms（課金時間2,810 ms）を確認した。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
>発展2の開始条件に合わせ、Gemini 対応と実装で追加した関西弁プロンプトを戻し、モデルを `us.amazon.nova-lite-v1:0` に戻した。`Plan: 0 to add, 1 to change, 1 to destroy.` を確認して適用し、Lambda を更新して Gemini 用の読み取りポリシーを削除した。登録済みシークレットは保持した。AWS CLI から Lambda に CloudFront の質問を送り、HTTP 200 の回答と `Using model: us.amazon.nova-lite-v1:0` を確認した。適用後の plan は `No changes.` だった。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）： `エラーが 0 件`
- 2-1 Green の変更：`model_id       = "us.amazon.nova-micro-v1:0"`
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：  
エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`  
カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`  
切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`  
切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
> `Hello` を30回送った結果、Blue（バージョン1、`us.amazon.nova-lite-v1:0`）は24回（80%）、Green（バージョン2、`us.amazon.nova-micro-v1:0`）は6回（20%）だった。Green の設定上の振り分けは10%。CloudWatch Logs では全30件で回答が返り、エラーは0件だった。コールドスタートを各バージョン1件除いた Lambda の平均実行時間は、Blue が約652 ms（23件）、Green が約810 ms（5件）だった。
- 2-1 切り替えたか、切り戻したか、その理由：
> 切り戻した。切り戻しにかかる時間を計測するため。
- 2-1 切り戻しにかかった時間：
> real    0m12.350s  
> user    0m4.126s  
> sys     0m0.838s
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
> AWS CLI の `update-alias` で `live` をバージョン1から2に変更した。直後の `terraform plan` は `aws_lambda_alias.live` に `function_version = "2" -> "1"` を検出し、`Plan: 0 to add, 1 to change, 0 to destroy.` と表示した。今回の運用先はバージョン2と決めたため、次回の適用でバージョン1に戻らないよう、実物に合わせて `terraform.tfvars` を `stable_version = "2"`（`canary_weight = 0`）にした。再度の plan は `No changes.` だった。
- 2-2 使った AI と、指示（貼り付け）：
```text
デプロイ、カナリアの確認、切り替えを実行して。

デプロイ前に承認を求めること

カナリアの状況を報告し、次に進んでいいか確認すること

切り替えを適用してよいかplanの結果を報告し、承認を求めること。

Green の変更：<例：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）>
判断の基準：<例：：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）>
```
- 2-2 ① デプロイの報告と、自分の判断：
```
教材の例に沿って、Green は Nova Micro のまま maxTokens を 512 から 16 に変更しました。AWS の実行先は allowed_account_ids と一致し、現在の live は Blue（v2）に全件を振り分けています。

green-2-2.tfplan の結果は Plan: 0 to add, 2 to change, 0 to destroy. です。Lambda のコードを更新して新バージョンを発行し、`live` の振り分けを Blue 90%、Green 10% にします。リソースの削除・置き換えはありません。

適用後は、バージョン別の件数、エラー、コールドスタートを除いた平均実行時間、回答の打ち切りを確認します。判断基準は、エラー0件、Green の平均実行時間が Blue の2倍以下、`stopReason` が max_tokens の回答が0件です。

この保存済み plan を適用してよければ「承認」と返信してください。 AWS への適用はまだ行っていません。
```
> 承認
- 2-2 ② カナリアの状況の報告と、自分の判断：
```
承認②：カナリアの結果と切り戻しの提案

Green は指定どおり v3 として発行され、`live` を Blue v2 に90%、Green v3 に10%振り分ける設定で、`Hello` を30回送りました。
バージョン	呼び出し	エラー	平均実行時間	出力上限で打ち切り
Blue v2	24回	0件	396.87 ms（22件）	0件
Green v3	6回	0件	370.67 ms（4件）	6件

平均実行時間はコールドスタートを除いています。Green はエラーと速度の基準を満たしましたが、6件すべてで stopReason: max_tokens となり、回答が途中で切れました。

Blue v2 に全件を戻すことを提案します。 切り戻し用の plan を作成してよければ「承認」と返信してください。plan の結果を報告し、適用前に改めて承認を求めます。
```
> 切り戻しを実施して
- 2-2 ③ 切り替えの報告と、自分の判断：
```
現在の live は Blue v2 に90%、Green v3 に10% を振り分けています。切り戻し用の blue-v2-rollback.tfplan は Plan: 0 to add, 1 to change, 0 to destroy. でした。

変更対象は live エイリアスだけです。v3 への振り分けを外し、全件を v2 に戻します。適用後はエイリアスの設定と、テスト呼び出しの ExecutedVersion を確認します。

この plan を適用してよければ「承認」と返信してください。 AWS への適用はまだ行っていません。
```
> 承認
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
```
指示をするだけで、これまでひとつずつ実施していたコマンドを自動で実行できた。
```

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Releasing state lock. This may take a few moments...`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
```
Versions: 41 件を削除しました。
DeleteMarkers: 27 件を削除しました。
バケット simplechat-tfstate-xxxxxxxxx-us-east-1 を削除しました。
```