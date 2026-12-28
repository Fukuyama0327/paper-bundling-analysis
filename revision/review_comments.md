# 今回の査読通知・コメント

出典: ユーザーが2026-12-28に本チャットへ提示したメール本文。受信日時・送信ヘッダーの検証はしていない。以下のEditor / AE / Reviewer本文は提示内容を転記したもの。見出しと管理IDは整理のため追加した。投稿前の共著者コメントとは区別する。

Manuscript: ISENG-3352 — *Optimal districting for contract bundling: evidence from bridge inspection data*  
Journal: Journal of Infrastructure Systems  
Revision due: 02-11-2027（添付ICSと照合して2027-02-11）  
Decision: revised manuscript requested; re-review予定。Major / Minorの区分はメール本文に明記なし。両査読者ともTechnical Paperの論文種別は適切と回答。

## Editor

Thank you for submitting your paper to the Journal of Infrastructure Systems. The Associate Editor (AE) and two reviewers provide comments aimed at improving the paper. Please revise the paper and submit a revised manuscript. Please also include a point-by-point response to the comments indicating how and where (citing line numbers) the comment has been addressed in the revised paper. The paper will be sent out for re-review.

## Associate Editor

Thank you for submitting your manuscript to the journal. The reviewers have completed reviews of the manuscript. They agree that the paper has significant intellectual merit and practical usefulness. However, as they have indicated in their reviews, a few areas need to be addressed before the paper can be considered ready for publication.

## Reviewer #1

This study develops a districting optimization framework that links stochastically arising bridge repair demands derived from a continuous-time Markov chain (CTMC) deterioration model to the spatial design of management areas for contract bundling. Applied to 322 reinforced-concrete bridges across six municipalities in Miyagi Prefecture, Japan, the model demonstrates that substantial contract-consolidation effects emerge at practically attainable scales of several hundred bridges, reducing the expected annual number of contracts by 69.9% compared to individual procurement. Furthermore, reconfiguring management areas across existing municipal boundaries under maximum within-area distance constraints (15-35 km) reduces expected contracts by 19.4% to 51.2% relative to current administrative boundaries. Below are some recommendations for the authors to consider:

### R1-01: homogeneous / independent annual demand, five-year inspections

The current formulation assumes that all bridges share an identical stationary annual repair-demand probability (q = 0.0123) and that repair demands occur independently across bridges. In reality, bridges vary significantly in age, span length, traffic volume, and environmental exposure; and neighboring bridges often experience correlated deterioration due to shared microclimates or seismic/flood events. Moreover, because bridge inspections in Japan occur on a 5-year cycle, repair demands are observed in 5-year inspection waves rather than uniformly every year, which could create bunching or temporal clustering not captured by an i.i.d. annual binomial model. Hence, while keeping the baseline model tractable, I recommend the authors to add a sensitivity analysis or illustrative extension showing how heterogeneous repair probabilities (q_i, e.g., stratified by bridge age or size) or periodic 5-year inspection clustering affect the expected number of contracts and optimal districting boundaries. Even a brief numerical check using bridge-specific covariates from the 5,525-bridge dataset would substantially strengthen confidence in the empirical findings.

### R1-02: road distances, contiguity, compatibility and capacity

The model measures bridge-to-bridge distances (d_{i,j}) using straight-line great-circle distances and imposes no spatial contiguity or road-network connectivity constraints. In mountainous regions like Miyagi Prefecture (e.g., Shichikashuku, Zao, and Kawasaki), straight-line proximity can mask substantial road travel times across ridges or valleys, and non-contiguous "enclave" assignments (as noted in lines 605-611) are difficult to administer in joint municipal procurement. Additionally, real-world contract bundling typically restricts packages to compatible work types (e.g., deck repair vs. substructure strengthening) and contractor capacity limits beyond a uniform count L. Hence, I suggest the authors to compare great-circle distances against road-network travel distances (or travel times) for the 322 target bridges, or at least verify the realized road-network diameters of the illustrative solutions in Fig. 7, to demonstrate that the resulting management areas remain operationally feasible for contractors mobilizing equipment between sites.

### R1-03: computation and secondary spatial objective

