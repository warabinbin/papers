# Papers & notes

LLMの生成を速くする仕組みを中心に、論文と技術資料を整理しています。特に、投機的デコーディングが**どの負荷で速くなるか**に関心があります。

## Speculative Decoding: 読み始めの5本

- **基礎** · [Fast Inference from Transformers via Speculative Decoding](https://proceedings.mlr.press/v202/leviathan23a.html)（ICML 2023）  
  小さいモデルで候補を作り、大きいモデルでまとめて検証する原典。ターゲットの出力分布を保つ仕組みと、受理率・ドラフトのコストが加速に効く理由。
- **ドラフト設計** · [EAGLE-3](https://arxiv.org/abs/2503.01840)（2025）  
  複数層の特徴を使ってトークンを直接予測する。旧EAGLEとの違いや、ドラフト学習データを増やす意味を追うのに向いている。
- **検証木** · [Sequoia](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ea1f5f0878d43ff4fb8bf64ef4a2326c-Abstract.html)（NeurIPS 2024）  
  候補を検証する木の形を動的計画法で選ぶ。候補を増やしたとき、受理トークン数の増加が検証コストに見合うかが読みどころ。
- **長文とバッチ** · [MagicDec](https://arxiv.org/abs/2408.11049)（2024）  
  入力長とバッチサイズによるボトルネックの変化を分析し、ドラフト側で疎なKVキャッシュを使う。低並行時の速度だけで手法を選ばないための一冊。
- **ブロック並列** · [DFusion](https://arxiv.org/abs/2612.23699)（2026、プレプリント）  
  ターゲットの複数の特徴を混ぜ、並列に生成する候補位置を区別する。DFlash2・DSparkなどへの適用を提案。結果は論文のSGLang・Qwen3-4Bでの評価条件とセットで読む。

## 実測を見るとき

- 自己回帰のみをベースラインにして、モデル、入力・出力長、温度、並行数をそろえる。
- 受理長と、実際にユーザーが感じるトークン生成間隔（ITL）、サーバー全体の出力 tok/s を分けて比較する。
- 速くならなかった条件も残す。比較例は [Speculators Open Research Hub](https://docs.vllm.ai/projects/speculators/en/stable/research/)。

## テーマ別メモ

- **推論**: [Speculative Decoding](https://github.com/warabinbin/papers/issues/2) · [vLLM](https://github.com/warabinbin/papers/issues/3) · [量子化](https://github.com/warabinbin/papers/issues/4)
- **基盤・OSS**: [推論最適化ツール](https://github.com/warabinbin/papers/issues/9) · [ルーティング・ゲートウェイ](https://github.com/warabinbin/papers/issues/10)
- **学習**: [事前学習](https://github.com/warabinbin/papers/issues/8) · [ポストトレーニング](https://github.com/warabinbin/papers/issues/6) · [合成データ](https://github.com/warabinbin/papers/issues/7) · [強化学習](https://github.com/warabinbin/papers/issues/5)
