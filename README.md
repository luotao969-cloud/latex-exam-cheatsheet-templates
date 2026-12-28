# LaTeX Exam Cheat Sheet Templates

Clean, print-ready 3-column US Letter and A4 LaTeX templates designed for STEM finals, formula sheets, and rapid study reference guides.

All templates use `multicols*` (starred, no unpredictable column rebalancing), tightened display math spacing (`\abovedisplayskip`/`\belowdisplayskip`), and zero floating environments so they compile cleanly on **Overleaf**, TeX Live, and MiKTeX without `Overfull \hbox` chaos.

## Quick Start: 3-Column Landscape Preamble (US Letter)

```latex
\documentclass[10pt,landscape]{article}
\usepackage[letterpaper,margin=0.25in]{geometry}
\usepackage{multicol}
\usepackage{amsmath,amssymb,amsthm}
\usepackage{enumitem}
\usepackage{microtype}

\setlength{\columnsep}{0.18in}
\setlength{\columnseprule}{0.4pt}
\setlength{\parindent}{0pt}
\setlength{\abovedisplayskip}{2pt}
\setlength{\belowdisplayskip}{2pt}
\setlength{\abovedisplayshortskip}{1pt}
\setlength{\belowdisplayshortskip}{1pt}
\setlist{nosep,leftmargin=1.1em}
\pagestyle{empty}

\begin{document}
\raggedright
\scriptsize
\begin{multicols*}{3}

\textbf{\large Calculus II — Quick Reference}
\hrule\vspace{3pt}

\textbf{Integration by Parts}
\[\int u\,dv = uv - \int v\,du\]

\textbf{Taylor Series (centered at $0$)}
\[e^x = \sum_{n=0}^{\infty}\frac{x^n}{n!},\quad \sin x = \sum_{n=0}^{\infty}\frac{(-1)^n x^{2n+1}}{(2n+1)!}\]

\textbf{Convergence Tests}
\begin{itemize}
  \item $n$-th term: $\lim a_n \neq 0 \Rightarrow$ diverges.
  \item Ratio: $L = \lim |a_{n+1}/a_n|$; conv. if $L<1$.
  \item Alternating: $b_n \downarrow 0 \Rightarrow$ conv.
\end{itemize}

\columnbreak
\textbf{\large Physics I — Mechanics}
\hrule\vspace{3pt}
\textbf{Kinematics (const. $a$)}
\[v = v_0 + at,\quad \Delta x = v_0 t + \tfrac{1}{2}at^2,\quad v^2 = v_0^2 + 2a\Delta x\]

\textbf{Work-Energy \& Impulse}
\[W = \int \vec{F}\cdot d\vec{r} = \Delta K,\quad \vec{J} = \Delta\vec{p} = \int \vec{F}\,dt\]

\columnbreak
\textbf{\large Linear Algebra}
\hrule\vspace{3pt}
\textbf{Eigenvalues \& Diagonalization}
\[\det(A-\lambda I)=0,\quad A=PDP^{-1}\]

\textbf{Least Squares (Normal Eq.)}
\[A^T A \hat{x} = A^T b\]

\end{multicols*}
\end{document}
```

## Switching to A4 (Europe / Asia)

Replace `letterpaper` with `a4paper` and `margin=0.25in` with `margin=6mm`.

## Browser Alternative (No Local TeX Setup)

If you prefer drafting visually with live Page-Fit overflow checks before compiling in Overleaf, you can edit multi-column sheets and export clean `.tex` directly in the browser with [CheatSheetPad's LaTeX Cheatsheet Maker](https://cheatsheetpad.com/latex-cheatsheet-maker/) or start from lecture slides with [PDF to Cheat Sheet](https://cheatsheetpad.com/pdf-to-cheatsheet/). For calculus-specific layouts, see the [Calculus Cheat Sheet Maker](https://cheatsheetpad.com/calculus-cheat-sheet-maker/).

Core editing, inline math rendering, Markdown export, and browser PDF printing run locally in your browser with no account required.

## Contributing

PRs for additional STEM subjects (Chemistry, Statistics, Signals & Systems, Data Structures, Operating Systems) are welcome—keep each snippet compiling cleanly inside `multicols*` without float environments.
