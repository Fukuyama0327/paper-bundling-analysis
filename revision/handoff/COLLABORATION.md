# 査読対応の分担と受け渡し

作成・更新: 2026-12-29。今回のユーザー方針は「査読・文章の修正案とCodex作成コードのレビューはClaude、計算・数式関連と実装・修正・再検証はWindows」。旧教本のMac中心の役割例より、この方針を優先する。コードレビューの担当追加は著者の明示指示による。[コードレビューの受け渡し](CODE_REVIEW.md)も参照する。

この文書は現在の分担の入口。[36項目の担当表](review_assignments.csv)、[Claudeへの依頼文](CLAUDE_START.md)、[Windowsへの依頼文](WINDOWS_COMPUTE_START.md)を合わせて使う。今回は引継ぎと連携方針の整備であり、新しい分析や本文修正の完了を意味しない。

## 1. 担当と編集範囲

| 担当ID | 担当 | 最初の成果物 | 編集する場所 |
|---|---|---|---|
| `claude_editor` | 査読の論点整理、既往研究・制度資料の精読、RQ・構成・Discussion・回答書・英語修正文案、Codex作成コードの独立レビュー | 章別修正案、根拠表、計算担当への依頼一覧、コードの指摘と修正案 | 自分のGitブランチの `revision/text_proposals/`・`revision/code_reviews/` とOneDriveの自分の領域 |
| `windows_chatgpt` | CTMC・期待契約件数・異質性等の数式、推定・感度・シミュレーション・最適化・空間診断、実装・実行・修正・再検証、再現可能な結果 | 技術的な可否・実施範囲のメモ、検証済みの数値と結果説明、レビュー対象の差分と検証根拠、指摘への対応 | 専用worktreeの自分のブランチ、OneDriveの自分の領域 |
| `windows_chatgpt`（統合窓口） | Claude案と計算結果を照合、査読表と回答書の対応・図表・数値・行番号を統合 | 対応状況と統合差分 | 採用内容を統合するブランチ。候補案とは区別 |
| 著者 | 保留事項、論文の主張、追加分析範囲、最終提出内容の判断 | 採否・方針の決定 | 決定履歴に記録 |

Claudeの実行ホスト・チャットはまだ確認していない。Macが使えなくても進められるよう、Windowsで共有フォルダを読めるClaudeを基本の想定とする。クラウド上のClaudeには手元のOneDrive/Gitが自動で見えると仮定せず、実際に接続・添付できた資料だけを受領済みとする。

「担当」は主担当であり、相手が何も確認しないという意味ではない。Claudeは計算結果を文章として誤解なく説明できるかを確認し、Windowsは採用する数式・数値・単位・比較条件を原典と実行結果へ戻って確認する。

コードレビューでは、Claudeが仕様・数式・入力の版・差分・検証結果に戻り、数式と実装の対応、入力条件、テストの妥当性、結果の解釈を独立に確認する。Claudeは指摘と修正案を返し、コードへの反映・実行・再検証はWindowsが担当する。レビュー完了と計算結果の検証完了は別に記録する。担当追加だけでClaudeへの送信・受領やレビュー開始を完了扱いにしない。

## 2. 正本と現在の資料

- Git: `https://github.com/Fukuyama0327/paper-bundling-analysis.git`。現在の受領基点は `codex/windows-revision-handoff` の `cd08d9995f3a3cace4c11bb97cd04515de0842bd`。この引継ぎキットは同ブランチへの追加文書として配布する。
- 非公開共通資料: OneDriveの博士課程直下 `paper-bundling-analysis/`。`root_id` は `paper-bundling-analysis-data-acaf0999-6aea-4eb4-973c-1fae6f68294d`。PC別の実パスはOneDrive版キットの `paths.local.json` に記載する。
- 提出版の基準: 共通ルートの `40_research/mac_chatgpt/b002/revision_context/paper/ISENG-3352.pdf`。PDF p.8–44が論文本体。旧 `b001/revision_context/ paper/` の先頭空白パスはWindowsで未着のため使わない。
- 英語ソース候補: Gitの `paper/20261022_DL/main_en.tex` と付属図。提出PDFとの一致確認前に「提出版そのもの」と呼ばない。`paper/latex/main.tex` は別系統の日本語稿なので英語改訂元と混同しない。
- 査読対応の起点: `revision/review_table.csv`（6列36行、著者コメント28件）、`revision/comment_replies.md`、`revision/baseline_inventory.md`。古い `revision_plan.md` は検討経緯であり確定実施命令ではない。
- 参考資料: 共通ルート `10_sources/mac_chatgpt/b001/references/`。原名は `00_coordination/reference_catalog_b001.csv` で引く。50資料中PDF36件をWindowsでopen・ページ数・先頭ページ文字層まで確認済み、代表4件は描画確認済み。全文精読済みという意味ではない。
- 元CSV: `10_sources/mac_chatgpt/b001/analysis_inputs/`。Macの未コミット原稿・図・ノート・結果の退避は `40_research/mac_chatgpt/b001/mac_working_snapshot/`。退避内容を現行コードに一括上書きしない。
- 実受領記録: `99_status/windows_chatgpt/materials-receipt-b001-b002/STATUS.md`。559元パス＋3代替パスで内容562/562件・297,655,219 bytes一致。Windowsから返した検証記録20件もMacで実受領・hash一致確認済み。

