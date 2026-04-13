# NeurIPS Single-Column Formatting Guide

Follow these rules when writing or editing content in a LatexReport project.

---

## 1. Tables

**Caption goes above the table.** Use `booktabs` rules only (`\toprule`, `\midrule`, `\bottomrule`), never `\hline`.

### Standard Table (tabularx + booktabs)

```latex
\begin{table}[t]
    \centering
    \small
    \caption{Dataset statistics.}
    \vskip -1em
    \begin{tabularx}{0.8\linewidth}{p{0.18\linewidth}CCCCC}
    \toprule
    Datasets & \#Nodes & \#Edges & \#Features & \#Classes \\
    \midrule
    Cora & 2,708 & 5,429 & 1,443 & 7 \\
    Pubmed & 19,717 & 44,338 & 500 & 3 \\
    \bottomrule
    \end{tabularx}
    \vskip -1em
    \label{tab:dataset}
\end{table}
```

Key points:

- `[t]` float to top
- `\small` for font size
- `\vskip -1em` after caption and after table to tighten spacing
- `tabularx` + `C` type for auto-centered equal-width columns
- First column uses `p{width}` for fixed width, rest use `C`
- Thousands separated by commas: `169,343`

### Multi-row Comparison Table

```latex
\begin{table}[t]
    \centering
    \small
    \caption{Comparison results (Metric A (\%) | Metric B (\%)).}
    \vskip -1em
    \begin{tabularx}{\linewidth}{p{0.12\linewidth}p{0.1\linewidth}CCCC}
    \toprule
    Dataset & Model & Method A & Method B & Method C & Ours \\
    \midrule
    \multirow{3}{*}{Cora}
    & GCN & 83.09 & 84.81 & 82.66 & \textbf{96.95} \\
    & GAT & 82.50 & 83.19 & 81.90 & \textbf{95.30} \\
    & GIN & 81.20 & 82.40 & 80.70 & \textbf{94.80} \\
    \midrule
    \multirow{3}{*}{Pubmed}
    & GCN & 84.86 & 84.93 & 83.50 & \textbf{92.27} \\
    & GAT & 83.70 & 84.10 & 82.90 & \textbf{91.50} \\
    & GIN & 82.50 & 83.60 & 82.10 & \textbf{90.80} \\
    \bottomrule
    \end{tabularx}
    \vskip -1em
    \label{tab:comparison}
\end{table}
```

Key points:

- `\multirow{3}{*}{Cora}` for row merging
- `\textbf{}` to bold the best result in each row
- Use `|` to separate two metrics (e.g., ASR | Acc) when needed

### Wide Table with Resizebox

When columns exceed 6, use `\resizebox` instead of `tabularx`:

```latex
\begin{table}[t]
    \centering
    \small
    \caption{Results across all settings.}
    \vskip -1em
    \resizebox{\linewidth}{!}{
    \begin{tabular}{lllcccccccc}
    \toprule
    Scenario & Dataset & Metrics (\%) & Method A & Method B & Method C & ... \\
    \midrule
    \multirow{3}{*}{Setting 1}
    & \multirow{3}{*}{Dataset 1} & Accuracy & 70.5$\pm$1.7 & ... & \textbf{70.3$\pm$1.1} \\
    & & Precision & ... \\
    & & Recall & ... \\
    \cmidrule{2-7}
    & \multirow{3}{*}{Dataset 2} & ... \\
    \bottomrule
    \end{tabular}}
    \vskip -1em
    \label{tab:full_results}
\end{table}
```

Key points:

- `\resizebox{\linewidth}{!}{}` scales table to page width
- `\cmidrule{2-7}` for partial horizontal rules (not from column 1)
- Standard deviation format: `$\pm$1.7`

---

## 2. Figures

**Caption goes below the figure.**

### Single Figure

```latex
\begin{figure}[t]
    \centering
    \includegraphics[width=0.93\linewidth]{figures/framework.pdf}
    \vskip -1.2em
    \caption{Overall framework of the proposed method.}
    \vskip -1.5em
    \label{fig:framework}
\end{figure}
```

### Wrapfigure (Common in NeurIPS)

Standard technique in single-column layout for embedding figures inline with text.

