# Project Management – Project 4: AI Academic Assistant

The group report is built from [REPORT_PM.tex](./REPORT_PM.tex). The compiled PDF is
[build/latex/REPORT_PM.pdf](./build/latex/REPORT_PM.pdf).

For the one-time LaTeX installation, VS Code setup, and PDF build instructions,
see the [LaTeX setup and build guide](./LATEX_SETUP.md).

## Structure

```
REPORT_PM.tex                main file: title page details, chapter order
preamble.tex                 shared packages and layout (do not change without telling the team)
references.bib               shared bibliography
frontmatter/
  titlepage.tex              title page (edit the details in REPORT_PM.tex)
  abstract.tex               abstract for the whole report (team)
  abbreviations.tex          list of abbreviations (everyone adds terms)
chapters/
  01_introduction.tex        Chapter 1 – Introduction (team)
  02_part1_bach.tex          Chapter 2 – Part 1: Initiation and Stakeholders (Bach)
  03_part2_nhan.tex          Chapter 3 – Part 2: Product and Agile (Nhan)
  04_part3_limon.tex         Chapter 4 – Part 3: Schedule and Budget (Limon)
  05_part4_quynhanh.tex      Chapter 5 – Part 4: Risk and Governance (Quynh Anh)
figures/                     images (PNG/PDF)
```

## Build

```sh
latexmk -pdf -interaction=nonstopmode -synctex=1 -outdir=build/latex REPORT_PM.tex
```

or press `Cmd+Option+B` / `Ctrl+Alt+B` in VS Code with LaTeX Workshop.

## Rules for working together

Abbreviations are defined centrally in [acronyms.tex](./acronyms.tex) with
`\newacronym{key}{SHORT}{Long form}`. Use `\acrshort{key}` for short forms,
`\acrshortpl{key}` for plurals, `\acrfull{key}` for an explicit expansion,
or `\gls{key}` for expansion on first use. Keep short forms in tables and headings.
The front-matter list uses `\printnoidxglossary`, so the usual `latexmk` build
requires no separate `makeglossaries` command.

1. **Edit only your own chapter file.** Changes to `REPORT_PM.tex`, `preamble.tex` or the
   front matter are agreed in the group first.
2. **Label prefixes** so references never clash:
   `intro-`, `p1-` (Bach), `p2-` (Nhan), `p3-` (Limon), `p4-` (Quynh Anh).
   Example: `\label{tab:p2-backlog}`, `\label{fig:p3-gantt}`.
3. **Tables:** use `booktabs` (`\toprule`, `\midrule`, `\bottomrule`), no vertical lines,
   no colours. Caption above the table. Example tables are in the comments of chapters 3 and 4.
4. **Figures:** put files in `figures/`, caption below the figure.
5. **Citations:** add entries to `references.bib`, cite with `\citep{key}` → [1]
   or `\citet{key}` → Author [1]. Use the natbib-compatible IEEE style (`IEEEtranN`).
   Only cited entries appear in the reference list.
6. **Shared numbers:** budget, dates and scope must match Table 2.7 (`tab:p1-assump`)
   in Chapter 2. If a number needs to change, tell the group before changing it.
7. **Git:** pull before you start and commit small changes with clear messages.
   Rebuild `build/latex/REPORT_PM.pdf` before pushing if you want the PDF updated.
