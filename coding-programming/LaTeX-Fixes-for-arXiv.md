- [Considerations for TeX Submissions](https://export.arxiv.org/help/submit_tex)
- [Common Mistakes](https://arxiv.org/help/faq/mistakes)

| Problem                                                                      | Solution                                                                                |
|------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| `Unable to convert to PDF.`                                                  | Add `\pdfoutput=1` to beginning of main file.                                           |
| `LaTeX Error: Option clash for package hyperref.`                            | Add override file `00README.XXX` with the line `nohypertex`.                            |
| `Package xkeyval Error: `printccs' undefined in families `@ACM@topmatter@'.` | Remove `printccs` from `settopmatter`.                                                  |
| `Package minted Error: You must invoke LaTeX with the -shell-escape flag.`   | Compile with `\usepackage[finalizecache,cachedir=.]{minted}`; include all `*.pygtex`, `*pygstyle` files; recompile and submit with `\usepackage[frozencache,cachedir=.]{minted}`. |
| arXiv unable to run `graphviz`.                                              | Generate DOT graph externally and replace graph with image.                             |
| Missing or broken bibliography.                                              | Include `.bbl` file generated from `.bib`.                                              |
| `Undefined control sequence. <argument> \mdseries@tt`                        | Add `\makeatletter\providecommand{\mdseries@tt}{}\makeatother` /before/ other packages. |
