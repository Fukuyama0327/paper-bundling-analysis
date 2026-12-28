# 段落4 マルコフ型の補修最適化 — 改訂案

対象: `main_en.tex` L111 付近の "Because the repair demands considered in this study arise in the future..."。b002とb003では変更なしとしていた段落。

## 1. 第2文の引用

現稿は、インフラ管理の例として `Golabi1997,Mizutani2023,Nakazato2023,Kivanc2025` を引用している。`Kivanc2025` はインフラを扱わないので、`Mizutani2020` に替える。文は変えない。

> ... to recent network- and system-level studies \cite{Golabi1997,Mizutani2020,Mizutani2023,Nakazato2023}.

## 2. "At the network, system, and portfolio levels, ..." と、次の "However, these studies generally take ..." の2文を差し替え

> At the network and system levels, Markov-based optimization has been extended to coordinate interventions across multiple assets. \citeN{Medury2013} selected pavement maintenance and rehabilitation activities under a limit on the network capacity lost to road works, and \citeN{Nakazato2023} derived repair policies that balance the annual repair cost of a group of facilities against its variance. \citeN{Dai2026}$^{\dagger}$ incorporated structural correlation into group maintenance of bridge systems. In an industrial application, \citeN{Kivanc2025} grouped component replacements at scheduled visits so that setup costs are shared. The study closest to contract bundling is that of \citeN{Mizutani2020}, who jointly optimized pavement repair and work zones. In their model, a fixed cost is incurred for each continuous work zone, and work extending beyond a maximum length is counted as an additional zone. Fixed costs are therefore shared only up to a limit, much as repairs can be combined into one contract only up to \(L\) bridges in the present study. Their decisions, however, concern which sections of a given road to repair and where to place work zones, not procurement or the areas over which repairs are pooled. All of these studies take the set of assets as given and optimize intervention decisions, rather than treating the management-area configuration itself as a decision variable.

第3文（CTMCの説明）と、"Extending this spatial perspective, \citeN{Mizutani2025} ..." 以降は変えない。`†` は本文未確認の印で、確認後に外す。

## 3. Introduction の引用（L71）

"used as inputs for optimizing management policies \cite{Madanat1994,Mizutani2020,Nakazato2023,Mehranfar2025,Kivanc2025}" は、主語が "infrastructure management under deterioration uncertainty" なので、`Kivanc2025` を外す。Introductionの新規性の文は、劣化から得た補修需要・契約の束ね・管理エリア設計の組合せを述べており、絞った内容と矛盾しない。変更は提案しない。

## 日本語の要点

- 現稿の "economic, structural, and spatial interdependencies" は、5本をまとめて引用していて、どの論文が何を扱うか分からない。論文ごとに書き分けた。
- 工事区間を数えるMizutani et al. (2020) は、固定費用を上限つきで共有する点が本研究と似ている。違いは、対象の道路が所与であることと、契約やエリアを決めないこと。
- この案は2文を9文に増やす。長すぎる場合は、Medury・Nakazato・Dai・Kıvançの3文を1文に縮め、Mizutaniの説明を残す。

## 回答書の案（L04の回答に加える。採用後に使う）

> We also revised the discussion of Markov-based intervention optimization (Lines [TBD]) to state what each study optimizes. We now explain the similarity between the limited sharing of fixed costs through work zones in Mizutani et al. (2020) and the bundling rule in this study, as well as the differences.
