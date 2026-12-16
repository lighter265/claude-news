# 技術ニュース要約 — 2026-12-17

## 📌 今日の3行サマリ

- Ruby の父・まつもとゆきひろ氏が、コードを 1 行も書かずレビューも AI に任せる開発について語った記事が、はてブで最多の 418 users を集めた。
- 一方で、プログラミング未経験の税理士が AI で業務ツールを自作し、月 100 時間の保守に追われた事例も 273 users と注目され、AI で作った後の維持が話題になっている。
- セキュリティでは、Cisco のファイアウォール製品で深刻度が最大の脆弱性が攻撃に悪用されていると報じられ、iOS のゼロデイ脆弱性「hotd0g」の公開も伝えられた。

## GitHub Trending

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | OpenAI Plugins：Codex 向けプラグインの実例集 — (原文: openai/plugins) | • OpenAI が公開する、Codex プラグインの厳選サンプル集。<br>• 各プラグインは `plugins/<name>/` に置かれ、`.codex-plugin/plugin.json` のマニフェストが必須となる。<br>• スキル、MCP 設定、エージェント、コマンド、フックなどを任意で同梱できる。<br><br>エージェントの拡張機能をひとまとめにして配布する際の、公式の構成例として参考になる。自作する場合は、マニフェストと任意要素の役割分担から確認するとよさそうだ。 | https://github.com/openai/plugins |
| 2 | Claude Code のベストプラクティス集 — (原文: shanraisshan/claude-code-best-practice) | • 「バイブコーディングからエージェンティックエンジニアリングへ」を掲げる、Claude Code の活用資料。<br>• サブエージェント、コマンド、スキルなどの概念と、ファイルの置き場所を整理している。<br>• Claude Code 開発者 Boris Cherny 氏の投稿へのリンクも掲載している。<br><br>機能が増えた Claude Code の全体像をつかむ入り口になる。個人がまとめた資料であるため、最新の仕様は公式ドキュメントと照らし合わせたい。 | https://github.com/shanraisshan/claude-code-best-practice |
| 3 | Passenger：C# と .NET 向けのオープンソース IDE — (原文: Zaneris/passenger) | • Avalonia で作られ、Windows、macOS、Linux で動作する無料の IDE。<br>• Roslyn ベースのエディタ、ホットリロード対応の独自デバッガ、CPU とメモリのプロファイラを備える。<br>• Avalonia と WPF の XAML 用ツールに加え、コーディングエージェント向けの MCP サーバーも内蔵する。<br><br>停止位置から処理の経過をさかのぼれるデバッグ機能も特徴として挙げている。既存の IDE からの移行を考える場合は、手元のプロジェクトで対応範囲を確かめたい。 | https://github.com/Zaneris/passenger |
| 4 | 本番運用を意識したエージェント型 RAG の実践講座 — (原文: jamwithai/production-agentic-rag-course) | • 「Mother of AI Project」の第 1 段階にあたる、学習者向けのプロジェクト。<br>• 論文を自動で取得し、内容を理解して質問に答える研究アシスタントを作る。<br>• 手を動かしながら、RAG（検索拡張生成）のシステムを基礎から組み立てる構成となっている。<br><br>arXiv の論文という具体的な題材で、データ取得から回答生成までを通して学べる。RAG を断片的に試してきた人が、全体の構成を整理する教材になりそうだ。 | https://github.com/jamwithai/production-agentic-rag-course |
| 5 | vLLM Ascend Plugin：Huawei Ascend で vLLM を動かすプラグイン — (原文: vllm-project/vllm-ascend) | • LLM 推論エンジン vLLM を Huawei Ascend で使うためのハードウェアプラグイン。<br>• コミュニティによって保守されている。<br>• 2026 年 10 月に正式版 v0.30.0、12 月に修正版の v0.30.0.post2 が公開された。<br><br>NVIDIA 製 GPU 以外でも vLLM を使えるようにする取り組みの一つである。対応するモデルや機能は、公式のサポート表で確認したい。 | https://github.com/vllm-project/vllm-ascend |
| 6 | Trivy：コンテナやリポジトリの脆弱性スキャナ — (原文: aquasecurity/trivy) | • 脆弱性、設定ミス、シークレット、SBOM をまとめて検査できるセキュリティスキャナ。<br>• コンテナイメージ、ファイルシステム、Git リポジトリ、仮想マシンイメージ、Kubernetes を対象とする。<br>• Aqua Security がオープンソースで公開している。<br><br>一つのツールで幅広い対象を検査でき、CI に組み込む選択肢になる。検出結果は量が多くなりやすいため、対応の優先順位を決めておくと運用しやすい。 | https://github.com/aquasecurity/trivy |
| 7 | Fiber：Express 風の Go 製 Web フレームワーク — (原文: gofiber/fiber) | • Node.js の Express に着想を得た、Go の Web フレームワーク。<br>• 高速な HTTP エンジンである Fasthttp の上に構築されている。<br>• メモリ割り当ての抑制と性能を重視しており、Go 1.26 以上が必要となる。<br><br>Express の書き方に慣れた開発者が Go に移る際の候補になる。標準の `net/http` とは土台が異なるため、使いたいミドルウェアとの互換性は事前に確認したい。 | https://github.com/gofiber/fiber |

