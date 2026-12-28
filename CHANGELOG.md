# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).
From 2025-01-13 onwards, versioning is done using [Calendar Versioning](https://calver.org/).
We use dots as date separators, because it is supported in `package.json` (and dashes are not).

## [Unreleased]

### Added

- Papers (English): `paper-seminar.tex`, the skeleton of a seminar paper with hints for students on the content of each section and the appendix "Use of AI Tools" after the references, and `docs/seminar-paper-checklist.md`.

### Changed

- Templates: `check.yml` uses `zauguin/install-texlive` v4.5.1 and `crate-ci/typos` v1.53.0.
- Templates: `check.yml` uses `awalsh128/cache-apt-pkgs-action` v2.0.3 for ImageMagick, too; v2.0.2 fixed the restore of its maintainer scripts.

## [2026.12.3]

### Changed

- The DANTE e.V. image is `2026-D`; the reitzig image for TeX Live 2026 is `2026.10`.
- Templates: `check.yml` uses `awalsh128/cache-apt-pkgs-action` v2.0.0 (except for ImageMagick, which fails to restore from a v2 cache); the extra `apt-get install` of the aspell dictionaries is no longer needed.
- Uni Stuttgart: the chapter heads use KOMA-Script's `chapterprefix=true` instead of a redefined `\chapterlinesformat`, and the footer uses `\chaptermarkformat` and `\sectionmarkformat`. A shorter footer for a chapter is set with `\chapter[head=...]{...}`; `\setchapterfooter` and `\resetchapterfooter` are gone.

### Fixed

- Dependencies: `tar` 8 (via `overrides`) instead of 7.5.22, which yeoman-environment pulls in through `@npmcli/arborist`; it fixes 7 high-severity advisories on symlink handling during extraction.

- Table of contents, list of figures, and list of tables: the page number links to its entry, not only the title.
- `make split-sentences` (latexindent with `localSettings.yaml`): a sentence may begin with a command such as `\emph{`, `\texttt{`, or `\Cref{` or with inline math; a sentence ending inside a group (`\emph{... binding.}`) keeps its closing brace on the same line; and a line break is only put where there was a space, so that `.\footnote{`, `et~al.\` with a control space, `}.};`, `\.Z`, and `{\color{red}\textbf{...}}` stay as they are. A full stop followed by a comment keeps the comment on its line (`% chktex 18`), and words ending in "al" ("formal.") end a sentence.

## [2026.11.20]

### Added

- Papers: `paper-anon.tex` typesets the paper for a double-blind review. ACM sets acmart's class option `anonymous`; IEEE and LNCS replace the authors, affiliations, and acknowledgments wrapped in `\anon{...}` by gray bars (as in [skeldoc](https://ctan.org/pkg/skeldoc)), with the same interface as acmart's `\anon`. The related work section shows how to cite one's own work and hide the institution in the text.
- `\TODO{...}`, `\FIXME{...}`, and `\CITE{...}` mark a normal TODO, an important one, and a claim that still needs a citation with whichever TODO package is selected; with zebra, `\FIXME` and `\CITE` are the template's own note types `\fixme` and `\source`.
- Theses: an example of a table set with [tabularray](https://ctan.org/pkg/tabularray): layout (columns, header rows, cells spanning rows or columns, row colors) in front of the content.

### Changed

- Code listings (`--listings=listings` and `minted`): the line numbers are not copied along with the code, using [accsupp](https://ctan.org/pkg/accsupp) (in PDF viewers that support `ActualText`, such as Acrobat, Evince, and Okular).
- TODOs: new option `--todo=zebra`, now the default: [zebra](https://ctan.org/pkg/zebra) sets TODOs as short inline notes with a numbered symbol in the margin and lists all open notes at the end of the document. `\comment[name]{...}` is a zebra note, and `\begin{comment}` still comments out text. See [ADR-0028](docs/decisions/0028-use-zebra-for-todos.md).
- TODOs: with `--todo=todonotes`, documents compiled with LuaLaTeX load [luatodonotes](https://ctan.org/pkg/luatodonotes), which places the notes so that notes and lines do not overlap; with `--latexcompiler=both`, pdfLaTeX still loads todonotes.
- Dissertation (`ustutt`): chapter heads show a small gray "Chapter N" line, the title, and a thin gray rule below. The previous head with the number in a gray box is kept as commented-out alternative in the preamble.
- Theses: definitions are set on a light gray background with a bar on the left.
- Theses: the dot leaders in the table of contents and the lists of figures and tables are light gray.
- Dissertation: the lists of figures, tables, listings, definitions, and abbreviations are at the end, after the bibliography and the appendices.
- Tables written in Markdown have their caption above the table, as all other tables.
- The scientific thesis sets the page numbers of section and subsection entries in the table of contents in sans-serif, like the entries themselves.
- The scientific thesis for the University of Stuttgart (`--thesisvariant=ustutt`) is laid out two-sided again (`twoside`, `open=right`), as the university requires double-sided PDFs.
- The scientific thesis for the University of Stuttgart sets the cover page in its previous layout and with its previous English labels ("Supervisor", "Course of Study", "Commenced", "Completed"; option `ustutt` of `scientific-thesis-cover`, version 5.3.0).
- The scientific thesis for the University of Stuttgart keeps the text block in the middle of the page (same left and right margins, as before 2025-10), while the page numbers alternate.
- The progress bars of the thesis are hidden by default; `\showprogresstrue` shows them.
- The list of abbreviations is titled "List of Abbreviations" and uses the more compact glossary style `index`.
- The example start and end dates on the scientific-thesis cover page and the date the links were last followed are in 2027.
- The README of the dissertation explains how to prepare the print version (front matter, interior, cover, and spine), based on the requirements of BoD – Books on Demand.
- The introduction of the thesis states in a TODO that its chapter structure is only an example to be agreed on with the supervisor: a `\todo` box with `--todo=todonotes`, bold red text otherwise.
- `--todo=todonotes` adds `todonotes` to the `Texlivefile`.

### Fixed

- Papers with `--listings=listings`: under LuaLaTeX, the box with the LaTeX code of an example no longer starts with a line of special characters (`œŒűŰőŐł…`). listings typesets the characters above U+00FF of the lines it skips; these lines are now read as empty lines.
- The example figures of the how-to chapters show a placeholder image instead of only a caption.
- Dissertation (`ustutt`): unnumbered chapters such as the abstract no longer show "Chapter 0", and chapter titles are not hyphenated. The chapter heads use KOMA-Script's own interface instead of `fncychap`.

## [2026.11.12]

### Security

- The transitive dependencies `minimatch` and `glob` are pinned to versions without the two moderate Dependabot alerts (npm overrides).

## [2026.11.9]

### Added

- IEEE: `IEEEtran-doi.bst`, the same modification of the plain `IEEEtran.bst` for papers without natbib, ships next to `IEEEtranN-doi.bst`.
- IEEE: `comparison/reference-guide-bibtex.tex` and `comparison/reference-guide-biblatex.tex` typeset every example of the IEEE Reference Guide (V 3.28.2025) next to the output of `IEEEtranN-doi.bst` and of `biblatex-ieee`; the `reference-guide` job of `check.yml` builds them (in ieee-enhanced only) and gh-pages publishes the PDFs.
- IEEE: FAQ on what IEEE PDF eXpress needs from the final PDF (embedded fonts, no Type 3, paper size) and how to check it.
- Under LuaLaTeX, loading `newtxmath` stops with an error pointing to `\setmathfont`, like `newtxtext` already does.

### Changed

- IEEE: `IEEEtranN-doi.bst` version 4 follows the IEEE Reference Guide (V 3.28.2025) in 101 of its 145 examples (version 3: 20): days in dates, `urldate` as "Accessed:", `language` as "(in Russian)", `translator`, `eid` as "Art. no.", `part`, series in parentheses after book titles, volume/editors/edition order in collections, "Standard" and "M.S. thesis" spelled out, and the entry types `online` (web page), `video`, `dataset`, and `software`.

### Fixed

- ACM and Markdown quick-start under LuaLaTeX: `selnolig` is loaded with the `english` option; without it (the class option is only passed by IEEEtran, llncs, and KOMA-Script) the package loaded no rules, so wrong ligatures such as "shelfful" were not suppressed.
- IEEE README: the font table stands after the benefits list instead of inside it (there it made the whole list loose), and names the real LuaLaTeX math font, TeX Gyre Termes Math.

## [2026.11.4]

### Added

- `IEEEtranN-doi.bst` carries its own version (3, 2026/11/03) next to the unchanged IEEEtranN.bst 1.14; the BibTeX banner and the first `.bbl` line name both, instead of reporting IEEEtranN.bst 1.14 only.
- The `Check` workflow verifies that "workflow" and "dwarflike" can be copied from the built PDF as plain words (no `fl`/`fi` ligature characters).
- Under LuaLaTeX, a `\usepackage{newtxtext}` added by hand stops the build with an error pointing to the fontspec setup, instead of silently switching to TeX Gyre Termes X without TeX ligatures (`` and '' as two single quotes).

### Fixed

- The generated LTeX+ and TeXtidote word lists are sorted like `make dictionaries` sorts them (case-insensitive), so the "Update files" bot and the "Dictionaries" workflow no longer rewrite them in turns (14 commits without a change in one PR).
- IEEE under LuaLaTeX: no more ``Font shape `TU/ptm/m/n' undefined`` warnings. IEEEtran selects Times before fontspec runs; the preamble now declares the `TU` shapes for `ptm` and `ppl`.
- Two-column papers (`ieee`, `acmart` with `sigconf`): the wide-table example is scaled to the column width (`\linewidth`), not to `\textwidth`, which let it run into the other column.
- `minted` listings use the same font size as `listings` ones (`\footnotesize`; `\small` in the `ustutt` dissertation) instead of the text size.

