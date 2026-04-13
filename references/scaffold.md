# Project Scaffolding

When invoked, create the following files in the target directory.

## File 1: `neurips_2024.sty`

Copy from `references/neurips_2024.sty` (bundled with this skill). This is the official NeurIPS style file with the conference footer removed.

## File 2: `main.tex`

Generate `main.tex` based on the report type. Replace `<<PLACEHOLDERS>>` with user-provided values.

### Individual Report (Skill)

```latex
\documentclass{article}
\usepackage[final, nonatbib]{neurips_2024}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{hyperref}
\usepackage{url}
\usepackage{enumitem}
\usepackage{xcolor}
\usepackage{colortbl}
\usepackage{tabularx}
\usepackage{multirow}
\usepackage{amsmath,amsthm}
\usepackage{mathtools}
\usepackage{subcaption}
\usepackage{wrapfig}
\usepackage{algorithm}
\usepackage{algorithmic}

% Custom column type for tabularx
\newcolumntype{C}{>{\centering\arraybackslash}X}

% Method name macro (change once, update everywhere)
\newcommand{\method}{<<METHOD_NAME>>}

% Theorem environments
\newtheorem{problem}{Problem}
\newtheorem{theorem}{Theorem}[section]
\newtheorem{proposition}[theorem]{Proposition}
\newtheorem{lemma}[theorem]{Lemma}
\newtheorem{definition}[theorem]{Definition}

% Algorithm input/output
\renewcommand{\algorithmicrequire}{\textbf{Input:}}
\renewcommand{\algorithmicensure}{\textbf{Output:}}

\title{<<TITLE>>}
\author{<<AUTHOR>>}
\date{}

\begin{document}

\maketitle

\section{Functionality}

Describe what your Skill does. Specify the input, output, and how it addresses the target task in social network analysis.

\section{References and Related Work}

Cite relevant prior work, methods, or tools that your Skill builds upon. Discuss how your approach relates to existing literature.

\section{Results}

Present quantitative or qualitative results with appropriate evaluation metrics.

\section{Analysis}

Analyze the results: what works, what does not, and why. Ablation studies or error analysis are encouraged.

\section{Visualization}

Provide at least one meaningful visualization (e.g., network graphs, performance plots, workflow diagrams).

\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

### Group Report (Agent)

```latex
\documentclass{article}
\usepackage[final, nonatbib]{neurips_2024}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{hyperref}
\usepackage{url}
\usepackage{enumitem}
\usepackage{xcolor}
\usepackage{colortbl}
\usepackage{tabularx}
\usepackage{multirow}
\usepackage{amsmath,amsthm}
\usepackage{mathtools}
\usepackage{subcaption}
\usepackage{wrapfig}
\usepackage{algorithm}
\usepackage{algorithmic}

% Custom column type for tabularx
\newcolumntype{C}{>{\centering\arraybackslash}X}

% Method name macro (change once, update everywhere)
\newcommand{\method}{<<METHOD_NAME>>}

% Theorem environments
\newtheorem{problem}{Problem}
\newtheorem{theorem}{Theorem}[section]
\newtheorem{proposition}[theorem]{Proposition}
\newtheorem{lemma}[theorem]{Lemma}
\newtheorem{definition}[theorem]{Definition}

% Algorithm input/output
\renewcommand{\algorithmicrequire}{\textbf{Input:}}
\renewcommand{\algorithmicensure}{\textbf{Output:}}

\title{<<TITLE>>}
\author{<<AUTHORS>>}
\date{}

\begin{document}

\maketitle

\section{Functionality}

Describe what your Agent does as a whole. Specify the overall workflow, how Skills are integrated, and how the Agent addresses the target task.

\section{References and Related Work}

Cite relevant prior work, methods, or tools that your Agent design builds upon. Discuss how your approach relates to existing literature.

\section{Results}

Present quantitative or qualitative results evaluating the Agent as a whole with appropriate metrics.

\section{Analysis}

Analyze the results: what works, what does not, and why. Discuss the effectiveness of Skill integration and the overall Agent workflow.

\section{Visualization}

Provide at least one meaningful visualization (e.g., network graphs, performance plots, Agent workflow diagrams).

\subsection*{Contribution Statement}

Briefly describe each member's contribution to the project.

\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

## File 3: `references.bib` (empty starter)

```bibtex
% Add your references here.
```
