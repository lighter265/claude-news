# 技術ニュース要約 — 2026-12-19

## 📌 今日の3行サマリ

- Google DeepMind で AI の解釈可能性（interpretability）チームを率いていた Neel Nanda 氏が退職を表明し、HN で最多の 112 ポイント・コメント 114 件を集めた。
- JR東日本の「えきねっと」への不正アクセスで、1万3336人分の JRE ID が漏えいしたと報じられ、JRE ID によるログインなどが停止している。
- 分散データベース CockroachDB が、今後の新バージョンをクローズドソースにすると公式ブログで発表した。

## GitHub Trending

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | Gemini API 向けのスキル集「gemini-skills」 — (原文: google-gemini/gemini-skills) | • Google の公式 Organization が公開しているリポジトリである。<br>• Gemini API や SDK、モデル・エージェントとのやり取りに使う「スキル」のライブラリとしている。<br>• README は、学習時点で知識が固定される LLM の弱点を補う狙いを説明している。<br><br>ライブラリや推奨される書き方は日々変わるため、最新の使い方をエージェントに渡す仕組みが各社で整えられつつある。対応するエージェントや導入手順は README で確認したい。 | https://github.com/google-gemini/gemini-skills |
| 2 | 運転支援をアップグレードする「openpilot」 — (原文: commaai/openpilot) | • comma.ai が開発する、ロボティクス向けの OS と位置付けたプロジェクトである。<br>• 現在は 325 車種以上の運転支援システムを拡張できるとしている。<br>• 車で使うには、対応デバイス「comma four」などが必要と説明している。<br><br>オープンソースの運転支援ソフトとして長く開発が続いているプロジェクトである。公道での利用には各国の法規や安全面の確認が欠かせないため、対応車種と条件は公式ドキュメントで確かめたい。 | https://github.com/commaai/openpilot |

