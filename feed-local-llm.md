# GitHub Trending — ローカルLLM記事 全数要約 — 2026-12-07

## ローカルLLM関連リポジトリ

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | 日常業務向けデスクトップアプリとエージェント構築用 Harness SDK「OpenWorker」 — (原文: andrewyng/openworker) | • 調査・文章作成・コードレビュー・各種ツールをまたぐタスク実行を行うデスクトップアプリを提供<br>• 同じ基盤を Harness SDK として公開し、独自のエージェント型デスクトップ/Webアプリを構築できる<br>• クラウドモデルとローカルモデルのどちらも選択でき、エージェントの権限と承認が必要な操作を利用者が設定できる<br><br>アプリ本体とSDKを併せて提供する構成で、モデルの選択肢にローカル実行が含まれる点がローカルLLM利用者にとっての関心事になる。権限設定と承認フローを利用者側で決められるため、手元のデータやツールを扱う用途での運用のしやすさが今後の評価点になりそうだ。 | https://github.com/andrewyng/openworker |
| 2 | Apple Silicon 向けLLM推論サーバー「oMLX」— 連続バッチ処理とSSDキャッシュをメニューバーから管理 — (原文: jundot/omlx) | • Apple Silicon 向けに最適化したLLM推論サーバーで、連続バッチ処理（continuous batching）に対応<br>• 階層型のKVキャッシュを備え、SSDへのキャッシュも利用する<br>• macOS のメニューバーから直接管理でき、CLI設定やベンチマークの資料も用意されている<br><br>作者は既存のLLMサーバーでは「手軽さ」と「制御性」のどちらかを選ばされたことを開発動機として挙げている。Mac 上でローカル推論を常用する利用者向けの選択肢であり、READMEは日本語を含む複数言語で提供されている。 | https://github.com/jundot/omlx |
| 3 | LLMと拡散モデルをローカルで実行・学習できるUI「Unsloth」 — (原文: unslothai/unsloth) | • LLMと拡散モデルの実行と学習の両方を行えるローカルUI／デスクトップアプリ<br>• GGUF・MLX 形式に加え、Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX などに対応すると説明されている<br>• Windows（x64/ARM64）、macOS、Linux（deb、ARM64 deb、AppImage）向けにネイティブアプリを配布<br><br>推論だけでなく学習までを1つのデスクトップアプリで扱える点を特徴として打ち出しており、プロジェクト側は「モデルの実行と学習を行える初のデスクトップアプリ」と称している。主要OSとARM64を広くカバーしているため、手元の環境でファインチューニングまで試したい利用者の入口になり得る。 | https://github.com/unslothai/unsloth |

## ⚠ Reddit r/LocalLLaMA（取得失敗）

本日の取得は失敗しました（RuntimeError: donsetch exited 3: [state] cookie vault lock failed: Permission denied (os error 13)
[state] cookie vault lock failed: Permission denied (os error 13)
[state] cookie vault persist failed: Permission denied (os error 13)
[state] cookie vault lock failed: Permission denied (os error 13)
[state] cookie vault persist failed: Permission denied (os error 13)）。Redditの記事は掲載していません。