## [2026.11.3]

### Added

- `scientific-thesis` (ustutt) README: FAQ for theses at ISTE (cover keys `institute=istesqa` and the project types, free-text institute, generator call for Times and roman front matter). [scientific-thesis-template#70](https://github.com/latextemplates/scientific-thesis-template/issues/70)
- Theses: writing hints from the ISTE fork of the thesis template: how to document the literature search (search engines, keywords, inclusion criteria; JabRef for the papers), an explicit contribution paragraph, who benefits and lessons learned in the conclusion, and the Goal Question Metric approach and the case-study checklist of Runeson and Höst in the evaluation. [scientific-thesis-template#70](https://github.com/latextemplates/scientific-thesis-template/issues/70)
- README: FAQ on including an SVG file (one-time Inkscape conversion to PDF, the `svg` package and its constraints). [scientific-thesis-template#122](https://github.com/latextemplates/scientific-thesis-template/issues/122)
- Tables: example of a wide table scaled to the text width with [adjustbox](https://ctan.org/pkg/adjustbox) (`max width=\textwidth`, scales only if too wide), with a hint when to prefer `tabularx` or a landscape page instead. [scientific-thesis-template#80](https://github.com/latextemplates/scientific-thesis-template/issues/80)
- pdfLaTeX, `listings`: the `literate` table that maps UTF-8 characters in listings covers more characters (ñ, Ø, ý, ł, Czech, Polish, and Turkish letters, €, £, §, °, µ, …, dashes, and quotes); README FAQ on the error "Invalid UTF-8 byte sequence (`\lst@EC`)" and how to add a character. LuaLaTeX needs no table. [scientific-thesis-template#9](https://github.com/latextemplates/scientific-thesis-template/issues/9)
- [ChkTeX](https://ctan.org/pkg/chktex) lint: `make chktex` and the job `chktex` of the `Check` workflow check the main file and the chapters for typographic and syntax issues; `.chktexrc` turns off the four warnings that do not fit the template (listed there with the reason) and accepts a spaced en dash, so no `-n` options are needed. The generated files pass without warnings; code in the templates that trips a warning carries `% chktex <number>` at the end of the line, and the example texts were fixed (`\ldots`, `etc.\` with a space, `XML\@.`, `--`). [scientific-thesis-template#108](https://github.com/latextemplates/scientific-thesis-template/issues/108)
- LuaLaTeX: no line break after a one-letter word such as "a" or "I" (`\suppressonecharbreak` of [chickenize](https://ctan.org/pkg/chickenize)); pdfLaTeX is unaffected. [scientific-thesis-template#84](https://github.com/latextemplates/scientific-thesis-template/issues/84)
- Papers (`acmart`, `ieee`, `lncs`, with `--githubpublish`): `comparison/` renders the same text with the publisher's class as distributed and with the template; `comparison/build.sh` puts the first, a middle and the last page side by side, the `Check` workflow builds them, and the README shows the images.
- `Check` workflow (`--githubpublish`): the weekly run compares the built PDF with the one published on gh-pages page by page and uploads the differing pages as artifact `pdf-diff`, so changes from a TeX Live update are visible without an error.
- `scientific-thesis` (ustutt): the declaration at the end of the thesis is the file `affirmation.tex` (German: `affirmation-de.tex`) of the template instead of the fixed `\Versicherung` of the cover package, so its text can be adapted. [scientific-thesis-template#119](https://github.com/latextemplates/scientific-thesis-template/issues/119)
- `scientific-thesis` (ustutt) README: FAQ on why the title page says "Masterarbeit" in an English thesis and how to set the type as free text. [scientific-thesis-template#97](https://github.com/latextemplates/scientific-thesis-template/issues/97)
- The main file header and the PDF properties (custom entry `Template`, shown by `pdfinfo -custom` and in the document properties of viewers) name the template and the generator version the document is based on. [scientific-thesis-template#93](https://github.com/latextemplates/scientific-thesis-template/issues/93)
- README: FAQ on a precompiled preamble with pdfLaTeX (`mylatex`) and its caveats, with a link to the decision record on compilation speed; `*.fmt` is ignored by git.
- README (biblatex templates): FAQ on changing the citation style to APA, Chicago, IEEE, etc., pointing to the GADR with rendered examples. [scientific-thesis-template#151](https://github.com/latextemplates/scientific-thesis-template/issues/151)

### Changed

- Theses: all variants number the pages continuously with arabic numerals from the title page on, as ISO 7144 requires (the Hamburg and THU variants used roman numerals for the front matter). The new flag `--pagenumbering=roman` keeps roman numerals for the front matter. ADR-0027 and a GADR record the options. [scientific-thesis-template#69](https://github.com/latextemplates/scientific-thesis-template/issues/69)
- Theses: writing hints that are question lists or short notes (the self-check questions on the scientific argument, the notes on the evaluation setup) are set as `mindflow` notes, gray and separated from the text, so they are visible as hints and not as thesis text.
- The longtable example uses booktabs rules (`\toprule`, `\midrule`, `\bottomrule`) without vertical lines, like the other table examples.
- README FAQ "How do I find the cause of a LaTeX error?": `-halt-on-error`, how to read the `!` line, `make log` and `texfot`, and what to look for when there is no PDF although the log shows only warnings (missing font or encoding file). [scientific-thesis-template#134](https://github.com/latextemplates/scientific-thesis-template/issues/134)
- Thesis (English): the German summary (`Kurzfassung`) is an appendix instead of a section after the abstract, as the examination regulations of the University of Stuttgart require. [scientific-thesis-template#105](https://github.com/latextemplates/scientific-thesis-template/issues/105)
- `scientific-thesis`: the entries of the table of contents are set in the sans-serif font of the headings on all levels (KOMA-Script's `\DeclareTOCStyleEntries`); before, only the chapter entries were. README FAQ on changing the fonts of the table of contents. [scientific-thesis-template#150](https://github.com/latextemplates/scientific-thesis-template/issues/150)

### Fixed

- latexmk no longer runs LaTeX one more time only because biblatex flipped its rerun flags in `.run.xml` and `.aux`: the generated `.latexmkrc` ignores these lines (patterns by John Collins). A clean build of the thesis takes four LaTeX runs instead of five.
- Warnings in the log of a clean build: "Command `\@parboxrestore` has changed" (`lineno` loaded first), "Token not allowed in a PDF string" (the todo on abbreviations), `ifplatform` under pdfLaTeX, and the undefined italic shape of Inconsolata under LuaLaTeX are gone; the diagonal-cell table uses `\centering` instead of a `center` environment. [scientific-thesis-template#135](https://github.com/latextemplates/scientific-thesis-template/issues/135)
- LuaLaTeX: math and siunitx numbers are set in the math font matching the text font (TeX Gyre Termes Math for `scientific-thesis` and `ieee`, XCharter Math for `ustutt`); before, unicode-math fell back to Latin Modern Math, so numbers in text and in formulas or `\num` differed in design and weight. [scientific-thesis-template#36](https://github.com/latextemplates/scientific-thesis-template/issues/36)
- `rotating` is loaded before `tablefootnote`, so packages added by the user that need it (`ctable`, `sidewaystable`) no longer fail with "Package rotating loaded after tablefootnote"; a sideways `ctable` is placed correctly. [scientific-thesis-template#101](https://github.com/latextemplates/scientific-thesis-template/issues/101)
- Theses: the abbreviations example names the right file (`abbreviations.tex`) and command (`\newabbreviation`), links glossaries-extra, and explains that `\glsunset`/`\glsreset` act on the next `\gls`; README FAQ on it. [scientific-thesis-template#121](https://github.com/latextemplates/scientific-thesis-template/issues/121)
- `ieee`: the date "(2015/08/26)" no longer appears before the reference list; the banner comment that `IEEEtranN-doi.bst` writes into the `.bbl` was longer than BibTeX's line limit, so its second half was typeset.

## [2026.11.1]

### Added

- Thesis: each chapter compiles on its own via [subfiles](https://ctan.org/pkg/subfiles) (`latexmk "10 - introduction"` in `chapters-<lang>/`, with a `.latexmkrc` there); the main file includes the chapters with `\subfileinclude`, and the `Check` workflow builds the first chapter on its own and uploads its PDF. [uni-stuttgart-dissertation-template#11](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/11)
- Document version from git via [gitver](https://ctan.org/pkg/gitver): `\gitVer` and `\versionBox` (commit and build time) when compiling with `--shell-escape`; offered commented out in all templates (the Markdown quick start also with a footer line); the `ustutt` thesis is compiled with `--shell-escape` and shows it in the page header. [uni-stuttgart-dissertation-template#1](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/1)
- `ustutt` README: FAQ on an English thesis with the German title page and Kurzfassung (use `thesis-example-en.tex`, or `\selectlanguage{english}` before `\tableofcontents`). [uni-stuttgart-dissertation-template#20](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/20)

### Fixed

- `ustutt` with `--lang=de`: the document class receives `ngerman` instead of `english`, so packages that read the class options (e.g., selnolig) treat the thesis as German; with `--howtotext=false`, the word "american" no longer appears after the abstract.
- `ieee` with LuaLaTeX: the paper is typeset in Times, Helvetica and Courier ([TeX Gyre Termes](https://tug.org/FontCatalogue/texgyretermes/), [Heros](https://tug.org/FontCatalogue/texgyreheros/), [Cursor](https://tug.org/FontCatalogue/texgyrecursor/); [Pagella](https://tug.org/FontCatalogue/texgyrepagella/) for compsoc journals) as IEEEtran intends, instead of Latin Modern; fontspec had replaced the class's Type 1 fonts and no main font was set.
- `ustutt`: the chapter number box is as wide as the text, so chapter pages no longer produce an "Overfull \hbox" warning (and no longer stick into the margin on layouts narrower than 12.34 cm). [uni-stuttgart-dissertation-template#21](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/21)
- `ustutt`: the footer no longer shows "Inhaltsverzeichnis"/"Contents" or the previous chapter's last section on pages where no section of the current chapter has started yet. [uni-stuttgart-dissertation-template#16](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/16)

## [2026.10.30]

### Added

- Thesis: the citation example cites a master's and a doctoral thesis and explains the entry types for theses (`@MastersThesis`, `@Thesis` with `type`). [scientific-thesis-template#33](https://github.com/latextemplates/scientific-thesis-template/issues/33)
- Tables: `\tablefootnote` for footnotes inside floating tables ([tablefootnote](https://ctan.org/pkg/tablefootnote)), with an example. [scientific-thesis-template#91](https://github.com/latextemplates/scientific-thesis-template/issues/91)
- Thesis README: FAQ on section headings sticking out into the left margin. [scientific-thesis-template#91](https://github.com/latextemplates/scientific-thesis-template/issues/91)
- Smaller PDFs: when compiling with `--shell-escape`, [graphicscache](https://ctan.org/pkg/graphicscache) re-encodes every included image once (lossless, at most 300 dpi) and caches it in `graphicscache/`; without shell escape nothing changes. [generator-latex-template#609](https://github.com/latextemplates/generator-latex-template/issues/609)
- `--texlive=2025`: the Texlivefile no longer lists `ltmermaid` (in TeX Live from 2026 on), and the Mermaid example is skipped when the package is missing, so the generated template installs and compiles on TeX Live 2025 again.
- Edits and comments by several authors via [phfcc](https://ctan.org/pkg/phfcc): `\FA{added}`, `\FA*{removed}`, `\FA[comment]`, with the initials in the margin; one command per author, `\phfDisableCommentingCommands` for the final version. [generator-latex-template#143](https://github.com/latextemplates/generator-latex-template/issues/143)
- Thesis documents with `--todo=todonotes`: inline TODOs are set as a titled box.
- README: an "Advanced quick start" sets up the document as a git repository with the template as remote, so template updates can be merged later; the FAQ on synchronizing updates points to it.
- `lncs`: a commented-out block sets all footnotes of a page side by side in one paragraph to save space ([footmisc](https://ctan.org/pkg/footmisc) option `para`, LuaLaTeX only). [lncs-enhanced#20](https://github.com/latextemplates/lncs-enhanced/issues/20)
- LaTeX hints: how to polish a single paragraph with `\looseness` once the text is final. [lncs-enhanced#14](https://github.com/latextemplates/lncs-enhanced/issues/14)

### Changed

- The list of abbreviations (thesis documents) and the acronym list (`mwe`) are sorted by TeX itself (`\makenoidxglossaries`); no `makeglossaries` run is needed, so the list also appears when compiling without latexmk; `.latexmkrc` no longer calls `makeglossaries-lite`. [scientific-thesis-template#43](https://github.com/latextemplates/scientific-thesis-template/issues/43)

### Fixed

- German theses: the bibliography heading reads "Literaturverzeichnis", a cited master's thesis "Masterarbeit" (biblatex's default "Magisterarbeit"), and back references "zitiert auf S."; the German biblatex settings were never included. [scientific-thesis-template#57](https://github.com/latextemplates/scientific-thesis-template/issues/57)
- `lncs`: `\citet` with two authors reads "A und B" in German papers; `splncs04nat.bst` writes `\andname{}`, a babel caption registered with `\setlocalecaption`. [lncs-enhanced#18](https://github.com/latextemplates/lncs-enhanced/issues/18)
- `\textcomment`: the highlighted text breaks across lines with LuaLaTeX ([lua-ul](https://ctan.org/pkg/lua-ul)); pdfLaTeX keeps the unbreakable `\colorbox`. [lncs-enhanced#15](https://github.com/latextemplates/lncs-enhanced/issues/15)
- Thesis documents (`scientific-thesis`, `ustutt`, `mwe`): the space of a table caption is now between caption and table, not above the caption (KOMA-Script option `captions=tableheading`). [scientific-thesis-template#86](https://github.com/latextemplates/scientific-thesis-template/issues/86)
- Abbreviations example: the first use of `\glspl{rdbms}` reads "Relational Database Management Systems (RDBMS)" instead of "RDBMS (RDBMS)".

## [2026.10.26]

### Added

- LuaLaTeX: [linebreaker](https://ctan.org/pkg/linebreaker) sets a paragraph again with more tolerance when a line would run into the margin. [#92](https://github.com/latextemplates/generator-latex-template/issues/92)
- README: "Further information" links the often referenced questions on TeX.SE and Barbara Beeton's "What every LaTeX newbie should know". [#173](https://github.com/latextemplates/generator-latex-template/issues/173)
- Papers: the README FAQ explains how to clean the sources for arXiv with [arxiv-latex-cleaner](https://github.com/google-research/arxiv-latex-cleaner). [#342](https://github.com/latextemplates/generator-latex-template/issues/342)
- Progress bars below headings (`\progress{60}`, using [progressbar](https://ctan.org/pkg/progressbar)) show how far each chapter is written: enabled in theses, as commented-out lines in papers. [#359](https://github.com/latextemplates/generator-latex-template/issues/359)
- `scientific-thesis`: a commented-out line switches to serif headings (classic English book style).
- Theses load [fewerfloatpages](https://ctan.org/pkg/fewerfloatpages) to avoid underfull float pages. [#370](https://github.com/latextemplates/generator-latex-template/issues/370)
- `.devcontainer/devcontainer.json`: the templates can be opened in GitHub Codespaces (or VS Code Dev Containers) to work inside the TeX Live image, without any local installation. [#437](https://github.com/latextemplates/generator-latex-template/issues/437)
- Papers: the README's "Further information" links the LaTeX setup guide of the scientific-thesis-template, since a paper template can be a student's first contact with LaTeX.

### Changed

- LuaLaTeX: widows and orphans are removed by [lua-widow-control](https://ctan.org/pkg/lua-widow-control), which lengthens or shortens a paragraph by one line instead of leaving an empty line at the bottom of the page; pdfLaTeX keeps [nowidow](https://ctan.org/pkg/nowidow). [#92](https://github.com/latextemplates/generator-latex-template/issues/92)
- Long URLs may break after any character ([xurl](https://ctan.org/pkg/xurl)), so they no longer run into the margin. [#133](https://github.com/latextemplates/generator-latex-template/issues/133)
- `scientific-thesis`: the running header and the page number are typeset in a smaller font.
- Theses: `docs/latex-setup.md` recommends Docker and VS Code first (linking to the README) and lists TeXstudio as the last alternative.
- Theses: `docs/latex-setup.md` no longer mentions Ubuntu 16.04.
- The README and, for theses, `docs/latex-setup.md` recommend the JabRef beta version instead of the outdated 5.15.

### Removed

- The [spelling](https://ctan.org/pkg/spelling) package is no longer loaded: it was switched off, and its text export breaks words at ligatures. Spell checking stays with aspell, LTeX+, TeXtidote, and typos.

### Fixed

- latexmk no longer reruns LaTeX because the recorder file (`.fls`) changed, which could end in exit code 12 without any error in the log (seen with `pdfcomment` under LuaLaTeX): the generated `.latexmkrc` ignores the `.fls` that currfile's `realmainfile` option reads.

## [2026.10.19]

### Added

- IEEE: references show the DOI (`IEEEtranN-doi.bst`). [ieee-enhanced#18](https://github.com/latextemplates/ieee-enhanced/issues/18)
- Papers: a section written in plain Markdown (`content-markdown.md`, German: `content-markdown.de.md`; LuaLaTeX).
- Theses: a chapter written in plain Markdown (`chapters-<lang>/NN - markdown.md`; LuaLaTeX).
- Theses: optional `[PDF]` link to the cited paper from JabRef's `file` field.
- Theses: section "Threats to Validity" in the evaluation chapter of the writing hints.
- Theses: numbered research questions (`\defRQ`, referenced as "RQ1" by `\refRQ`) using [refenums](https://github.com/koppor/refenums) 2.0.0, included as `refenums.sty`.
- VS Code: [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint) recommended, configured by `.markdownlint.yml`.
- VS Code: LTeX+ knows the words of the aspell word lists (`.vscode/ltex.dictionary.<language>.txt`).
- `make dictionaries` merges the word lists of aspell, LTeX+, and TeXtidote.
- CI: after a push that changes a word list, the workflow `Dictionaries` runs `make dictionaries` and commits the merged word lists.
- CI: [typos](https://github.com/crate-ci/typos) checks the spelling, also in comments (configured in `.typos.toml`). The generator's own CI runs it, too.

### Changed

- IEEE: repeated author names are written out instead of a dash, as in the current [IEEE Reference Guide](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE_Reference_Guide.pdf).
- IEEE: citation ranges are written out (`[1], [2], [3]` instead of `[1]–[3]`), as the [IEEE Reference Guide](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE_Reference_Guide.pdf) (V 3.28.2025) now asks for.
- IEEE: references in the text as the [IEEE Editorial Style Manual](https://journals.ieeeauthorcenter.ieee.org/your-role-in-article-production/ieee-editorial-style-manual/) asks for: "Fig. 1" (also at the beginning of a sentence), "(1)" for equations ("Equation (1)" at the beginning of a sentence).
- IEEE: captions read "Fig. 1." (babel had changed them to "Figure 1.").
- IEEE: the example tables are tables (caption "TABLE I" above) instead of figures.
- Papers: the minted variant keeps the caption style of the document class (the `caption` package is no longer loaded).
- Examples: the caption of the cross-reference example table is above the table.
- minted: listing lines are labeled with `\label` and referenced with `\zcref` (or `\cref`) like everything else (`\labelline`, `\refline`, `\llabel`, and `\lref` removed).
- Theses: each chapter is a file in `chapters-en/` or `chapters-de/` (`NN - <name>.tex`, numbered in steps of 10), included by the main file.
- Theses: a short README.md in `chapters-en/` and `chapters-de/`.
- Theses: the parts of the writing hints (background, problem exposition, …, evaluation) are chapters.
- Theses (University of Hamburg, English): the title page shows "Thesis Title" as placeholder.
- Markdown example: "a whole chapter" (theses) or "a whole section" (papers) instead of "a longer part".
- CI and `make spellcheck`: aspell, textlint, and TeXtidote also check the Markdown files.
- CI and `make spellcheck`: aspell and TeXtidote run in the [Docker image by DANTE e.V.](https://hub.docker.com/r/danteev/texlive).
- The DANTE e.V. image is `2026-C`.
- README.md: FAQ on adding words (e.g., names of tools) to the spell checkers.
- README.md: how to run the `make` targets in Docker without a local `make`.
- README.md: link to the LaTeX snippets moved to the introduction.
- README.md: "Disabled features" is a subsection of "Benefits".
- README.md (also the German one) and `docs/latex-setup.md`: markdownlint findings fixed.

### Fixed

- Theses with `--crossref=cleveref`: the table of the used AI tools is formatted as latexindent formats it.
- Theses (English): algorithms are captioned "Algorithm" (instead of "Algorithmus").
- Typos fixed, mostly in comments; German comments in the English files translated.
- Generator: the name "Scientific Thesis" in the choice of the document class is spelled correctly.

## [2026.10.16]

### Added

- Theses show UML diagrams without further tools: [MetaUML](https://ctan.org/pkg/metauml) class and component diagrams (LuaLaTeX) and a [pgf-umlsd](https://ctan.org/pkg/pgf-umlsd) sequence diagram.
- `--uml=mermaid`: Mermaid diagrams via ltmermaid.
- README.md of published theses: how to generate an own copy with PlantUML or Mermaid.
- [TeXtidote](https://github.com/sylvainhalle/textidote) checks spelling, grammar, and style: configuration `.textidote`, `make spellcheck-textidote`, CI job `textidote` for English documents (annotations).
- VS Code: [JabRef 4 VSCode](https://marketplace.visualstudio.com/items?itemName=jabref.jabref-4-vscode) recommended.
- CI checks the documentation of this repository with markdownlint and textlint.
- Documentation: wording follows textlint (write-good, terminology); ADR 0003 states its chosen option.

### Changed

- The template repositories use minted in their main files; the variants using the listings package are named `*-basic-listings*`.
- The tikz-uml, PlantUML, and Mermaid examples show the same four diagrams (sequence, class relations, class visibility, components).
- The Docker question comes after the UML question; with PlantUML or Mermaid, it offers the DANTE e.V. image (default), which contains these tools.
- With `--docker=dante`, the README, the `Makefile`, and the VS Code settings use the DANTE e.V. image.
- The DANTE e.V. image is pinned to `2026-B` for TeX Live 2025 and 2026 (instead of `edge`).
- README.md: minted FAQs merged and moved up.
- `make spellcheck` runs all spell checkers.
- GitHub workflows of this repository: actions pinned to commit SHAs.
- README.md: talk and paper moved to "Resources".
- README.md: development hints moved to CONTRIBUTING.md, roadmap removed.

### Fixed

- The interactive generator offers TeX Live 2025 and 2026 (default), also for Overleaf.
- The PlantUML example no longer uses the undefined command `\lualatex`.
- The PlantUML example is skipped if PlantUML or `--shell-escape` is missing.
- Example texts: spelling and grammar fixed.
- `make spellcheck-aspell` (previously `make aspell`) works and uses the word list of the document language.
- `make showundef` reads the log file.
- Makefile: `.PHONY` lists all targets.

## [2026.10.15]

### Added

- The scientific thesis has a variant for the Technische Hochschule Ulm (`--thesisvariant=thu`).
- The table examples show colored rows and cells. [scientific-thesis-template#87](https://github.com/latextemplates/scientific-thesis-template/pull/87)
- `make log` shows the relevant messages of the LaTeX log (texlogsieve).
- Paper templates contain a commented example for a self-archiving version (`authorarchive` for IEEE and LNCS, class option `authorversion` for ACM).

### Changed

- The Universität Hamburg variant ships its logo as vector graphic (`figures/uhh-logo.pdf`).
- The scientific thesis is laid out single-sided (`twoside=false`, `open=any`); the header shows the chapter on the left and the section on the right.
- The `mwe` (Markdown quick-start) document is laid out single-sided.
- `make format` indents all main files, not only `MASTER_TEX`.
- The VS Code settings (`vscode.settings.json` and the README hints) provide a dark-mode-respective color (`#121314` instead of `#cccccc`), based on the [Dark 2026 `editor.background` from VS Code default theme](https://github.com/microsoft/vscode/blob/1.141.2/extensions/theme-defaults/themes/2026-dark.json#L108).
- Recommend the `james-yu.latex-workshop` VS Code extension, replacing `manhen.latex-workshop-2` since it is unmaintained and has been removed from the stores.
- The generated `dependabot.yml` groups all GitHub Actions updates into one weekly PR.
- The generated `check.yml` pins all GitHub Actions to commit SHAs.
- README.md: sections reordered.
- README.md: the Overleaf hint names the TeX Live version of the template.
- README.md: passages in another language are an FAQ.
- README.md: compilation hints consolidated in "LaTeX compilation".
- The generated `.latexmkrc` replaces `_latexmkrc` (also with `--overleaf`).
- The generated `Makefile` runs the LaTeX tools in the Docker image (`make LOCAL=1` runs them locally).
- The generated `vscode.settings.json` contains the Docker settings of LaTeX Workshop and does not build on save.
- README.md: links the decision records of the generator.
- The decision records of the scientific-thesis-template moved to `docs/decisions`.
- README.md: "Usage with docker" merged into "Docker-based (recommended)".
- Embedding the `.bib` file into the PDF is opt-in.
- minted (TeX Live 2025 and later) compiles without `--shell-escape`.

### Fixed

- The list of abbreviations is generated when building with `latexmk`.
- The `.markdown.in` file written by the [markdown](https://ctan.org/pkg/markdown) package is ignored by git and removed by `latexmk -c`.
- The generated `.dockerignore` and README's "Directories" section reference `figures/` (instead of `graphics/`) matching `.gitignore`.
- The VS Code settings (`vscode.settings.json` and the README hints) use `latex-workshop.view.pdf.color.light.backgroundColor` and `latex-workshop.view.pdf.color.dark.backgroundColor` instead of the deprecated `latex-workshop.view.pdf.backgroundColor`, which LaTeX Workshop no longer applies (see [James-Yu/LaTeX-Workshop#3316](https://github.com/James-Yu/LaTeX-Workshop/pull/3316)).
- README.md: the download links of the IEEE and LNCS templates point to the current repositories.
- textlint ignores expl3 function names, Markdown reference IDs, and the name of the markdown package.
- German documents load only `autotype` (not additionally `selnolig`) for correct ligatures.
- `make view` opens the PDF on Linux and macOS.
- German documents configure `autotype` with `ligatures=selective` instead of the outdated `ligbreak`.
- TeX Gyre Heros (the sans-serif font with `--font=times`) is available in bold.
- `kvoptions-patch` is loaded only up to TeX Live 2025; LaTeX 2026-06-01 aborts loading it.
- README.md: the self-archiving FAQ appears in all paper templates; ACM uses `authorversion` instead of `authorarchive`.
- `vscode.settings.json`: the recipes run `lualatex` (resp. `pdflatex`) with `biber` or `bibtex`, and `--shell-escape` where needed.
- README.md: the scientific thesis examples are labeled "with minted" (they contain no PlantUML).

## [2026.10.13]

### Added

- The LaTeX hints show how to write text in Markdown using the [markdown](https://ctan.org/pkg/markdown) package (emphasis, lists, a table with caption and label, a citation, a footnote, and references). This eases the start for LaTeX newcomers. The example is shown under LuaLaTeX only, because the package needs `--shell-escape` under pdfLaTeX; a pdfLaTeX build prints a hint instead. The markdown package's cache directory (`_markdown_*/`) is ignored by git.
- Markdown's own reference syntax `<#id>` typesets the type name and the number ("Table 1") via `\zcref` (or `\cref` with `--crossref=cleveref`) instead of the bare number. This applies to the Markdown example and to the `mwe` quick start, whose manuscript now uses `<#id>` instead of raw `\zcref`.
- The header of the main file states in which lines `\begin{document}` and the first heading are, so the content is found without scrolling through the long preamble.

### Changed

- The how-to text of the theses references sections via `\Zcref`/`\zcref` (or `\Cref`/`\cref` with `--crossref=cleveref`) instead of a hardcoded `Section~\ref`.
- The README's tool hints distinguish a Docker-based setup (recommended) from a traditional installation: the [TeX Live image by the Island of TeX](https://gitlab.com/islandoftex/images/texlive) works the same on Windows, macOS, and Linux and makes `minted` work without a separate Python setup. The theses' `docs/latex-setup.md` is structured the same way, and the VS Code hints show how LaTeX Workshop compiles in the container.
- The README uses the TeX Live image of the Island of TeX directly, with the tag matching the template's TeX Live version (also in the VS Code setting `latex-workshop.docker.image.latex`), instead of an own image `ltg` built from the generated `Dockerfile`. Building an own image remains an option for adding tools. The commands to compile in the container are copy-and-paste ready for Windows (PowerShell and Command Prompt), Linux, and macOS.

## [2026.10.8]

### Added

- Theses show a listing spanning multiple pages (`listings` and `minted`), demonstrating that only non-floating listings can break across pages. [scientific-thesis-template#96](https://github.com/latextemplates/scientific-thesis-template/issues/96)

### Changed

- The example and paper-structure texts avoid words that textlint's `write-good` rule flags (`Finally`, `rarely`, `a few`, `just`, `several`), so a fresh paper has no textlint annotations. A sentence-initial `Finally,` is allowed in `.textlintrc.json`, because it marks a sequence rather than weakening a statement.
- The writing hints of the theses (the abstract guide and the chapter-structure hints) avoid the words `write-good` flags (`usually`, `various`, `likely`, `quickly`, …), so a fresh thesis has no textlint annotations either.

### Fixed

- In two-column documents (IEEE, ACM `sigconf`/`sigplan`/`acmtog`), the "Corresponding LaTeX code" boxes of the examples break across columns and pages. An unbreakable box overflowed into the floats or the bottom margin when the floats of a page left the narrow columns too little room, which overlapped the sub-figure examples in the IEEE `minted` variant.
- IEEE: the sub-figure examples place their `figure*` at the top of the page (`[!t]`, as in IEEEtran's `bare_conf.tex`) instead of the bottom (`[!b]`). With `[!b]`, `stfloats` placed both figures at the bottom of a page whose top already held the 16x9 figure, leaving the columns almost no room for text.
- IEEE: the two columns of the last page are balanced by the [flushend](https://ctan.org/pkg/flushend) package, also when the text ends in the first column. The `balance` package was loaded but never used, and a `\balance` added by hand failed with "You have called `\balance` in second column" whenever the text reached the second column; `pbalance` does not work together with `stfloats`. [ieee-enhanced#24](https://github.com/latextemplates/ieee-enhanced/issues/24)
- IEEE, ACM: the code listing of the diagonal-table example (`diagbox`) no longer runs out of the column. The table has a short first cell now; before, latexindent's column alignment put 71 spaces of padding in front of `& foo & bar`, and minted repeated them on every wrapped line of the listing.
- ACM: the paragraph and hyphenation examples no longer run out of the column. The link to Andrew Stacey's *Document Revision System* is a clickable title with the URL in a footnote (a line holding only a URL cannot stretch, so TeX let it stick out), and the `\verb` snippets are short (`\allowbreak{}`, `"=`), because verbatim text cannot break.

## [2026.10.1]

### Added

- Theses (`scientific-thesis`, `ustutt`) have an appendix "Use of AI Tools" with the example table from the [layout requirements of the CS department of the University of Stuttgart](https://www.f05.uni-stuttgart.de/informatik/dokumente/Formulare/Formvorgaben-Abschlussarbeiten_en.pdf), as required by its new declaration. [scientific-thesis-template#191](https://github.com/latextemplates/scientific-thesis-template/issues/191)

### Changed

- The generated `latexmkrc` is organized in sections and lists commented-out alternatives for continuous preview (`-pvc`), the job name, and the PDF viewer (e.g., evince). [#141](https://github.com/latextemplates/scientific-thesis-template/issues/141)

### Fixed

- `latexmk -pv` opens the PDF on Linux and macOS: the SumatraPDF viewer is only configured on Windows.
- German `scientific-thesis` documents use the German title page and declaration (they used the English ones).

## [2026.9.28]

### Added

- IEEE: a commented-out `\pagestyle{plain}` after `\maketitle` for page numbers in submissions, reviews, and non-IEEE use; the IEEE camera-ready version stays without page numbers.
- IEEE: the README explains how to use the template for a term paper at Technische Hochschule Ulm (THU).
- The figure examples show how to include a JPEG photo (`figures/ulm-minster.jpg`, CC0 from Wikimedia Commons).
- Papers: the "Related Work" section points to [ScienceOS](https://www.scienceos.ai/) (EU-hosted) for searching related work and to writing hints in [Student Thesis Projects](https://vdf.ch/product/student-thesis-projects-en.html) and [Writing for Computer Science](https://doi.org/10.1007/978-1-4471-6639-9). Each title is a clickable link, and its URL is also given in a footnote.

### Fixed

- With `listings`, long code lines without spaces (e.g., `\includegraphics[width=.4\linewidth]{example-image-a}`) in the "Corresponding LaTeX code" boxes are now wrapped instead of running out of the box.
- Fixed typos in the example and writing-hint texts ("been solved", "Three", "Parameter", "gleitende", "Absätze").

## [2026.9.23]

### Added

- New `--crossref` CLI flag: `zref-clever` (default) or `cleveref` (the previous behavior).
- The generated `check.yml` of the LaTeX templates has a report-only `textlint` job ([write-good](https://github.com/btford/write-good) and terminology rules) that annotates weakening words in the English `.tex` files ("only" is allowed); the configuration is in `.textlintrc.json`. The example and writing-hint texts were revised accordingly.
- Theses (`scientific-thesis`, `ustutt`) come with a hand-in checklist (`docs/thesis-checklist.md`), and their README and writing hints recommend the open-access book [Student Thesis Projects](https://vdf.ch/product/student-thesis-projects-en.html). The writing hints now also explain how to serve both readers who read from beginning to end and readers who open the thesis anywhere.

### Changed

- Cross-references now use [zref-clever](https://ctan.org/pkg/zref-clever) (`\zcref`, and `\Zcref` at the start of a sentence, a template-defined short form of `\zcref[S]`) instead of [cleveref](https://ctan.org/pkg/cleveref), because zref-clever works with tagged (accessible) PDFs and cleveref does not fully. Theses use [zref-vario](https://ctan.org/pkg/zref-vario) (`\zvref`) for page-aware references. Type names follow the document language, so the German `\crefname` block is gone.

## [2026.7.29]

### Added

- Added a minimal Markdown quick start, selectable as the `mwe` document class (write content in Markdown, compile with LuaLaTeX + biber). See the README for details.
- The Markdown quick start demonstrates acronyms via the `glossaries` package: define once in the wrapper `.tex`, and the `markdown` package recognizes them automatically in the running Markdown text (`witiko/glossaries` theme); explicit `[X]{.acronym}` markup works too. [markdown-latex-quickstart#4](https://github.com/latextemplates/markdown-latex-quickstart/issues/4)
- Generated documents (`scientific-thesis`, `ustutt`, `acmart`, `ieee`, and `lncs`) now embed the `.bib` file into the generated PDF (via the `embedfile` package), so readers can extract the bibliography data, e.g., with JabRef. The paper READMEs got a "Final submission" section explaining how to remove the attachment if a publisher's submission check rejects it.
- `lncs` now really supports `--bibtextool=biblatex`: the document uses the [biblatex-lncs](https://ctan.org/pkg/biblatex-lncs) style (numeric, `splncs04` look) with biber instead of natbib + `splncs04nat`. Previously the choice existed but had no effect. [lncs-enhanced#3](https://github.com/latextemplates/lncs-enhanced/issues/3)
- Papers carry an opt-in boolean for rectangular ("block") paragraphs directly in the preamble: uncomment `\rectangularparagraphstrue` to stretch every paragraph's last line to the full column width (`\parfillskip=0pt`). Off by default — the comment explains that good results need copy fitting.
- Papers (`acmart`, `ieee`, `lncs`) avoid a lone short word as a paragraph's last line: `impnattypo` (v1.8) with only its `lastparline` feature, loaded under LuaTeX only — there it vetoes the offending line break per paragraph instead of stretching `\parfillskip` globally (the side effect that got the package reverted in 2018). pdfTeX builds are untouched. [lncs-enhanced#16](https://github.com/latextemplates/lncs-enhanced/issues/16)
- The LNCS example content now demonstrates the class's theorem-like environments (`definition`, `proposition`, `lemma`, `theorem`, `proof`, `corollary`, `example`) with a displayed, referenced equation — covering what the retired upstream `llncs.dem` demonstration showed, so the template's example is a superset of it. [lncs-enhanced#29](https://github.com/latextemplates/lncs-enhanced/issues/29)
- Soft-wrapped `listings` code lines are now marked with a gray hook arrow (↪) at the start of each continuation line, so wrapped lines are distinguishable from real line breaks. The arrow is kept out of copied/extracted text via `accsupp` (`ActualText`). Applies to the non-minted `listings` variants. [Source](https://tex.stackexchange.com/a/649475/9075)
- New global `--authoryear` CLI flag for author-year citations: `lncs` switches to biblatex with the `authoryear` style (llncs's `citeauthoryear` needs Springer `.bst` files not in TeX Live), `acmart` uses `\citestyle{acmauthoryear}`, and the theses switch their biblatex style from `alphabetic` to `authoryear`. Ignored for `ieee` (IEEE mandates numeric citations); the `mwe` quick start is author-year already. [lncs-enhanced#23](https://github.com/latextemplates/lncs-enhanced/issues/23)

### Changed

- The paper READMEs (`acmart`, `ieee`, `lncs`) now show the "Examples" section with the rendered PDF links right below the title, before "Usage", so readers see the output first. `acmart` gained an "Examples" section (it publishes example PDFs but previously listed none).
- Every generated README now links the [latex-snippets site](https://latextemplates.github.io/latex-snippets/) near the top, so readers can inspect the source snippets the template is assembled from.
- The LNCS and IEEE README Overleaf note now states the template is based on TeX Live 2025 (was 2024) and only shows for TeX Live 2026+ generations, because Overleaf now provides TeX Live 2025 (and the generator no longer tests 2024).

### Fixed

- Generated papers now start with `\ifdefined\pdfoutput\pdfoutput=1\fi`, so arXiv processes them with `pdflatex` instead of falling back to DVI-producing `latex`, which failed with errors such as `! I can't find file 'clmr28t10+20'`. The README's "Final submission" section explains the line. [lncs-enhanced#44](https://github.com/latextemplates/lncs-enhanced/issues/44)
- The LNCS README no longer links the never-generated `llncs-dem.pdf`/`llncs-doc.pdf`: the documentation link now points to the CTAN-hosted `llncsdoc.pdf`, and the retired `llncs.dem` demonstration is replaced by a pointer to `samplepaper.tex` in Springer's proceedings-templates zip. [lncs-enhanced#29](https://github.com/latextemplates/lncs-enhanced/issues/29)

## [2026.6.30]

### Added

- The generated README now has a FAQ entry explaining how to render the `tikz-uml` UML example on Overleaf: because Overleaf does not fetch the git submodule that provides the package, upload `tikz-uml.sty` into the project. Shown only when `uml=tikz-uml`.

### Fixed

- English `\initialism` (used by `\OMG`, `\BPEL`, `\BPMN`, `\UML`) now works: the `lccaps` package providing `\textlcc` is loaded and bundled via `Texlivefile`. Previously `\textlcc` was undefined whenever those macros were used. An example in the "Other Features" hints section now demonstrates `\initialism`. [#328](https://github.com/latextemplates/generator-latex-template/issues/328)
- German spell-checking: the generated `.aspell.de.pws` personal dictionary is now tagged with language `de` (was `en`), so `aspell -l de_DE` no longer aborts with "Expected language de but got en". [#369](https://github.com/latextemplates/generator-latex-template/issues/369)

## [2026.6.26]

### Added

- Restored example sections that the reworked "LaTeX Hints" chapter had dropped: Formulas and Equations, Figures with `tikz`, Plots with `pgfplots`, and Tables spanning multiple pages (`longtable`). The packages are pulled in only when examples are enabled.
- Added a UML diagram example, selectable for theses via a new `uml` option (`none` (default), `tikz-uml`, or `PlantUML`), analogous to the TODO-package choice. The chosen example is wrapped in `\IfFileExists` guards so a plain generation still compiles (the demo is skipped with a note), and the README explains how to enable it (`tikz-uml` via git submodule + `TEXINPUTS`; PlantUML via Lua​LaTeX + `--shell-escape` + a PlantUML install).
- Added a German abstract (`Kurzfassung`) section to the English scientific-thesis output, for German courses of study that require both abstracts. [scientific-thesis-template#158](https://github.com/latextemplates/scientific-thesis-template/pull/158)
- Added instructions for using VSCode with the LaTeX Workshop extension to the LaTeX setup documentation. [scientific-thesis-template#152](https://github.com/latextemplates/scientific-thesis-template/pull/152)

### Changed

- Bumped `actions/checkout` from v6 to v7 in the generated `check.yml` (and the on-demand `generate-workflows.py` matrix).
- The UML example's prerequisites are derived from the `uml` choice: with `uml=tikz-uml` the generated `check.yml` checks out submodules recursively and `latexmkrc` adds the `tikz-uml` submodule directory to `TEXINPUTS`; with `uml=plantuml` the workflow installs PlantUML and `--shell-escape` is enabled (`requiresShellEscape` now derives from `listings == "minted" || uml == "plantuml"` instead of the blanket `isThesis`).
- Restored typesetting tweaks from the legacy `config.tex` that were missing from the generated output: widow/orphan control (`nowidow` + `\displaywidowpenalty`), top-alignment of floats on float-only pages (`\@fptop`/`\@fpbot`), extra table row height (`\extrarowheight`), and — for German documents — a larger `\emergencystretch` to reduce hyphenation.

### Fixed

- Restored grammar and spelling improvements in the generated thesis files that a regeneration had overwritten (for example "two-sided printing", "Troubleshooting", and "language of the current document"). [scientific-thesis-template#154](https://github.com/latextemplates/scientific-thesis-template/pull/154), [#510](https://github.com/latextemplates/generator-latex-template/issues/510)
- The longtable example is now skipped in two-column layouts (IEEE, and the ACM `sigconf`/`sigplan`/`acmtog` formats), where `longtable` cannot be used ("longtable not in 1-column mode") — it had broken the ACM and IEEE paper builds.
- The generated `check.yml` spell-check now picks the aspell dictionary per file by its language suffix, so the German paper variants (`paper-de*.tex`) are checked against German instead of English (previously hundreds of false positives).
- Added the example package names introduced by the restored examples (`pgfplots`, `tikz`, `longtable`, `gnuplot`, `compat`, `programmatically`) to the English aspell dictionary (`.aspell.en.pws`) so the paper spell-check passes.

## [2026.6.14]

### Changed

- Fixed the indentation in the generated `.tex` files (TeXLive 2026)

## [2026.6.13]

### Added

- Added support for TeXLive 2026.

### Changed

- Use a full example author name on the scientific-thesis title page (`Bernhard Diener` instead of the abbreviated `Lars K.`).
- Disabled the `spell-check` CI job in the generated `check.yml` for the scientific-thesis template (the example content trips too many aspell false positives to maintain).
- Updated npm dependencies: `chalk` 4 → 5, `yeoman-generator` 8.1 → 8.2, and `prettier` to 3.8.4.
- Migrated ESLint to flat config (`eslint.config.js`) for ESLint 10 and revived the test suite on Node's built-in test runner (`node --test`, replacing Jest), run via `npm test` and in CI.
- Added a generator test that runs the generator across all switch combinations and asserts it produces output: a fast pairwise subset in `npm test`, and the full matrix via `npm run test:all`. The combination matrix lives in a single shared module (`__tests__/matrix.js`).
- Removed the committed per-variant LaTeX/MiKTeX CI matrix (the generated `check-*.yml`); variant coverage is now the generation check in `npm test`, with `check-make.yml` as the LaTeX smoke build. The matrix can still be regenerated from `.github/generate-workflows.py`.

### Fixed

- The title page of the scientific thesis template shows English terms. [#174](https://github.com/latextemplates/scientific-thesis-template/pull/174)
- Added `aliascnt` to the LNCS `Texlivefile` for TeX Live 2026+, where `llncs.cls` requires it as a separate package (it is not packaged separately on TeX Live 2025).

## [2025.12.10]

### Added

- Added biblatex example

### Changed

- The configuration file for latexmk is now named `.latexmkrc` instead of `latexmkrc`

## [2025.10.25]

### Added

- Added initial support for University of Hamburg

## [2025.10.20]

### Fixed

- Fixed "Inconsolata" on MiKTeX/Windows
- Use `zauguin/install-texlive@v4` also in "pdf" task of `check.yml`

### Added

- Added `.github/dependabot.yml` for updating the actions in the workflow using dependabot.

## [2025.4.11]

### Added

- Added support to use `lualatex-dev`.
- Added more words to personal aspell dictionary.
- Added `.aspell.de.pws` for German documents.
- Added support for TeXLive 2025.

### Fixed

- Fixed utf-8 marking in generated `.aspell-en.pws`.
- Fixed generation of `-shell-escape`.

## Removed

- Removed support for TeXLive 2023.
- Removed double `\usepackage{selnolig}`.

## Changed

- Always use `awalsh128/cache-apt-pkgs-action@latest` in `check.yml`

## [2025.3.4]

### Changed

- Updated [zauguin/install-texlive](https://github.com/zauguin/install-texlive) to `v4`.
- Change output PDF check workflow name to "pdf (latexmk paper)".
- Updated `cache-apt-pkgs-action` to use the `latest` version.
- `.fls` is now also updated as test result (refs [texlogsieve#14](https://gitlab.com/lago/texlogsieve/-/issues/14#note_2342385986)).

## [2025.2.14]

### Removed

- Removed `minim-math`, since the `.sty` file seems to be missing on both MiKTeX and TeX Live.

## [2025.2.12]

### Changed

- Switched from [unicode-math](https://www.ctan.org/pkg/unicode-math) to [minim-math](https://www.ctan.org/pkg/minim-math) (when not on overleaf or TeXLive < 2024 or ACM) [#348](https://github.com/latextemplates/generator-latex-template/issues/348)

### Fixed

- `pdflatex` run works again if both lualatex and pdflatex are used.

## [2025.1.31]

### Fixed

- Fixed magic comment `!BIB program` for biblatex.
- Database mode for JabRef is now biblatex (in case of biblatex is chosen).
- (ustutt) Fixed path to `cover.tex` in `README.md`.

### Added

- Added `commands.tex` to collects all LaTeX macros / commands for a better overview on available (custom) LaTeX commands.
- (ustutt) Added LaTeX installation hints

### Changed

- Refined `README.md`

## [2025.1.24]

### Added

- Added [TeXcount](https://app.uio.no/ifi/texcount/index.html) to GitHub workflow.
- GitHub workflow job summary for `latexmk` generated using [texlogsieve](https://ctan.org/pkg/texlogsieve).

### Changed

- Links in `README.md` to example `.tex` files are now relative.

### Fixed

- "Check make" workflow works again.

## [2025.1.23]

### Added

- Full support to generate University of Stuttgart PhD Thesis template (in English and German)

### Changed

- Updated `.gitignore` and `.dockerignore`

## [2025.1.20]

### Added

- Added `.aspell.en.pws` and `.aspell.conf` to ignore some LaTeX commands at aspell.
- Added `latexindent` to GitHub actions (`check.yml`).
- Added support for [spelling](https://www.ctan.org/pkg/spelling) package (which highlights bad spellings in red - if `.spell.bad` containing misspelled words exists)

### Fixed

- Fixed tag for iot Docker image.

### Changed

- Refined `Makefile`

## [2025.1.14]

### Added

- Added support for TeXLive 2024.
- Added `both` as option, which includes `\ifluatex` to switch between LuaLaTeX and pdflatex.
- Added [hyphenex](https://ctan.org/pkg/hyphenex) to enable more correct English hyphenation.
- Added [autotype](https://ctan.org/pkg/autotype) to enable automatic language-specific typography for German documents. [#223](https://github.com/latextemplates/generator-latex-template/issues/223)
- Added [selnolig](https://ctan.org/pkg/selnolig) to enable automatic language-specific typography for English documents. [#223](https://github.com/latextemplates/generator-latex-template/issues/223)
- Added support for [`todonotes`](https://ctan.org/pkg/todonotes).
- Added many examples and LaTeX configurations from [University of Stuttgart PhD Thesis Template](https://github.com/latextemplates/uni-stuttgart-dissertation-template).
- Added hint on copying `_latexmkrc` to `latexmkrc` to avoid issues that `latexmk` calls `latex` instead of `pdflatex`.

### Changed

- Switched from [pbalance](https://ctan.org/pkg/pbalance) back to [balance](https://ctan.org/pkg/balance) package, because `pbalance` sometimes lead to an endless loop.
- Implementation: No `default` branches any more for `switch`es on `documentclass`
- Dropped support for TeXLive 2022 and 2023.
- `Texlivefile` is now always generated.
- Updated to [yeoman-generator v5.1.0](https://github.com/yeoman/yo/releases/tag/v5.1.0)
- Updated reitzig image to 2024.11
- Use full image of [iot's docker image](https://gitlab.com/islandoftex/images/texlive#tex-live-docker-image).
- Generated GitHub workflow is now using [GitHub action install-texlive](https://github.com/zauguin/install-texlive) instead of Docker-based build.

### Fixed

- `.github/workflows/check.yml` now works for Island of TeX docker image, too.
- There is no space within `e.g.` and `i.e.` (Commands `\eg` and `\ie`).
- `.gitignore` now contains correct PDF ignore for `paper.pdf`.
- Fixed installation of pygments in reitzig Docker image.

### Removed

- `texlogsieve` is not filtering the outputs of `latexmk` anymore.
- Removed support for TeXLive 2022 and TeXLive 2023.
- Removed support for LNCS older than January 2022. See [tex.sx](https://tex.stackexchange.com/a/630060/9075) for details.

## [0.8.0] – 2023-07-24

### Added

- Added support for German on LNCS and IEEE.
- Added support for TeXLive 2023.
- Added support for [Island of TeX's Docker image](https://gitlab.com/islandoftex/images/texlive#tex-live-docker-image).

### Changed

- Modern loading of German hyphenation patterns. Source: [babel-german#6](https://github.com/jspitz/babel-german/issues/6)
- Switched from [pbalance](https://ctan.org/pkg/pbalance) back to [balance](https://ctan.org/pkg/balance) package, because `pbalance` sometimes lead to an endless loop
- `--language=x` is now `--lang=x`
- `ieee_variant` changed to `ieeevariant`
- `acm_...` changed to `acm...`
- `tweak_outerquote` changed to `tweakouterquote`

### Fixed

- Various LaTeX fixes to get compilation running on TeXLive 2023

## [0.7.0] – 2022-06-06

### Added

- Support for setting paper size for all outputs
- Magic comment for [LTeX](https://github.com/valentjn/vscode-ltex#ltex-extension-for-vs-code-grammarspell-checker-using-languagetool-with-support-for-latex-markdown-and-others) (because of [vscode-ltex#632](https://github.com/valentjn/vscode-ltex/issues/632))

### Changed

- Refined description of usage of [llncsconf](https://ctan.org/pkg/llncsconf) package.
- Always rely on [cleveref](https://ctan.org/pkg/cleveref). See [ADR-0003](docs/decisions/0003-use-cleveref.md).

### Fixed

- Fixed line break in introduction
- License statement in `package.json`

## [0.6.0] – 2022-06-03

### Added

- Added generations of GitHub actions
- Switch for `overleaf`. If set, `_latexmkrc` is generated instead of `latexmkrc`. [lncs-enahnced#40](https://github.com/latextemplates/lncs-enhanced/issues/40)

### Changed

- Update `splncsnat` to [splncs04nat](https://github.com/tpavlic/splncs04nat). [lncs-enahnced#35](https://github.com/latextemplates/lncs-enhanced/issues/35)

### Fixed

- Fixed reference to examples in IEEE template
- Fixed run for TeXLive 2021
- Correct `\keywords{}` syntax for LCNS. [lncs-enahnced#39](https://github.com/latextemplates/lncs-enhanced/issues/39)

## [0.5.0] – 2022-02-28

### Fixed

- Examples now also work on overleaf. `\currfile` now correctly returns `main.tex`/`paper.tex` instead of `output.tex`.
  Implementation: Added parameter `realmainfile` to package [currfile](https://ctan.org/pkg/currfile)

### Added

- Included more elements from the "original" scientific-thesis template.
- Added LaTeX package [hyphenex](https://ctan.org/pkg/hyphenex) to ensure that English words are correctly hyphenated.

## [0.4.0] – 2022-02-03

### Added

- Refined support for ACM by adding `acm_format` and `acm_review`
- Added support for generating a `Dockerfile` (`--docker=reitzig` or `--docker=dante`)
- Added support for log filtering using [texlogsieve](https://ctan.org/pkg/texlogsieve) [#87](https://github.com/latextemplates/generator-latex-template/issues/87)

### Fixed

- Filename of ACM articles is `paper.tex` (and not `main.tex`)

### Changed

- LNCS is now based on the official CTAN package [llncs](https://ctan.org/pkg/llncs)

### Removed

- Drop support for TeXLive 2019 and 2020, because TeXLive 2021 is supported by Overleaf

## [0.3.0] – 2021-09-16

### Added

- Added initial support for [ACM](https://ctan.org/pkg/acmart)
- Added initial support for [mindflow](https://www.ctan.org/pkg/mindflow) (when TeXLive >= 2021 is used)

### Fixed

- Sections "Introduction" and "Related Work" are sections in IEEE when not using "howtotext". Fixes [#70](https://github.com/latextemplates/generator-latex-template/issues/70)
- Fixed support for TeXLive 2019

### Changed

- Changed from `\columnwidth` to `\linewidth`, which is more readable for `.tex` authors.
  Hint by <https://tex.stackexchange.com/a/17085/9075>.

## [0.2.0] – 2021-08-23

### Added

- Add option `howtotext` which includes the text of @dfahland's [LaTeX template for Bachelor and Master theses at Eindhoven University of Technology](https://github.com/dfahland/Master-or-Bachelor-thesis-Template-Eindhoven-University-of-Technology)
- Added support for [Springer's LNCS](https://www.springer.com/computer/lncs)
- Added support for [IEEE](https://www.ieee.org/conferences/publishing/templates.html)
- Added support for passing options through the command line
- Added special condition for TeXLive 2021 (which offers more packages)
- Added number example for [situnitx](https://ctan.org/pkg/siunitx)
- Added switch `--githubpublish` to enable generating `README.md` for repositories hosted at <https://github.com/latextemplates>.
- Added support for [minted](https://ctan.org/pkg/minted)
- `.editorconfig` is now generated
- For development, `launch.json` is added
- Added initial [subfig](https://www.ctan.org/pkg/subfig) configuration

### Changed

- Changed filename pattern to `.preamble.en.tex`, meaning: first comes the category, then the language, then the real file extension.
- Changed from MIT+CC0 licenses to 0BSD. See [benbalter/talks#15](https://github.com/benbalter/talks/issues/15#issuecomment-866607666) for the reasoning regarding templates.
- When generating a conference paper, the main file name is `paper.tex` and the bibliography is named `paper.bib`. The defaults are `main.tex` and `bibliography.bib`.
- Changed from `\textwidth` to `\columnwidth`, which works same in one-column documents, but produces intended results in two-column documents.

### Fixed

- siunitx: `Error: Key 'siunitx/group-four-digits' accepts only a fixed set of choices.`
- Development: Fixed GitHub actions to really cover German as check

## [0.1.2] – 2020-04-29

### Changed

- Renamed `.gitignore` to `dot.gignore` to enable uploading at npm publish

## [0.1.1] – 2020-04-29

### Added

- Add support for configuring font

## [0.1.0] – 2019-10-20

First release of Markdown Architectural Decision Records.

[Unreleased]: https://github.com/latextemplates/generator-latex-template/compare/2026.12.3...main
[2026.12.3]: https://github.com/latextemplates/generator-latex-template/compare/2026.11.20...2026.12.3
[2026.11.20]: https://github.com/latextemplates/generator-latex-template/compare/2026.11.12...2026.11.20
[2026.11.12]: https://github.com/latextemplates/generator-latex-template/compare/2026.11.9...2026.11.12
[2026.11.9]: https://github.com/latextemplates/generator-latex-template/compare/2026.11.4...2026.11.9
[2026.11.4]: https://github.com/latextemplates/generator-latex-template/compare/2026.11.3...2026.11.4
[2026.11.3]: https://github.com/latextemplates/generator-latex-template/compare/2026.11.1...2026.11.3
[2026.11.1]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.30...2026.11.1
[2026.10.30]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.26...2026.10.30
[2026.10.26]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.19...2026.10.26
[2026.10.19]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.16...2026.10.19
[2026.10.16]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.15...2026.10.16
[2026.10.15]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.13...2026.10.15
[2026.10.13]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.8...2026.10.13
[2026.10.8]: https://github.com/latextemplates/generator-latex-template/compare/2026.10.1...2026.10.8
[2026.10.1]: https://github.com/latextemplates/generator-latex-template/compare/2026.9.28...2026.10.1
[2026.9.28]: https://github.com/latextemplates/generator-latex-template/compare/2026.9.23...2026.9.28
[2026.9.23]: https://github.com/latextemplates/generator-latex-template/compare/2026.7.29...2026.9.23
[2026.7.29]: https://github.com/latextemplates/generator-latex-template/compare/2026.6.30...2026.7.29
[2026.6.30]: https://github.com/latextemplates/generator-latex-template/compare/2026.6.26...2026.6.30
[2026.6.26]: https://github.com/latextemplates/generator-latex-template/compare/2026.6.14...2026.6.26
[2026.6.14]: https://github.com/latextemplates/generator-latex-template/compare/2026.6.13...2026.6.14
[2026.6.13]: https://github.com/latextemplates/generator-latex-template/compare/2025.12.10...2026.6.13
[2025.12.10]: https://github.com/latextemplates/generator-latex-template/compare/2025.10.25...2025.12.10
[2025.10.25]: https://github.com/latextemplates/generator-latex-template/compare/2025.5.20...2025.10.25
[2025.10.20]: https://github.com/latextemplates/generator-latex-template/compare/2025.4.11...2025.10.20
[2025.4.11]: https://github.com/latextemplates/generator-latex-template/compare/2025.3.4...2025.4.11
[2025.3.4]: https://github.com/latextemplates/generator-latex-template/compare/2025.2.14...2025.3.4
[2025.2.14]: https://github.com/latextemplates/generator-latex-template/compare/2025.2.12...2025.2.14
[2025.2.12]: https://github.com/latextemplates/generator-latex-template/compare/2025.1.31...2025.2.12
[2025.1.31]: https://github.com/latextemplates/generator-latex-template/compare/2025.1.24...2025.1.31
[2025.1.24]: https://github.com/latextemplates/generator-latex-template/compare/2025.1.23...2025.1.24
[2025.1.23]: https://github.com/latextemplates/generator-latex-template/compare/2025.1.20...2025.1.23
[2025.1.20]: https://github.com/latextemplates/generator-latex-template/compare/2025.1.14...2025.1.20
[2025.1.14]: https://github.com/latextemplates/generator-latex-template/compare/0.8.0...2025.1.14
[0.8.0]: https://github.com/latextemplates/generator-latex-template/compare/0.7.0...0.8.0
[0.7.0]: https://github.com/latextemplates/generator-latex-template/compare/0.6.0...0.7.0
[0.6.0]: https://github.com/latextemplates/generator-latex-template/compare/0.5.0...0.6.0
[0.5.0]: https://github.com/latextemplates/generator-latex-template/compare/0.4.0...0.5.0
[0.4.0]: https://github.com/latextemplates/generator-latex-template/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/latextemplates/generator-latex-template/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/latextemplates/generator-latex-template/compare/0.1.2...0.2.0
[0.1.2]: https://github.com/latextemplates/generator-latex-template/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/latextemplates/generator-latex-template/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/latextemplates/generator-latex-template/releases/tag/0.1.0

<!-- markdownlint-disable-file MD013 MD024 CHANGELOG-RULE-003 -->
