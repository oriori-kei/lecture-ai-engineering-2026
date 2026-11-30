# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
従来のエージェント：search_materials、MCPサーバー経由：glossary_search_glossary

- STEP 2 の [tool call]：
[tool call]   glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool call]   glossary_search_glossary({'query': 'MCP'})

- STEP 4 の [tool call]：
[tool call]   aws_aws___search_documentation({'topics': ['general'],'search_phrase': 'Amazon S3 versioning overview'})

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：
app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加した。
ツール一覧を表示し、新しいツールが公開されているか確認した。
「第2回では何を学びますか？」と質問し、追加したツールが実際に呼び出されるか確認した。
uv run pytest -q を実行した。

- 結果：
モデルに見えているツールの数が7個から8個に増加し、glossary_get_lecture_summary が追加された。
質問に対して、以下のツール呼び出しが確認できた。
[tool call]   glossary_get_lecture_summary({'lecture': 2})
第2回の講義内容として、ファインチューニングやLoRA、QLoRAなどについて回答が得られた。
入力：5,942 tokens
出力：263 tokens
モデル応答回数：2回
テスト結果：21 passed in 4.50s

- 気づき・疑問：
MCPサーバー側に1行追加するだけで、エージェント本体を変更せずに新しいツールを利用できることが確認できた。
ツールの実装とエージェントを分離することで、複数のAIエージェントから共通の機能を利用でき、開発や保守の効率化につながると考えた。
自分の研究でも、文献検索や数理計算・実験データの取得などをMCPサーバーのツールとして公開すれば、複数のAIから共通して利用できるのではないかと考えた。