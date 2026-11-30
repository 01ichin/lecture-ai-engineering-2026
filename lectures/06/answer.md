# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
- MCP サーバーに公開したツールと、その説明文：
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：

## 宿題

- 取り組んだレベル：基礎
- やったこと：ツールの追加
- 結果：
(aie2026-exercises) @01ichin ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.agent --mcp --list-tools
モデルに見えているツール: 2 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  
  用語集の番号もカッコ書きで返す。
  引数: {"query": {"title": "Query", "type": "string"}}

[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}
(aie2026-exercises) @01ichin ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.agent --mcp --trace "第2回では何を学びますか？"
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**について学びます！

おもな内容は次のとおりです。

1. **事前学習とファインチューニングの違い**
   - すでに広く言葉を学んだ（事前学習）AIモデルに、目的のデータ（例：お店のFAQなど）を追加で学習させて、自分の用途にぴったり合うように調整する方法（ファインチューニング）を学びます。
   - どんなときに向いていて、どんなときに向いていないのか（新しすぎる情報や変わる情報は別のやり方がいいことなど）も知ることができます。

2. **SFT（教師あり微調整）**
   - 人間が用意した「入力と、それに続く正しい答え（出力）」のペアを使って学習させる方法を学びます。データの質や形式がとても大切になります。

3. **PEFTとLoRA（ローラ）**
   - AIモデルのすべてのパラメータ（頭脳のパーツ）を学習させると大変（お金も時間もかかる）なので、**「一部分だけ」を効率よく学習させる仕組み（LoRA）**を学びます。これにより、パソコンのメモリを大きく節約できます。
   - ※おまけ（発展）として、さらにモデルを軽くする「QLoRA」についても触れます。

4. **演習で実際にためしてみる**
   - Google Colabという仕組みを使って、小さなAIモデル（Qwen3.5-0.8B）を架空のFAQデータでLoRA学習させます。
   - 「学習する前」と「学習した後」で、決まった形式（JSONなど）できれいに答えられるようになるかを比べます。
   - あわせて、AIがまちがった情報を自信満々に出してしまう「過学習」や「ハルシネーション」にも注意することを学びます。

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[time] 回答完了まで 4.38 秒（検索・埋め込みを含む）
[usage] 入力 1,408 tokens / 出力 415 tokens / モデル応答 2 回
[cost] 生成APIの推定コスト: $0.001460 USD（埋め込み・索引構築分は含まない）
(aie2026-exercises) @01ichin ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run pytest -q
..................                                                         [100%]
18 passed in 4.75s
(aie2026-exercises) @01ichin
- 気づき・疑問：ツールを追加することでエージェントの動きを変えられることが分かった。とりあえず追加はできたが自由にツールを追加するには試行錯誤が必要そうである。
