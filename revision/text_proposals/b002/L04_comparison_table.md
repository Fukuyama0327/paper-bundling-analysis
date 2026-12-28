# R2-L04 比較表

査読者の指定する4軸（何を最適化するか、需要は既知か確率的か、管理境界は固定か変数か、実際の調達成果を評価したか）で並べる。色や網掛けは使わない。

## 表の案

**Table [TBD]. Comparison of representative studies with the present study**

| Study | What is optimized or examined | Demand | Grouping or boundaries | Actual procurement outcomes evaluated |
|---|---|---|---|---|
| Arachi et al. (2022) | Effect of municipal unions on procurement performance (not an optimization) | Observed contracts | Existing unions, given | Yes: rebate, delay, cost overrun |
| Ridderstedt and Nilsson (2022) | Effect of bundling on cost (not an optimization) | Observed contracts | Existing bundles, given | Yes: winning bids and bid participation |
| Qiao (2019) | Effects of bundling; assignment of projects to contracts to minimize cost | Known candidate projects | Contracts are variables; management areas not considered | Yes: cost, duration, competition, overrun and delay |
| Qiao et al. (2026) | Assignment of projects to contracts to minimize total cost | Known candidate projects | Contracts are variables; management areas not considered | Indirectly: models estimated from past contracts |
| Gooijer (2024) | Comparison of clustering strategies by simulation (not an optimization) | Simulated | Predefined strategies | No |
| Haugland et al. (2007) | Delivery districts for vehicle routing | Stochastic | District boundaries are variables | No |
| Diglio et al. (2020); Pomes et al. (2025) | Compact districts with balanced demand | Stochastic | District boundaries are variables | No |
| Markov-based intervention optimization (e.g., Medury and Madanat 2013; Nakazato et al. 2023) | Intervention policies | Stochastic deterioration | Asset portfolio, given | No |
| **This study** | Management areas that minimize the expected number of contracts | Stochastic, derived from a deterioration model | Management areas are variables | No |

## 表を読むときの注意

- 本研究の最後の列は **"No"**。期待契約件数はモデルの計算値で、実際の入札や契約の成果ではない。ここを正直に書くことが、L02への回答にもなる。
- 4軸のどれか1つだけなら、本研究と同じ組合せの先行研究がある（確率的需要と可変の境界は Haugland、Diglio、Pomes）。違いは2列目の目的と、需要を劣化モデルから導く点に出る。
- したがって「確率的需要の地域分割を初めて扱った」とは書かない。

## 行ごとの確認水準

| 行 | 水準 | 残る確認 |
|---|---|---|
| Arachi | WP本文（一部のページ） | 雑誌版での結果の変更 |
| Ridderstedt and Nilsson | WP本文（一部のページ） | 雑誌版での結果の変更 |
| Qiao 2019 | 本文（一部のページ） | なし |
| Qiao et al. 2026 | 本文（一部のページ） | なし |
| Gooijer | 要旨と現稿の記述 | Demand列の "Simulated" |
| Haugland | 二次（R008、Pomes et al.） | 目的関数の正確な記述 |
| Diglio 2020 | 要旨と二次（Pomes et al.） | 目的関数の正確な記述 |
| Pomes 2025 | 本文（一部のページ） | なし |
| Markov型 | 現稿の記述のみ | **著者の確認が必要** |

## 著者コメント「新規性が減る」への答え

表がなくても、確率的な地域分割の先行研究は査読者が自分で見つけられる。こちらから示して違いを書くほうが安全。表にすると、劣化モデルから需要を導き、期待契約件数を目的に境界を決めた研究が、確認した範囲では他にないことも見える。

## 回答書の案（採用後に使う）

> We added a comparison table (Table [TBD]) covering what each study optimizes or examines, whether demand is known or stochastic, whether boundaries are fixed or variable, and whether actual procurement outcomes are evaluated. While preparing it, we identified earlier work on districting under stochastic demand, which we now cite. We have narrowed our claim accordingly: the contribution lies in deriving repair demand from a deterioration model, converting it into the expected number of contracts, and using that number to design management areas. The table also states that this study does not evaluate actual procurement outcomes.