```latex
\begin{wrapfigure}{r}{0.5\linewidth}
    \vskip -1em
    \small
    \centering
    \includegraphics[width=\linewidth]{figures/overview.png}
    \caption{Task overview.}
    \vskip -1.5em
    \label{fig:overview}
\end{wrapfigure}
```

### Two Subfigures Side by Side

```latex
\begin{figure}[t]
    \small
    \centering
    \begin{subfigure}{0.49\linewidth}
        \includegraphics[width=0.98\linewidth]{figures/result_a.pdf}
        \vskip -0.5em
        \caption{Setting A}
    \end{subfigure}
    \begin{subfigure}{0.49\linewidth}
        \includegraphics[width=0.98\linewidth]{figures/result_b.pdf}
        \vskip -0.5em
        \caption{Setting B}
    \end{subfigure}
    \vskip -1.5em
    \caption{Impact of different settings on performance.}
    \vskip -1em
    \label{fig:comparison}
\end{figure}
```

### Stacked Subfigure Groups

```latex
\begin{figure}[t]
    \small
    \centering
    \begin{subfigure}{\linewidth}
        \begin{minipage}{0.49\linewidth}
            \includegraphics[width=\linewidth]{figures/exp1_metric1.pdf}
            \vskip -0.5em
        \end{minipage}
        \hfill
        \begin{minipage}{0.49\linewidth}
            \includegraphics[width=\linewidth]{figures/exp1_metric2.pdf}
            \vskip -0.5em
        \end{minipage}
        \vskip -0.5em
        \caption{Experiment 1}
    \end{subfigure}
    \begin{subfigure}{\linewidth}
        \begin{minipage}{0.49\linewidth}
            \includegraphics[width=\linewidth]{figures/exp2_metric1.pdf}
            \vskip -0.5em
        \end{minipage}
        \hfill
        \begin{minipage}{0.49\linewidth}
            \includegraphics[width=\linewidth]{figures/exp2_metric2.pdf}
            \vskip -0.5em
        \end{minipage}
        \vskip -0.5em
        \caption{Experiment 2}
    \end{subfigure}
    \caption{Results across different experiments.}
    \vskip -1em
    \label{fig:stacked}
\end{figure}
```

---

## 3. Math Formulas

### Single-Line Equation

```latex
\begin{equation}
    \mathbf{H} = \text{GCN}(\mathbf{A}, \mathbf{X}), \quad \hat{\mathbf{Y}} = \text{softmax}(\mathbf{W} \cdot \mathbf{H}),
\end{equation}
```

### Multi-Line Optimization with Constraints

```latex
\begin{equation}
\begin{aligned}
    \min_{\theta} \quad & \mathcal{L}_{task}(\theta) + \lambda \mathcal{L}_{reg}(\theta) \\
    \text{s.t.} \quad & \|\theta\| \leq \epsilon
\end{aligned}
\label{eq:optimization}
\end{equation}
```

### Compact Equation with \small

```latex
\begin{equation}
\begin{aligned} \small
    & \min_{\theta} \mathcal{L}_{Pre}(\mathcal{D}, \theta) + \lambda \mathcal{L}_{W}(\theta + \delta^*) \\
    &\text{s.t.} \quad \delta^* = \arg \max_{\|\delta\| \leq \epsilon} \mathcal{L}_{W}(\theta + \delta^*),
\end{aligned}
\end{equation}
```

### Equation Rules

- Only number equations that are referenced later in text
- Immediately follow new symbols with a `where` clause explaining each

---

## 4. Algorithm Pseudocode

```latex
\begin{algorithm}[t]
\caption{Training Algorithm of {\method}}
\begin{algorithmic}[1]
\REQUIRE Dataset $\mathcal{D}$, learning rate $\eta$, epochs $T$
\ENSURE Trained model $f_\theta$

\STATE Initialize parameters $\theta$
\WHILE{not converged}
    \FOR{$t = 1, 2, \dots, T$}
        \STATE Compute loss $\mathcal{L}(\theta)$
        \STATE Update $\theta \leftarrow \theta - \eta \nabla_\theta \mathcal{L}$
    \ENDFOR
\ENDWHILE
\end{algorithmic}
\label{alg:training}
\end{algorithm}
```

---

