# R2-L00〜L03 改訂案（b002との差分）

段落Bはb002のまま。段落の位置もb002と同じ。

## A. 規模の経済と不経済（L02）— 差し替え

> Studies of highway and bridge contracts show that bundling has both favorable and unfavorable effects. In a study of Indiana contracts, \citeN{qiao2019tra} estimated that project cost decreased with the number of bundled projects for bridge work, although not all of the estimates were statistically significant, whereas only some types of road work showed savings. \citeN{ridderstedt2023} found strong economies of scale in Swedish pavement replacement contracts. At a given scale, however, adding a site increased the cost, and a wider spread among sites reduced the probability of bidding. Larger bundles were also associated with weaker bidding competition for bridge and road work \cite{qiao2021}. For bridge work, the probability of cost overrun first decreased and then increased when more than about 16 projects were bundled \cite{qiao2024}, and the corresponding value for time delay was about nine projects \cite{qiao2026delay}. These values come from observational data in a single state and are not general design standards. \citeN{assaf2024} further identified limited competition, higher bonding requirements, and fewer opportunities for local contractors as challenges of bundling. A smaller number of contracts is therefore not equivalent to a better procurement outcome. In this study, the expected number of contracts measures the potential for contract consolidation, not cost, competition, or contractor participation.

## C. 共同調達（L01）— 差し替え

> Bundling across municipal boundaries further requires joint procurement. \citeN{arachi2024} compared Italian public works contracts awarded by municipal unions with those awarded by individual municipalities. Contracts awarded by unions had shorter delays, but the study found no clear evidence of cost savings: differences in winning rebates were not significant after matching, and cost overruns did not differ significantly in the full sample. A meta-regression of 18 studies by \citeN{belsebo2021} also reported mixed effects of intermunicipal cooperation on cost, with advantages associated with small populations and delegation to a higher tier of government. \citeN{vandegoorberg2024} examined how Dutch municipalities direct and monitor joint procurement organizations. These studies indicate that the outcomes of cooperation depend on institutional arrangements as well as scale. They take the cooperating group as given and do not examine which assets should be managed together.

## D. 契約の組み方の最適化 — 差し替え

> Several studies have treated the formation of bundles as a decision problem. \citeN{qiao2019} and \citeN{qiao2026} assigned a given pool of candidate projects to contracts so as to minimize total cost, using a greedy heuristic. \citeN{miralinaghi2022} combined bundling with the scheduling of urban road projects in a bilevel model. \citeN{do2025} clustered projects by scope similarity and spatial proximity, and \citeN{shi2026} grouped expressway maintenance sections into contracts by similarity under limits on contract size. In these studies, the projects or sections to be grouped are known in advance. The stochastic emergence of future repair demands is not considered, and \citeN{do2025} noted that municipal boundaries and administrative constraints remain to be incorporated. \citeN{gooijer2024}, focusing on spatial grouping, used simulation to compare maintenance clustering strategies on an abstract network containing 15 bridges selected from a database of Dutch bridges. The strategies were predefined rather than obtained by optimizing the clusters themselves.

## E. 地域分割（段落3の末尾）— 差し替え

> Districting has also been applied to road maintenance. \citeN{kandula1997} designed districts for snow removal in which the workload of each district is matched to an integer number of vehicles. For winter gritting, \citeN{muyldermans2002} treated the number of trucks as the most important objective, and one of the models of \citeN{muyldermans2003} minimizes a lower bound on the number of vehicles, obtained by dividing the workload of each district by the vehicle capacity and rounding up. The expected number of contracts used in the present study has a similar rounding structure. In those studies, however, the workload is known, whereas the number of repairs in the present study is a random variable derived from a deterioration model. Uncertain demand has been considered in other districting studies. \citeN{haugland2007} designed delivery districts that minimize expected routing cost before demands are revealed, and \citeN{diglio2020}$^{\dagger}$ and \citeN{pomes2025} developed stochastic programming models that seek compact districts while balancing uncertain demand. These models do not consider the number of contracts required to carry out the demand that arises in each district.

## F. まとめ（段落5の前半）— 差し替え

> Table [TBD] compares representative studies with the present study. Previous work has optimized the grouping of known projects into contracts, designed maintenance districts with known workloads, designed districts under uncertain demand, and optimized interventions under stochastic deterioration. To the best of our knowledge, however, no study has derived future bridge repair demand from a deterioration model, converted it into the expected number of contracts under a bundling rule, and used that number as the objective for designing management areas.

この後に現稿の "This study addresses this gap by ..." 以降をそのまま続ける（M13の対象なので変更しない）。

## 書誌

b002の `arachi2022` と `ridderstedt2022` は使わず、次に差し替える。`belsebo2021`、`diglio2020`、`haugland2007`、`kandula1997`、`miralinaghi2022`、`muyldermans2003`、`pomes2025`、`shrestha2025`、`vandegoorberg2024` はb002の書誌を使う。

