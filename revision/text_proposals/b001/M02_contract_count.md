# R2-M02 目的は期待契約件数であり、費用ではない

査読原文: *Clarify that the optimization minimizes expected contract count, not total procurement cost or social cost.*

提出版は方法章（L288–294）で既に限定している。問題は、要旨・序論・結論に同じ限定がないことと、L311–316 が費用最小化と等価だという印象を与えること。

件数は四捨五入前の値から計算した（現行 2.588321、個別発注 3.970192、全橋1エリア 1.193327、D=15 km 2.087125、D=35 km 1.262041 件/年）。閉形式でも現行値と322橋の値を独立に再計算し、一致した。採用前の照合は CE-003。

## 1. 要旨 L11–14（PDF p.8）

現行:
> …and bridge assignments are optimized under a maximum within-area distance constraint.

提案:
> …and bridge assignments are optimized to minimize this expected number, rather than procurement cost, under a maximum within-area distance constraint.

理由: 目的関数が何かを要旨の中で特定する。

## 2. 要旨 L19–20、L25–27（PDF p.9）

現行:
> For 322 bridges, the expected number of contracts was 69.9% lower than under individual procurement.

提案:
> For 322 bridges, the expected number of contracts was 69.9% lower than under individual procurement (1.19 versus 3.97 contracts per year).

現行:
> …were 19.4–51.2% lower than under the current administrative districting.

提案:
> …were 19.4–51.2% (0.50–1.33 contracts per year) lower than under the current administrative districting with bundling allowed within each municipality.

理由: 絶対件数の併記は R2-M12 にも対応する。二つの削減率は分母が違う。69.9% は個別発注比、19.4–51.2% は「市町内でL=5のバンドリングを許した」モデル値との比で、観測した発注件数との比ではない。

留意: 要旨の語数が増える。投稿規定の上限は統合時に確認が必要。

## 3. 序論 L43–45（PDF p.9–10）

現行:
> In this study, we focus on the extent to which repair demands can be consolidated into fewer contracts through bundling and evaluate this potential using the expected number of contracts.

提案（1文追加）:
> In this study, we focus on the extent to which repair demands can be consolidated into fewer contracts through bundling and evaluate this potential using the expected number of contracts. This measure counts procurement units; it does not measure total procurement cost or social cost.

理由: 直前の文がFHWAのコスト縮減を引いているため、ここで切り分けないと費用の論文と読まれる。

## 4. 方法 L311–316（PDF p.21、`main_en.tex` 551行）

現行:
> The objective Z(x) also admits a simple economic interpretation. If each contract entails a common fixed procurement or administrative cost F > 0, and each repaired bridge entails an additive cost c ≥ 0 that is independent of the districting configuration, the expected annual cost under this simplified cost structure is FZ(x) + cq|I|. Because q|I| is independent of x, minimizing this expected cost is equivalent to minimizing Z(x). This equivalence arises from the fixed per-contract cost and does not imply construction-cost economies of scale.

**案A（推奨）: 限定を付けて残す**
> The objective Z(x) is a contract count and should not be read as total procurement cost or social cost. Minimizing the two is equivalent only under a restrictive cost structure. If every contract entailed the same fixed administrative cost F > 0, and every repaired bridge an additive cost c ≥ 0 independent of the districting configuration, the expected annual cost would be FZ(x) + cq|I|, and minimizing it would be equivalent to minimizing Z(x) because q|I| does not depend on x. We use this structure only as an illustration and have not verified it against procurement records. It omits costs that may vary with the configuration, including contractor mobilization and travel between dispersed sites, coordination among municipalities, and price effects of bidder competition. Where such costs are material, an assignment with a smaller Z(x) does not necessarily have a lower total cost.

**案B: 段落を削除する**
L288–294 の限定だけで足りるとする。短くなるが、R1-04 がこの段落を引用して議論を求めているので、回答書で削除の理由を説明する必要がある。

理由: 案Aは R1-04 の「動員費が事務費の節減を相殺し得る」という指摘を、金額を仮定せずに受け止められる。等価性の記述は CE-004 で確認を依頼。

## 5. 結論 L657–660（PDF p.39）

現行:
> Overall, the results show that enlarging the management scale can increase opportunities for contract consolidation and that further benefits can be obtained by reconfiguring management areas across existing administrative boundaries, even under geographical constraints.

提案:
> Overall, the results show that enlarging the management scale can increase opportunities for contract consolidation and that further reductions in the expected number of contracts can be obtained by reconfiguring management areas across existing administrative boundaries, even under geographical constraints.

理由: "benefits" では何の便益か分からない。測った量の名前に置き換えるだけで、M13 が扱う主張の強さは変えていない。

## 6. 結論 L661–664（PDF p.39–40）

現行:
> The scope of this study is the potential to consolidate repair demands into fewer contracts, and construction costs, bidding competition, and institutional coordination for joint procurement are not directly considered.

提案（1文追加）:
> The scope of this study is the potential to consolidate repair demands into fewer contracts, and construction costs, bidding competition, and institutional coordination for joint procurement are not directly considered. A smaller expected number of contracts therefore does not by itself demonstrate lower total procurement cost or better procurement outcomes.

## 回答書の案（採用後に使う。行番号は統合後）

> We agree. The optimization minimizes the expected annual number of contracts, not total procurement cost or social cost. We now state this in the Abstract, Introduction, and Conclusions as well as in the Methodology (Lines [TBD]). We also revised the paragraph on the economic interpretation of Z(x) to state that equivalence with cost minimization holds only under a fixed per-contract cost structure that we have not verified empirically, and to name the costs it omits (Lines [TBD]).

（案Bを採る場合は最後の文を差し替える。）

## 未確定点

- 案A／案Bの選択（著者）。
- 競争・価格への影響を裏付ける文献は L02 で確認する。上の英文は「含めていない費用」を挙げるだけで、影響の向きは主張していない。