## Hacker News

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 自分のスマートフォンを自分で所有するための取り組み — (原文: Own Your Phone Initiative) | • 取得時点の HN で最多の 215 ポイント・コメント 49 件を集めた。<br>• 「Own Your Phone」を掲げる取り組みの公式サイトである。<br>• 名称からは、端末に対する利用者の主導権を訴える内容がうかがえる。<br><br>購入した端末を利用者がどこまで自由に扱えるかという論点は、HN でも関心が高い。運営主体や具体的な要求は公式サイトで確認したい。 | https://www.ownyourphone.org/ |
| 2 | Google、Gemini Live 1 と Gemini Live Duplex 1 を発表 — (原文: Gemini Live 1 and Gemini Live Duplex 1) | • Google の公式ブログで公開され、98 ポイント・コメント 34 件。<br>• Gemini の新モデルとして 2 種類が紹介されている。<br>• 「Duplex」の名称からは、聞きながら話す双方向の対話を意識したモデルとみられる。<br><br>音声対話では OpenAI も GPT-Live のアーキテクチャを公開しており、各社の開発が続いている。提供範囲や料金は公式ブログで確認したい。 | https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ |
| 3 | X サーバーの新版 Xorg-Server 26.1.0 が公開 — (原文: Xorg-Server 26.1.0) | • X.Org のメーリングリストで告知され、48 ポイント・コメント 5 件。<br>• X Window System のサーバー実装である Xorg-Server の新版にあたる。<br>• 変更点は告知メールに記載されている。<br><br>Linux デスクトップでは Wayland への移行が進む一方、X11 に依存する環境も残っている。利用中の場合は、ディストリビューションでの提供時期と変更点を確認したい。 | https://lists.x.org/archives/xorg-announce/2026-December/003775.html |
| 4 | Meta のモデル「Muse Ember 1.1」 — (原文: Muse Ember 1.1) | • Meta の開発者向けサイトのモデル紹介ページで、23 ポイント・コメント 11 件。<br>• Muse シリーズの「Ember」のバージョン 1.1 が掲載されている。<br>• 性能や料金は raw データからは読み取れない。<br><br>はてなブックマークでも Muse の Windows 対応が話題になっており、Meta の AI への関心が続いている。用途や他モデルとの違いは公式ページで確認したい。 | https://dev.meta.ai/models/muse-ember |
| 5 | Cisco、深刻度が最大のファイアウォール・VPN の脆弱性の悪用を警告 — (原文: Cisco warns of max severity firewall and VPN flaw exploited in attacks) | • BleepingComputer の記事で、3 ポイント。<br>• Cisco が、ファイアウォールと VPN に関わる深刻度最大の脆弱性について警告したと伝えている。<br>• URL から対象は ASA と FTD とみられ、すでに攻撃に悪用されているという。<br><br>HN での得点は低いが、社外との境界に置かれる機器であり影響は大きくなりうる。該当製品を運用している場合は、Cisco の公式情報で対象バージョンと対策を早めに確認したい。 | https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/ |
| 6 | Kubernetes v1.38「The Lotus of the Heart」が公開 — (原文: Kubernetes v1.38: The Lotus of the Heart) | • Kubernetes 公式ブログのリリース告知で、2 ポイント。<br>• バージョン 1.38 が 12 月 16 日付で公開された。<br>• リリースごとのテーマ名は「The Lotus of the Heart」。<br><br>クラスタを運用している場合は、廃止される API や既定値の変更を先に確認しておきたい。マネージドサービスでの提供時期は事業者ごとに異なる。 | https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/ |
| 7 | NATS サーバー、オープンソース版へのバックポートを終了 — (原文: NATS server: no more open source backports) | • NATS 公式ブログの、リリース手順の変更に関する記事で、3 ポイント。<br>• 投稿タイトルは、オープンソース版へのバックポートがなくなると伝えている。<br>• 対象となるバージョンや開始時期は公式ブログに記載がある。<br><br>古い系列を使い続けている利用者は、修正を受け取るために新しい版への更新が必要になる可能性がある。タイトルは投稿者の要約を含みうるため、正確な方針は本文で確認したい。 | https://nats.io/blog/nats-server-release-process-changes/ |
| 8 | AI をうまく使うには「同調しない姿勢」が必要 — (原文: You have to be disagreeable to use AI well) | • Sean Goedecke 氏のブログ記事で、11 ポイント。<br>• AI を使いこなすには、簡単に同意しない姿勢が必要だと主張している。<br>• 取得時点でコメントは付いていない。<br><br>AI の提案をそのまま受け入れず、疑って押し返すことの大切さを説く内容とみられる。個人の見解であり、具体的な根拠や例は記事本文で確認したい。 | https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/ |

