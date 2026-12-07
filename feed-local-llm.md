# GitHub Trending — ローカルLLM記事 全数要約 — 2026-12-08

## ローカルLLM関連リポジトリ

| # | タイトル | 要約 | URL |
|---|----------|------|-----|
| 1 | NVIDIA Blackwell 向けに最適化したローカルLLM推論エンジン「Basalt」 — (原文: jesdga95/basalt) | • NVIDIA Blackwell GPU（sm_120）に最適化した、大規模言語モデル向けのローカル推論エンジン<br>• Linux と Windows x64 に加え、DGX Spark（GB10、Arm64）でも動作する<br>• Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Gemma 4、GLM-5.3-Flash など複数のモデルに対応すると説明されている<br><br>VRAM に収まらない部分（mixture-of-experts モデルの expert 群）をシステムメモリ側に置く構成が説明されており、単一GPUで大きめの MoE モデルを動かす用途を想定しているとみられる。対象ハードウェアを Blackwell 世代に絞っているため、該当GPUや DGX Spark の利用者にとっての選択肢となる一方、実際の性能は各自の環境での確認が必要になる。 | https://github.com/jesdga95/basalt |

## ⚠ Reddit r/LocalLLaMA（取得失敗）

本日の取得は失敗しました（RuntimeError: donsetch exited 3: [state] cookie vault lock failed: Permission denied (os error 13)
[state] cookie vault lock failed: Permission denied (os error 13)
[state] cookie vault persist failed: Permission denied (os error 13)
[state] cookie vault lock failed: Permission denied (os error 13)
[state] cookie vault persist failed: Permission denied (os error 13)）。Redditの記事は掲載していません。
