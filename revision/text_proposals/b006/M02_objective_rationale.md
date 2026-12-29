# 目的関数の説明 — 案C（L311–316 の差し替え）

対象: 方法章 "The objective Z(x) also admits a simple economic interpretation. ..." の段落全体。関連: R2-M02、R1-04、R2-X01（目的関数の実用性）。

## 使った論法

著者の発表資料にある説明を使う。

- 中間発表（2026-12-18）スライド8と発表者ノート: 契約金額だけでは捉えにくい、手続きの集約可能性を契約件数で評価する。
- JAAM発表資料 p.8: 契約ごとに繰り返す発注手続の集約に着目する。

現稿は「仮定を置けば費用最小化と同じ」と説明する。この論法は「契約ごとに繰り返す手続きを減らせるから件数を見る」と説明するので、費用の仮定が要らない。査読者の「費用ではないと明確に」という指摘とも合う。

裏付けになる資料も手元にあった。

| 資料 | 内容 | 場所 |
|---|---|---|
| Assaf et al. (2024)（R006、現稿で引用済み） | 扱う契約が減ることによる、発注者の調達・管理の負担軽減を、束ねの機会に挙げる | PDF p.6 表2 |
| 国土交通省 (2023) 包括的民間委託導入の手引き（R019） | 契約の一本化で発注手続きの事務時間が縮減するとし、効果の検証項目に「発注件数の変化」を挙げる | PDF p.31, 42（印刷 p.29, 40） |

手引きの対象は維持管理業務の包括委託で、橋梁補修工事に限らない。効果は「期待」で、導入後に検証するとされている。実証された効果とは書かない。

## 提案英文

> We use the expected number of contracts as the objective because bundling can reduce work that is repeated for each contract. For the owner, this work includes preparing design and tender documents, estimating costs, and carrying out bidding and contracting procedures. For the contractor, it includes estimating, bidding, and contracting. \citeN{assaf2024} identified lower procurement and management workloads from handling fewer contracts as one of the opportunities offered by project bundling. A guide by the Ministry of Land, Infrastructure, Transport and Tourism on comprehensive private-sector maintenance contracts likewise expects a single contract to shorten the administrative time spent on procurement, and lists the change in the number of procurements among the items for verifying the effects \cite{mlit2023comprehensive}. Because this workload is not directly visible in contract prices, we compare management areas by the number of contracts needed to meet the same repair demand.
>
> The objective Z(x) therefore represents the potential to consolidate procurement procedures. It is not total procurement cost or social cost. It does not include contractor mobilization and travel between dispersed sites, coordination among municipalities, or the effect of bidder competition on prices. Relaxing the distance limit D can lower Z(x) while increasing mobilization and travel costs, so an assignment with a smaller Z(x) does not necessarily have a lower total cost.

## 他の案との比較

| 案 | 内容 | 評価 |
|---|---|---|
| A（b001） | 等価性を残し、限定を付ける | 仮定を検証していないと認める説明が中心になる |
| B（b001） | 段落を削除 | 件数を使う理由が弱くなる |
| **C（推奨）** | 等価性をやめ、件数を使う理由に差し替える | 理由と限界の両方を書ける。著者の発表とも揃う |

案Cでは式 FZ(x)+cq|I| を使わないので、CE-004（等価性の確認）は不要になる。採用が決まるまで取り下げない。

## 研究②の試算は使わない案

中間発表スライド17には、一括発注による積算額の変化の試算がある（未発表のため金額は書かない）。費用の話として強いが、次の理由で本論文には入れない案とする。

- 研究②の途中段階の結果で、落札率のモデルは未推定。
- 距離による移動費の増加は扱っていないので、R1-04への直接の答えにならない。
- 入れると、費用の検証をさらに求められるおそれがある。

結論の今後の課題として、費用評価への拡張に触れるに留める。

> Extending the objective to procurement expenditure, including differences in estimated costs and bid prices between bundled and separate contracts, is left for future work.

## 書誌

```latex
\bibitem[\protect\citeauthoryear{}{MLIT}{2023}]{mlit2023comprehensive}
MLIT (Ministry of Land, Infrastructure, Transport and Tourism). 2023. \textit{Guide to introducing comprehensive private-sector contracts for infrastructure maintenance} [In Japanese]. Tokyo: MLIT. [TBD: URL]
```

英題は仮訳。原題は「インフラメンテナンスにおける包括的民間委託導入の手引き」（令和5年3月、国土交通省総合政策局）。

## 回答書の案（採用後に使う）

**R2-M02**
> We agree. The optimization minimizes the expected annual number of contracts, not total procurement cost or social cost. We removed the paragraph that equated the two under a simplified cost structure. We now explain that the contract count represents procedures repeated for each contract, and we name the costs it omits (Lines [TBD]). The same distinction is made in the Abstract, Introduction, and Conclusions.

**R1-04（動員費の部分だけ。LとDの根拠は別に回答する）**
> We removed the cost-equivalence statement in former Lines 311–316, because it could suggest that minimizing Z(x) also minimizes cost. We now state that relaxing the distance limit D can reduce the contract count while increasing mobilization and travel costs, which may offset the administrative savings (Lines [TBD]).

## 日本語の要点

- 件数を使う理由は、契約ごとに繰り返す手続きを減らせるから。
- 件数は総費用ではない。移動費、自治体間の調整、競争の影響は含まない。
- 距離の上限を緩めると、件数は減るが移動費は増え得る。
