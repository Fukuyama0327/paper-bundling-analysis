# 文章案バッチ b007（claude_editor）

作成: 2026-12-29 ／ 基準commit: `d09b280` ／ 状態: **案Cは著者が採用を決定。英語原稿には未反映**

## 1. 決定: 目的関数の説明は案C

L311–316（`main_en.tex` 551行の段落全体）を、[b006の案C](../b006/M02_objective_rationale.md)の英文に差し替える。b001の案Aと案Bは使わない。

| 影響する箇所 | 扱い |
|---|---|
| b001 M02 の4節（案A・案B） | 取り下げ |
| b001 M02 の回答書案の後半（等価性を限定付きで残すという説明） | b006の回答書案に差し替え |
| b001 M02 の1〜3節、5〜6節（要旨・序論・結論の文） | そのまま提案として残す |
| CE-004（費用の等価性の確認） | **取り下げ**。式 FZ(x)+cq\|I\| を本文で使わないため |

b006の回答書案は「要旨・序論・結論でも同じ区別をした」と書いている。現稿の要旨にはこの区別がないので、b001 M02 の1節と3節を反映しない場合は、回答書からこの一文を外す。

## 2. 結論の今後の課題は語句の追加だけにする

b006で提案した独立の一文は、現稿の結論と重なる。使わずに、既存の文へ次の語句だけを足す。

現行:
> Further extensions could incorporate spatial contiguity, work types and construction conditions, construction-cost economies of scale arising from bundled repairs, bidding competition, and institutional arrangements for joint procurement.

提案:
> Further extensions could incorporate **procurement expenditure**, spatial contiguity, work types and construction conditions, construction-cost economies of scale arising from bundled repairs, bidding competition, and institutional arrangements for joint procurement.

## 3. 書誌: 手引きのURL

b006の `[TBD: URL]` を次に替える。手元のPDFとファイルサイズが一致した。

```latex
\bibitem[\protect\citeauthoryear{}{MLIT}{2023}]{mlit2023comprehensive}
MLIT (Ministry of Land, Infrastructure, Transport and Tourism). 2023. \textit{Guide to introducing comprehensive private-sector contracts for infrastructure maintenance}. Tokyo: MLIT. \url{https://www.mlit.go.jp/report/press/content/001595230.pdf}. (in Japanese)
```

英題は仮訳。

## 4. b005の文を修正: Pomes et al. (2025) と Diglio et al. (2020)

Pomes et al. (2025) のモデル部分（2〜3節）を読んだ。目標値からのずれすべてではなく、**許容幅を超えた過不足だけ**に費用がかかる（式(1)(7)、確率版は式(13)(19)）。Diglio et al. (2020) も許容幅を置く。b005の文は不正確なので、次に替える。

b005（使わない）:
> In the latter models, deviations of district demand from a target value are penalized, whereas the present study pools demand to reduce the expected number of contracts.

差し替え:
> In the latter two models, district demand that falls outside an allowed range around a reference value incurs shortage or surplus costs, whereas the present study pools demand to reduce the expected number of contracts.

続く "None of these models considers the number of contracts ..." はそのまま使う。比較表の行（コンパクトさと需要の均衡、確率的、地区が変数）も本文と合っているので変えない。

## 残る確認

- Pomes et al. (2025) の計算実験と解法は通読していない。
- Fig. 5 は共著者と相談中。M13は保留、X02は未合意のまま。
- 数値の追加計算はしていない。
