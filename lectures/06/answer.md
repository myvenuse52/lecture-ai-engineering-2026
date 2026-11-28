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
  サーバー側の `app/mcp_server.py` の末尾にある `# TODO(宿題・基礎)` の下に `server.tool()(tools.get_lecture_summary)` の1行だけを書き足しました。エージェント側の設定（`app/mcp_servers.json`）や本体（`app/mcp_agent.py`）は一切変更していません。
- 結果：
  - git statusで、変更されたファイルが `app/mcp_server.py` だけであることを確認しました。
  - `uv run python -m app.mcp_agent --list-tools` を実行すると、モデルに見えているツールが 2 個になり、`glossary_get_lecture_summary` が増えていることを確認できました。
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか?"` を実行したところ、`[tool call] glossary_get_lecture_summary({'lecture': 2})` が自動的に呼び出され、第2回の講義要点（ファインチューニングとLoRA）が正しく回答されました（入力 1,274 tokens / 出力 199 tokens / モデル応答 2 回）。
  - `uv run pytest -q` を実行したところ、第6回関連を含む 20 個のテストはすべてパス（passed）しました（過去の第1回課題ファイル `app/ask.py` を参照する 1 件のみ ImportError となりました。
- 気づき・疑問：
  - エージェント側のコードや設定ファイルを1文字も直していないのに、MCPサーバー側でツールを1行公開しただけで、起動時に自動で新しいツールの一覧を読み込み、質問内容に合わせて使い分けてくれたのがとても便利だと実感しました。
  - 疑問として、今回はツールが2個だけだったので迷わず選んでくれましたが、これが10個・20個と増えていった場合、説明文の書き方次第で間違ったツールを選んでしまうことがあるのか気になりました。
