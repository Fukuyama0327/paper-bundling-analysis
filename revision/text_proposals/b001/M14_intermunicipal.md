# R2-M14 市町村連携

査読原文: *Discuss intermunicipal collaboration that is necessary for this framework to work in the real world. This is very important.*

著者方針: 群マネの手引き等の実務的な話を入れて書く。

置き場所: 新設する Discussion の一節（[M15_structure.md](M15_structure.md) の 3）。提出版で連携に触れるのは序論 L54–62 と結論 L661–676 だけで、契約主体・費用・責任の説明はない。

## 一番大事な発見

手引きは広域連携を3パターンに分けている。このうち**「共同発注」は、事業者を共同で選んでも契約は自治体ごとに別々**（R024 PDF p.10）。

本モデルは、異なる市町の補修需要を1件の契約に入れられると数える。したがって契約件数の減少がそのまま当てはまるのは、契約が一本になる代行型・協議会型。共同発注型では、行政界を越えても契約書の数は減らず、減り得るのは事業者選定の手続きになる。査読者に指摘される前に本文で書いておくのがよい。

## 提案英文

**Implementation through Intermunicipal Collaboration**

> The model identifies which bridges could be pooled. It does not determine which organization would procure the repairs, how the costs would be shared, or who would remain responsible for the bridges. These matters must be agreed among the participating municipalities before a management area that crosses their boundaries can operate.
>
> The first matter is the contracting entity. The MLIT guide to group management describes three patterns of wide-area collaboration (MLIT 2025). In the delegation pattern, one entity concludes a single contract that also covers the works of the others. In the council pattern, a council formed by the municipalities procures and contracts in its own name. In the joint-procurement pattern, the municipalities select a contractor together but conclude separate contracts. The guide notes that such arrangements generally rest on entrustment contracts under civil law, including intermunicipal agreements, and that schemes under the Local Autonomy Act are also possible, although their use outside water supply and sewerage is currently limited.
>
> This distinction affects how Z(x) should be read. Equation (13) allows repair demands from different municipalities to be placed in one contract, which corresponds to the delegation and council patterns. Under the joint-procurement pattern, the selection procedure is shared, but at least one contract per participating municipality remains. The reductions reported here would then refer to selection procedures rather than to signed contracts. [TBD: CE-001]
>
> The second matter is cost sharing. The guide suggests allocating common costs by workload, by the quantity of managed assets or population, or by a combination of these. A municipality that delegates procurement may also pay an administrative fee, whereas no fee may be needed when the municipalities take turns as the lead. Such fees and coordination efforts are not included in Z(x).
>
> The third matter is responsibility. In Nara Prefecture, the prefecture procures bridge works entrusted to it by municipalities under written agreements. The prefecture, as the contracting entity, is responsible for the execution of the works, while each municipality makes the final decision on the condition rating of its bridges. The guide cautions municipalities against leaving management responsibility and decisions on bridge measures to the partner. Pooling procurement therefore does not transfer the duties of the bridge owner.
>
> The Nara case also shows that participation can differ by type of work. By fiscal year 2024, 27 municipalities had used the prefectural scheme for bridge inspection and 34 for maintenance planning, compared with 5 for repair design and 6 for repair works. Because this study concerns repair works, experience with joint inspection should not be taken as evidence that joint repair procurement is equally established.
>
> The optimized assignments can support these discussions by showing which municipalities would need to cooperate and how many bridges each area would contain. [TBD: CE-002] The participating municipalities would still need to agree on the contracting entity, cost allocation, repair standards, and responsibilities, and to confirm which repairs can actually be combined in one contract.

任意の追加文（米国の例。R013 は現行の文献リストにないため、採用時に書誌を追加）:
> In the Nebraska County Bridge Match Program, the state enters into an agreement only with the lead county of a multicounty proposal and requires an interlocal cooperative agreement among all participating counties to be on file beforehand (FHWA [年: 要確認]).

## 出典

| 記述 | source ID | PDF p. | 印刷 p. | 確認 |
|---|---|---:|---:|---|
| 3パターン、契約の一本化／別々、民法上の委託が一般的、自治法の適用は上下水道以外で限定的 | R024 | 10 | 9 | 本文・図を画像で確認 |
| 奈良県: 協定書、委託費＋事務費、履行責任は県、判定区分は市町村が最終決定、実績の市町村数 | R024 | 12 | 11 | 本文・図を画像で確認 |
| 役割分担（代行・共同発注・協議会） | R024 | 35 | 34 | 文字層で確認 |
| 費用分担（業務量割・数量割・複合配分）、事務費 | R024 | 40 | 39 | 文字層で確認 |
| 管理責任・措置方針を他自治体へ委ねることへの注意 | R024 | 49 | 48 | 文字層で確認 |
| ネブラスカ州: 代表郡との協定、郡間協定の事前提出 | R013 | 1（長い1ページ） | — | 文字層で確認。発行年は未確認 |

R024 は「群マネの手引きVer.1」（国土交通省、2025年10月）で、引用済みの MLIT (2025) と同じ資料。奈良県の実績は、点検・計画策定が平成22〜令和6年度、補修設計・修繕工事が平成25〜令和6年度。

## 日本語の要点

1. モデルが決めるのは「どの橋をまとめ得るか」まで。契約主体・費用分担・責任は自治体間の協議で決まる。
2. 契約件数の減少は契約が一本になる方式を前提にしている。
3. 発注をまとめても、道路管理者の責任は各市町村に残る。
4. 奈良県では点検・計画に比べ、補修設計・工事の参加市町村が少ない。理由は資料に書かれていないので、推測を書いていない。

## 必要な計算

- CE-001: 市町別に契約する場合の件数。代表解で確認してから、上の `[TBD]` を数値または定性文に置き換える。
- CE-002: 代表解の各エリアがまたぐ市町数。

## 回答書の案（採用後に使う）

> We agree that this is essential. We added a subsection on intermunicipal collaboration to the new Discussion section (Lines [TBD]). It covers the contracting entity, cost sharing, and the division of responsibility, drawing on the MLIT guide to group management and the experience of Nara Prefecture. It also clarifies that the reductions in contract count assume an arrangement in which works of several municipalities can be placed in a single contract.

## 未確定点

- 共同調達の成果に関する学術文献（Arachi et al. 2024 ほか）は本文未確認のため引用していない。L01 で扱う。
- 6市町に既存の協定や連携があるかは未調査。本文では触れていない。
