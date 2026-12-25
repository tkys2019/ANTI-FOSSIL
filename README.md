# ANTI-FOSSIL | Raw Intelligence

> **If we built an intelligence that never saw the world through human eyes, would it discover the same laws of motion?**  
> **人間の目で世界を見たことのない知能も、私たちと同じ運動法則を見つけるだろうか。**

**Status / 現状**　Research manifesto · 0 lines of code · No results yet  
研究マニフェスト公開段階 · コード0行 · 実験結果なし

## The imprint / 人間の魚拓

In Japan, a *gyotaku* is a print made by pressing paper against an inked fish. Imagine trying to discover the shape of life in the universe from a stack of prints, all taken from the same fish.

一匹の魚から、何万枚もの魚拓を取る。その山を眺めて「宇宙の生命は、みなこの形に行き着く」と結論づけたら、さすがに気が早い。

We train machines on our words, our pictures, and our categories. Then we look inside and find traces of ourselves. How much of that resemblance did we put there? How much would any learner discover by living in the same universe?

人間の言葉、人間が撮った写真、人間がつけた名前で機械を育てる。その中を覗くと、そこに人間の面影がある。どこまでが私たちの残した魚拓で、どこからが同じ宇宙に生きれば誰もが出会う構造なのだろう。

**We want to grow an alien intelligence. Our first experiment gives it every chance to prove us wrong.**

**異質な知能を育てたい。だから最初に、魚拓仮説が負ける実験を用意する。**

## Three bets / 三つの仮説

| Hypothesis / 仮説 | What we expect to see / 観測されるはずのこと |
| --- | --- |
| **H1 · Imprint / 魚拓** | At matched predictive accuracy, removing a particular human cue reduces alignment with human judgments. Restoring the cue restores alignment. <br>予測精度を揃えても、人間由来の手がかりを一つ外すと、人間の判断との類似度が下がる。戻せば類似度も回復する。 |
| **H2 · Convergence / 収斂** | As prediction improves, learners agree more closely on which physical states are similar, even across sensors and architectures. <br>予測が上達するほど、センサーや計算構造が違っても「どの物理状態どうしが似ているか」という判断が近づく。 |
| **H3 · Partial convergence / 部分収斂** | Learners recover the same physical invariants and predict the same interventions, yet group states differently. <br>同じ保存量を捉え、外から力を加えた結果も同じように予測できる。それでも状態の分類の仕方は異なる。 |

These predictions can overlap. A shared representation across machines can still differ from ours. We will report each comparison separately.

三つは両立しうる。機械どうしが似ていても、人間に似ているとは限らない。比較結果はそれぞれ分けて報告する。

## Experiment 01 / 最初の実験

### One pendulum, two instruments / 一つの振り子、二つの観測装置

Watch a pendulum pass through its lowest point. A single photograph cannot tell you which way it is moving. A short history can. What does a learner keep when it has room to remember only a few bits?

振り子が真下を通過する瞬間を一枚の写真に収める。これだけでは、右に向かっているのか左に向かっているのか分からない。少し前から見ていれば分かる。では、数ビットしか記憶できない知能は、何を残すだろう。

1. **Build a small universe / 小さな宇宙をつくる**  
   Simulate an ideal pendulum. Record synchronized RGB frames and signals from two simulated magnetic sensors. Keep the equations, angle, angular velocity, and energy hidden from the learners for evaluation.  
   理想振り子をシミュレートし、RGB映像と仮想磁気センサー2個の信号を同期して記録する。運動方程式、角度、角速度、エネルギーは評価用に取り分け、学習器には渡さない。

2. **Change one thing at a time / 一つずつ変える**  
   Begin with the same predictor on each stream. Then compare a recurrent network and a reservoir on both streams. Within each condition, test the effect of adding human categories such as “left” and “right” as an auxiliary training task. Include shuffled labels as a control.  
   まず同じ予測器で入力だけを変える。次に、両方の入力で再帰型ネットワークとリザバーを比較する。各条件で「左」「右」など人間の分類を補助課題として加え、ラベルをシャッフルした対照群も置く。

3. **Predict across time / 遠い未来まで予測する**  
   Predict a distribution over future observations from a window of past measurements. Vary the memory budget and forecast horizon independently. Compare against repeating the last observation and a simple linear predictor.  
   過去の観測列から未来の観測値の確率分布を予測する。記憶容量と予測時間を独立に変え、直前の値をそのまま返す方法や線形予測と比べる。

4. **Give it a push / 横からひと押しする**  
   Train on a limited range of impulses. Hold out combinations of push timing, strength, and initial state. Supply the push as an input and ask what happens next. Split by entire trajectories so neighboring frames cannot leak into the test set.  
   限られた範囲の外力で学習させる。押すタイミング、強さ、初期状態の組み合わせを一部取り置き、押し方を入力してその後を予測させる。隣接フレームの混入を防ぐため、軌道単位で訓練用と評価用に分ける。

