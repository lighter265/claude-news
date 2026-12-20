# 技術ニュース要約 — 2026-12-21

## 📌 今日の3行サマリ

- ChatGPT（Codex）と会話するだけで漫画を制作できるキットとガイドを紹介した note 記事が、はてなブックマークで最多の 442 users を集めた。
- Bearer トークンをやめて DPoP を使おうと呼びかける Zenn 記事が、はてブ（161 users）と Zenn（75）の両方で上位に入った。
- Gemini のチャットタイトルを他人の分まで閲覧できたとする脆弱性報告が、HN で最多の 75 ポイントを集めた。

## GitHub Trending

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | Google のパラメトリック人体モデル基盤「GNM」 — (原文: google/GNM) | • 人体のパラメトリックモデルと認識スタックをまとめたオープンなエコシステムで、最初の成果として「GNM Head」を公開している。<br>• 名称は Generative aNthropometric Model の略で、「genome（ゲノム）」と同じ発音だと説明している。<br>• 最も正確で網羅的な 3D パラメトリック人体モデルを目指すとしている。<br><br>3D モーファブルモデル（3DMM）はコンピュータビジョン、CG、生成 AI で広く使われている。Google がこの分野の基盤をオープンに出したことで、研究や制作ツールでの採用がどこまで進むかが注目される。 | https://github.com/google/GNM |
| 2 | AI エージェント向けスキル 3,800 件超の集積「Agentic Awesome Skills」 — (原文: sickn33/agentic-awesome-skills) | • Claude Code、Codex、Cursor、Gemini CLI などで使えるスキル（SKILL.md）を 3,800 件以上集めたライブラリ。<br>• 「AAS Core」でローカルのカタログ検索、エージェント自身によるスキル選択、計画のプレビューを提供するとしている。<br>• CLI、MCP、プラグインの形で利用できると説明している。<br><br>スキルの数が増えるにつれ、どれを使うかを選ぶ仕組みが課題になっている。大量のスキルを持つ場合の検索・選択をツール側で支援しようとする動きの一例といえる。 | https://github.com/sickn33/agentic-awesome-skills |
| 3 | Matt Pocock 氏が日常で使うエージェントスキル集 — (原文: mattpocock/skills) | • 作者が自身の .agents ディレクトリから公開した、実務向けのエージェントスキル集。<br>• GSD、BMAD、Spec-Kit などのようにプロセス全体を管理するのではなく、小さく組み合わせやすいことを重視している。<br>• 特定のモデルに依存せず使えると説明している。<br><br>「バイブコーディングではなく本物のエンジニアリングのため」と位置付け、開発者が主導権を保てる軽量なスキルを志向している。大型フレームワークとの使い分けを考える材料になりそうだ。 | https://github.com/mattpocock/skills |
| 4 | antirez 氏の DeepSeek 4 向けローカル推論エンジン「DwarfStar」 — (原文: antirez/ds4) | • Redis 作者の antirez 氏によるリポジトリで、Metal、CUDA、ROCm に対応したネイティブ推論エンジン。<br>• DeepSeek V4 Flash（実験的なビジョンモデルを含む）や V4.1 Flash、Mistral 5 Nano/Flash などに最適化するとしている。<br>• 一般の人が所有できるハードウェアで優れた大規模モデルを動かすことを目標に掲げている。<br><br>対象モデルを絞り込んで最適化する方針で、汎用推論エンジンとは異なるアプローチをとっている。モデルごとの対応状況はバックエンドによって差があるため、README で確認したい。 | https://github.com/antirez/ds4 |
| 5 | エージェント同士で知識を共有するフレームワーク「Knolo」 — (原文: HiveForensics-AI/knolo-core) | • 知識を持ち運び可能で検証できる「Knowledge Image」にまとめ、ダイジェストで固定して共有する仕組み。<br>• MCP 経由でローカルにマウントし、どの知識が使われたかを証明できるとしている。<br>• ローカルファーストかつ決定的で、ベクトル DB を必要としないと説明している。<br><br>エージェントに渡す知識の出所や再現性を管理する需要に応える試みといえる。コンテナイメージに似た考え方を知識の受け渡しに持ち込んだ点が特徴で、実運用での使い勝手が今後の焦点になる。 | https://github.com/HiveForensics-AI/knolo-core |
| 6 | 150 以上のセキュリティツールを AI から操作する MCP サーバー「HexStrike AI」 — (原文: 0x4m4/hexstrike-ai) | • Claude、GPT、Copilot などの AI エージェントから 150 以上のセキュリティツールを実行できる MCP サーバー。<br>• ペネトレーションテスト、脆弱性発見、バグバウンティ、セキュリティ研究の自動化を用途に挙げている。<br>• 現在のバージョンは v6.0 としている。<br><br>LLM に攻撃的なセキュリティツールを直接扱わせる構成のため、許可された対象と範囲での利用が前提になる。防御側の検証効率化に役立つ一方、悪用への懸念も議論されやすい分野だ。 | https://github.com/0x4m4/hexstrike-ai |
| 7 | Apple の「探す」ネットワークで自作トラッカーを作る「OpenHaystack」 — (原文: seemoo-lab/openhaystack) | • Apple の Find My（探す）ネットワークを使って、個人の Bluetooth 機器を追跡するためのフレームワーク。<br>• キーホルダーやかばんに付ける自作タグを作れるほか、Bluetooth 対応機器への組み込みも可能としている。<br>• ドイツの研究グループ SEEMOO Lab によるプロジェクト。<br><br>以前から知られるリポジトリだが、改めてトレンド入りした。AirTag 互換の仕組みを研究・自作する用途で参照されており、README には免責事項の項目も設けられている。 | https://github.com/seemoo-lab/openhaystack |
| 8 | セルフホスト型の写真・動画管理「Immich」 — (原文: immich-app/immich) | • 高性能なセルフホスト型の写真・動画管理ソリューション。<br>• 日本語を含む多言語の README を用意している。<br>• 大切な写真や動画には「3-2-1 バックアップ」を必ず守るよう警告している。<br><br>クラウドの写真サービスの代替として定着しているプロジェクトで、継続的にトレンドに入っている。自宅サーバーで運用する場合はバックアップ方針を併せて設計することが推奨される。 | https://github.com/immich-app/immich |

