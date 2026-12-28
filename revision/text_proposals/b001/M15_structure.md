# R2-M15 重複の短縮と独立Discussion

査読原文: *Shorten repetitive portions of the management-scale analysis and create a separate discussion section.*

## 1. 重複している箇所

「100〜300橋で集約が大きく進み、数百橋の規模で効果が出る」という同じ結論が6回出てくる。

| 箇所 | 行（PDF p.） | 扱いの案 |
|---|---|---|
| 要旨 | L16–22（8–9） | 残す |
| 序論・貢献3 | L87–90（11） | 残す |
| 文献レビュー末尾 | L169–173（14） | **削る**。貢献3の繰り返しで、文献から言えることではない |
| 管理規模分析の末尾 | L506–513（32） | 残す（ここが本来の場所） |
| 結論 | L642–649（39） | 1文に縮める |
| 図の説明文 | L474–481（29–30） | 下の短縮文に統合 |

上の複数箇所に M13 保留の表現が含まれる。**削除・短縮を採用すると、その表現の出現回数も減る**。主張を弱める意図ではないが、M13 の判断と切り離せるかは著者が確認してほしい。

## 2. 管理規模分析の短縮文（L468–513、PDF p.29–32）

式(22)–(24)、Fig. 3–5、本文の数値はすべて残す。数値は閉形式で再計算し一致した。

> Figure 3 shows the expected annual number of contracts f(N, L) for the estimated annual repair-demand probability q. Let X ~ Binomial(N, q) denote the number of bridges requiring repair within a management area in one year. Under individual procurement (L = 1), the expected number of contracts is E[X] = Nq. When L > 1, repair demands arising in the same area and year can share a contract, so f(N, L) increases more slowly with N.
>
> This effect depends on how often repair demands coincide. Figure 4(a) shows the probability of two or more repair demands within one year over N = 1, …, 1000, a range extending beyond the 322 bridges of the application:
>
> [Eq. (22)]
>
> For L ≥ 2, this event is a necessary condition for consolidation. Its probability is 12.7% for N = 50 and 90.8% for N = 322.
>
> Figure 4(b) shows the reduction rate relative to individual procurement, and Fig. 5 shows the share of its asymptotic upper bound, 1 − 1/L, that is attained:
>
> [Eq. (23)]
>
> [Eq. (24)]
>
> A larger L raises the upper bound, while the incremental improvement from increasing N gradually diminishes. For L = 3, 5, 7, and 10, 90% of the respective upper bound is attained at 394 to 434 bridges. For the main setting of L = 5, 80% and 90% are attained at 226 and 397 bridges. At N = 322, the reduction rate is 69.9%, or 87.4% of the 80% upper bound.
>
> The contract-consolidation effect thus increases substantially as the management scale expands from approximately 100 to 300 bridges, while further improvement beyond approximately 400 bridges becomes more gradual. 【以下2文は M13 保留のため現行文のまま】 This is a practically attainable management scale for groups of bridges such as those considered in this study. The analysis thus provides quantitative evidence that enlarging management areas for contract bundling can be practically relevant at realistic bridge-management scales.

削ったもの: Fig. 3 の読み方の二重説明（L474–481）、Fig. 5 の指標の目的説明（L500–501）、"on the order of several hundred bridges, rather than thousands"（L508–510）。最後の句は著者が重視してきた主張なので、残したい場合は最終段落に戻せる。

## 3. 独立 Discussion の構成案

節の順は Application Example → **Discussion** → Conclusions。

| 節 | 中身 | 移す元 | 対応ID | 状態 |
|---|---|---|---|---|
| 1. Meaning of the Contract Count | 件数と費用の違い、絶対件数、動員費との相殺 | L625–628 | M02, M12, R1-04 | 文案可 |
| 2. Trade-offs among Contract Count, Distance, and Balance | Z・R・M・橋数の偏り | L602–603 | X01, M08, R1-02, R1-03 | 計算結果待ち |
| 3. Implementation through Intermunicipal Collaboration | 契約主体、費用分担、責任 | 新規 | M14, L01 | [M14](M14_intermunicipal.md) に文案 |
| 4. Assumptions and Limitations | 共通q、独立性、年内補修、工種適合性、競争 | L661–676 | O01, M03, M05–M07, L02, L03 | 骨格のみ |

節4では、検証した仮定と未検証の仮定を分けて書く。どちらに入るかは Windows の結果が出てから決める。

### 節2に入れられる既存の事実

保存済みの36解の集計（`revision/evidence/baseline_realized_radius.csv`）から確認できる。

- 最小件数の解は橋数が大きく偏る。D=35 km、M=3 は 315・6・1橋。
- Table 2 の解のうち、D=15 km（M=6）、D=20 km（M=5）、D=35 km（M=3）には**1橋だけのエリア**がある。1橋のエリアにはまとめる相手がない。
- 現行区割りの実現距離は 16.330 km で、D=15 km の条件は満たさない。D=15 km の比較は、同じ制約の下の比較ではない。

文案:
> The solutions with the fewest expected contracts are not balanced. For D = 35 km and M = 3, the three areas contain 315, 6, and 1 bridges, and the reported solutions for D = 15 km and D = 20 km also include an area with a single bridge. Such an area offers no opportunity for bundling with other bridges. The model does not constrain balance, so these solutions should be read together with the number and size of the areas rather than by contract count alone.

第二目的（R の最小化）を採用すると解が変わり得るので、数値は統合時に確定版で確認する。

## 4. 結論の短縮（L642–649）

現行は L506–513 とほぼ同文。提案:

> Under the main contract-bundling limit of L = 5, the contract-consolidation effect increased substantially as the number of bridges in a management area increased from approximately 100 to 300 and more gradually beyond approximately 400. For N = 322, the expected number of contracts was 69.9% lower than under individual procurement. 【L646–649 の "These results demonstrate … practically attainable." は M13 保留のため現行文のまま】

## 5. 分量

短縮文は現行（式を除き約630語）の半分弱。Discussion を新設すると全体では増える見込み。本体は現在37ページで、ASCE の原則30ページを既に超えて申告済み（O04）。増える分の候補として、Fig. 5 と式(24)を補足資料へ移す案があるが、87.4% と 226・397橋の根拠なので、移す場合は本文から参照できるようにする。

## 回答書の案（採用後に使う）

> We shortened the management-scale analysis by merging the overlapping explanations of Figs. 3–5 and removed repeated statements of the same finding from the Literature Review and Conclusions (Lines [TBD]). We also created a separate Discussion section covering the meaning of the contract count, spatial trade-offs, intermunicipal collaboration, and the assumptions and limitations of the study (Lines [TBD]).
