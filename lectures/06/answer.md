# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'}) / [tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general']})
- 気づき・疑問： 設定にサーバーを追加すると、エージェント側のコードを変えずに使えるツールが増えた。fetchはCodespaces内で起動し、AWSの検索はURLで外部サーバーに接続した。どちらを使ったかは、回答と一緒に表示される呼び出し記録で確かめられる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