## 3. GitとOneDriveの使い分け

| 内容 | 正本・受け渡し先 | 運用 |
|---|---|---|
| コード、テスト、数式仕様、軽量な文章案・差分 | Git | 担当別ブランチ。入力・結果の版はcommit IDで指定 |
| 文献PDF、原データ、Office資料、大きい図、ログ・完了計算結果 | 非公開OneDrive | 原資料を保持し、担当・バッチ別に保存 |
| 担当の状態、依頼・回答、採否、PC別パス | OneDriveの担当別領域・調整領域 | 同じstatusや台帳を2担当で同時編集しない |

GitHubは公開リポジトリ。追加する文献PDF・原データ・私的な連絡・PC別設定はOneDriveに置く。以前に公開を了承された提出資料の扱いを、新規文献PDFの公開許可へ拡大しない。

各Git checkout・worktreeはOneDriveの外に置く。Windowsの受領worktreeは当初detached HEADだったため、編集は専用ブランチで行う。推奨名はWindows `codex/revision-compute`、Claude `claude/revision-text`、統合 `codex/revision-integration`。既存なら状態を確認して再利用・別名を選ぶ。別担当は別worktree、または別checkoutを使い、同じフォルダでcheckoutを切り替えない。

Claudeはまず `revision/text_proposals/` に章別Markdown・修正前後対照・回答案を作る。数式を変える案は依頼として渡す。Windowsは計算コード・技術メモを編集する。両者が `main_en.tex`、`review_table.csv` を並行編集しない。採用後に統合担当が英語稿・査読表へ反映する。査読原文、訳、著者コメントは保持し、新しい状態は別の担当表・回答案で管理する。

同じ修正で複数コメントに答えられても、回答書は元IDごとに対応させる。改訂稿の行番号は統合後の版から取得する。未確定の数値・行番号は `[TBD: request_id]` とし、実施済みの回答を書かない。

## 4. 相互依頼と確定成果物

共有ルートの配置:

```text
00_coordination/chatgpt/cooperation-v001/   初回の方針キット（発行済み・不変）
00_coordination/windows_chatgpt/cooperation-v002/ コードレビュー担当を追加した現行キット
00_coordination/windows_chatgpt/            統合判断・決定履歴
40_research/claude_editor/<batch>/          文案、文献根拠、Windowsへの依頼
40_research/windows_chatgpt/<batch>/        数式、実験仕様、Claudeへの結果説明
30_verified/windows_chatgpt/<batch>/        根拠・計算を確認した採用候補の結果
90_transfer/<actor>/<batch>/               manifest.json、READY.json
99_status/<actor>/                         STATUS.md、受領記録
```

`claude_editor` は役割IDで、実行端末が変わっても同じ原資料を指せるようにする。端末変更は自分のSTATUSに記録する。作業中のDB・仮想環境・途中の大容量出力はローカルで保持し、完了した小バッチだけを発行する。

相互依頼は自分のバッチ内 `requests.csv` に保存する。列は `request_id, review_ids, question, needed_artifact, acceptance_criteria, priority, dependency, status`。ID例はClaude発 `CE-001`、Windows発 `WC-001`。相手のファイルを直接更新せず、自分の `answers.csv` に `request_id, answer, artifact_path, code_commit, verification, unresolved` を返す。同じIDで依頼と回答をつなぐ。

Claudeの提出単位は、対応ID・対象章/段落・現行表現・提案英文・日本語の修正理由・出典（source IDとPDF物理/印刷ページ）・必要な計算結果・未確定点。本文未確認の要旨情報を本文精読済みと扱わない。

Windowsの提出単位は、対応ID・式/記号/仮定・入力hash・code commit・実行コマンド・環境・シナリオ・表/図/ログのパス・数値の検証方法・解釈と限界。目的値、下界、実測gap、停止理由、第一/第二目的の許容差を記録し、「計算実行」「検証済み」「本文採用」を区別する。