## InfoQ Japan

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | Cloudflare、エージェント向けブラウザエンジン「Kitesurf」を発表 | • Cloudflare が新しいブラウザエンジン Kitesurf を発表した。<br>• 人ではなく AI エージェントによる利用を想定している。<br>• 記事の執筆は Renato Losio 氏。<br><br>エージェントが Web を操作する場面が増え、専用の実行環境を用意する動きが出ている。既存ブラウザとの互換性や提供形態は記事本文で確認したい。 | https://www.infoq.com/jp/news/2026/12/cloudflare-kitesurf-browser/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global |
| 2 | OpenAI、音声対話を支える GPT-Live のアーキテクチャを公開 | • OpenAI が GPT-Live のアーキテクチャを公開した。<br>• 継続的で、状態を保持する音声対話を実現する仕組みとしている。<br>• 記事の執筆は Eran Stiller 氏。<br><br>音声対話では、応答の速さに加えて会話の文脈を保ち続ける設計が課題になる。同種のサービスを作る開発者にとって、構成を学ぶ材料になりそうだ。 | https://www.infoq.com/jp/news/2026/12/openai-gpt-live/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global |
| 3 | Uber、Kubernetes 基盤でスケーリングの「意図」と「実行」を分離 | • Uber の Kubernetes 基盤におけるスケーリング設計を紹介している。<br>• どう拡縮したいかという意図と、実際の実行を分けた点が特徴となっている。<br>• 記事の執筆は Matt Saunders 氏。<br><br>判断と実行を分けると、それぞれを独立して変更や検証をしやすくなると考えられる。Uber 規模での事例であるため、自社の規模に合うかは見極めが必要である。 | https://www.infoq.com/jp/news/2026/12/uber-kubernetes-scaling/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global |
| 4 | 第 3 レベルの .name ドメイン登録廃止は、なりすましを助長するのか | • ICANN による、第 3 レベルの .name ドメイン登録の廃止を取り上げている。<br>• 廃止がなりすまし被害を助長するのではないかという懸念を論じている。<br>• 記事の執筆は Olimpiu Pop 氏。<br><br>メールや各種アカウントに使っているドメインを失うと、本人確認の前提が崩れるおそれがある。該当するドメインの利用者は、移行の条件と期限を確認したい。 | https://www.infoq.com/jp/news/2026/12/name-domain-drop/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global |

