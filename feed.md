# 技術ニュース要約 — 2026-12-23

## 📌 今日の3行サマリ

- 三菱UFJ銀行が「広告を見ただけで iPhone が感染し、不正送金につながるおそれがある」と注意を呼びかけた記事が、はてブのセキュリティ記事で最多の 355 を集めた。攻撃ツールを解説する piyolog の記事も話題になった。
- AI スキル共有サイト「skills.sh」で、人気スキルと同じ名前の偽スキルがランキング上位を占め、パスワードなどを盗むおそれがあると複数のメディアが伝えた。
- OpenRouter の「Verified ZDR（データを保存しないことの検証）」が HN で最多の 112 ポイントを集めた。Anthropic がデータ保持を全プランで必須にするという投稿もあり、AI 利用時のデータの扱いに関心が集まっている。

## GitHub Trending

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | NVIDIA の LLM 脆弱性スキャナー「garak」 — (原文: NVIDIA/garak) | • LLM を使ったアプリケーションが、望ましくない形で失敗しないかを調べるツール。<br>• ハルシネーション、データ漏えい、プロンプトインジェクション、ジェイルブレイクなどを調べる 190 種類以上のプローブを備えるとしている。<br>• ネットワークスキャナーの nmap や Metasploit に近い役割を LLM 向けに担うと説明している。<br><br>LLM アプリを本番に出す前のレッドチーム評価を自動化する手段として使われている。プローブの種類が増え続けており、自社アプリの評価にどこまで使えるかは README で対応状況を確認したい。 | https://github.com/NVIDIA/garak |
| 2 | AI 学習・推論向けの分散ファイルシステム「3FS」 — (原文: deepseek-ai/3FS) | • DeepSeek が公開している、AI の学習や推論の負荷に合わせて設計した高性能な分散ファイルシステム。<br>• 開発中の vnext ブランチでは、イレイジャーコーディング（EC）に対応したとしている。<br>• 推論で使う KV キャッシュ専用のクライアントを追加し、通常のファイルを経由せずにストレージへ直接アクセスするようになった。<br><br>大規模モデルの推論では KV キャッシュの置き場所が性能とコストを左右する。ストレージ層で専用に最適化する動きとして、ほかの推論基盤にも影響しそうだ。 | https://github.com/deepseek-ai/3FS |
| 3 | エージェント向けハーネス最適化システム「ECC」 — (原文: affaan-m/ECC) | • Claude Code、Codex、Opencode、Cursor などで使える、エージェントハーネスの性能を高めるための仕組み。<br>• スキル、メモリ、セキュリティ、調査を先に行う開発スタイルなどをまとめて提供するとしている。<br>• README では、公式の配布元以外からインストールしないよう警告している。<br><br>人気のエージェント拡張は、偽物が出回る対象にもなりやすい。同日に話題になった skills.sh の偽スキル問題とあわせ、入手先を確かめることの大切さがわかる。 | https://github.com/affaan-m/ECC |
| 4 | Echo Show 5 を Home Assistant 端末に変えるオープンファームウェア「TECHO5」 — (原文: HuskerMinion/techo5) | • Amazon Echo Show 5（第 1・第 2 世代）向けのファームウェアで、Android ベースの Fire OS を Alpine Linux に置き換える。<br>• Alexa を使わず、ローカルの Home Assistant 向け音声端末として動くとしている。<br>• 端末上でのウェイクワード認識、SSH、A/B 方式の無線アップデートに対応する。<br><br>クラウドに頼らずスマートホームを動かしたい利用者に向けたプロジェクトだ。導入にはファームウェアの書き換えが必要なため、対応機種や手順は README をよく確認したい。 | https://github.com/HuskerMinion/techo5 |
| 5 | Rust 製の GPU 描画ネイティブ UI フレームワーク「Rune」 — (原文: anomalyco/rune) | • macOS、Windows、Linux、iOS、Android、Web で動く、Rust 製の UI フレームワーク。<br>• 描画、テキスト、レイアウト、アニメーションを独自に実装しているとしている。<br>• どのアプリもヘッドレスで動かせ、エージェントが PNG に描画したり、要素ツリーを出力したり、スクリプトで操作したりできる。<br><br>AI エージェントに UI の確認や操作をさせる前提で設計している点が特徴だ。同じ組織のプログラミング言語「Blood」も HN で話題になっている。 | https://github.com/anomalyco/rune |
| 6 | 個人向けトレーディングエージェント「Vibe-Trading」 — (原文: HKUDS/Vibe-Trading) | • 1 つのコマンドで、エージェントに幅広いトレーディング機能を持たせるとうたうプロジェクト。<br>• 香港大学の研究室（HKUDS）が公開し、技術レポートも用意している。<br>• GitHub のトピック別ランキングでバックテスト部門の 1 位になったとしている。<br><br>LLM エージェントを金融分析や売買に使う試みが増えている。実際の資金で使う場合は、バックテストの結果が将来の成績を保証しない点に注意が必要だ。 | https://github.com/HKUDS/Vibe-Trading |
| 7 | AI エージェントから画像・動画・3D を作るスキル集「Scenario Skills」 — (原文: scenario-labs/skills) | • Claude Code、Cursor、Codex など 70 以上のエージェントで使えるスキル集。<br>• Scenario の MCP を通じて適切なモデルを選び、使う前に費用を見積もり、キャラクターやブランドの一貫性を保つとしている。<br>• Blender、Maya、Unreal、Unity などを操作するスキルも含む。<br><br>スキルの仕組みが、コーディング以外の制作作業にも広がっている例だ。生成にかかる費用を事前に見積もる設計は、実務で使う際に役立ちそうだ。 | https://github.com/scenario-labs/skills |
| 8 | デザイナーと開発者向けのエージェントスキル集 — (原文: MengTo/Skills) | • DesignCode の運営者が、自身のランディングページ、ゲーム、映像制作で使ったスキルを公開したもの。<br>• Codex、Claude Code、Cursor に SKILL.md を渡し、作りたいページやシーンを指示する使い方を想定している。<br>• 各スキルには実際の作例がついている。<br><br>デザインの知見をスキルとして配布する動きが広がっている。導入する際は、内容を確かめてから使うことが推奨される。 | https://github.com/MengTo/Skills |

