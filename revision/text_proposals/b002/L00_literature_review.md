# R2-L00〜L03 文献レビューの差し替え案

対象: `main_en.tex` の Literature Review（提出PDF L99–173）。

| 現稿の段落 | 扱い |
|---|---|
| 1 "Studies on contract bundling for bridges and roads..." | A・B・Cに差し替え |
| 2 "Studies have also treated the formation..." | Dに差し替え |
| 3 "A related research area that explicitly addresses..." | 残し、末尾の文 "However, they do not use the expected number..." をEに差し替え |
| 4 "Because the repair demands considered..." | 変更なし |
| 5 "Taken together, previous studies..." | 前半2文をFに差し替え。"This study addresses this gap" 以降は変更なし |

`†` は要旨または二次情報しか確認していない引用。本文確認後に `†` を外す。

## 提案英文

### A. 規模の経済と不経済（L02）

> Studies of highway and bridge contracts show that bundling has both favorable and unfavorable effects. \citeN{qiao2019} analyzed highway contracts using ten years of data and examined the effects of bundling on cost, duration, competition, and the risks of overrun and delay. Bundling could reduce cost through economies of scale, but larger bundles attracted fewer bidders for most project types, with traffic work as an exception. \citeN{ridderstedt2022} found strong but diminishing economies of scale in Swedish pavement replacement contracts. At a given scale, the cost increased with the number of bundled sites and the number of different tasks. \citeN{assaf2024} identified opportunities and challenges from actual bundled projects. The challenges included limited competition, higher bonding requirements, and fewer opportunities for local contractors, whereas bundling small projects could also attract more bidders. A smaller number of contracts is therefore not equivalent to a better procurement outcome. In this study, the expected number of contracts measures the potential for contract consolidation, not cost, competition, or contractor participation.

### B. 適合性（L03）

> Whether projects can be combined also depends on their compatibility. \citeN{assaf2023} identified geographic proximity, similarity in project types, homogeneity of work types, and condition rating as critical factors in bundling decisions. Their list also includes environmental permitting requirements and traffic and work zone control. In the model of \citeN{qiao2026}, the similarity of pay items affects the cost of a bundle, and limits on the probabilities of cost and time overruns can be added. \citeN{shrestha2025} scored the compatibility of resurfacing projects by location, treatment type, cost, length, and access to asphalt plants. The present model represents compatibility only through the maximum distance within an area and the maximum number of bridges per contract. It does not distinguish work types, technical specialties, traffic control, funding sources, or environmental approvals. If repairs had to be separated into incompatible groups under the same contract limit, the expected number of contracts for a given area would be equal to or greater than the value reported here. [TBD: CE-005]

### C. 共同調達（L01）

> Bundling across municipal boundaries further requires joint procurement. \citeN{arachi2022} compared Italian public works contracts awarded by municipal unions with those awarded by individual municipalities. Contracts awarded by unions had shorter delays but slightly lower winning rebates, and cost overruns did not differ significantly in the full sample. \citeN{vandegoorberg2024} surveyed Dutch municipalities on the governance of joint procurement organizations and examined how member municipalities direct and monitor them, including through representation in governing bodies and involvement in preparing requirements. A meta-regression by \citeN{belsebo2021}$^{\dagger}$ associated cost advantages of intermunicipal cooperation with small populations and delegation to a higher tier of government. These studies indicate that the outcomes of cooperation depend on institutional arrangements as well as scale. They take the cooperating group as given and do not examine which assets should be managed together.

### D. 契約の組み方の最適化

> Several studies have treated the formation of bundles as a decision problem. \citeN{qiao2019} and \citeN{qiao2026} assigned a given pool of candidate projects to contracts so as to minimize total cost, using a greedy heuristic. \citeN{miralinaghi2022}$^{\dagger}$ combined contract bundling with the scheduling of urban road projects in a bilevel model that considers project cost and travel time. In these studies, the candidate projects are known in advance, and neither the stochastic emergence of future repair demands nor the design of management areas is part of the decision. \citeN{gooijer2024}, focusing on spatial grouping, used simulation to compare maintenance clustering strategies on an abstract network containing 15 bridges selected from a database of Dutch bridges. The strategies were predefined rather than obtained by optimizing the clusters themselves.

