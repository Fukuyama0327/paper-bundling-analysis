# 文章案バッチ b005（claude_editor）

作成: 2026-12-29 ／ 基準commit: `d09b280` ／ 状態: **提案。本文未反映**

著者が取得した Diglio et al. (2020) の本文を通読した結果。b003とb004への小さな修正だけを示す。

## 1. `†` を外す

`diglio2020` に付けた `$^{\dagger}$`（本文未確認の印）を、次の2か所から外す。文の内容は本文と合っていたので変えない。

- b003 `L00_revisions.md` の段落E
- b004 `L04_table_main_text.md` の比較表

## 2. 段落Eの最後の文を差し替え

b003の "These models do not consider the number of contracts required to carry out the demand that arises in each district." を次に替える。

> In the latter models, deviations of district demand from a target value are penalized, whereas the present study pools demand to reduce the expected number of contracts. None of these models considers the number of contracts required to carry out the demand that arises in each district.

理由: Diglio et al. (2020) は距離の上限も扱い、本研究と設定が近い。違いは目的にあるので、それを書く。Pomes et al. (2025) も需要の均衡を扱うが、本文は一部しか確認していない。採用前に、目標値からのずれに費用を課すことを確かめる。

## 3. 本文で分かったこと

| 項目 | Diglio et al. (2020) | 本研究 |
|---|---|---|
| 需要 | 乱数で作った3つのシナリオ（実データなし） | 点検データから推定した劣化モデル |
| 割り当てる単位 | 市町村（イタリア・ノヴァーラ県の88市町村など） | 橋梁 |
| 目的 | 距離に基づく割当費用と、需要の過不足・再割当の費用の期待値 | 期待契約件数 |
| 需要が分かった後の調整 | 外注と、単位の再割当 | なし |
| 距離の上限 | 拡張として扱う（地区の代表点からの距離） | 制約として扱う |

市町村を単位とするので、市町村の境界をまたいで施設を割り当て直すことは扱っていない。

## 残る確認

- Dai et al. (2026): 著者も取得できなかった。要旨だけの確認なので `†` を残す。本文を確認できないまま投稿する場合は、b004の文を要旨で言える範囲（構造の相関を考慮したグループ維持管理）に留める。現在の案はその範囲に収まっている。
- Pomes et al. (2025): 本文は一部だけ確認。
- Arachi et al. (2024): 画面で通読済み。PDFは未保存。

M13は保留、X02は未合意のまま。数値の追加計算はしていない。
