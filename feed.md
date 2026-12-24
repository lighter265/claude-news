# 技術ニュース要約 — 2026-12-25

## 📌 今日の3行サマリ

- 「古い iOS の iPhone では、広告を表示しただけで感染するおそれがある」というケータイ Watch の記事が、はてブで最多の 270 を集めた。iOS を最新の状態に保つことの大切さが改めて意識されている。
- OpenAI の Codex が、MIDI や楽譜、コードを使った作曲を断るようになったという GitHub Issue が HN で 165 ポイントを集めた。同じ日には ChatGPT と Codex で効果音や BGM を作れる音声生成が使えるようになったとの報道もあり、AI の利用ルールの線引きが話題になっている。
- Linux の定期実行ツール anacron の上流コードに 2025 年 12 月からバックドアが入っていたという報告が oss-security に投稿された。キーボードメーカー Keychron の配布ソフトが改ざんされたという告知も出ており、ソフトの配布経路を狙った問題が続いた。

## GitHub Trending

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 会議向けのローカルファーストな AI メモアプリ「anarlog」 — (原文: fastrepl/anarlog) | • 会議のメモを取るオープンソースの AI アプリで、Granola の代わりになるものとしている。<br>• 会議に bot を参加させず、端末の音声を拾って手元で文字起こしでき、データはローカルの SQLite に保存する。<br>• 自分の API キーを使う BYOK 方式で、Rust と GPUI でネイティブアプリとして作られている。<br><br>会議の内容を外部に送りたくないという需要に応える設計だ。EU の GDPR やセキュリティについての説明ページも用意されており、企業での利用も意識しているとみられる。 | https://github.com/fastrepl/anarlog |
| 2 | 再利用できる CSS トランジション集「transitions.dev」 — (原文: Jakubantalik/transitions.dev) | • 43 種類以上のトランジション（画面の動きの効果）を集めたライブラリ。<br>• カードのサイズ変更や、数字がぼかしとずれを伴って切り替わる表現などを、そのまま使える CSS で提供する。<br>• UI の動きを扱うエージェントと、作業の流れに組み込めるスキルも用意している。<br><br>見本を Web サイトで実際に動かして確認でき、気に入ったものをコピーして使える。コーディングエージェント向けのスキルとして配る形は、最近の UI ライブラリでよく見られる。 | https://github.com/Jakubantalik/transitions.dev |
| 3 | コーディングエージェントで製品紹介動画を作る「Cinetic」 — (原文: Leonxlnx/cinetic) | • コードからモーションデザインの動画を作る、コーディングエージェント向けのスキル。<br>• 製品の発表や機能デモの概要を渡すと、台本作り、アニメーション、音楽に合わせた編集、書き出しの確認までを支援する。<br>• 完成した動画と一緒に、修正できるコードも手に入るとしている。<br><br>動画をコードで作るため、あとから文言やタイミングを直しやすい。紹介用の 1 分の動画もこのツールで作ったとしている。 | https://github.com/Leonxlnx/cinetic |