### E. 確率的需要の地域分割（段落3の末尾）

> Districting has also been applied to road maintenance, for example to design districts that support efficient service routes (Kandula and Wright 1997$^{\dagger}$; Muyldermans et al. 2003$^{\dagger}$). Uncertain demand has been considered as well. \citeN{haugland2007}$^{\dagger}$ designed delivery districts before stochastic demands are revealed, and \citeN{diglio2020}$^{\dagger}$ and \citeN{pomes2025} developed stochastic programming models that seek compact districts while balancing uncertain demand. Stochastic demand is therefore not new to districting. However, the objectives of these models concern routing, compactness, or balance. They do not evaluate how demand within a district is consolidated into contracts.

### F. まとめ（段落5の前半）

> Table [TBD] compares representative studies with the present study. Previous work has optimized the grouping of known projects into contracts, designed districts under uncertain demand, and optimized interventions under stochastic deterioration. To the best of our knowledge, however, no study has derived future bridge repair demand from a deterioration model, converted it into the expected number of contracts under a bundling rule, and used that number as the objective for designing management areas.

この後に現稿の "This study addresses this gap by ..." から段落の最後までを**そのまま**続ける。最後の文はM13の対象なので変えていない（削除候補としての扱いはb001のM15を参照）。

## 追加する書誌（現稿の書式）

```latex
\bibitem[\protect\citeauthoryear{}{Arachi et al.}{2022}]{arachi2022}
Arachi, G., D. Assisi, B. Cesi, M. G. Giuranno, and F. Russo. 2022. ``Inter-municipal cooperation in public procurement.'' CEIS Research Paper 548. Rome: Tor Vergata University.

\bibitem[\protect\citeauthoryear{}{Bel and Seb\H{o}}{2021}]{belsebo2021}
Bel, G., and M. Seb\H{o}. 2021. ``Does inter-municipal cooperation really reduce delivery costs? An empirical evaluation of the role of scale economies, transaction costs, and governance arrangements.'' \textit{Urban Aff. Rev.} 57 (1): 153--188. \url{https://doi.org/10.1177/1078087419839492}

\bibitem[\protect\citeauthoryear{}{Diglio et al.}{2020}]{diglio2020}
Diglio, A., S. Nickel, and F. Saldanha-da-Gama. 2020. ``Towards a stochastic programming modeling framework for districting.'' \textit{Ann. Oper. Res.} 292 (1): 249--285. \url{https://doi.org/10.1007/s10479-020-03631-7}

\bibitem[\protect\citeauthoryear{}{Haugland et al.}{2007}]{haugland2007}
Haugland, D., S. C. Ho, and G. Laporte. 2007. ``Designing delivery districts for the vehicle routing problem with stochastic demands.'' \textit{Eur. J. Oper. Res.} 180 (3): 997--1010. \url{https://doi.org/10.1016/j.ejor.2005.11.070}

\bibitem[\protect\citeauthoryear{}{Kandula and Wright}{1997}]{kandula1997}
Kandula, P., and J. R. Wright. 1997. ``Designing network partitions to improve maintenance routing.'' \textit{J. Infrastruct. Syst.} 3 (4): 160--168. \url{https://doi.org/10.1061/(ASCE)1076-0342(1997)3:4(160)}

\bibitem[\protect\citeauthoryear{}{Miralinaghi et al.}{2022}]{miralinaghi2022}
Miralinaghi, M., A. Davatgari, S. E. Seilabi, and S. Labi. 2022. ``Contract bundling considerations in urban road project scheduling.'' \textit{Comput.-Aided Civ. Infrastruct. Eng.} 37 (4): 427--450. \url{https://doi.org/10.1111/mice.12740}

\bibitem[\protect\citeauthoryear{}{Muyldermans et al.}{2003}]{muyldermans2003}
Muyldermans, L., D. Cattrysse, and D. Van Oudheusden. 2003. ``District design for arc-routing applications.'' \textit{J. Oper. Res. Soc.} 54 (11): 1209--1221. \url{https://doi.org/10.1057/palgrave.jors.2601626}

\bibitem[\protect\citeauthoryear{}{Pomes et al.}{2025}]{pomes2025}
Pomes, A., A. Diglio, S. Nickel, and F. Saldanha-da-Gama. 2025. ``Multi-stage stochastic districting: Optimization models and solution algorithms.'' \textit{Ann. Oper. Res.} 346 (3): 2225--2251. \url{https://doi.org/10.1007/s10479-024-06459-7}

\bibitem[\protect\citeauthoryear{}{Ridderstedt and Nilsson}{2022}]{ridderstedt2022}
Ridderstedt, I., and J.-E. Nilsson. 2022. ``Economies of scale versus the costs of bundling in the procurement of highway pavement replacement.'' VTI Working Paper 2022:4. Swedish National Road and Transport Research Institute.

\bibitem[\protect\citeauthoryear{}{Shrestha et al.}{2025}]{shrestha2025}
Shrestha, K. J., M. M. Uddin, D. Iyiola, and P. Paul. 2025. \textit{Evaluation and development of cost prediction models for resurfacing projects to improve M\&R analysis and project development}. RES2024-08. Nashville, TN: Tennessee Department of Transportation.

\bibitem[\protect\citeauthoryear{}{van de Goorberg et al.}{2024}]{vandegoorberg2024}
van de Goorberg, D. J. P., M. A. J. Stuijts, and A. J. Thomas. 2024. ``Towards the development of a governance system for central purchasing body collaboration and performance.'' \textit{Standards} 4 (3): 79--101. \url{https://doi.org/10.3390/standards4030006}
```

