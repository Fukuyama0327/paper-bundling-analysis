# R2-L04 比較表（本文用）

**b003の表を置き換える。** 置く場所は Literature Review の最後の段落（b003の段落F）の直後。段落Fの "Table [TBD] compares ..." は `Table~\ref{tab:literature_comparison} compares ...` にする。

## b003からの変更

- マルコフ型の行の根拠を、現稿の記述から論文本文に替えた。内容の判定は変わらない。
- Mizutani et al. (2020) を独立した行にした。
- 本文に収まるよう語数を減らした。見出しの4つの軸は査読者の指摘と同じ。

## LaTeX

```latex
\begin{table}[t]
\centering
\caption{Comparison of representative studies with the present study.}
\label{tab:literature_comparison}
\footnotesize
\renewcommand{\arraystretch}{0.9}
\begin{tabular}{>{\raggedright\arraybackslash}p{0.23\linewidth}
                >{\raggedright\arraybackslash}p{0.25\linewidth}
                >{\raggedright\arraybackslash}p{0.15\linewidth}
                >{\raggedright\arraybackslash}p{0.15\linewidth}
                >{\raggedright\arraybackslash}p{0.10\linewidth}}
\toprule
Study & Optimized or examined & Demand & Boundaries or grouping & Actual procurement outcomes \\
\midrule
\citeN{ridderstedt2023} & Effect of bundling on cost & Observed contracts & Given bundles & Yes \\
\citeN{arachi2024} & Effect of municipal unions on procurement & Observed contracts & Given unions & Yes \\
\citeN{qiao2026} & Total contract cost & Known projects & Variable contracts & Indirectly \\
\citeN{do2025} & Similarity and proximity of bundled projects & Known projects & Variable contracts & No \\
\citeN{shi2026} & Similarity within contracts & Known sections & Variable contracts & No \\
\citeN{kandula1997} & Compactness and deadhead travel & Known workload & Variable districts & No \\
Muyldermans et al. \citeyear{muyldermans2002,muyldermans2003} & Number of vehicles & Known workload & Variable districts & No \\
\citeN{haugland2007} & Expected routing cost & Stochastic & Variable districts & No \\
\citeN{diglio2020}$^{\dagger}$; \citeN{pomes2025} & Compactness with balanced demand & Stochastic & Variable districts & No \\
\citeN{Medury2013}; \citeN{Nakazato2023} & Intervention policy & Stochastic deterioration & Given assets & No \\
\citeN{Mizutani2020} & Repair and work zone policy & Stochastic deterioration & Given road; variable work zones & No \\
\midrule
This study & Expected number of contracts & Derived from a deterioration model & Variable management areas & No \\
\bottomrule
\end{tabular}
\end{table}
```

`booktabs` と `array` は現稿で読み込み済み。**組版は未確認**。確認する点は、表が1ページに収まるか、`\citeyear` に2件を渡した行が意図どおり "(2002, 2003)" と出るか、`\citeN` が表の中で折り返すか。`$^{\dagger}$` は作業中の印で、投稿版には残さない。

"Indirectly" は、過去の契約から推定したモデルで費用を評価しているという意味。本研究の "No" は、期待契約件数がモデルの計算値で、入札の成果ではないため。

## 書誌

b002とb003の書誌を使う。`Medury2013`、`Nakazato2023`、`Mizutani2020` は現稿にある。

## 回答書の案

b003の案を使う。最初の文の後に "The table is placed in the main text at the end of the Literature Review." を加える。
