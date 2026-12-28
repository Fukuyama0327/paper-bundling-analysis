> 2026-12-29: この文書は初回移行用。受領・初回確認後の担当依頼は [WINDOWS_COMPUTE_START.md](WINDOWS_COMPUTE_START.md)、現在の分担は [COLLABORATION.md](COLLABORATION.md) を使う。

このチャットは既存の遠隔PJ「win-bundling」における、paper-bundling-analysisの査読対応の引継ぎ先です。ユーザーはMacをしばらく使えなくなるため、Windows主体の解析・統合と、Mac/スマホからの状況確認を希望しています。

最初は読み取り専用の環境確認をしてください。期待するPJフォルダは C:\Users\shunf\paper-bundling-analysis、originは https://github.com/Fukuyama0327/paper-bundling-analysis.git です。移行用ブランチは codex/windows-revision-handoff です。まずホスト名、cwd、実際のorigin、branch、HEAD、未コミット変更を確認し、既存ファイル・他担当・長時間ジョブを変更しないでください。pullやcheckoutで既存変更を上書きしないでください。

Macで作成したrevision一式と英語ソース候補は、移行前は未追跡だったため、単に既存mainをpullするだけでは受領できません。origin一致を確認後に移行用ブランチの存在を調べ、既存作業を保ったまま読めるcheckout/worktreeを使ってください。ブランチがまだ届いていなければ未着と報告し、環境確認など独立部分を先に行ってください。

受領後は revision/handoff/START_HERE_WINDOWS.md、revision/review_table.csv、revision/comment_replies.md、revision/baseline_inventory.md、revision/handoff/collaboration_manual.md を読んでください。私用Pageの教本は https://chatgpt.com/space/page_670ec193c0488191abeeaf3834977b1f です。アクセスできなければGit側のコピーを参照してください。

査読表は6列・36行で、「現時点のコメント」28件と「コメントへの回答（検討用）」を含みます。原文・翻訳・ユーザーコメントを保持してください。異質性・非定常性の数式計算と最適化の実装は別問題です。実務的な主張の調整（M13）は保留、第一段階スクリーニングへの位置付け変更も未合意です。旧詳細計画を確定済みの実施命令と解釈しないでください。

Pythonの実パス・版、Gurobiのimport/ライセンス利用可否、元点検CSV・参考資料・旧ログ・既存ジョブを確認してください。過去にbridge-extract-gpuというconda環境を使った記録がありますが、現在も同じとは断定しないでください。秘密情報は表示しないでください。

保存済みデータが受領できたら、既存 scripts/compute_realized_radius.py を新しい作業出力先へ実行し、36解の橋数・目的値一致とR≤Dを検算するのが最初の小バッチです。Gurobiによる追加最適化、元データの再取得、本文変更、他PJへの指示、自動監視設定はまだ始めないでください。

最後に「実行ホスト／repoとブランチ／受領資料／Python・Gurobi／既存結果の確認／不足資料／既存ジョブ／次の作業」を、確認済み事実と過去の記録を分けて報告してください。