## はてなブックマーク (tech)

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | まつもとゆきひろ氏が自らを開発ループから外した理由 | • エンジニア type の記事で、この日最多の 418 users を集めた。<br>• Ruby の父として知られるまつもと氏が、コードを 1 行も書かず、レビューも AI に任せる開発について語っている。<br>• 自身を開発ループから外した理由が主題となっている。<br><br>著名な言語設計者の実践として関心を集めている。対象となる開発の性質によって向き不向きがあるため、前提条件は記事本文で確認したい。 | https://type.jp/et/feature/32323/ |
| 2 | 未経験の税理士が AI で業務ツールを自作、月 100 時間の「保守地獄」に | • ITmedia NEWS の記事で、273 users。<br>• プログラミング経験のない税理士が、AI を使って業務ツールを自作した事例を扱っている。<br>• その後、月 100 時間の保守作業に追われることになったという。<br><br>AI によって作るハードルは下がっても、維持の負担は残ることを示す事例である。業務に使う場合は、作る前に保守の担当と範囲を決めておきたい。 | https://www.itmedia.co.jp/news/article/2612/16/2000004051/ |
| 3 | Meta の AI「Muse」が Windows に対応、PC の操作も任せられる | • PC Watch の記事で、169 users。<br>• Muse が Windows で使えるようになったと伝えている。<br>• PC の操作まで任せられる点が紹介されている。<br><br>同じ日には Qiita の「2026年12月現在の Muse の活用状況」も 159 users を集めている。PC の操作を任せる場合は、与える権限と扱うデータの範囲を確認しておきたい。 | https://pc.watch.impress.co.jp/docs/news/2165136.html |
| 4 | 家庭用 PC で動く音楽生成 AI「ACE Music v1 Flash」など、生成 AI 技術 5 つを解説 | • テクノエッジの連載「生成AIウィークリー」の記事で、148 users。<br>• 家庭用 PC で動く無料の音楽生成 AI「ACE Music v1 Flash」を、「Suno v6 超え」として紹介している。<br>• 学びたい知識をブラウザゲームに変換する「Game-Anything」なども取り上げている。<br><br>手元の PC で動く生成 AI の選択肢が、音楽の分野でも広がっている。性能の比較は評価方法に左右されるため、実際の出力で確かめたい。 | https://www.techno-edge.net/article/2026/12/16/6029.html |
| 5 | 「今すぐ Lean を使ってください」と勧める Qiita 記事 | • Qiita の記事で、137 users。<br>• 定理証明支援系でありプログラミング言語でもある Lean の利用を勧めている。<br>• タグには「数学」「AI」などが付いている。<br><br>AI が生成した証明やコードを機械的に検証する手段として、Lean への関心が高まっている。筆者が勧める理由と始め方は記事本文で確認したい。 | https://qiita.com/grandchildrice/items/d68fe6425f285f78b738 |
| 6 | GPU の排熱で湯を沸かす家庭用給湯器の新モデルが登場 | • CNET Japan の記事で、107 users。<br>• 自宅の給湯器を「AI データセンター」として使う新モデルを紹介している。<br>• GPU の計算で生じる排熱を給湯に利用する。<br><br>データセンターの電力消費と排熱が課題となるなか、熱を家庭で使う発想である。費用の負担、騒音、故障時の対応など、実用面の条件は記事本文で確認したい。 | https://japan.cnet.com/article/35256459/ |
| 7 | IT 業界で進む淘汰、大手は堅調でも倒産は最多に | • 日本経済新聞の記事で、92 users。<br>• 大手が堅調な一方で、IT 業界の倒産が最多になったと報じている。<br>• AI が下請け構造を変えつつあると指摘している。<br><br>前日に「IT業界、案件が枯れてきた」という匿名投稿が話題になったのと重なるテーマである。倒産件数の集計範囲や要因の内訳は記事本文で確認したい。 | https://www.nikkei.com/article/DGXZQOUC013AG0R01C26A2000000/ |
| 8 | iOS のゼロデイ脆弱性「hotd0g」が公開される | • GIGAZINE の記事で、15 users。<br>• iPhone や iPad のアプリが、他のアプリのデータを読み書き・改変できる脆弱性だと伝えている。<br>• 「hotd0g」という名称で公開された。<br><br>アプリ同士を隔離する仕組みに関わるため、影響は小さくないとみられる。対象となる iOS のバージョンと修正の有無を確認し、更新が提供されたら早めに適用したい。 | https://gigazine.net/news/20261216-hotd0g-ios/ |