The mixed-integer piecewise-linear optimization model in Eq. (20) uses O(I^2 M) pairwise distance constraints and symmetry-breaking inequalities (N_1 > N_2 > ... > N_M), yet the manuscript reports no computational metrics (such as solver runtimes, optimality gaps, or problem sizes) to confirm scalability. Furthermore, as noted on line 569, multiple distinct bridge assignments can achieve the exact same minimum expected number of contracts Z(x) because the objective depends solely on the bridge counts N_k rather than internal spatial compactness. Therefore, I recommend the authors to report solver runtimes and MIP optimality gaps in the Optimization Settings and Computational Implementation section so readers can assess computational tractability. In addition, the authors are recommended to introduce a secondary tie-breaking objective (such as minimizing average within-area distance or realized maximum diameter R(x)) so that among assignments with identical Z(x), the model selects the most spatially compact configuration rather than an arbitrary optimal partition.

### R1-04: empirical L / D and economic trade-offs

Although lines 311-316 note that minimizing Z(x) is equivalent to minimizing expected annual cost under a simplified fixed-cost structure FZ(x) + cqI, the paper treats the bundling limit L purely as an exogenous parameter without anchoring L = 5 or the trade-off with distance D in empirical procurement data. Enlarging D to reduce administrative contract counts Z(x) increases contractor mobilization and travel costs between dispersed bridge sites, creating an economic trade-off that is currently invisible when D is treated purely as a hard constraint. That being said, I recommend the authors to ground the choice of L = 5 and D = 15-35 km in Japanese public procurement practices (e.g., typical bundled contract sizes or local contractor bidding zones in MLIT guidelines), and briefly discuss how mobilization cost penalties over larger diameters D might offset the administrative savings of reducing Z(x).

## Reviewer #2

### GENERAL ASSESSMENT

The paper presents a promising framework for organizing bridges into management areas to increase opportunities for bundling repair projects. The framework combines a continuous-time Markov chain deterioration model, a stationary annual repair-demand probability, an analytical expression for the expected number of contracts, and a spatial assignment model constrained by maximum within-area distance.

In this reviewer's opinion, the study addresses a relevant infrastructure-management problem and offers some linkages between/among some key concepts -- deterioration modeling, contract bundling, and districting optimization. Its principal strength is that it considers repair demands that arise stochastically over time, and its use of actual bridge inspection records strengthens the empirical foundation of the study.

However, several key unsubstantiated assumptions currently drive the results, therefore, additional validation, sensitivity analysis, and clarification are needed before the conclusions can be considered robust or even valid. Authors should justify that the study's analytical rigor supports the practical claims made about bridge-management districting and contract bundling. Contract bundling issues are not well addressed in the study. Also, the practical conclusions are highly dependent on several simplifying assumptions: a common repair-demand probability for all bridges, independence of repair demands, immediate repair within the year of demand, homogeneity of repair work, a fixed maximum number of bridges per contract, and the absence of contiguity, workload, capacity, cost, and institutional constraints. These assumptions, which weaken the paper, are acknowledged in certain areas even though their effects are not sufficiently tested. The manuscript therefore demonstrates the behavior of a highly stylized analytical model more convincingly than it demonstrates the effectiveness of an implementable management strategy.

### MAJOR COMMENTS AND RECOMMENDED REVISIONS

This reviewer identifies a few additional areas that the authors should review and possibly revise, in order to enhance the paper further. I enumerate these areas with very brief descriptions below.

- **R2-M01:** State explicit research questions in the Introduction and align the final conclusions with these RQs.
- **R2-M02:** Clarify that the optimization minimizes expected contract count, not total procurement cost or social cost.
- **R2-M03:** Provide a stronger empirical justification for the repair-demand definition, annual reset, and choice of (L=5).
- **R2-M04:** Report statistical uncertainty for the deterioration parameters and annual repair-demand probability.
- **R2-M05:** Conduct sensitivity analyses with respect to q, L, preprocessing decision parameters, and stationary versus current-condition demand levels.
- **R2-M06:** Evaluate heterogeneous repair probabilities across bridges or bridge classes.
- **R2-M07:** Examine the effect of correlated repair demands. Or at least comment on the issue.
- **R2-M08:** Add contiguity, compactness, balance, or center-based accessibility analysis.
- **R2-M09:** Validate the analytical expected-contract function using simulation.
- **R2-M10:** Report optimization diagnostics and evidence of optimality.
- **R2-M11:** Compare optimized solutions with additional feasible benchmarks, not only current municipal boundaries.
- **R2-M12:** Discuss absolute as well as percentage reductions in expected contracts.
- **R2-M13:** Moderate the claims made regarding practical attainability and real-world benefits.
- **R2-M14:** Discuss intermunicipal collaboration that is necessary for this framework to work in the real world. This is very important.
- **R2-M15:** Shorten repetitive portions of the management-scale analysis and create a separate discussion section.

### ADEQUACY/INADEQUACY OF THE LITERATURE REVIEW

