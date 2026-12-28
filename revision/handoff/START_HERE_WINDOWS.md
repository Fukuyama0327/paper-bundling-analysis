# Windows主体で査読対応を再開する

> 2026-12-29更新: 資料・環境の初回確認は完了し、現在はClaudeが査読・文章案とCodex作成コードのレビュー、Windowsが計算・数式、実装・修正・再検証と統合窓口を担当する。[現行分担](COLLABORATION.md)・[担当表](review_assignments.csv)・[コードレビュー](CODE_REVIEW.md)・[Windows担当の依頼文](WINDOWS_COMPUTE_START.md)を先に読む。以下は初回移行時の手順・経緯として保持する。

ユーザー方針: Macはしばらく使えなくなるため、解析・統合はWindows主体に切り替える。Macは遠隔PJの確認用にも使う。既存のアプリ内リモートPJ **win-bundling** を使用する。

## 確認できた接続先

- リモートPJ: `win-bundling`
- ホスト表示名: `DESKTOP-QECOEIU`
- PJフォルダ: `C:\Users\shunf\paper-bundling-analysis`
- コード正本: `https://github.com/Fukuyama0327/paper-bundling-analysis.git`
- 移行用ブランチ: `codex/windows-revision-handoff`
- 移行前のMac HEAD: `c652045b92500d98c149065c9d87055270bc3ff5`

これはアプリのPJ一覧で確認した接続先。Windowsの実ファイル・現在のPython・ライセンス・ジョブを、このMacチャットから検査済みという意味ではない。別PJの「Windows進捗」チャットをこのPJの担当として転用しない。

## 最初に行うこと

1. Windows側で実行ホスト、cwd、origin、ブランチ、HEAD、未コミット変更を読み取る。既存変更をreset・clean・上書きしない。
2. originが上記と一致する場合に移行用ブランチをfetchする。未コミット作業があれば保持し、必要なら別worktreeで移行版を開く。無条件のpullやcheckoutはしない。
3. `revision/review_table.csv` を確認する。原文・日本語訳・方針案・ユーザーコメント・コメントへの回答の6列、36行。ユーザーコメント28件を保持していることを確認する。
4. Pythonの実パス・版とGurobiのimport/ライセンス利用可否を確認する。過去の `bridge-extract-gpu` 環境を候補にするが、現状を確認せず動作済みとしない。ライセンスやトークンの中身を表示しない。
5. 保存済みの322橋・距離行列・36解があることを確認し、既存 `compute_realized_radius.py` で検算する。出力は新しい作業フォルダへ置く。正本を上書きしない。
6. 点検元データの所在、既存の長時間ジョブ、旧Gurobiログ、共有資料ルートを確認し、確認結果と次の作業を報告する。

最初の到達目標は環境・引継ぎ資料・既存結果をWindowsで確認できること。追加の最適化や原稿の書き換えを同時に始めない。

## 読む順番と現在の合意

- [査読表](../review_table.csv): 今後の検討の編集元。原文・訳・ユーザーコメントを保持する。
- [コメントへの回答](../comment_replies.md): 異質性・非定常性の数式、第二目的、信頼区間、検算、比較案の説明。
- [提出版と既存成果](../baseline_inventory.md): 提出PDFと英語ソースの違い、データの所在。
- [協業教本のコピー](collaboration_manual.md): Pageが開けない環境でも参照できる。役割例より、今回のWindows主機というユーザー方針を優先する。

異質性と非定常需要では、期待契約件数の計算と再最適化を分けて検討する。現在の1変数PWLをそのまま使えると決めつけない。第二目的はZ優先・R最小化が検討案。実務的な主張の修正（M13）は保留で、スクリーニング手法への全面的な位置付け変更は未合意。詳細な旧計画を確定済み実施リストとして扱わない。

## Gitで届くものと別確認が必要なもの

この移行用変更は、今回のrevision一式、提出英語ソース候補と付属図、投稿前の共著者コメントを収録する。投稿前の図表コメントPDFは元ファイル名にWindowsで使えない`?`が含まれるため、`source_materials/september_figure_comments.pdf`としてコピーを収録する。元のMacファイルは変更しない。

Git管理外の元点検CSV・参考文献PDF・過去のoutputs・Macのその他の未コミット変更は、Gitの共有だけでは届かない。必要なものをWindowsの既存資料領域で確認し、不足を具体的に報告する。Mac側の未コミットのJAAM稿・日本語稿等を、この移行用変更に混ぜて確定していない。

## Mac・スマホからの確認

アプリ内の `win-bundling` の担当チャットを窓口にし、実行はWindows側に置く。元のMacチャットが自動でWindows実行へ変わるとは考えない。担当チャットの指示受領、実際の実行、ファイル受領、計算完了を分けて報告する。自動監視や長時間ジョブはまだ設定していない。