## Zenn

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | エンジニアに信頼される PdM になるために、システム構成図を書いた | • ソフトバンクの記事で、この日の取得分で最多の 45 いいね。<br>• プロダクトマネージャーが、自らシステム構成図を書いた経験を紹介している。<br>• エンジニアからの信頼を得ることを目的としている。<br><br>図を書く過程は、システムへの理解を深め、会話の土台をそろえる助けになる。職種をまたいだ協力の進め方として参考になりそうだ。 | https://zenn.dev/softbank/articles/1ad6f9bea41ecc |
| 2 | GitHub の設定画面を手作業で操作する生活から卒業する | • 41 いいねを集めた記事。<br>• 画面上で 1 つずつ行うリポジトリ設定をやめる方法を扱っている。<br>• tech カテゴリの記事である。<br><br>リポジトリが増えるほど、手作業の設定は漏れやばらつきの原因になる。使うツールや適用の手順は記事本文で確認したい。 | https://zenn.dev/tmknom/articles/repository-configurator |
| 3 | useEffect は「外部システムとのやり取りのパターン」に応じて使う | • 34 いいねを集めた、React に関する記事。<br>• `useEffect` を経験則で使うのではなく、パターンに応じて使い分けるよう提案している。<br>• 外部システムとのやり取りを判断の軸に置いている。<br><br>`useEffect` は使いどころを誤りやすく、不具合の原因になりやすい。チームで判断基準をそろえる際の材料になりそうだ。 | https://zenn.dev/calloc134/articles/react-side-effect-patterns |
| 4 | E2E テストを AI に丸投げする前に必要な整備 | • レバテックの記事で、24 いいね。<br>• E2E テストを AI に任せる前に整えておくべきことを扱っている。<br>• はてなブックマークでも 41 users を集めた。<br><br>AI に任せる範囲を広げるほど、土台となる環境やルールの質が結果を左右する。整備の具体的な項目は記事本文で確認したい。 | https://zenn.dev/levtech/articles/c022b2c9d5c019 |
| 5 | Go 1.28 以降は構造体を渡すコードを短く書けそう | • 23 いいねを集めた、Go に関する記事。<br>• 構造体を渡す際の記述が短くなる見通しを紹介している。<br>• URL からは、複合リテラルの型推論に関する変更であることがうかがえる。<br><br>型名の繰り返しが減れば、引数に構造体を使うコードが読みやすくなる可能性がある。今後のバージョンの話であり、正式な仕様はリリース時に確認したい。 | https://zenn.dev/aqyuki/articles/go-type-inferred-composite-literal |
| 6 | 盛り上がったはずの Claude Code 交流会に誰も来なくなった話 | • セーフィーの記事で、21 いいね。<br>• 当初は盛り上がった Claude Code の交流会に、参加者が来なくなった経緯を扱っている。<br>• idea カテゴリの記事である。<br><br>ツールの社内普及では、最初の関心をどう継続させるかが課題になりやすい。参加者が離れた理由やその後の工夫は記事本文で確認したい。 | https://zenn.dev/safie_inc/articles/1a26dcf7454f2d |
| 7 | 一人で 1,000 PR の大型リリース、スピードと質を両立させる開発プロセス | • カウシェの記事で、17 いいね。<br>• 一人で 1,000 件のプルリクエストに及ぶ大型リリースを扱っている。<br>• 速さと品質を両立させるための開発プロセスを紹介している。<br><br>一人あたりの変更量が増えると、確認の仕組みが品質を左右する。チームの規模やプロダクトの性質を踏まえて、取り入れられる部分を見極めたい。 | https://zenn.dev/kauche/articles/kauche-launch-speed-and-quality |
| 8 | Python 4,000 行を、人間のレビューに頼らず 2 週間で TypeScript に移植 | • bita の記事で、12 いいね。<br>• 約 4,000 行の Python コードを、2 週間で TypeScript に移植した事例を紹介している。<br>• 人間のレビューに頼らずに進めた点が特徴となっている。<br><br>レビューの代わりに何で正しさを確かめるかが、この進め方の要点になる。検証の方法と残った課題は記事本文で確認したい。 | https://zenn.dev/bita/articles/5b4537891fd9cb |
