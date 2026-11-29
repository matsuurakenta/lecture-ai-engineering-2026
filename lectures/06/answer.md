# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：  glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：サーバーのツール名にはサーバー名が付いて区別され、質問に応じて複数の MCP ツールが呼び出されることを確認した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->
### 基礎
- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`に`server.tool()(tools.get_lecture_summary)`を追加
- 結果：
```
uv run python -m app.mcp_agent --trace "講義の第２回について教えて"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
AIエンジニアリング講座（AIE2026）の第2回についてご案内します。

第2回では**「ファインチューニングとLoRA」**をテーマに、以下の内容を学びます。

~略~

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,940 tokens / 出力 395 tokens / モデル応答 2 回
```

### 実装
- 取り組んだレベル：実装
- やったこと：`make_quiz` を `app/mcp_server.py` で公開し、指定した回の用語がない場合は確認問題を作れない旨のメッセージを返すようにした。第2回と第99回のクイズを `--trace` 付きで依頼した。
- 結果：  
引数範囲内
```
uv run python -m app.mcp_agent --trace "講義の第２回のクイズ作って"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回の確認問題をお届けします！復習にぜひ挑戦してみてください。

**【確認問題】**
Q: 「過学習」の意味は？

---
~略~

```
引数範囲外
```
uv run python -m app.mcp_agent --trace "講義の第99回のクイズ作って"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第99回という回は用語集に登録されていないため、確認問題を作成することができません。

講義の回番号を確認して、もう一度教えていただけますでしょうか？

--- trace ---
[tool call]   glossary_make_quiz({'lecture': 99})
[tool return] glossary_make_quiz -> 第99回の用語が用語集にないため、確認問題を作れません。…
[usage] 入力 5,613 tokens / 出力 53 tokens / モデル応答 2 回
```
### 発展
- 取り組んだレベル：発展
- やったこと：Codex の MCP サーバーの設定方法を公式ドキュメントで調べ、演習の `app/mcp_servers.json` と比較した。調査日：2026年11月26日。
- 結果：
    - 設定を書く場所：  
`~/.codex/config.toml`：ユーザーの各プロジェクトに共通  
`.codex/config.toml` プロジェクト内の左記ファイルはそのプロジェクト用
Codex は TOML 形式の `config.toml` で設定する。

    - コマンドで起動する例：
  ```toml
    [mcp_servers.glossary]
    command = "uv"
    args = ["run", "python", "-m", "app.mcp_server"]
  ```

    - URL に接続する例：

  ```toml
  [mcp_servers.aws]
  url = "https://knowledge-mcp.global.api.aws"
  ```
    - 有効になる範囲：  
    `config.toml`の記載場所次第。Codexすべてで有効にするか、プロジェクト単位で有効にするかを決められる。

  参照：[Codex の MCP 設定](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)、[Codex の設定の基本](https://learn.chatgpt.com/docs/config-file/config-basic)、[OpenAI Docs MCP](https://developers.openai.com/learn/docs-mcp)。
- 気づき・疑問：  
演習は JSON の `mcpServers` にサーバーを記述し、Codex は TOML の `[mcp_servers.名前]` に記述する。どちらもコマンド起動には `command` と `args`、外部サーバーへの接続には `url` を使う。