## Hacker News

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | OpenAI Codex が MIDI・楽譜・コードによるオリジナル曲の作曲を断るように — (原文: OpenAI Codex now refuses to compose original music via MIDI, notation, and code) | • OpenAI の codex リポジトリに立てられた GitHub Issue で、取得時点の HN で最多の 165 ポイント・コメント 48 件。<br>• MIDI や楽譜、プログラムを使ってオリジナルの曲を作るよう頼むと、Codex が断るようになったと報告している。<br>• 意図した仕様なのか不具合なのかは、Issue の続報で確認する必要がある。<br><br>著作権への配慮などで AI が創作の依頼を断る場面は以前からあり、どこで線を引くかは議論になりやすい。開発ツールで音楽を扱う利用者にとっては影響が大きいため、OpenAI の回答が注目される。 | https://github.com/openai/codex/issues/70477 |
| 2 | 上流の anacron に 2025 年 12 月からバックドア — (原文: Backdoor in upstream anacron since Dec 2025) | • セキュリティ情報のメーリングリスト oss-security への投稿で、25 ポイント。<br>• anacron は、常に起動していないマシンでも定期的な処理を実行させる Linux のツール。<br>• 上流（元の開発元）のコードに、2025 年 12 月からバックドアが入っていたと報告している。<br><br>本当であれば、多くのディストリビューションに影響するおそれがある。影響を受けるバージョンや対処方法は、投稿と各ディストリビューションの告知で確認したい。 | https://www.openwall.com/lists/oss-security/2026/12/24/12 |
| 3 | プログラミング言語 Roc は「sans-io」 — (原文: Roc is sans-io) | • 関数型言語 Roc の設計を解説するブログ記事で、23 ポイント・コメント 6 件。<br>• sans-io は、処理の中身と入出力（I/O）を切り離して書く設計の考え方。<br>• Roc がこの考え方を言語の仕組みとして取り入れている点を説明しているとみられる。<br><br>入出力を切り離すと、テストしやすく、さまざまな環境で再利用しやすくなる。言語の段階でこれを支える取り組みとして興味深い。 | https://arjunbajaj.com/roc-is-sans-io/ |
| 4 | Oracle のクラウド部門で週 100 時間労働や給与への不満、退職が続くと報道 — (原文: Oracle's cloud division faces 100-hour weeks,pay complaints and departures) | • Business Insider の記事で、15 ポイント。<br>• 流出した社内メモをもとに、Oracle のクラウド部門の新しい優先事項と労働環境を伝えている。<br>• なお URL には「2021-7」とあり、2021 年の記事の可能性がある。<br><br>クラウド事業の競争が激しいなかで、現場の負担が大きくなっていると伝える内容だ。いつの話なのかは記事の日付で確かめたい。 | https://www.businessinsider.com/leaked-memo-shows-oracles-flagship-cloud-units-new-priorities-2021-7 |
| 5 | Windows 11 にネイティブの NVMe ドライバーを導入へ — (原文: Microsoft to bring native NVMe driver to Windows 11, improving SSD performance) | • Tom's Hardware の記事で、14 ポイント・コメント 3 件。<br>• Microsoft が Windows 11 に NVMe 専用のネイティブドライバーを導入し、SSD の性能向上と CPU 使用率の低下を見込んでいると伝えている。<br>• SLC ドライブ向けの改善とともに、まず Windows Insider 向けに提供される。<br><br>これまで NVMe SSD は、汎用的な仕組みを通して扱われる部分があった。一般向けにいつ提供されるかや、実際の効果の大きさは今後の検証を待ちたい。 | https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders |
| 6 | SpaceX がウクライナでの衛星通信速度を制限、ドローン戦への使用を理由に — (原文: SpaceX says it restricted satellite speeds in Ukraine over drone warfare) | • BBC の記事で、9 ポイント・コメント 3 件。<br>• SpaceX がウクライナでの衛星通信（Starlink とみられる）の速度を制限したと説明したと伝えている。<br>• 理由として、ドローンを使った戦闘への使用を挙げている。<br><br>民間企業の通信インフラが戦争の行方に関わる例として、以前から議論されてきた話題だ。制限の範囲や影響は記事で確認したい。 | https://www.bbc.com/news/articles/cxyvv777r1rdo |
| 7 | 米軍への攻撃に使われたイランのドローンから Nvidia 製チップが見つかったとの報告 — (原文: Nvidia chips found in Iranian drones used against U.S. forces) | • coldwar2.org の記事で、9 ポイント・コメント 3 件。<br>• 米軍への攻撃に使われたイランのドローンに、Nvidia のチップが使われていたとする報告を伝えている。<br>• 入手した経路などの詳細は本文で確認する必要がある。<br><br>半導体の輸出規制がどこまで有効かを問う話題といえる。報告の出どころや信頼性は、ほかの報道とあわせて確認したい。 | https://coldwar2.org/report-nvidia-chips-found-in/ |
| 8 | Cargo・mise・sccache・pitchfork から Buck2 へ移行した話 — (原文: We migrated from {Cargo, mise, sccache, pitchfork} to Buck2) | • ersc.io の技術ブログで、3 ポイント。<br>• Rust のビルドツール Cargo や、ツールのバージョン管理の mise、ビルドキャッシュの sccache などを組み合わせた構成をやめた。<br>• 代わりに Meta 製のビルドシステム Buck2 にまとめた経験を紹介している。<br><br>複数のツールを組み合わせる構成は、規模が大きくなると管理が難しくなりやすい。移行で何が良くなり、何に苦労したかは本文で確認できる。 | https://ersc.io/blog/buck2-migration/ |

## InfoQ Japan

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | OpenClaw 2.0 がリリース、セットアップを簡素化しエージェントの共同作業に対応 | • InfoQ の Daniel Dominguez 氏による記事。<br>• AI エージェント基盤の OpenClaw がバージョン 2.0 になった。<br>• セットアップの手順を簡単にし、複数のエージェントが一緒に作業できるようにしたと伝えている。<br><br>エージェントを動かすまでの手間を減らすことは、利用を広げるうえで大切だ。エージェント同士の連携は各社が力を入れている分野でもある。 | https://www.infoq.com/jp/news/2026/12/openclaw-2-release/ |
| 2 | OpenAI が GPT-6 Astra をリリース、コーディングとコンピューター操作向け | • InfoQ の Daniel Dominguez 氏による記事。<br>• OpenAI が、コーディングとコンピューター操作に向けたモデル「GPT-6 Astra」を公開したと伝えている。<br>• 性能や提供条件などの詳細は記事で確認できる。<br><br>コーディングと PC 操作を担うエージェント向けのモデルは、各社の競争が激しい分野だ。既存のモデルとの違いや料金が今後の注目点になる。 | https://www.infoq.com/jp/news/2026/12/openai-gpt6-astra/ |
| 3 | AWS、EventBridge 向けに機能を強化したカスタムイベントバスを発表 | • InfoQ の Renato Losio 氏による記事。<br>• AWS のイベント連携サービス EventBridge で、機能を強化したカスタムイベントバスが発表された。<br>• 具体的に強化された点は記事で確認できる。<br><br>EventBridge はサービス同士をイベントでつなぐ構成の中心になる。カスタムイベントバスの強化は、イベント駆動の設計を取り入れているチームに関係しそうだ。 | https://www.infoq.com/jp/news/2026/12/aws-enhanced-eventbridge-buses/ |
| 4 | Amazon EKS、アップグレード後 7 日以内なら Kubernetes のバージョンを戻せる新機能 | • InfoQ の Renato Losio 氏による記事。<br>• Amazon EKS で、Kubernetes のバージョンを上げたあと 7 日以内であれば元に戻せるようになった。<br>• これまでは、一度上げたバージョンを戻すのが難しかった。<br><br>バージョンを戻せると、アップグレードで問題が起きたときの不安が小さくなる。クラスターの更新を先送りしがちな運用チームにとって助けになりそうだ。 | https://www.infoq.com/jp/news/2026/12/eks-version-rollback/ |
| 5 | Google が A2UI v0.9 をリリース、フレームワークに依存しない生成 UI | • InfoQ の Daniel Curtis 氏による記事。<br>• Google が、AI が生成する UI の仕組み「A2UI」のバージョン 0.9 を公開した。<br>• 特定のフレームワークに依存せず、ほかの環境にも持ち込めることを特徴としている。<br><br>AI エージェントが文章だけでなく画面の部品を返す「生成 UI」は注目が集まっている分野だ。共通の形式が広がるかが今後の焦点になる。 | https://www.infoq.com/jp/news/2026/12/google-a2ui-genui/ |
| 6 | Cloudflare がエージェント向けブラウザエンジン「Kitesurf」を発表 | • InfoQ の Renato Losio 氏による記事。<br>• Cloudflare が、AI エージェントが使うことを前提にしたブラウザエンジン「Kitesurf」を発表した。<br>• 人が見るためではなく、エージェントが Web を操作する用途を想定している。<br><br>エージェントによる Web 操作が増え、それに合わせた基盤作りが進んでいる。Cloudflare は同時期に企業向け AI 基盤も公開しており、エージェント分野への取り組みを強めている。 | https://www.infoq.com/jp/news/2026/12/cloudflare-kitesurf-browser/ |
| 7 | AI による根本原因分析、重点がモデルの推論からコンテキストエンジニアリングへ | • InfoQ の Mark Silvester 氏による記事。<br>• 障害の根本原因を AI で分析する取り組みについて扱っている。<br>• モデルの推論能力よりも、AI に渡す情報（コンテキスト）をどう整えるかが重要になっていると伝えている。<br><br>ログやメトリクスなど、どの情報をどう渡すかで分析の質が大きく変わるという見方だ。運用の現場で AI を使うときの考え方として参考になる。 | https://www.infoq.com/jp/news/2026/12/ai-rca-context-engineering/ |
| 8 | Cloudflare、ケイパビリティベースの企業向け AI プラットフォーム「Cloudflare OS」をオープンソースで公開 | • InfoQ の Bruno Couriol 氏による記事。<br>• Cloudflare が、企業向けの AI プラットフォーム「Cloudflare OS」をオープンソースで公開した。<br>• 必要な権限だけを与える「ケイパビリティベース」のモデルを採用している。<br><br>AI エージェントに何を許すかを細かく管理する仕組みは、企業で使ううえで重要になる。オープンソースにしたことで、中身を確かめたうえで導入を検討できる。 | https://www.infoq.com/jp/news/2026/12/cloudflare-os-ai-platform-secure/ |

## はてなブックマーク (tech)

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 古い iOS の iPhone は「広告を表示するだけで感染する」おそれ、その手法を整理 | • ケータイ Watch の記事で、はてブで最多の 270。<br>• 古いバージョンの iOS では、広告が表示されただけでマルウェアに感染するおそれがあると伝えている。<br>• その攻撃の手法を整理して解説している。<br><br>利用者が何も操作しなくても感染する攻撃は、気づきにくく危険性が高い。iOS をできるだけ最新に保つことが基本の対策になる。 | https://k-tai.watch.impress.co.jp/docs/news/2167704.html |
| 2 | 「有償化は考えていない」はずの「CrystalDisk」作者が会社を作った理由 | • レバテック LAB のインタビュー記事で、247。<br>• ディスクの状態を確認する定番フリーソフト「CrystalDiskInfo」などの作者に話を聞いている。<br>• 有償化しない方針だった作者が、会社を設立した理由を語っている。<br><br>長く無料で使われてきた個人開発のソフトを、どう続けていくかを考える材料になる。今後の提供方法が変わるかどうかも気になるところだ。 | https://levtech.jp/media/detail_999/ |
| 3 | AI によってやる気をなくしてしまったエンジニアの生き残り戦略 | • 個人ブログの記事で、138。<br>• 育休から復帰したら、AI によるコーディングが広がっていたという体験をもとにしているとみられる。<br>• やる気をなくした状態から、どう働き続けるかを考えている。<br><br>AI が開発の進め方を大きく変えるなかで、エンジニアの気持ちの面を扱った記事として共感を集めている。具体的な戦略は本文で確認できる。 | https://tubone-project24.xyz/2026/12/23/back-from-parental-leave-ai-coding/ |
| 4 | 老舗プロバイダー「BEKKOAME/INTERNET」がサービス提供を終了 | • ベッコアメ・インターネットの公式のお知らせで、66。<br>• BEKKOAME/INTERNET のサービスを終了すると発表した。<br>• タグには「歴史」「メール」などが付いている。<br><br>日本のインターネットの初期から続いてきたプロバイダーの終了として、惜しむ声が集まっている。メールアドレスなどを使っている人は、終了日と移行の案内を確認したい。 | https://www.bekkoame.jp/support/oshirase_20261223.html |
| 5 | 気象庁、Apple 子会社の iTunes と Microsoft に天気予報の業務許可 | • ケータイ Watch の記事で、62。<br>• 気象庁が、Apple の子会社である iTunes 株式会社と Microsoft に、予報業務の許可を出したと伝えている。<br>• 日本で独自に天気予報を出すには、気象庁の許可が必要になる。<br><br>両社が自社のサービスで、日本向けに独自の予報を出す準備とみられる。どのサービスで使われるかは今後の発表を待ちたい。 | https://k-tai.watch.impress.co.jp/docs/news/2167794.html |
| 6 | 不正アクセスを受けた「お名前.com デスクトップクラウド」がサービス終了 | • お名前.com の公式のお知らせで、61。タグには「これはひどい」も付いている。<br>• 不正アクセスを受けていたクラウドサービス「デスクトップクラウド」を終了すると発表した。<br>• 朝日新聞（はてブ 29）は、利用者のデータは返却しないと伝えている。<br><br>不正アクセスの再発が続いたうえでの終了となった。データが返却されないため、利用者は手元のバックアップや今後の補償の案内を確認する必要がある。 | https://www.onamae.com/news/article/11744/ |
| 7 | 設計の重要性、むしろ高まっていませんか？ | • Qiita の記事で、48。<br>• AI がコードを書く時代になって、ソフトウェア設計の重要性はむしろ高まっているのではないかと問いかけている。<br>• タグには「設計」「開発」が付いている。<br><br>実装を AI に任せるほど、全体の構造を決める人の判断が品質を左右するという見方だ。同じ日には、仕様・実装・テストをエンジニアがまとめて担う体制を紹介する記事も読まれている。 | https://qiita.com/IshitaTakeshi/items/a40f5fc35e5761c85942 |
| 8 | Keychron Launcher で配布されたソフトウェアの改ざんについてのお知らせ | • Keychron 製品の国内代理店 KOPEK JAPAN のお知らせで、26。<br>• キーボードの設定ツール「Keychron Launcher」で配布されたソフトウェアが改ざんされていたと告知している。<br>• 影響の範囲や対処方法はお知らせで確認できる。<br><br>公式の配布経路が狙われると、利用者が自分で見分けるのは難しい。該当するソフトを入れた人は、案内に沿って確認と対処を進めたい。 | https://kopek.jp/keychron-launcher-security-incident/ |

## Zenn

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 「Authorization: Bearer」をやめて DPoP を使おう | • Zenn で最も多い 289 のいいねを集めた記事。<br>• Bearer トークンは、盗まれるとそのまま他人に使われてしまう弱点がある。<br>• DPoP は、トークンを特定の鍵と結びつけて、持ち主であることを証明させる仕組みで、その使い方を紹介している。<br><br>API のアクセストークンが漏れたときの被害を小さくする方法として、DPoP への関心が高まっている。導入の手順や注意点は本文で確認できる。 | https://zenn.dev/indigo_san/articles/dpop-instead-of-bearer |
| 2 | Anthropic が発表した新言語「Rattle」を覗いてみた | • 99 のいいねを集めた記事。<br>• Anthropic が発表したプログラミング言語「Rattle」を実際に調べている。<br>• どのような特徴を持つ言語なのかを紹介しているとみられる。<br><br>AI 企業が新しい言語を出したことで、AI がコードを書く前提の言語設計に関心が集まっている。言語の詳細は本文と公式の情報で確認したい。 | https://zenn.dev/suzuki_hoge/articles/2026-12-rattle-789368b8d8c061 |
| 3 | さようなら Rails | • 94 のいいねを集めた記事。<br>• Web フレームワーク Ruby on Rails から離れることを決めた経緯を書いているとみられる。<br>• 離れる理由や移行先は本文で確認できる。<br><br>長く使ってきた技術から移るときの判断は、多くの開発者が気になるテーマだ。Rails の今後の位置づけを考える材料にもなる。 | https://zenn.dev/iototaku/articles/deb065a8ddb58a |
| 4 | 越境が大事っぽいけど難しい | • レバテックの記事で、64 のいいね。<br>• 自分の担当範囲を超えて仕事をする「越境」について書いている。<br>• 大事だとわかっていても実践は難しい、という悩みを扱っている。<br><br>職種やチームの垣根を越える働き方は、AI で一人が担える範囲が広がるなかで改めて注目されている。具体的な工夫は本文で確認できる。 | https://zenn.dev/levtech/articles/0795f69b112afd |
| 5 | その処理、Wasm で書く？ JS で書く？ | • Progate の記事で、54 のいいね。<br>• ブラウザで動く処理を WebAssembly（Wasm）で書くか JavaScript で書くかを考えている。<br>• どのような場面で Wasm を選ぶべきかの判断基準を示しているとみられる。<br><br>Wasm は速いという印象があるが、JavaScript とのやり取りの手間などで逆に遅くなる場合もある。選ぶときの考え方の整理として参考になる。 | https://zenn.dev/progate/articles/when-to-use-wasm |
| 6 | フロントエンドのテストを速くしたいなら Vitest の設定を見直そう | • 40 のいいねを集めた記事。<br>• テストツール Vitest の設定を見直して、フロントエンドのテストを速くする方法を紹介している。<br>• 具体的な設定項目と効果は本文で確認できる。<br><br>テストの時間が短くなると、開発の待ち時間や CI の費用を減らせる。設定の変更だけで済むなら、試しやすい改善になる。 | https://zenn.dev/socialplus/articles/a06277d632f76d |
| 7 | 将棋で「双方負け」になる局面があることを Lean 4 で証明する | • 37 のいいねを集めた記事。<br>• 将棋のルール上、両方の対局者が負けになる局面がありうることを扱っている。<br>• それを定理証明支援系 Lean 4 で厳密に証明している。<br><br>身近なゲームのルールを題材に、形式的な証明の書き方を学べる記事だ。Lean 4 に触れてみたい人の入り口にもなる。 | https://zenn.dev/ymg_aq/articles/dd26b9afa43de4 |
| 8 | 型チェック・Lint・整形を Rust 製に替え、検査時間が 6 分から 1 分半に | • ZOZO の技術記事で、34 のいいね。<br>• 型チェックを tsrs、Lint を Oxlint、整形を Oxfmt と、Rust で作られたツールに置き換えた。<br>• その結果、検査にかかる時間が 6 分から 1 分半に短くなったとしている。<br><br>JavaScript・TypeScript の開発ツールを Rust 製に替える動きが広がっている。移行で気をつけた点は本文で確認できる。 | https://zenn.dev/zozotech/articles/015c191f0ae8b8 |