## Hacker News

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 全ユーザーの Gemini チャットタイトルをライブで取得できた — (原文: I Got a Live Feed of Everyone's Gemini Chat Titles) | • 個人ブログの脆弱性レポートで、取得時点の HN で最多の 75 ポイント・コメント 18 件。<br>• タイトルによると、他のユーザーの Gemini チャットのタイトルを継続的に取得できる状態だったとしている。<br>• 記事は writeups（技術的な報告）として公開されている。<br><br>チャットのタイトルには相談内容の要約が含まれることが多く、漏えいすればプライバシーへの影響は小さくない。問題の原因や Google 側の対応状況は記事本文で確認したい。 | https://paul.koeck.dev/writeups/gemini-chat-titles |
| 2 | Bun 1.5、Claude Code のメモリ 40% 削減を支えたコンパイラを一般公開 — (原文: Bun 1.5: the compiler behind Claude Code's 40% memory cut opens to everyone) | • The New Stack の記事で、10 ポイント。<br>• Bun 1.5 で JavaScript の AOT（事前）コンパイラが誰でも使えるようになったと伝えている。<br>• このコンパイラは Claude Code のメモリ使用量を 40% 削減した技術だとしている。<br><br>Bun は Anthropic 傘下で開発が続いており、社内で効果を確かめた技術を一般に開放した形といえる。他の JavaScript アプリでどの程度の効果が出るかは、今後の検証報告が待たれる。 | https://thenewstack.io/bun-javascript-aot-compiler/ |
| 3 | 「Anthropic は悪役に見え始めている」 — (原文: Anthropic is starting to look like the bad guy) | • Transformer の論考記事で、9 ポイント・コメント 3 件。<br>• URL には Jack Clark 氏、RSI（再帰的自己改善）、Dario Amodei 氏、AI リスクといった語が含まれている。<br>• Anthropic の姿勢や発言を批判的に検討する内容とみられる。<br><br>安全性を重視する企業として知られる Anthropic に対し、その方針を問い直す論調の記事だ。具体的にどの言動が論点になっているかは本文で確認したい。 | https://www.transformernews.ai/p/anthropic-is-starting-to-look-like-clark-rsi-amodei-ai-risk |
| 4 | 米上院、Nvidia を対象とした半導体規制を土壇場で可決 — (原文: Senate passes chip curbs targeting Nvidia at 11th hour) | • Politico の記事で、5 ポイント。<br>• 米上院が Nvidia を対象とする半導体の輸出などに関する規制を、会期終盤に可決したと伝えている。<br>• 具体的な規制内容は記事本文で確認が必要。<br><br>AI 向け半導体をめぐる規制は、米国の産業政策と安全保障の両面から議論が続いている。下院での扱いや Nvidia の事業への影響が今後の焦点になる。 | https://www.politico.com/news/2026/12/20/senate-passes-chip-curbs-targeting-nvidia-at-11th-hour-01222266 |
| 5 | Meta の Muse、AI との会話をもとに Facebook と Instagram の広告を表示へ — (原文: Meta's Muse will use AI conversations to inform ads on Facebook and Instagram) | • Ad Age の記事で、6 ポイント・コメント 5 件。<br>• Meta の AI「Muse」でのユーザーの会話内容を、Facebook と Instagram の広告に活用する方針と伝えている。<br>• 記事 URL からは、データ利用と広告に関するポリシーの話題とみられる。<br><br>AI アシスタントとの会話は検索履歴以上に個人的な内容を含みうるため、広告利用には議論が起きやすい。オプトアウトの有無や対象地域などの詳細に注目したい。 | https://adage.com/technology/meta/aa-muse-data-advertising-policy/ |
| 6 | Keychron のファームウェアが侵害される — (原文: Keychron Firmware Compromised) | • Notebookcheck の記事で、4 ポイント。<br>• キーボードメーカーの Keychron が、公式のダウンロードリンクが乗っ取られたとしてマルウェアに関する警告を出したと伝えている。<br>• 公式配布経路を狙ったサプライチェーン型の事例といえる。<br><br>周辺機器のファームウェア更新は確認が手薄になりがちで、公式サイトでも安全とは限らないことを示す事例だ。該当期間にダウンロードしたユーザーは、メーカーの案内を確認する必要がある。 | https://www.notebookcheck.net/Popular-keyboard-brand-issues-malware-warning-over-hijacked-official-download-links.1484078.0.html |
| 7 | Quest Diagnostics の侵害で患者 245 万人の健康データが流出 — (原文: Quest Diagnostics breach exposes health data of 2.45M patients) | • BleepingComputer の記事で、4 ポイント。<br>• 米国の大手臨床検査会社 Quest Diagnostics で侵害があり、245 万人分の健康データが流出したと伝えている。<br>• 侵害の経路や流出した項目の詳細は記事本文で確認が必要。<br><br>医療データは再発行できない性質の情報が多く、流出時の影響が長く続きやすい。医療分野を狙う攻撃は続いており、委託先を含めた管理体制が改めて問われる。 | https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/ |
| 8 | Linux カーネル 7.4 がリリース — (原文: The 7.4 kernel has been released) | • LWN.net の記事で、3 ポイント・コメント 3 件。<br>• Linux カーネル 7.4 の正式リリースを伝えている。<br>• 主な変更点は LWN の記事で確認できる。<br><br>カーネルは定期的にリリースが続いており、各ディストリビューションへの取り込みはこれから進む。新機能やドライバ対応の詳細は LWN のマージウィンドウの解説記事が参考になる。 | https://lwn.net/Articles/1115143 |

## InfoQ Japan

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | AI による根本原因分析、モデル推論からコンテキストエンジニアリングへ | • 障害の根本原因分析（RCA）に AI を使う際の重点が変わりつつあると伝えている。<br>• モデルの推論能力そのものより、どの情報をどう与えるか（コンテキストエンジニアリング）が重視されるようになったとしている。<br>• 著者は Mark Silvester 氏。<br><br>運用分野で AI を活用する際、ログやメトリクスなどの文脈の整え方が成果を左右するという見方が広がっている。自社の運用データをどう整理するかが、導入の鍵になりそうだ。 | https://www.infoq.com/jp/news/2026/12/ai-rca-context-engineering/ |
| 2 | Cloudflare、ケイパビリティベースの企業向け AI 基盤「Cloudflare OS」をオープンソースで公開 | • Cloudflare が企業向けの AI プラットフォーム「Cloudflare OS」をオープンソースで公開した。<br>• 権限管理にケイパビリティベースのモデルを採用している。<br>• URL からはセキュリティを重視した設計が特徴とみられる。<br><br>AI エージェントに社内システムを操作させる際は、何を許可するかを細かく制御することが課題になる。ケイパビリティ方式はその解決策の一つで、他の基盤への影響も注目される。 | https://www.infoq.com/jp/news/2026/12/cloudflare-os-ai-platform-secure/ |
| 3 | Cursor、毎秒 300 回超のプッシュに耐えるため Git ストレージに S3 ベースの WAL を採用 | • Cursor が Git ストレージを毎秒 300 回を超えるプッシュに対応させたと伝えている。<br>• そのために S3 をベースにした WAL（先行書き込みログ）を採用したとしている。<br>• 著者は Leela Kumili 氏。<br><br>AI エージェントが大量のコミットやプッシュを行うようになり、Git の基盤にかかる負荷の性質が変わってきている。人間向けを前提とした仕組みをどう拡張するかの事例として参考になる。 | https://www.infoq.com/jp/news/2026/12/cursor-continuity-git-storage/ |
| 4 | Anthropic、社内の分析クエリの 95% を Claude が処理していると報告 | • Anthropic が、社内のデータ分析クエリの 95% を Claude が処理していると報告した。<br>• データ分析業務で AI が中心的な役割を担っている事例として紹介されている。<br>• 著者は Renato Losio 氏。<br><br>分析クエリの作成を AI に任せる動きは多くの企業で進んでいるが、その割合を具体的に示した事例は多くない。正確性の担保やレビュー体制の詳細は記事で確認したい。 | https://www.infoq.com/jp/news/2026/12/anthropic-claude-analytics/ |
| 5 | Cloudflare、強整合性を実現するグローバル協調システム「Meerkat」を発表 | • Cloudflare が、グローバル規模で強整合性を実現する協調システム「Meerkat」を発表した。<br>• URL からは合意（コンセンサス）アルゴリズムに関する内容とみられる。<br>• 著者は Renato Losio 氏。<br><br>世界中に分散したエッジで一貫性のあるデータを扱うことは難しい課題として知られる。Cloudflare の各種サービスの基盤にどう使われるかが注目される。 | https://www.infoq.com/jp/news/2026/12/cloudflare-meerkat-consensus/ |
| 6 | AWS Lambda、長時間実行ワークロードへ適用範囲を拡大 | • AWS Lambda がサーバーレスの適用範囲を長時間実行のワークロードに広げたと伝えている。<br>• URL によると、タイムアウトの上限が 90 分に延びたとみられる。<br>• 従来の 15 分制限で難しかった処理も対象になりうる。<br><br>これまでコンテナやバッチサービスを使っていた処理を Lambda に寄せられる場面が増えそうだ。料金や同時実行の制約を含めた比較検討が必要になる。 | https://www.infoq.com/jp/news/2026/12/lambda-90-minute-timeout/ |
| 7 | エージェントが 3 週間で 30 万行をリファクタリング、その意味を巡り議論続く | • AI エージェントが 3 週間で 30 万行のコードをリファクタリングした事例を取り上げている。<br>• この成果が何を証明するのかについて、実務家の間で議論が続いていると伝えている。<br>• 著者は Steef-Jan Wiggers 氏。<br><br>大規模な自動リファクタリングは生産性の面で注目される一方、品質や保守性の評価は簡単ではない。成果をどう測るかという議論は、今後の導入判断にも関わってくる。 | https://www.infoq.com/jp/news/2026/12/agentic-refactoring-case-study/ |

## はてなブックマーク (tech)

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 「いかにも AI 漫画」から脱却、ChatGPT（Codex）と会話するだけで漫画を作れる制作キットとガイド | • note の記事で、この日最多の 442 users を集めた。<br>• ChatGPT（Codex）との会話だけで漫画をまるごと制作できるキットと、その完全ガイドを紹介している。<br>• 「いかにも AI が作った」印象から抜け出すことを狙いにしている。<br><br>画像生成 AI で漫画を作る試みは増えているが、絵柄やコマ構成の不自然さが課題とされてきた。コーディングエージェントを制作進行に使う点も含め、創作分野での AI 活用の一例として関心を集めたようだ。 | https://note.com/fresh_kiwi2408/n/nb4332c4e27f4 |
| 2 | 知識差の仕事が AI に代わり、夜型やリモートが不利になってきている | • きしだなおき氏のブログで、318 users。<br>• 知識の差で価値を出す仕事が AI に置き換わり、経験、人間関係、思考力が重要になったと論じている。<br>• その結果、夜型の働き方やリモートワークが不利になってきていると指摘している。<br><br>AI 時代に求められる能力が変化する中で、働き方への影響を考察した記事だ。人とのやり取りが価値の源泉になるという見方には賛否がありそうで、議論を呼んでいる。 | https://nowokay.hatenablog.com/entry/2026/12/20/003534 |
| 3 | Authorization: Bearer をやめて DPoP を使おう | • Zenn の記事で、161 users。<br>• Bearer トークンの代わりに DPoP（Demonstrating Proof of Possession）を使うことを勧めている。<br>• タグには OAuth、JWT、RFC、ブラウザなどが付いている。<br><br>Bearer トークンは盗まれるとそのまま使われてしまう弱点があり、DPoP は鍵の所持を証明させることでこれを緩和する仕組みだ。API の認可設計を見直すきっかけになりそうな記事として注目された。 | https://zenn.dev/indigo_san/articles/dpop-instead-of-bearer |
| 4 | 三井住友銀行、iPhone 版アプリの更新を呼びかけ　前日に不正出金の報道 | • CNET Japan の記事で、149 users。<br>• 三井住友銀行が iPhone 版アプリの更新をユーザーに呼びかけたと伝えている。<br>• 前日には数百万円規模の不正出金が報じられていた。<br><br>銀行アプリを狙った不正の詳細はまだ限られているが、利用者側でできる対策としてアプリの最新化が求められている。銀行からの続報に注意したい。 | https://japan.cnet.com/article/35256666/ |
| 5 | 1Password の情報流出、発端は開発者が応募した偽の採用面接 | • 窓の杜の記事で、112 users。<br>• 1Password の情報流出の発端は、開発者が応募した偽の採用面接だったと伝えている。<br>• 攻撃に AI が使われた形跡があり、不正コードは稼働開始から 24 分でロールバックされ、保管庫は無事だったとしている。<br><br>開発者を偽の求人で狙う手口は以前から報告されており、AI によって手口が巧妙化している可能性がある。短時間で検知・対応できた点も含め、開発組織のセキュリティ対策の参考になる事例だ。 | https://forest.watch.impress.co.jp/docs/serial/yajiuma/2166281.html |
| 6 | 日本語を正しく読む音声合成は何が難しいのか | • 音声合成研究者による note の記事で、99 users。<br>• 日本語を正しく読み上げる音声合成の難しさを解説している。<br>• タグには LLM、言語、音声などが付いている。<br><br>日本語は漢字の読み分けやアクセントなど、テキストから音声への変換で判断が必要な要素が多い。LLM の登場で何が変わり、何が残る課題なのかを知るのに役立ちそうだ。 | https://note.com/hyama5/n/n59d13682c031 |
| 7 | 仕様検証に使う形式言語を比較（Z3 / Quint / Alloy / Lean 4 ほか全 17 種） | • Zenn の記事で、91 users。<br>• 仕様の検証に使える形式言語やツールを 17 種類比較している。<br>• Z3、Quint、Alloy、Lean 4 などを取り上げている。<br><br>AI がコードを書く場面が増え、仕様の正しさを機械的に確かめる形式手法への関心が高まっている。ツール選定の入り口として参考になる記事だ。 | https://zenn.dev/neko3cs/articles/formal-spec-verification-tools-comparison |
| 8 | 生成 AI が偽ショッピングサイトに誘導、8 月までで 6 千件超 | • 産経新聞の記事で、67 users。<br>• 検索結果が汚染され、生成 AI が偽のショッピングサイトに誘導する事例が 8 月までに 6 千件を超えたと伝えている。<br>• タグには詐欺、セキュリティ、リテラシーなどが付いている。<br><br>AI による回答や要約が詐欺サイトを参照してしまう問題は、検索の仕組みが変わる中で新たなリスクになっている。利用者側でも、購入前にサイトの正当性を確認する習慣が求められる。 | https://www.sankei.com/article/20261220-X4XDY25EIBMI3NB7NVRQV7PFDM/ |

## Zenn

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | Authorization: Bearer をやめて DPoP を使おう | • Zenn で 75 いいね、はてブでも 161 users を集めた。<br>• Bearer トークンの代わりに DPoP を使うことを提案している。<br>• DPoP はトークンの利用時に鍵の所持を証明させる仕組み。<br><br>トークン盗難への対策として DPoP は標準化されているが、実際の採用はまだ限られている。導入の手順や注意点を知る入り口として読まれているようだ。 | https://zenn.dev/indigo_san/articles/dpop-instead-of-bearer |
| 2 | ECS Fargate の踏み台に移行した話 | • レバテックの技術ブログで、43 いいね。<br>• 踏み台（バスティオン）サーバーを ECS Fargate に移行した経緯をまとめている。<br>• 運用中のインフラを移行した実践的な事例。<br><br>常時稼働の EC2 踏み台をやめ、必要なときだけコンテナを起動する構成は、コストや管理の面で検討されることが多い。同様の移行を考えるチームにとって参考になりそうだ。 | https://zenn.dev/levtech/articles/99358abbdbb87f |
| 3 | 入社 2 か月、AI 駆動開発の認知負荷とどう付き合ってきたか | • Hacobu の技術ブログで、42 いいね。<br>• 入社 2 か月の筆者が、AI 駆動開発で感じた認知負荷との付き合い方を振り返っている。<br>• アイデア（idea）カテゴリの記事。<br><br>AI がコードを高速に生成する一方で、それを理解・レビューする人間の負担が増えるという声は多い。新しい環境に入ったばかりの立場からの実感として共感を集めたようだ。 | https://zenn.dev/hacobu/articles/a072cd829f43cd |
| 4 | VPN をプロトコルレベルで理解する | • Zenn の記事で、41 いいね。<br>• VPN の仕組みをプロトコルのレベルから解説している。<br>• 普段は意識しにくい通信の中身に踏み込んだ内容とみられる。<br><br>VPN は日常的に使われる一方、内部の仕組みを理解している人は多くない。ネットワークの基礎を学び直したい人に向いた記事だ。 | https://zenn.dev/gorugoo/articles/fe963211a08f90 |
| 5 | ローカル LLM のコーディングエージェントを試してみた | • mediba の技術ブログで、32 いいね。<br>• ローカルで動く LLM を使ったコーディングエージェントを試した記録。<br>• クラウドの API を使わずに開発支援を行う構成を検証している。<br><br>コストやデータの扱いの観点から、ローカル環境でエージェントを動かしたいという需要がある。実用性がどの程度かを判断する材料として参考になる。 | https://zenn.dev/mediba/articles/bda41840a0f52f |
| 6 | Anthropic が発表した新言語 Rattle を覗いてみた | • Zenn の記事で、30 いいね。<br>• Anthropic が発表した新しいプログラミング言語「Rattle」を実際に触ってみた内容。<br>• 前日に話題になった Rattle への関心の高さがうかがえる。<br><br>HN ではリポジトリ削除を求める PR が読めなくなったという投稿も上がるなど、Rattle は引き続き注目されている。言語の設計や狙いを知る手がかりになる記事だ。 | https://zenn.dev/suzuki_hoge/articles/2026-12-rattle-789368b8d8c061 |
| 7 | 新登場の「Gemini Agent」を実機検証 | • ソフトバンクの技術ブログで、30 いいね。<br>• Google の「Gemini Agent」を実際に動かして検証している。<br>• 自律実行、承認フロー、管理コンソールまで解説している。<br><br>企業で AI エージェントを導入する際は、自律性と人間による承認のバランスが重要になる。管理機能まで含めて検証した記事として、導入検討の参考になりそうだ。 | https://zenn.dev/softbank/articles/8263621ebd895d |
| 8 | デジタル庁「AI 駆動開発実践ガイドブック」（DS-930）を整理する | • Zenn の記事で、15 いいね。<br>• デジタル庁が公開した「AI 駆動開発実践ガイドブック」（DS-930）の内容を整理している。<br>• アイデア（idea）カテゴリの記事。<br><br>行政機関が AI を使った開発の進め方を文書化したことで、公共分野の調達や開発にも影響が出る可能性がある。原典を読む前の概要把握に役立ちそうだ。 | https://zenn.dev/gekal/articles/digital-agency-ai-driven-development-guidebook |