```latex
\bibitem[\protect\citeauthoryear{}{Arachi et al.}{2024}]{arachi2024}
Arachi, G., D. Assisi, B. Cesi, M. G. Giuranno, and F. Russo. 2024. ``Intermunicipal cooperation in public procurement.'' \textit{Reg. Stud.} 58 (11): 2055--2073. \url{https://doi.org/10.1080/00343404.2024.2350615}

\bibitem[\protect\citeauthoryear{}{Do et al.}{2025}]{do2025}
Do, Q., T. Le, M. T. Trinh, and C. Le. 2025. ``Multiobjective project clustering optimization for enhancing highway contract bundling decisions.'' \textit{J. Constr. Eng. Manage.} 151 (11): 04025166. \url{https://doi.org/10.1061/JCEMD4.COENG-16359}

\bibitem[\protect\citeauthoryear{}{Muyldermans et al.}{2002}]{muyldermans2002}
Muyldermans, L., D. Cattrysse, D. Van Oudheusden, and T. Lotan. 2002. ``Districting for salt spreading operations.'' \textit{Eur. J. Oper. Res.} 139 (3): 521--532. \url{https://doi.org/10.1016/S0377-2217(01)00184-9}

\bibitem[\protect\citeauthoryear{}{Qiao et al.}{2019}]{qiao2019tra}
Qiao, Y., J. D. Fricker, and S. Labi. 2019. ``Effects of bundling policy on project cost under market uncertainty: A comparison across different highway project types.'' \textit{Transp. Res. Part A} 130: 606--625. \url{https://doi.org/10.1016/j.tra.2019.10.001}

\bibitem[\protect\citeauthoryear{}{Qiao et al.}{2021}]{qiao2021}
Qiao, Y., S. Labi, and J. D. Fricker. 2021. ``Does highway project bundling policy affect bidding competition? Insights from a mixed ordinal logistic model.'' \textit{Transp. Res. Part A} 145: 228--242. \url{https://doi.org/10.1016/j.tra.2021.01.006}

\bibitem[\protect\citeauthoryear{}{Qiao et al.}{2024}]{qiao2024}
Qiao, Y., A. Nafakh, M. Alinizzi, J. D. Fricker, and S. Labi. 2024. ``Sensitivity of cost overrun propensity and severity to highway project bundling.'' \textit{J. Manage. Eng.} 40 (2): 05023011. \url{https://doi.org/10.1061/JMENEA.MEENG-5425}

\bibitem[\protect\citeauthoryear{}{Qiao et al.}{2026b}]{qiao2026delay}
Qiao, Y., M. Alinizzi, M. Pourgholamali, J. D. Fricker, and S. Labi. 2026b. ``Transportation project bundling policy impacts on construction time delay: Some empirical evidence.'' \textit{Transp. Res. Part A} 203: 104698. \url{https://doi.org/10.1016/j.tra.2025.104698}

\bibitem[\protect\citeauthoryear{}{Ridderstedt and Nilsson}{2023}]{ridderstedt2023}
Ridderstedt, I., and J.-E. Nilsson. 2023. ``Economies of scale versus the costs of bundling: Evidence from procurements of highway pavement replacement.'' \textit{Transp. Res. Part A} 173: 103701. \url{https://doi.org/10.1016/j.tra.2023.103701}

\bibitem[\protect\citeauthoryear{}{Shi et al.}{2026}]{shi2026}
Shi, X., X. Gong, Y. Ke, and X. Wu. 2026. ``Bundling strategies for routine expressway maintenance projects with similarity thresholds.'' \textit{J. Constr. Eng. Manage.} 152 (8): 04026125. \url{https://doi.org/10.1061/JCEMD4.COENG-18202}
```

`qiao2026delay` を加えると "Qiao et al. 2026" が2本になる。採用時は、現稿の `qiao2026` の表示年を `2026a` に変える。

## 日本語の要点

- **A**: 橋梁では束ねると費用が下がる傾向がある。一方で応札競争は弱まり、費用超過は約16件、遅延は約9件を境に増える。値は一つの州の観察データで、L=5の根拠には使わない。
- **C**: 共同発注は工期の遅れが短い。費用の節減ははっきりしない。
- **D**: 束ね方の最適化は、どれも対象の事業や区間が既知。自治体の境界は今後の課題とされている。
- **E**: 整数の台数や切り上げを扱う地区設計は既にある。本研究との違いは、需要が劣化モデルから得た確率変数であることと、契約を数えること。

## 回答書の案（採用後に使う。b002のL02を差し替え、L01とL03はb002のまま）

**L02**
> We agree that a reduction in contract count is not necessarily an improvement in procurement outcomes. We added empirical evidence on cost, bidding competition, cost overrun, and time delay, including findings that these outcomes can worsen when many projects are bundled. We now state that the expected number of contracts measures only the potential for consolidation (Lines [TBD]).
