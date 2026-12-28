# 既存結果の確認記録

- `baseline_audit.json`: 提出版・ソース候補・正本入力/出力のSHA-256、既存結果の要約、入力の標本数、共変量の利用可能性、未保存の診断項目。追加の感度分析や最適化結果ではない。
- `baseline_realized_radius.csv`: 既存36解と現行管理の37行。保存済み割当から目的値・橋数・距離を検算して作成。
- `review_table_user_comments_before_reply.csv`: ユーザーのコメント追記後、回答列を追加する直前のCSV原本。既存5列の値を全行保持したことを照合済み。

CSVの再確認コマンド（リポジトリ直下から。出力先は作業用）:

```bash
python3 scripts/compute_realized_radius.py \
  --output tmp/revision_review/realized_radius_verified.csv
```

実行結果: 保存行との一致36/36、R≤Dの確認36/36。計算にGurobiは使用していない。

`Nondominated` は既存のL=5・36解内の比較。真のパレートフロンティアや、同じZを持つ全割当内で最小のRを証明したものではない。`ElapsedSeconds` は旧本計算の記録値で、事前求解を含まない。実測最終MIP gapはこのCSVにも追加できていない。

投稿PDF・英語TeX候補・既存正本ファイルの実体は移動も上書きもしていない。ハッシュは本整理時の版を特定するためのもので、英語ソースから完全に同一の投稿PDFが生成できることを認証するものではない。
