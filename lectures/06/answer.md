# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：
app/mcp_server.py（最後 1 行を書き足し）
server.tool()(tools.search_glossary)
# TODO(宿題・基礎): get_lecture_summary も公開
server.tool()(tools.get_lecture_summary)

- 結果：
以下の通りとなった。演習で追加のAWSの接続を追加した場合などは、もっと表示がされた

(aie2026-exercises) @kosukem ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --list-tools "第2回では何を学 びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
モデルに見えているツール: 2 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}
(aie2026-exercises) @kosukem ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run pytest -q
.....................                                                                                                                  [100%]
21 passed in 4.23s
(aie2026-exercises) @kosukem ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ 

- 気づき・疑問：
ツールの接続が想像以上に簡単にできたのには驚いた