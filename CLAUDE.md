# LatexReport

LaTeX report scaffolding skill for NeurIPS-style academic documents.

## Usage

This skill configures a LaTeX project with NeurIPS formatting. When invoked:

1. Read `SKILL.md` for the full workflow
2. Read `references/scaffold.md` for what files to create (templates)
3. Copy `references/neurips_2024.sty` to the target directory
4. Generate `main.tex` from the scaffold, filling in user-provided title and author
5. Generate `references.bib` as empty starter
6. Compile with `pdflatex` to verify

When writing or editing content, read `references/formatting.md` for tables, figures, math, algorithms, spacing, and layout rules.

## Writing Rules

- Never use dashes as punctuation
- Plan logic before writing: claim, supporting points, conclusion
- One information point per sentence, in logical order