Arachi と Ridderstedt は、読んだ版であるワーキングペーパーを引用している。雑誌版（Regional Studies 58(11): 2055–2073、Transp. Res. Part A 173）の本文を確認できたら差し替える。

## 日本語の要点

- **A**: 束ねると規模の経済が働くが、多くの工種で応札者が減り、箇所数や工種が増えると費用も増える。件数の減少を調達の改善とは言わない。
- **B**: 既往研究は工種の類似性などを重視する。本モデルが見ているのは距離と1契約あたりの橋数だけ。適合しない工事を分ければ、件数は同じか増える。
- **C**: 伊では、市町村連合の契約は工期遅延が短いが、値引き率はやや低く、費用超過に有意差はない。成果は規模だけでなく制度にも左右される。
- **D**: 契約の組み方の最適化は、候補事業が既知という前提。
- **E**: 確率的需要の地域分割は既にあるが、目的は配送経路・コンパクト性・均衡。
- 費用分担、調達権限、説明責任（L01の残り）は、b001のM14（Discussion）で群マネの手引きと奈良県の例を使って扱う。レビュー本文では重複させない。

## 回答書の案（採用後に使う）

**L01**
> We added studies on joint procurement by municipalities (Lines [TBD]), covering evidence on procurement outcomes and governance. Interagency agreements, procurement authority, cost allocation, and accountability are discussed in the new Discussion subsection on intermunicipal collaboration (Lines [TBD]).

**L02**
> We agree that a reduction in contract count is not necessarily an improvement in procurement outcomes. We added evidence on both the economies and diseconomies of bundling, and we now state that the expected number of contracts measures only the potential for consolidation (Lines [TBD]).

**L03**
> We expanded the discussion of project similarity and compatibility (Lines [TBD]). We also state that the model does not distinguish work types, specialties, traffic control, funding sources, or environmental approvals, and we explain how separating incompatible repairs would affect the expected number of contracts.