## Hacker News

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | Google で AI 解釈可能性チームを 3 年率いた研究者が退職を表明 — (原文: I resigned from Google today. I ran the AI interpretability team for 3 years) | • Neel Nanda 氏の X への投稿で、取得時点の HN で最多の 112 ポイント・コメント 114 件。<br>• 本人は Google で AI の解釈可能性チームを 3 年間率いていたとしている。<br>• HN には、本人名義とみられる The Guardian の寄稿や、「AI チェルノブイリ」を警告して退職したとする同紙の記事も投稿されている。<br><br>解釈可能性は、AI モデルの内部で何が起きているかを理解しようとする研究分野で、安全性研究の柱の一つである。退職の理由や主張の詳細は、本人の投稿と寄稿で確認したい。 | https://twitter.com/NeelNanda5/status/2134011578966216936 |
| 2 | RTX 3090 1 枚で Mistral 5 Nano (95B) を毎秒 107.9 トークンで動かす「chonk.cpp」 — (原文: Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)) | • GitHub で公開されたプロジェクトの Show HN で、73 ポイント・コメント 17 件。<br>• 95B パラメータのモデルを、RTX 3090 1 枚で動かしたとしている。<br>• 生成速度は毎秒 107.9 トークンと示している。<br><br>一世代前の消費者向け GPU で大型モデルを動かす工夫は関心を集めやすい。量子化の方式や精度への影響など、数値の前提条件はリポジトリで確認したい。 | https://github.com/V3sr/chonk.cpp |
| 3 | CockroachDB の新バージョンはクローズドソースに — (原文: New versions of CockroachDB are going to be closed source) | • Cockroach Labs の公式ブログの記事で、22 ポイント・コメント 9 件。<br>• 今後の新バージョンをクローズドソースにすると伝えている。<br>• 記事の URL には「source-code-protection」とある。<br><br>データベース製品ではライセンス変更が続いており、利用者は移行や継続利用の判断を迫られる場合がある。既存バージョンの扱いや適用時期は公式の説明で確認したい。 | https://www.cockroachlabs.com/blog/source-code-protection/ |
| 4 | Redis が GitHub での侵害を確認、乗っ取られたアカウントが署名鍵に到達 — (原文: Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key) | • knoxcall のブログ記事で、19 ポイント・コメント 3 件。<br>• Redis が GitHub 上での侵害を確認したと伝えている。<br>• 乗っ取られたアカウントがパッケージの署名鍵に影響したとしている。<br><br>署名鍵が関わる場合、配布物の信頼性そのものに影響しうるため、ソフトウェアサプライチェーンの観点で注目される。一次情報は Redis 側の発表で確認し、影響するバージョンや鍵の更新状況を把握したい。 | https://knoxcall.com/blog/article/redis-github-breach-package-signing-key |
| 5 | Meta のモデル「Muse Glimmer 1.5 30B」が Hugging Face に公開 — (原文: Muse Glimmer 1.5 30B) | • Hugging Face のモデルページで、11 ポイント・コメント 3 件。<br>• 「meta-models」Organization から公開された 30B 規模のモデルである。<br>• Meta の研究ブログによる「Muse Glimmer 1.5」の紹介記事も別に投稿されている。<br><br>重みが公開されたモデルであれば、手元での検証や派生モデル作りに使える可能性がある。ライセンスや性能評価は、モデルカードと公式ブログで確認したい。 | https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B |
| 6 | GitHub Apps が Actions のワークフローを認証情報として信頼可能に — (原文: GitHub Apps now trust Actions workflows as credentials) | • GitHub 公式の Changelog で、3 ポイント。<br>• GitHub Apps が Actions のワークフローを認証情報として扱えるようになったとしている。<br>• 2026-12-18 付けの更新である。<br><br>長期間有効な秘密鍵を CI に置かずに済む方向の変更とみられ、鍵管理の負担軽減につながる可能性がある。設定方法や信頼条件の指定は Changelog で確認したい。 | https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/ |
| 7 | エージェントを介した AI 研究で人間の監督を測る — (原文: Staying in the loop: Measuring human oversight of agent-mediated Al research) | • OpenAI の公式記事で、3 ポイント。<br>• AI エージェントが研究を担う場面での、人間による監督の度合いを測る取り組みを扱っている。<br>• タイトルは「ループにとどまる（Staying in the loop）」としている。<br><br>研究の自動化が進むほど、人間が判断に関われているかをどう確認するかが課題になる。測定の方法と結果は記事本文で確認したい。 | https://openai.com/index/human-oversight-of-ai-research/ |
| 8 | GL.iNet の修正済み MediaTek ドライバで WPA2/WPA3 を回避する「PiSKuit」 — (原文: PiSKuit: WPA2/WPA3 Bypasses (and More) on GL.iNet's Fixed Mediatek Driver) | • 個人ブログのセキュリティ記事で、3 ポイント。<br>• GL.iNet 製品の MediaTek ドライバで、WPA2/WPA3 を回避できる問題を報告している。<br>• タイトルでは、そのほかの問題も含むとしている。<br><br>無線 LAN の暗号化を回避される場合、同じネットワーク内の通信が危険にさらされうる。対象機種を使っている場合は、ファームウェアの更新状況を確認したい。 | https://subjective.work/blog/piskuit/en.html |

## InfoQ Japan

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | Amazon EKS、アップグレード後 7 日以内なら Kubernetes のバージョンをロールバック可能に | • InfoQ の Renato Losio 氏による記事。<br>• Amazon EKS に、Kubernetes のバージョンを戻せる新機能が加わったと伝えている。<br>• ロールバックできるのは、アップグレードから 7 日以内としている。<br><br>これまでクラスタのバージョンアップは一方通行で、慎重な事前検証が求められてきた。戻せる範囲や制約を確認したうえで、アップグレード手順に組み込みたい。 | https://www.infoq.com/jp/news/2026/12/eks-version-rollback/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global |
| 2 | Google が A2UI v0.9 をリリース、フレームワークに依存しない生成 UI | • InfoQ の Daniel Curtis 氏による記事。<br>• Google が A2UI のバージョン 0.9 をリリースしたと伝えている。<br>• 移植可能で、フレームワークに依存しない生成 UI と位置付けている。<br><br>AI エージェントが画面を組み立てて返す「生成 UI」は、各社で仕組み作りが進んでいる分野である。対応するクライアントや仕様の安定度は、記事と公式ドキュメントで確認したい。 | https://www.infoq.com/jp/news/2026/12/google-a2ui-genui/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global |

## はてなブックマーク (tech)

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 2026 年のローカル LLM まとめ | • 「きしだのHatena」の記事で、この日最多の 238 users を集めた。<br>• 2026 年のローカル LLM の動向を 1 年分振り返っている。<br>• タグには「コーディング」「価格」なども付いている。<br><br>手元の PC で動かせるモデルの性能や、機材の価格は 1 年で大きく変わった。年末に全体像をつかむ資料として読まれているようだ。 | https://nowokay.hatenablog.com/entry/2026/12/18/030822 |
| 2 | Yahoo! JAPAN ID 新規登録時の LINE 連携は「必須ではない」、LINEヤフーが告知を修正 | • ITmedia NEWS の記事で、155 users。<br>• 新規登録時の LINE アカウント連携について、LINEヤフーが告知を修正したと伝えている。<br>• 連携は「必須ではない」と説明が改められたという。<br><br>タグには「これはひどい」も付いており、当初の告知への反発がうかがえる。新規登録の手順や連携の扱いは公式の案内で確認したい。 | https://www.itmedia.co.jp/news/article/2612/18/2000004184/ |
| 3 | 住所を持たずに配送できる、個人情報を手放す設計 | • Zenn の記事で、はてブでも 148 users を集めた。<br>• サービス側が利用者の住所を保持せずに、配送を実現する設計を扱っている。<br>• タグには「設計」「セキュリティ」「EC」などが付いている。<br><br>保持するデータを減らせば、漏えい時の被害や管理の負担を抑えやすくなる。個人情報の漏えいが相次ぐなか、設計段階で持たない選択肢として参考になりそうだ。 | https://zenn.dev/pandanoir/articles/payment-token-official-name |
| 4 | 「えきねっと」に不正アクセス、1万3336人分の JRE ID が漏えい | • INTERNET Watch の記事で、143 users。<br>• JR東日本の「えきねっと」への不正アクセスで、1万3336人分の JRE ID が漏えいしたと伝えている。<br>• JRE ID によるログインや一部機能が停止中だという。<br><br>多くの人が使う鉄道予約サービスに関わるため、影響は広い。利用者は公式の案内を確認し、同じパスワードを他のサービスで使い回している場合は変更しておきたい。 | https://internet.watch.impress.co.jp/docs/news/2166125.html |
| 5 | 1Password の自動入力機能に情報漏えいのおそれ、設定の確認を | • ASCII.jp の記事で、133 users。<br>• パスワード管理ツール 1Password の自動入力機能に、情報漏えいのおそれがあると伝えている。<br>• タグには「AI」「ブラウザ」「設定」などが付いている。<br><br>自動入力は便利な反面、意図しないページで情報が入力される危険と隣り合わせである。記事の案内に沿って、自分の設定を見直しておきたい。 | https://ascii.jp/elem/000/004/462/4462158/ |
| 6 | 相次ぐサイバー攻撃を受け、年末年始にサービスを「計画停止」する動きが広がる | • ITmedia NEWS の記事で、130 users。<br>• 年末年始にサービスをあえて止める企業が増えていると伝えている。<br>• 背景として、相次ぐサイバー攻撃を挙げている。<br><br>休暇中は監視や対応の人手が減り、攻撃を受けた際の被害が広がりやすい。利用者側も、年末年始の停止予定を事前に確認しておくと安心だ。 | https://www.itmedia.co.jp/news/article/2612/18/2000004180/ |
| 7 | AI 時代でも学び続ける | • note の記事で、129 users。<br>• AI が普及した時代に、エンジニアが学び続ける意味を扱っている。<br>• タグには「学習」「考え方」「仕事」などが付いている。<br><br>AI に任せられる作業が増えるなか、何を自分で身につけるべきかは多くの開発者の関心事である。Zenn でも同じテーマの記事が読まれている。 | https://note.com/suthio/n/n0d5f1fd7ea09 |
| 8 | 30 分でわかる『データ指向アプリケーションデザイン』第 2 版 | • xerial.org のスライド資料で、103 users。<br>• 書籍『データ指向アプリケーションデザイン』第 2 版の内容を 30 分で紹介している。<br>• 2026-12-17 の発表資料とみられる。<br><br>同書はデータベースや分散システムの設計を学ぶ定番書として知られる。全体像を先につかんでから本編を読む際の手引きになりそうだ。 | https://xerial.org/slides/2026-12-17-ddia2-in-30min/ |

## Zenn

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 週明けに出勤したら CI の LLM 料金が 15 万円に | • TimeTree の記事で、今回掲載した Zenn 記事の中で最多の 132 いいね。<br>• CI で動かしていた LLM の料金が、週末のうちに 15 万円まで膨らんだ経験を扱っている。<br>• URL からは、週末に処理がループしたことが原因とうかがえる。<br><br>LLM を自動処理に組み込むと、不具合がそのまま費用に跳ね返る。利用上限の設定や異常検知など、事前の備えを見直すきっかけになりそうだ。 | https://zenn.dev/timetree/articles/ci-llm-cost-weekend-loop |
| 2 | E2E テストを AI に丸投げする前の整備 | • レバテックの記事で、73 いいね。<br>• E2E テストを AI に任せる前に、整えておくべきことを扱っている。<br>• 「丸投げ」の前段階に焦点を当てている。<br><br>AI にテストを書かせても、環境やデータが整っていなければ安定しない。導入前の準備として何が必要かを考える材料になる。 | https://zenn.dev/levtech/articles/c022b2c9d5c019 |
| 3 | AI 駆動開発の認知負荷を下げるための工夫 | • 個人の記事で、43 いいね。はてブでも 30 users を集めた。<br>• AI を使った開発で増える認知負荷を、どう下げているかを紹介している。<br>• 筆者自身が実践している工夫をまとめている。<br><br>AI が生成するコードや情報の量が増えるほど、人が確認する負担は大きくなる。Hacobu の記事など、同じテーマの投稿が相次いでいる。 | https://zenn.dev/choimake/articles/ai-dev-cognitive-load-tips |
| 4 | 大規模言語モデル「Noetra-226B-A20」の開発：事後学習と生成の高速化 | • Noetra の技術ブログで、36 いいね。<br>• 自社開発の大規模言語モデル「Noetra-226B-A20」を扱っている。<br>• 事後学習と、生成の高速化に焦点を当てている。<br><br>同じブログでは、事前学習と長いコンテキストへの対応を扱った「Noetra-110B」の記事も公開されている。国内でのモデル開発の工程を知る資料になりそうだ。 | https://zenn.dev/noetra_techblog/articles/090c0938ed32b7 |
| 5 | 自作 RDB で学ぶストレージ管理 | • 個人の記事で、34 いいね。<br>• リレーショナルデータベースを自作しながら、ストレージ管理を学ぶ内容である。<br>• データの格納方法など、DB の内部構造に踏み込んでいる。<br><br>普段は意識しない DB の内部も、手を動かして作ると理解しやすい。性能問題の原因を考える際の土台にもなりそうだ。 | https://zenn.dev/sumasate_tec/articles/learn-rdb-storage-management |
| 6 | GitHub の新機能「PR artifacts」を試す | • 個人の記事で、30 いいね。<br>• GitHub の新機能である PR artifacts を、いろいろ試した内容である。<br>• 実際に動かした結果をもとにしている。<br><br>プルリクエストまわりの新機能は、レビューの進め方に影響しうる。公式ドキュメントとあわせて読むと、使いどころをつかみやすい。 | https://zenn.dev/peoplex_blog/articles/github-pr-artifacts |
| 7 | AI 時代にエンジニアは何を勉強すべきか、ジュニアの目線から | • 個人の記事で、30 いいね。<br>• AI 時代にエンジニアが何を学ぶべきかを論じている。<br>• 経験の浅いジュニアの立場から語っている。<br><br>はてブでも「AI 時代でも学び続ける」が読まれており、学び方への関心は高い。経験年数によって見え方が違う点も含めて読みたい。 | https://zenn.dev/satto_workspace/articles/fb42320d69f5d6 |
| 8 | Cloudflare 公式 MCP サーバーを Claude につなぎ、不正アクセス調査を一度の質問で | • 個人の記事で、29 いいね。<br>• Cloudflare 公式の MCP サーバーを Claude に接続している。<br>• 不正アクセスの調査を、一度の質問で済ませる使い方を紹介している。<br><br>ログの確認や集計を AI に任せれば、調査の初動を早められる可能性がある。一方で、権限の範囲や結果の検証は人が確認しておきたい。 | https://zenn.dev/nanasess/articles/cloudflare-mcp-claude |