This reviewer also finds that the literature review is rather weak. Several strongly related and relevant topics deserve to be covered in the literature review. These can be categorized as shown below:

**R2-L01:** Studies that addressed joint and cooperative procurement. (The framework requires collaboration among municipalities. The literature review should examine governance structures, interagency agreements, cost allocation, procurement authority, and accountability in joint infrastructure procurement.)

**R2-L02:** Studies that addressed the economies and diseconomies of project bundling. (The manuscript emphasizes fewer contracts, but bundling may affect bidder competition, maintenance of work costs, small-contractor participation to the bidding market, etc. Therefore, a reduction in contract count is not necessarily equivalent to an improvement in procurement outcomes.)

**R2-L03:** Studies that addressed compatibility constraints in bundle formation. (Bridges requiring repair in the same year may involve different work types, technical specialties, traffic-control requirements, funding sources, or environmental approvals. Literature on project similarity/compatibility and effect on bundling should be discussed more fully.)

**R2-L04:** Overall, the literature review should culminate in a compact conceptual table or structured synthesis identifying what prior studies optimize, whether demand is known or stochastic, whether management boundaries are fixed or decision variables, and whether actual procurement outcomes are evaluated. This would make the claimed novelty easier to verify.

### METHODOLOGICAL CONCERNS [R2-X01]

There are several methodological concerns that need to be addressed. These include the inappropriate assumptions of homogeneous deterioration, repair-demand probability and stationary regimes; the independence of repair demands; the unclear definition of repair demand, lack of a cogent justification for excluding the condition-improving observations, impractical objective function; justification for using five bridges per contract, and inadequate characterization of the statistical uncertainty surrounding the estimated transition rates. The paper should avoid implying that the lowest-contract solution is necessarily the preferred policy. Instead, it should present a trade-off frontier involving contract count, geographical extent, number of areas, balance, and perhaps coordination burden.

### VALIDATION/VERIFICATION OF THE RESULTS [R2-X02]

The manuscript appropriately demonstrates computational results but does not sufficiently validate the deterioration model, expected-contract model, or optimized districts.

The paper should reposition the model as a first-stage strategic planning or screening tool. It can identify promising bridge pools or collaborative areas, after which a second-stage evaluation would examine engineering compatibility, costs, market conditions, and institutional feasibility.

### OTHER COMMENTS THAT COULD HELP ENHNACE THE PAPER FURTHER

Here are a few other comments that the authors could consider, to enhance their paper further:

- **R2-O01:** First, authors should provide greater clarity to all the assumptions made, particularly, those made implicitly.
- **R2-O02:** Second, provide a table summarizing all scenario parameters and their practical interpretations.
- **R2-O03:** Third, provide the Gurobi version, computing environment, runtime, and final optimality gaps.
- **R2-O04:** Finally, consider moving lengthy mathematical derivations or supplementary diagnostics to an external repository if necessary to meet the journal's page limit.

## 事務局の提出要件（メール本文からの要約）

この節は原文の転記ではなく作業用チェックリスト。最終提出時には通知原文と投稿画面を照合する。

- **E-01:** 改訂原稿と各指摘への詳細回答書。修正箇所は**改訂原稿の行番号**を示す。再査読あり。
- **E-02:** 原稿はWordまたはLaTeX（.tex）。表はWord/LaTeXまたは原稿末尾。表題・連番を付け、表に図や色付き・網掛けセルを入れない。
- **E-03:** 図はTIFF / EPS / PS / PDFで1図ずつ。PDFはフォントを埋め込む。ラスター図は300 dpi以上を確認し、3.5または7 inch幅で文字を読める大きさにする。
- **E-04:** **Figure caption一覧は独立したWordファイル**として提出。すべてのサブパネルを含める。
- **E-05:** 各著者の職位・所属・住所を別々の脚注にし、原稿1ページ目下部に掲載。
- **E-06:** 略語等は初出で正式名称。SI単位。式の連番。引用は著者年方式。
- **E-07:** 行列・ベクトル・テンソルは太字、変数・小文字ギリシャ文字は斜体、数字・大文字ギリシャ文字・演算子は立体。
- **E-08:** Data Availability Statementは結論後または謝辞前に置き、投稿フォームと一致させる。
- **E-09（推奨）:** Practical Applicationsは150–200語の平易な実務者向け要約。メールは「encouraging」「add」としており、必須とは書いていない。
- **E-10:** Editorial ManagerのSubmissions Needing Revisionから提出。本文中の「変更履歴版も必須」という指定はないので、提出画面を確認して必要なら用意する。