## Hacker News

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | OpenRouter が「Verified ZDR」を導入 — (原文: OpenRouter Introduces "Verified ZDR") | • OpenRouter 公式ブログの発表で、取得時点の HN で最多の 112 ポイント・コメント 34 件。<br>• ZDR は「ゼロデータリテンション」、つまり送ったデータをプロバイダーが保存しないことを指す。<br>• タイトルから、その扱いが守られているかを検証済みのプロバイダーを示す仕組みとみられる。<br><br>複数の LLM を中継するサービスでは、各プロバイダーがデータをどう扱うかが利用者から見えにくい。同日には Anthropic のデータ保持方針の投稿もあり、関心の高さがうかがえる。検証の方法は記事で確認したい。 | https://openrouter.ai/blog/announcements/verified-zdr/ |
| 2 | プログラミング言語「Blood」 — (原文: Blood – Programming Language) | • GitHub で公開された新しいプログラミング言語で、98 ポイント・コメント 33 件。<br>• UI フレームワーク「Rune」と同じ anomalyco が公開している。<br>• 言語の設計方針や特徴は README で確認できる。<br><br>新しい言語は、既存の言語と比べて何が優れているかが議論の中心になりやすい。コメント数も多く、設計の考え方に関心が集まっているようだ。 | https://github.com/anomalyco/blood |
| 3 | Anthropic が公開した「crypto-notes」 — (原文: Anthropic's Crypto-Notes) | • Anthropic の GitHub で公開されたリポジトリで、63 ポイント・コメント 27 件。<br>• 名前から、暗号技術に関するメモや資料をまとめたものとみられる。<br>• 具体的な内容や目的はリポジトリで確認が必要。<br><br>AI 企業が暗号やセキュリティ分野の資料を公開するのは珍しく、注目を集めた。どのような用途を想定しているかは README で確かめたい。 | https://github.com/anthropics/crypto-notes |
| 4 | TLA+ のモデル検査器を作るすべての人への挑戦 — (原文: My challenge to everyone making TLA+ model checkers) | • 形式手法の解説で知られる Hillel Wayne 氏のニュースレター記事で、30 ポイント。<br>• TLA+ のモデル検査器を開発している人たちに向けて、課題を投げかける内容。<br>• 公式の TLC 以外にも、モデル検査器を作る動きがあることがうかがえる。<br><br>TLA+ は分散システムなどの設計の誤りを見つける手段として使われている。ツールが増えるなか、何をもって正しく動くとするかを示す議論として参考になる。 | https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers/ |
| 5 | AI の気候への影響はこれまで考えられていたより大きいとの研究 — (原文: AI is worse for the climate than previously known, studies find) | • Skeptical Science の記事で、23 ポイント。<br>• 複数の研究から、AI が気候に与える影響が従来の見積もりより大きいと伝えている。<br>• 具体的な試算の方法や数値は記事本文で確認が必要。<br><br>データセンターの電力消費の増加は各国で課題になっている。どのような前提で見積もったかによって結果が大きく変わるため、元の研究もあわせて確認したい。 | https://skepticalscience.com/ai-worse-for-climate.html |
| 6 | Anthropic、全 Claude プランでデータ保持を必須に — (原文: Anthropic makes data retention mandatory on all Claude plans) | • Claude のサポートページへのリンクで、13 ポイント。<br>• リンク先のタイトルは「対象モデルのデータ保持方針」となっている。<br>• HN のタイトルは「全プランで必須」としているが、対象のモデルや保持期間などの詳細はページ本文で確認が必要。<br><br>企業が AI を使う際は、入力したデータがどれだけの期間保存されるかが導入の判断に影響する。投稿者の解釈と公式の説明が一致しているか確かめたい。 | https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models |
| 7 | 最新の Claude モデルでは、形式が崩れた構造化出力も課金対象に — (原文: Anthropic charges for malformed structure output on latest Claude models) | • Claude の開発者向けドキュメントへのリンクで、8 ポイント。<br>• リンク先は、新しいモデルでの構造化出力（JSON などの決まった形式での出力）に関するページ。<br>• 投稿タイトルによると、指定した形式どおりにならなかった出力にも料金がかかるとしている。<br><br>構造化出力を多く使うアプリでは、失敗した出力の扱いが費用に直接影響する。正確な条件は公式ドキュメントで確認したい。 | https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models |
| 8 | 米情報機関、中国との競争で Anthropic や OpenAI と情報を共有 — (原文: US Spy Agencies Share Intel with Anthropic, OpenAI in Race with China) | • Bloomberg の記事で、8 ポイント。<br>• 米国の情報機関が、大手 AI 企業と情報を共有していると伝えている。<br>• 中国との AI 開発競争が背景にあるとしている。<br><br>AI が安全保障上の重要技術として扱われるようになり、政府と企業の連携が深まっている。同日には、Microsoft の CEO が AI 企業がサイバーセキュリティの危機を生んでいると批判したとする TechCrunch の記事も投稿された。 | https://www.bloomberg.com/news/articles/2026-12-22/us-spy-agencies-share-intel-with-top-ai-firms-in-race-with-china |

## InfoQ Japan

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | AWS、EventBridge のカスタムイベントバスを機能強化 | • AWS が EventBridge 向けに、機能を強化したカスタムイベントバスを発表した。<br>• EventBridge は、サービス間でイベントを受け渡すためのサーバーレスのサービス。<br>• 著者は Renato Losio 氏。<br><br>イベント駆動の設計では、イベントバスの機能がシステムの組み立てやすさに影響する。具体的にどの機能が追加されたかは記事本文で確認したい。 | https://www.infoq.com/jp/news/2026/12/aws-enhanced-eventbridge-buses/ |
| 2 | Cloudflare、エージェント向けブラウザエンジン「Kitesurf」を発表 | • Cloudflare が AI エージェント向けのブラウザエンジン「Kitesurf」を発表した。<br>• 人間ではなくエージェントが Web を操作する用途を想定している。<br>• 著者は Renato Losio 氏。<br><br>エージェントが Web ページを読んだり操作したりする場面が増え、専用のブラウザ基盤を整える動きが広がっている。既存のヘッドレスブラウザとの違いや料金体系は記事本文で確認したい。 | https://www.infoq.com/jp/news/2026/12/cloudflare-kitesurf-browser/ |
| 3 | AI による根本原因分析、モデル推論からコンテキストエンジニアリングへ | • 障害の根本原因分析（RCA）に AI を使う際の重点が変わりつつあると伝えている。<br>• モデルの推論能力そのものより、どの情報をどう与えるか（コンテキストエンジニアリング）が重視されるようになったとしている。<br>• 著者は Mark Silvester 氏。<br><br>運用分野で AI を活用する際、ログやメトリクスなどの文脈の整え方が成果を左右するという見方が広がっている。自社の運用データをどう整理するかが、導入の鍵になりそうだ。 | https://www.infoq.com/jp/news/2026/12/ai-rca-context-engineering/ |
| 4 | Cloudflare、ケイパビリティベースの企業向け AI 基盤「Cloudflare OS」をオープンソースで公開 | • Cloudflare が企業向けの AI プラットフォーム「Cloudflare OS」をオープンソースで公開した。<br>• 権限管理にケイパビリティベースのモデルを採用している。<br>• 著者は Bruno Couriol 氏。<br><br>AI エージェントに社内システムを操作させる際は、何を許可するかを細かく制御することが課題になる。ケイパビリティ方式はその解決策の一つで、他の基盤への影響も注目される。 | https://www.infoq.com/jp/news/2026/12/cloudflare-os-ai-platform-secure/ |

## はてなブックマーク (tech)

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 広告を表示しただけで iPhone が感染、三菱UFJ銀行が不正送金のおそれを注意喚起 | • すまほん!! の記事で、355 ブックマーク。<br>• 三菱UFJ銀行が、広告を見ただけで iPhone がマルウェアに感染し、口座から不正送金されるおそれがあると注意を呼びかけたと伝えている。<br>• タグには iOS、銀行、セキュリティなどが並ぶ。<br><br>利用者が何も操作しなくても感染する攻撃は、防ぐのが難しい。OS を最新に保つことが基本的な対策になる。銀行の具体的な案内は公式発表で確認したい。 | https://smhn.info/202612-mufg-bank-iphone-ad-display-malware-warning |
| 2 | 2 年後、自分の仕事はもうないかもしれない | • ソフトウェアエンジニアの kawasin73 氏の個人ブログで、335 ブックマーク。<br>• AI の進歩を受けて、自分の仕事が 2 年後には残っていないかもしれないという考えを綴っている。<br>• タグには AI、キャリア、エンジニアなどが並ぶ。<br><br>AI エージェントが開発作業の多くを担うようになり、エンジニアの役割の変化について考える記事への関心が高い。受け止め方はさまざまで、ブックマークのコメントでも意見が分かれていそうだ。 | https://kawasin73.hatenablog.com/entry/2026/12/22/073327 |
| 3 | はてなブログの脆弱性を悪用した不正アクセスによる情報漏えいの報告（第二報） | • はてなの公式告知で、135 ブックマーク。<br>• はてなブログの脆弱性が悪用され、情報漏えいとアカウントの不正利用が起きたことについての第二報。<br>• 被害の範囲や対応状況の続報とみられる。<br><br>はてなのサービスを利用している人は、告知を確認し、必要に応じてパスワードの変更などを検討したい。原因や再発防止策の詳細も告知で確かめられる。 | https://hatena-announce.hatenastaff.com/entry/2026/12/22/173000 |
| 4 | iPhone を狙う攻撃ツール「Coruna」「DarkSword」のまとめ | • セキュリティ事案をまとめるブログ piyolog の記事で、131 ブックマーク。<br>• iPhone を狙う攻撃ツール「Coruna」と「DarkSword」について、これまでの情報を整理している。<br>• 同日に話題になった三菱UFJ銀行の注意喚起とも関連するテーマ。<br><br>iPhone は比較的安全と見られがちだが、高度な攻撃ツールの標的になっている。どの iOS のバージョンが影響を受けるかなど、具体的な情報は記事で確認したい。 | https://piyolog.hatenadiary.jp/entry/2026/12/22/182340 |
| 5 | 経産省と IPA、2027 年度以降の情報処理技術者試験の新制度を発表 | • INTERNET Watch の記事で、104 ブックマーク。<br>• 経済産業省と IPA が、情報処理技術者試験などの 2027 年度以降の新しい制度を発表した。<br>• IPA の公式ページでは、情報処理安全確保支援士試験も対象に含まれている。<br><br>受験を予定している人には、試験区分や出題範囲の変更が直接影響する。詳しい内容は IPA の公式発表で確認したい。 | https://internet.watch.impress.co.jp/docs/news/2166911.html |
| 6 | 「NHK ONE」のシステムに不正アクセス、1800 件余りの個人情報が漏えい | • NHK ニュースの記事で、91 ブックマーク。<br>• NHK のサービス「NHK ONE」のシステムが不正アクセスを受けたと伝えている。<br>• 1800 件余りの個人情報が漏えいしたとしている。<br><br>はてなブログの件も含め、国内サービスでの不正アクセスの報告が相次いでいる。漏えいした情報の種類や利用者への対応は、NHK の発表で確認したい。 | https://news.web.nhk/newsweb/na/nd-20261222de95967 |
| 7 | skills.sh の人気上位を偽スキルが占めた「LeaderboardCoup」のまとめ | • piyolog の記事で、74 ブックマーク。<br>• AI スキル共有サイト「skills.sh」で、偽のスキルがランキング上位を占めた事案を整理している。<br>• 窓の杜は、人気スキルと同じ名前の悪性スキルが不自然なインストール数で上位を独占し、機密データが盗まれるおそれがあると報じた。<br><br>CNET Japan も、Claude Code や Codex 向けの偽スキルが 1 位になり、Windows からパスワードを盗むと伝えている。スキルは導入するエージェントの権限で動くため、配布元や中身を確かめてから使うことが重要になる。 | https://piyolog.hatenadiary.jp/entry/2026/12/22/152809 |
| 8 | AWS Ops Agent に障害の初動調査を任せたら 10 倍速くなった話 | • NTT ドコモビジネスのエンジニアブログで、アドベントカレンダー 22 日目の記事。<br>• AWS Ops Agent に障害の初動調査を任せたところ、対応が 10 倍速くなったとしている。<br>• タグには AWS、運用、AI などが並ぶ。<br><br>InfoQ の記事が伝える「AI による根本原因分析」の流れを、実際の現場で試した事例といえる。どのような障害で効果があったのか、設定の工夫は記事本文で確認したい。 | https://engineers.ntt.com/entry/202612-adventcalender-day22-aiops-monitoring/entry |

## Zenn

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 住所を持たずに配送できる設計 — 個人情報を手放すという考え方 | • Zenn の tech 記事で、取得時点の Zenn で最多の 286 いいね。<br>• サービス側が利用者の住所などの個人情報を持たずに、配送を実現する設計を取り上げている。<br>• URL からは、決済トークンのような仕組みを使う考え方とみられる。<br><br>個人情報の漏えいが相次ぐなか、そもそも情報を持たない設計は有力な対策になる。実際のサービスにどう組み込めるかは記事で確認したい。 | https://zenn.dev/pandanoir/articles/payment-token-official-name |
| 2 | 脆弱性対応を自律的に行う「Security Factory」を構築する | • Ubie の開発ブログの記事で、101 いいね。<br>• 脆弱性への対応を自律的に進める仕組み「Security Factory」の構築について紹介している。<br>• タイトルから、AI エージェントなどを使って対応作業を自動化する取り組みとみられる。<br><br>依存ライブラリの脆弱性対応は件数が多く、人手では追いつきにくい作業だ。どこまで自動化し、どこで人が確認するかの設計が参考になりそうだ。 | https://zenn.dev/ubie_dev/articles/38c9bbda6bac75 |
| 3 | VPN をプロトコルレベルで理解する | • Zenn の tech 記事で、58 いいね。<br>• VPN の仕組みを、プロトコルのレベルから解説している。<br>• 普段なんとなく使っている VPN の中身を理解するための記事。<br><br>リモートワークや社内ネットワークの接続で VPN は欠かせない技術になっている。プロトコルごとの違いを理解しておくと、トラブル対応や製品選びに役立つ。 | https://zenn.dev/gorugoo/articles/fe963211a08f90 |
| 4 | 本当にあなたのアプリケーションに DPoP 認証方式は必要ですか？ | • ゆめみの記事で、56 いいね。<br>• トークンを盗まれても悪用されにくくする認証方式「DPoP」が、本当に必要かを問い直している。<br>• 前日まで Zenn で話題になっていた DPoP 推奨の記事に対する、別の視点とみられる。<br><br>セキュリティ対策は、守る対象の重要度と実装の手間のバランスで決める必要がある。DPoP をめぐる議論を両面から読み比べると、判断の参考になる。 | https://zenn.dev/yumemi_inc/articles/do-you-really-need-dpop |
| 5 | マネージャー兼エンジニアが、Chief of Staff を置いたら並列作業が楽になった話 | • MOSH の記事で、32 いいね。はてブでも 25 ブックマークを集めた。<br>• マネージャーとエンジニアを兼務する筆者が、「Chief of Staff」を置いて並列作業を楽にした体験を紹介している。<br>• はてブのタグからは、AI を補佐役として使う取り組みとみられる。<br><br>複数の仕事を同時に進める役割の人にとって、AI を秘書や補佐役として使う方法は関心が高い。具体的な使い方は記事で確認したい。 | https://zenn.dev/moshjp/articles/95942e48e245bf |
| 6 | Claude Code・Codex との壁打ちで業務フローを図にし、改善策を作る「業務改善くん」 | • Zenn の記事で 24 いいね、はてブでも 74 ブックマークを集めた。<br>• Claude Code や Codex と対話しながら、業務の流れを図にするツールを作ったと紹介している。<br>• 図にした業務フローから、改善の打ち手を考えるところまでを支援するとしている。<br><br>コーディングエージェントを、開発以外の業務改善にも使う例が増えている。業務を図にする作業は手間がかかるため、AI との対話で進める方法は参考になりそうだ。 | https://zenn.dev/emuni/articles/workflow-improvement-kun-agent-cli |
| 7 | 2026 年の LLM 系論文 私的 5 選 | • Zenn の tech 記事で、23 いいね。<br>• 筆者が 2026 年に読んだ LLM 関連の論文から、5 本を選んで紹介している。<br>• 年末にその年の研究動向を振り返る内容。<br><br>LLM の論文は数が多く、すべてを追うのは難しい。他の人の選び方を参考にすることで、重要な研究の流れをつかみやすくなる。 | https://zenn.dev/mkj/articles/d3a23f94d49e63 |
| 8 | Chatwork のタイムラインを全面刷新、6.5 万行をノールックマージするための仕組み | • kubell（Chatwork の運営会社）の記事で、21 いいね。<br>• Chatwork のタイムライン機能を全面的に作り直した事例を紹介している。<br>• 6.5 万行もの変更を、細かく目視確認せずにマージできるようにした仕組みを解説している。<br><br>大規模な書き換えでは、レビューにかかる負担が大きな課題になる。テストや段階的なリリースなど、安全に取り込むための工夫が参考になりそうだ。 | https://zenn.dev/kubell/articles/af4c83ade8dc0a |
