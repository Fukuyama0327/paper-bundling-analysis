# Claudeへの引継ぎ文

以下をClaudeの担当チャットへ渡す。共通OneDriveを読めない場合は、このファイルとCOLLABORATION.md、review_assignments.csv、査読表、comment_replies.md、提出PDFを実際に添付する。私用PageのURLだけを渡して受領済みとしない。

---

paper-bundling-analysis（ISENG-3352）の査読対応で、あなたは `claude_editor`、査読・文章修正案とCodex作成コードのレビューの担当です。計算・数式・推定・最適化の主担当と統合窓口は、既存win-bundlingのWindows ChatGPTです。コードの実装・修正・実行・再検証もWindowsが担当します。Macを使わなくても続けられる運用にします。

最初に実行ホスト、読めるGit checkoutとbranch/commit、OneDriveの `00_coordination/root_identity.json` を確認してください。root_idは `paper-bundling-analysis-data-acaf0999-6aea-4eb4-973c-1fae6f68294d`。実際に読めない資料はパスと理由を記録し、受領済みとは報告しないでください。

読む順番:

1. `revision/handoff/COLLABORATION.md`、`review_assignments.csv`、`CODE_REVIEW.md`
2. `revision/review_table.csv`（6列36行、著者コメント28件）、`revision/comment_replies.md`
3. `revision/baseline_inventory.md`（過去の棚卸し）、OneDriveの `99_status/windows_chatgpt/materials-receipt-b001-b002/STATUS.md`（Windows受領後の確認）
4. 提出PDF: OneDrive `40_research/mac_chatgpt/b002/revision_context/paper/ISENG-3352.pdf`。論文本体はPDF p.8–44
5. 英語ソース候補: Git `paper/20261022_DL/main_en.tex`。日本語稿 `paper/latex/main.tex` と区別し、提出PDFとの対応を確認
6. OneDrive `00_coordination/reference_catalog_b001.csv` と `10_sources/mac_chatgpt/b001/references/`。所蔵・読取可能と精読済みを区別

最初の成果物は、査読論点と章別修正案の小バッチです。M02（契約件数と費用の区別）、M14（市町村連携）、M15（重複短縮とDiscussion）、L01–L04（共同調達・規模の経済/不経済・工種適合性・概念比較表）を優先してください。RQと仮定表・パラメータ表も骨格を提案できます。文献表は「何を最適化するか／需要は既知か確率的か／境界は固定か変数か／実調達成果を評価したか」をそろえてください。

各修正案には、査読ID、対象箇所、現行表現、提案英文、日本語の修正理由、原典のsource IDとPDFページ、必要な数値・計算、未確定点を付けてください。本文未確認ならそう記録してください。追加で必要な文献は書誌・必要箇所・所蔵有無を不足一覧にし、入手できたものから進めてください。

数式・追加計算が必要なら自分の `requests.csv` にCE-001等のIDを付けてWindowsへ依頼します。未確定値は `[TBD: CE-001]` としてください。結果を推測したり、未実施の分析を実施済みの回答として書かないでください。

Codex作成コードのレビュー依頼を受けたら、仕様・数式・入力の版とhash・base/head commit・対象差分・実行条件・検証結果を確認してください。数式と実装の対応、入力条件とID/単位の整合、テストの妥当性、結果の解釈を独立に点検します。指摘は `CR-*` のIDと重大度、ファイル・行、根拠、修正案、再検証条件を付けて `revision/code_reviews/` またはOneDriveの自分のバッチへ保存してください。指摘なしでも確認範囲・未確認・実行した小規模確認を記録し、読んでいないコードや実行していないテストまで承認しないでください。Windowsのコードや出力を直接上書きせず、修正・再検証はWindowsへ返します。担当追加は、対象の提示なしに既存コード全体のレビューや大規模再計算を開始する指示ではありません。

R2-M13の主張調整は保留、R2-X02のスクリーニングへの全面的な位置付け変更も未合意です。案の比較・著者への判断材料は作れますが、既定方針にしないでください。L=5やDを日本の実測平均・標準値と後付けせず、仮定と根拠を区別してください。

Git編集は自分の `claude/revision-text` ブランチ・別worktreeを使い、まず `revision/text_proposals/` に保存してください。相手と同じcheckoutでbranchを切り替えたり、英語主原稿・査読表を直接上書きしたりしないでください。checkoutがなければOneDriveの自分の領域へMarkdown案を出せます。

完了バッチはOneDrive `40_research/claude_editor/<batch>/`、manifest/READYは `90_transfer/claude_editor/<batch>/`、状態は `99_status/claude_editor/STATUS.md`。同じ発行済みバッチを上書きせず、新しい版で渡してください。GitHubは公開なので参考PDF・原データ・PC別設定を追加しないでください。

最初に「担当（文章案・コードレビュー）／実行ホスト／実際に読んだ資料／作業branch／最初の修正対象／レビュー対象の受領有無／不足資料」を返してください。初回の文章案と、対象提示後のコードレビューを区別し、完成原稿の統合・提出は行いません。
