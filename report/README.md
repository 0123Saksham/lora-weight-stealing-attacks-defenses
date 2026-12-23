# COL873 Report — build instructions

Files:
- `main.tex` — the full paper (complete prose; ACL non-anonymous format)
- `custom.bib` — references
- `acl.sty`, `acl_natbib.bst` — official ACL style
- `figures/*.pdf` — the four result figures

## Build on Overleaf (recommended)
1. New Project → Upload Project → zip this `report/` folder and upload it.
2. Set the compiler to **pdfLaTeX** (Menu → Compiler).
3. Compile. Overleaf runs bibtex automatically; hit Recompile twice so citations
   and cross-references resolve.

## Build locally (if you have a TeX distribution)
```bash
pdflatex main
bibtex main
pdflatex main
pdflatex main
# or simply:  latexmk -pdf main.tex
```

## Notes
- Every number, table and figure is taken from the repo's own result files
  (`results_full/full_results.json`, `results_full/causal_eval_results.json`,
  `col873_artifacts/results.json`). No value was invented.
- The author block uses the `[final]` (non-anonymous) ACL option, so your names
  and roll numbers appear on the PDF, as the submission requires.
- Read it once end-to-end and adjust any phrasing you want to be in your own
  voice before submitting.