## 5. Text Formatting Patterns

### Compact Lists

```latex
\begin{itemize}[leftmargin=*,itemsep=2pt,topsep=3pt,parsep=0pt,partopsep=0pt]
    \item First item.
    \item Second item.
\end{itemize}
```

### Inline Paragraph Headings

```latex
\noindent \textbf{Heading.}
Body text follows directly on the same line...

\vskip 0.5em
\noindent \textbf{Next Heading.}
Next paragraph...
```

### Inline Enumerations

```latex
The method should:
\textit{(i)} first requirement;
\textit{(ii)} second requirement;
\textit{(iii)} third requirement.
```

---

## 6. Spacing Control

```latex
% Vertical spacing
\vskip -0.5em    % mild tightening
\vskip -1em      % standard tightening (most common)
\vskip -1.2em    % moderate tightening
\vskip -1.5em    % aggressive tightening
\vskip -2em      % very aggressive tightening
\vskip 0.2em     % small gap between paragraphs
\vskip 0.5em     % medium gap between paragraphs

% Horizontal spacing
\hspace{2pt}     % align single-digit numbers
\hspace{4pt}     % align two-digit gaps
\quad            % separator inside equations
\hfill           % auto-fill horizontal space
```

---

## 7. Citations and References

```latex
% Inline citations
~\cite{kipf2016semi}                          % follows text closely
~\cite{kipf2016semi,velivckovic2017graph}     % multiple citations

% Equation references
Eq.~(\ref{eq:loss})

% Figure and table references
Fig.~\ref{fig:framework}
Table~\ref{tab:dataset}

% Section references
Sec.~\ref{sec:method}
Appendix~\ref{app:proof}
```

---

## 8. Symbol Conventions

| Type | Format | Example |
| ---- | ------ | ------- |
| Scalar | italic | $N$, $d$, $K$ |
| Vector | bold lowercase | $\mathbf{x}$, $\mathbf{h}$ |
| Matrix | bold uppercase | $\mathbf{A}$, $\mathbf{W}$, $\mathbf{X}$ |
| Set | calligraphic | $\mathcal{V}$, $\mathcal{E}$, $\mathcal{G}$ |
| Loss function | calligraphic L + subscript | $\mathcal{L}_{W}$, $\mathcal{L}_{Pre}$ |
| Model/function | italic lowercase + subscript | $f_E$, $f_C$ |
| Parameters | Greek letters | $\theta$, $\lambda$ |
| Prediction | hat | $\hat{y}$, $\hat{\mathbf{Y}}$ |
| Norm | double bars + subscript | $\|\cdot\|_2$ |
| Expectation | blackboard bold | $\mathbb{E}$ |

---

## 9. NeurIPS Single-Column Layout Rules

**General:**

- Use `table` and `figure`, never `table*` or `figure*` (single-column has no spanning concept)
- Use `\noindent \textbf{Heading.}` instead of `\subsubsection` (subsubsection wastes a full line)
- NeurIPS space is relatively generous; standard `\vskip -1em` level spacing is usually sufficient
- `[leftmargin=*]` on lists is still recommended

**Figure layout:**

- A single row should contain **4 subfigures** ideally; 3 is acceptable if landscape-oriented; with only 1 or 2, use `wrapfigure` or pair with a table
- Large figure (e.g., framework): if landscape (width >> height), use `figure` at full width; if square or portrait, use `wrapfigure`
- Figure text size must be close to body text size
- Figures must appear near the text that first references them
- Use `subfigure` (not `minipage`) for proper subcaptions `(a)(b)(c)`

**Table layout:**

- Single-column can fit 7 to 8 columns without `resizebox`
- `wraptable` is usable; tables can also be placed side by side with figures
- Table width should fill at least 95% of line width; use `tabularx` for this
- For wider tables: `\small` + `\resizebox{\linewidth}{!}{}` + `tabular`

**General rules:**

- **booktabs only**: `\toprule`, `\midrule`, `\bottomrule`; never `\hline`
- **Bold best results**: `\textbf{}` for best value per column/group
- **Caption placement**: tables above, figures below
- **Table font**: always `\small`
- **Thousands separator**: `169,343` not `169343`
- **No mixed punctuation**: English papers use English punctuation only