コードレビュー依頼には、仕様と未合意点、base/head commit、対象差分、入力の版・hash、実行条件、テスト・検算結果をそろえる。Claudeは `CR-*` の指摘ID、重大度、ファイル・行、根拠、修正案、再検証条件を自分のレビュー成果物に残す。Windowsは同じIDに修正commitと再検証結果を返す。詳しくは [CODE_REVIEW.md](CODE_REVIEW.md)。査読表は36項目のまま保持し、コードレビューは横断担当として扱う。

確定時は自分の出力を固定し、共有ルート基準の相対パス・bytes・SHA-256・root_id・actor・batch_id・Git commitをmanifestに記載、manifest実体のSHA-256をREADYに入れて最後に発行する。受領側は実体を照合して自分のreceiptを残す。到着順は保証されないのでREADYだけで受理しない。発行後の変更は新バッチにする。

各担当のSTATUSには更新時刻（タイムゾーン付き）、実行ホスト、読んだキットの版、branch/commit、完了範囲、未解決依頼、成果物、次の作業を書く。Git/OneDriveはファイルの共有経路であり、ファイルを置くだけで相手が起動・読了する仕組みではない。自動監視は未設定。チャットで依頼するか、再開時に双方のSTATUSと未回答requestsを読む。

## 5. 最初の作業と並行できる範囲

1. **Claude:** 査読表・著者コメント・提出PDFを読み、M02（目的は契約件数）、M14（市町村連携）、M15（構成短縮）とL01–L04（文献レビュー）の修正案を先に作る。RQ案、仮定表、パラメータ表の骨格も作れる。追加計算の数値はTBDで待つ。
2. **Windows:** 既存58求解ログと主36ケースの対応確認、求解診断の不足一覧、異質性・非定常性・第二目的・CI・シミュレーション・道路診断・比較基準の技術仕様と計算量見通しを整理する。初回成果物は実施案であり、今回の引継ぎだけを根拠に大規模再計算を一括開始しない。
3. **相互確認:** Claudeが説明・引用の不足を依頼、Windowsが数式・数値上の制約を返す。技術面が確認できた単位から著者と実施範囲を詰める。すでに許可された作業について再承認を求める必要はない。
   Codexが実装した変更は仕様・差分・検証根拠を添えてClaudeのコードレビューへ渡す。Windowsが指摘を反映し再検証する。未レビュー・未解決の点は統合時に明示し、レビュー済みと報告しない。
4. **統合:** 採用する案・結果の版を記録し、本文→図表→結論→ID別回答書をそろえる。結果が出る前の回答案を「追加分析した」と完成扱いにしない。

## 6. 維持する判断と技術上の注意

- **R2-M13は保留。R2-X02の第一段階スクリーニングへの全面的な位置付け変更は未合意。** Claudeは候補表現と影響を提示できるが、既定方針として書き換えない。記述を正確にするM02と、論文の位置付け変更は別に扱う。
- L=5・D=15–35 kmを、日本の平均・標準・推奨値と断定しない。年内補修・リセットは実証済み事実と仮定を分ける。根拠資料の「施工対象間距離」と「管理全橋の直径」を同定しない。
- 異質なq_iや最新健全度からの非定常需要は、固定配置の期待値計算と再最適化の定式化を分ける。平均qへの置換で同じ問題が解けるとしない。
- 第二目的はZを優先してRを最小化する案。採用・許容差・計算負荷は未確定。Zの厳密最適を証明していない求解から「Zを全く悪化させない最適解」と断定しない。
- 5年周期点検と全橋同年点検は別。橋齢は322橋中197橋不明。最新IIIの既存8橋、元判定欠損1件、観測時点の違いを需要算定で区別する。
- 5,525橋は抽出母集団、主推定入力のユニーク橋は5,145。旧323橋・旧qの検算をそのまま主結果にしない。
- 現行6市町の基準値は「市町内でL=5のバンドリングを許したモデル値」。観測した実発注件数ではない。69.9%減と現行比の削減率の分母を分け、件/年も付記する。
- 全整数PWLの表現精度とMIP最適性は別。Status=2、設定gap=0.005から各ケースの実測gap=0とは言わない。旧ログと新しいWindows実行の環境を混ぜない。
- 道路距離は未作成。方法・道路への接続・対象車両条件を確認してから使う。既存GISの宮城県部分はCP932で読取成功。

## 7. 引継ぎの完了条件

資料キットの保存、Windowsへの受領、Claudeへの受領、各担当の着手を別々に記録する。WindowsのGit/OneDrive資料は実受領済み。Claudeにはこのキットと依頼文を渡し、実行ホスト・読取可否・担当範囲の返答で受領を確認する。Claudeの返答前に「両担当が作業開始済み」とは報告しない。
