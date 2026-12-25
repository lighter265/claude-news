# GitHub Trending — ローカルLLM記事 全数要約 — 2026-12-26

## ローカルLLM関連リポジトリ

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | AI向けプロンプトの共有・収集ライブラリ — (原文: f/prompts.chat) | • 旧称「Awesome ChatGPT Prompts」で、コミュニティのプロンプトを共有・検索・収集できる<br>• ChatGPT、Claude、Geminiのほか、LlamaやMistralなどのモデルでも利用できるとしている<br>• 無料のオープンソースで、組織内でのセルフホストにも対応する<br><br>特定のモデルに依存しないプロンプト集で、ローカルLLMの実行基盤そのものではない。セルフホストできるため、プロンプトを外部に出さずに組織内で管理したい場合の選択肢になる。 | https://github.com/f/prompts.chat |
| 2 | 100以上のLLM APIを統一形式で呼び出すAIゲートウェイ — (原文: BerriAI/litellm) | • 100以上のLLM APIを、OpenAI形式または各社のネイティブ形式で呼び出せる<br>• コスト追跡、ガードレール、負荷分散、ログ記録の機能を備える<br>• Rust製コアとPython SDKで構成され、セルフホストに対応する<br><br>Bedrock、Azure、OpenAI、Anthropic、VertexAIなどのクラウドAPIに加え、vLLMやNVIDIA NIMも対応先に挙げている。自前で運用する推論サーバーとクラウドのモデルを同じ窓口で扱えるため、両者を併用する構成で接続や利用状況の管理をまとめやすい。 | https://github.com/BerriAI/litellm |

## ⚠ Reddit r/LocalLLaMA（取得失敗）

本日の取得は失敗しました（RuntimeError: donsetch exited 3: ）。Redditの記事は掲載していません。
