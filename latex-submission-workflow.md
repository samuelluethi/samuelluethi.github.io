# LaTeX submission workflow: one self-contained `.tex` for Editorial Manager

## Why

Editorial Manager (EM) and similar systems often:

- don't run BibTeX/Biber, or run LaTeX only once (→ citations show `??`),
- use an old TeX Live, so biblatex `.bbl` files from a newer local install are rejected,
- flatten all uploads into one folder (subfolder paths break),
- pick up stale files from earlier uploads.

The robust solution is to submit **one flattened `.tex`** with the bibliography pasted in as a plain
`thebibliography` block and all inputs and tables inlined.

---

## 1. Setup while writing

Use **natbib + BibTeX** (not biblatex). A natbib `.bbl` is plain LaTeX and works on any TeX version.

```latex
\usepackage[round]{natbib}     % or [square], to match the journal style
% ...
\bibliographystyle{apalike}    % or the journal's .bst / plainnat
\bibliography{refs}            % refs.bib, e.g. Better BibTeX auto-export from Zotero
```

Keep biblatex-style citation commands if you like, via aliases in the preamble:

```latex
\newcommand{\parencite}{\citep}
\newcommand{\textcite}{\citet}
```

Remove any `\usepackage{biblatex}`, `\addbibresource{...}` and `\printbibliography`.

Notes:
- `\parencite[see][12]{key}` → works with `\citep` too.
- biblatex-only features (`\autocite`, `\citeauthor*`, refsections, ...) need manual adjustment.

### Tables

Table fragments (e.g. from Stata `esttab`) can be included inside `tabular` with:

```latex
\makeatletter
\newcommand*{\ExpandableInput}[1]{\@@input#1 }
\makeatother
```

---

## 2. Building the submission file

### Script: `inline_tables.py`

`latexpand` only expands `\input` / `\include`, not custom macros. This script inlines every
`\ExpandableInput{...}`:

```python
import re, sys, pathlib

src = pathlib.Path(sys.argv[1]).read_text(encoding="utf-8")

def repl(m):
    p = pathlib.Path(m.group(1).strip())
    if not p.suffix:              # \input-style: add .tex if no extension
        p = p.with_suffix(".tex")
    return p.read_text(encoding="utf-8").rstrip("\n")

out = re.sub(r"\\ExpandableInput\{([^}]*)\}", repl, src)
sys.stdout.write(out)
```

### Build commands (run from the folder containing `main.tex`)

```bash
# 1. Full local compile to produce an up-to-date main.bbl
pdflatex main && bibtex main && pdflatex main && pdflatex main

# 2. Inline \input/\include files and paste the bibliography
latexpand --expand-bbl main.bbl main.tex > tmp.tex

# 3. Inline \ExpandableInput tables
python inline_tables.py tmp.tex > submission.tex
rm tmp.tex
```

Why this order:
- `latexpand` strips comments by default, so commented-out `\ExpandableInput` lines are not expanded.
- `\ExpandableInput` calls inside `\input` sub-files are already pulled into `tmp.tex`.
- Paths are resolved relative to the working directory, as LaTeX does, so run from the main folder.

The leftover `\newcommand{\ExpandableInput}` definition in the preamble is harmless.

### Test before uploading

Copy `submission.tex` into an **empty folder** with only:
- figure files,
- any journal class / `.bst` / `.sty` not in standard TeX Live,

then compile with `pdflatex` (twice). If it builds there, it should build on EM.

---

## 3. Uploading to Editorial Manager

- Upload `submission.tex` as the LaTeX source / manuscript item; figures as LaTeX support files.
- **Delete all old files** from previous uploads (old `.bib`, `.bbl`, other `.tex` files). EM builds in
  item order, so the main `.tex` should be first.
- Use flat file names, with no subfolders in `\includegraphics` paths.
- Don't upload the `.bib`. It's no longer needed.

---

## 4. Troubleshooting `??` on EM

Check the build log appended to the EM-generated PDF.

| Symptom | Likely cause | Fix |
|---|---|---|
| Reference list present, citations `??` | EM ran LaTeX only once | Look for "Rerun" / "Citation undefined" in log; ask the editorial office about multiple passes |
| No reference list at all | `\bibliography{}` still in file, BibTeX overwrote with empty `.bbl` | Remove `\bibliography` and `\bibliographystyle`; keep only `thebibliography` |
| No reference list, pasted block starts with `\refsection` / `\datalist` | It's a biblatex `.bbl`, which can't be pasted | Switch to natbib + BibTeX |
| Odd/old output | Stale files in the submission | Delete all old items; check item order |
| Citation formatting errors | natbib missing or loaded with different options by the journal class | Load natbib with same options as locally |
| "I couldn't open database file" / missing `.bst` | File name/path mismatch or custom style not uploaded | Flat names; upload `.bst` |

---

## Appendix: if you must stay with biblatex

A pasted biblatex `.bbl` doesn't work. The only route is to supply the `.bbl` as a file, either uploaded
as `main.bbl` (same base name as `main.tex`) or embedded at the very top of the `.tex`:

```latex
\begin{filecontents*}{\jobname.bbl}
... full contents of main.bbl ...
\end{filecontents*}
\documentclass{article}
```

**Caveat:** the `.bbl` format is tied to the biblatex version (see the header line
`% $ biblatex bbl format version 3.x $`). If EM's TeX Live is older, biblatex rejects it with
"wrong format version" and you get `??` again. That's why natbib is recommended.