### What would change our minds? / 何が出たら考えを変えるか

- **H1** — If removing and restoring labels has no meaningful effect within a predefined margin, the label-based version of the imprint hypothesis loses support.  
  ラベルを外しても戻しても、差が事前に定めた許容幅に収まるなら、ラベルに由来する魚拓説は弱まる。
- **H2** — If equally capable learners consistently disagree about state similarity beyond variation across random seeds, broad convergence loses support in this setting.  
  同等の予測能力を持つ学習器の間で、初期値の違いによるばらつきを超えて状態の捉え方が異なり続けるなら、この条件での広い収斂説は弱まる。
- **H3** — If the apparent differences vanish after a simple change of coordinates, we have little evidence for distinct ways of organizing the same physics.  
  座標を簡単に変換するだけで差が消えるなら、同じ物理現象を別の仕方で捉えたと主張する根拠は乏しい。

Before training, publish the data splits, compute budgets, seed count, similarity metrics, and decision thresholds. Check how much of the physical state each sensor can reveal. A blind spot in an instrument can masquerade as a difference in intelligence.

学習前にデータ分割、計算予算、試行数、類似度の指標、判定基準を公開する。各センサーから物理状態をどこまで復元できるかも調べる。観測装置の死角が、知能の違いに見えることがある。

Compare representations on the same held-out states using representational similarity analysis (RSA). Test whether simple decoders recover energy between pushes. For H1, collect independent human similarity judgments on the same trajectories. Until then, report only machine-to-machine comparisons. Claims about brains require neural measurements.

同じ未学習の状態に対して表現類似性分析（RSA）を行い、外力が加わらない区間のエネルギーを簡単な変換で読み出せるか調べる。H1の検証には、同じ軌道を人間がどれほど似ていると感じるかを別途測る。それまでは機械間の比較に限る。脳との類似を論じるには神経活動の測定が必要だ。

## Beyond the pendulum / 振り子の先へ

Move from simulations to physical sensors, then to radio telescope streams and other difficult signals. Try evolved topologies and physical reservoirs. Log every filter, sampling choice, and objective. Even a “raw” waveform bears the imprint of its instrument.

シミュレーションから実機へ、さらに電波望遠鏡などの複雑な観測信号へ進む。進化計算で探索した構造や物理リザバーも試す。フィルター、標本化の条件、目的関数はすべて記録する。「生の波形」にも観測装置の魚拓は残る。

Freeze and archive the learned representations before asking an LLM to explain them. Test candidate equations on unseen trajectories and interventions. Keep anything we cannot translate. It may be the most interesting part.

LLMに説明させる前に、学習した表現を固定して保存する。候補の数式は未知の軌道と介入実験で検証する。翻訳できなかったものも捨てない。そこが一番面白いかもしれない。

## Reading list / 先行研究

- [Unsupervised neural network models of the ventral visual stream](https://pubmed.ncbi.nlm.nih.gov/33431673/) — How far can vision models get without labels? / ラベルなしで視覚野の応答をどこまで予測できるか。
- [Discovering physical concepts with neural networks](https://arxiv.org/abs/1807.10300) — What survives a bottleneck? / 情報を絞るとどんな物理概念が残るか。
- [Discovering State Variables Hidden in Experimental Data](https://arxiv.org/abs/2112.10755) — Which variables describe a moving system? / 運動を記述する変数をどう見つけるか。
- [Challenging Common Assumptions in the Unsupervised Learning of Disentangled Representations](https://proceedings.mlr.press/v97/locatello19a.html) — Can observations alone identify the underlying factors? / 観測だけで背後の要因を特定できるか。
- [Universally Converging Representations of Matter Across Scientific Foundation Models](https://arxiv.org/abs/2512.03750) — How much do models of matter agree? / 物質を学んだモデルの表現はどこまで一致するか。

## Wanted / 募集

The first pull request could be tiny. Give us one simulated pendulum, two synchronized observation streams, and a plot showing where a linear predictor fails. A counterexample that breaks the experiment is equally welcome.

最初のPRは小さくていい。振り子を一つ、同期した観測列を二種類、線形予測が外れるところを示すグラフを一枚。実験の穴を突く反例も大歓迎。

Physicists, neuroscientists, signal processing enthusiasts, people with spare GPUs, and mad scientists of every persuasion are welcome. If the fish comes back, we publish that too.

物理学者、神経科学者、信号処理が好きな人、GPUを余らせている人、あらゆる流派のマッドサイエンティストを募集します。また同じ魚が出てきたら、それも発表しよう。

**Somebody, please build this!**  
**誰かやってー！**
