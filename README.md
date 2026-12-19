# Papers & notes

LLMの生成を速くする仕組みを中心に、論文と技術資料を整理しています。特に、投機的デコーディングが**どの負荷で速くなるか**に関心があります。

## Speculative Decoding: 読み始めの5本

1. **原典** · [Fast Inference from Transformers via Speculative Decoding](https://proceedings.mlr.press/v202/leviathan23a.html)（ICML 2023）  
   候補をまとめて検証し、ターゲットの出力分布を保つ仕組み。受理長とドラフト・検証のコストを分けて考える出発点。
2. **MTP** · [DeepSeek-V3 Technical Report §2.2](https://arxiv.org/html/2412.19437v2#S2.SS2)（2024）  
   学習時に組み込んだ複数トークン予測を、推論時のドラフトにも転用できる。MTPは学習の仕組みであり、それ自体が推論時の検証手順ではない。学習目的の背景は [Better & Faster Large Language Models via Multi-token Prediction](https://arxiv.org/abs/2404.19737)。
3. **逐次ドラフト** · [EAGLE-3](https://arxiv.org/abs/2503.01840)（2025）  
   ターゲットの複数層の特徴を使い、ドラフトモデルが候補トークンを逐次予測する。
4. **ブロック並列ドラフト** · [DFlash](https://arxiv.org/abs/2602.06036)（2026）  
   ドラフトをブロック単位で並列に生成する。EAGLE-3と比べて、候補を作るコストがどう変わるかを見る。
5. **半自己回帰ドラフトと適応的な検証** · [DSpark](https://arxiv.org/abs/2607.05147)（2026）  
   ドラフト側は軽い逐次処理でブロック内の依存を扱い、検証側は候補の確信度と負荷に応じて検証長を調整する。

## 深掘り

- **[DFlash2](https://docs.vllm.ai/projects/speculators/en/latest/user_guide/algorithms/dflash2/)**（実装資料）: DFlashを読んだあと、局所動的畳み込みと候補セレクタが並列ドラフトに何を加えるかを見る。
- **[Sequoia](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ea1f5f0878d43ff4fb8bf64ef4a2326c-Abstract.html)**（NeurIPS 2024）: 検証木の形を動的計画法で選ぶ。候補を増やす利得と検証コストの釣り合いが読みどころ。
- **[MagicDec](https://arxiv.org/abs/2408.11049)**（2024）: 入力長やバッチサイズによるボトルネックの変化を分析し、ドラフト側に疎なKVキャッシュを使う。
- **[DFusion](https://arxiv.org/abs/2612.23699)**（2026、プレプリント）: ターゲットの特徴の混ぜ方と候補位置の区別を工夫する。DFlash2・DSparkなどへの適用を提案。数値はSGLang・Qwen3-4Bの評価条件とセットで読む。

## 実測を見るとき

- 自己回帰のみをベースラインにして、モデル、入力・出力長、温度、並行数をそろえる。
- 受理長と、実際にユーザーが感じるトークン生成間隔（ITL）、サーバー全体の出力 tok/s を分けて比較する。
- 速くならなかった条件も残す。比較例は [Speculators Open Research Hub](https://docs.vllm.ai/projects/speculators/en/stable/research/)。

## テーマ別メモ

- **推論**: [Speculative Decoding](https://github.com/warabinbin/papers/issues/2) · [vLLM](https://github.com/warabinbin/papers/issues/3) · [量子化](https://github.com/warabinbin/papers/issues/4)
- **基盤・OSS**: [推論最適化ツール](https://github.com/warabinbin/papers/issues/9) · [ルーティング・ゲートウェイ](https://github.com/warabinbin/papers/issues/10)
- **学習**: [事前学習](https://github.com/warabinbin/papers/issues/8) · [ポストトレーニング](https://github.com/warabinbin/papers/issues/6) · [合成データ](https://github.com/warabinbin/papers/issues/7) · [強化学習](https://github.com/warabinbin/papers/issues/5)
