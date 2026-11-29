# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'}) / [tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general']})
- 気づき・疑問： 設定にサーバーを追加すると、エージェント側のコードを変えずに使えるツールが増えた。fetchはCodespaces内で起動し、AWSの検索はURLで外部サーバーに接続した。どちらを使ったかは、回答と一緒に表示される呼び出し記録で確かめられる。

## 宿題

- 取り組んだレベル：基礎
- やったこと：用語集のMCPサーバーで、既存の関数 `get_lecture_summary` をツールとして公開した。関数は教材にあったので、`app/mcp_server.py` に登録用の1行を足した。
- 結果：`--list-tools` の一覧は7件から8件に増えた。「第2回では何を学びますか？」と質問すると、エージェントは講義回を `2` として渡し、ツールから「第2回 ファインチューニングとLoRA」の要点を受け取った。`uv run pytest -q` は21件すべて成功した。
- 気づき・疑問：「第2回では何を学びますか？」という質問にAIが答えると、一見、講義を読んで大事なところを選んでくれたように見える。ところが、ツールの返り値を見ると、第2回の要点はすでに教材に用意されていた。今回AIが判断したのは、この質問なら講義の要点を調べる道具が合っていて、そこに「2」を渡せばよい、という部分だった。

  たとえば営業で「前回、お客様と何を約束したか」と聞く場合、正しい商談記録を見つけるところまでは今回とよく似ている。けれど、議事録に「次回、見積もりを出せるか検討する」と書いてあったとき、それを「次回、見積もりを出す約束」と読んでよいかは、もう一段別の判断になる。私が仕事でAIを使うなら、まず元の発言まで探してもらい、それを顧客との約束として扱ってよいかは自分で確かめたい。

「第2回では何を学びますか？」と質問したときの呼び出しと返り値

```text
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
```
