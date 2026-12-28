<% const templateRepo = { acmart: "acm-enhanced", ieee: "ieee-enhanced", lncs: "lncs-enhanced", "scientific-thesis": "scientific-thesis-template", ustutt: "uni-stuttgart-dissertation-template", mwe: "markdown-latex-quickstart" }[documentclass]; -%>
<% const snippetsHint = "The LaTeX snippets this template is assembled from can be inspected at <https://latextemplates.github.io/latex-snippets/>."; -%>
<% if (githubpublish) {
  switch (documentclass) {
    case "lncs": -%>
# Enhanced LNCS Template

> Quick start for modern LaTeXing with [LNCS](http://www.springer.com/computer/lncs).
<% if (overleaf) { -%>

This template is made for TeX Live <%= texlive %>.
On Overleaf, select TeX Live <%= texlive %> in the project settings (Menu → Settings → Compiler → TeX Live version).
<% } -%>
<% break; case "ieee": -%>
# Enhanced IEEE Template

> Quick start for modern LaTeXing for an IEEE conference, based on the [Manuscript Template for Conference Proceedings](https://www.ieee.org/conferences_events/conferences/publishing/templates.html).

<% if (overleaf) { -%>
This template is made for TeX Live <%= texlive %>.
On Overleaf, select TeX Live <%= texlive %> in the project settings (Menu → Settings → Compiler → TeX Live version).

<% } -%>
The official template is distributed via CTAN as the [IEEEtran package](https://ctan.org/pkg/ieeetran), which is actively maintained.
However, de-facto configurations (hyperref) and modern features of latex (microtype) are not configured.
This template does it.

This template is for the conferences.
It is based on the `bare_conf_compsoc.tex` distributed by IEEE.
In case you need other configurations, please adapt `paper.tex` or run the [latex template generator].
<% break; case "acmart": -%>
# ACM

> Quick start for modern LaTeXing for an ACM conference.

<% if (overleaf) { -%>
This template is made for TeX Live <%= texlive %>.
On Overleaf, select TeX Live <%= texlive %> in the project settings (Menu → Settings → Compiler → TeX Live version).

<% } -%>
The official template is distributed via CTAN as the [acmart package](https://ctan.org/pkg/acmart), which is actively maintained.
However, de-facto configurations (hyperref) and modern features of latex (microtype) are not configured.
This template does it.

This template is for the conferences.
In case you need other configurations, please adapt `paper.tex` or run the [latex template generator].
<% break; case "ustutt": -%>
# University of Stuttgart PhD Thesis Template

> Unofficial LaTeX template for PhD theses at the University of Stuttgart, Germany.

<%- snippetsHint %>

## Example PDFs

- Thesis 🇩🇪: [thesis-example.pdf](http://latextemplates.github.io/uni-stuttgart-dissertation-template/thesis-example.pdf)
- Thesis 🇺🇸: [thesis-example-en.pdf](http://latextemplates.github.io/uni-stuttgart-dissertation-template/thesis-example-en.pdf)
- Thesis using the listings package (instead of minted) for source code 🇩🇪: [thesis-example-basic-listings.pdf](http://latextemplates.github.io/uni-stuttgart-dissertation-template/thesis-example-basic-listings.pdf)
- Thesis using the listings package (instead of minted) for source code 🇺🇸: [thesis-example-basic-listings-en.pdf](http://latextemplates.github.io/uni-stuttgart-dissertation-template/thesis-example-basic-listings-en.pdf)
- Book cover: [cover.pdf](http://latextemplates.github.io/uni-stuttgart-dissertation-template/cover.pdf)
- Spine of the book cover: [spine.pdf](http://latextemplates.github.io/uni-stuttgart-dissertation-template/spine.pdf)

## Quick start

1. Download
2. Windows: Open MiKTeX Console and install package `inconsolata`
3. Install font [Inconsolata](https://fonts.google.com/specimen/Inconsolata)
4. Install Python and install minted3: `python -m pip install --force-reinstall latexminted`
5. Start texing: edit the chapters in <% if (githubpublish) { %>[`chapters-en/`](chapters-en/) (English) or [`chapters-de/`](chapters-de/) (German)<% } else { %>[`chapters-<%= language %>/`](chapters-<%= language %>/)<% } %>, which `<%= filenames.main %>.tex` includes.
6. Compile with "<%= reallatexcompiler %> + <%= bibrunner %>" in your TeX editor or with `latexmk <%= filenames.main %>` / `make` on the command line.

With the Docker-based setup (see ["Docker-based (recommended)"](#docker-based-recommended)), steps 2 to 4 are not needed: the image contains the font and `latexminted`.
<% break; case "scientific-thesis": -%>
# LaTeX Template for a Scientific Thesis

This template is a general template for scientific theses.
Currently, it is the unofficial LaTeX template for Master, Bachelor, Diploma, and Student Theses at the computer science departments listed below, each with example PDFs; other departments are untested.
The template will be extended to support theses from more institutions.

<%- snippetsHint %>

## Supported institutions

### University of Stuttgart, Computer Science

- 🇺🇸 [English example](https://latextemplates.github.io/scientific-thesis-template/main-english.pdf)
- 🇺🇸 [English example using the listings package (instead of minted) for source code](https://latextemplates.github.io/scientific-thesis-template/main-basic-listings-english.pdf)
- 🇩🇪 [German example](https://latextemplates.github.io/scientific-thesis-template/main-german.pdf)
- 🇩🇪 [German example using the listings package (instead of minted) for source code](https://latextemplates.github.io/scientific-thesis-template/main-basic-listings-german.pdf)

### Universität Hamburg, Computer Science

- 🇺🇸 [English example](https://latextemplates.github.io/scientific-thesis-template/main-english-university-of-hamburg.pdf)
- 🇩🇪 [German example](https://latextemplates.github.io/scientific-thesis-template/main-german-university-of-hamburg.pdf)

### Technische Hochschule Ulm (THU), Computer Science

- 🇺🇸 [English example](https://latextemplates.github.io/scientific-thesis-template/main-english-thu.pdf)
- 🇩🇪 [German example](https://latextemplates.github.io/scientific-thesis-template/main-german-thu.pdf)

## Quick start

1. Download

    1. Go to the development version at <https://github.com/latextemplates/scientific-thesis-template/archive/main.zip>. Reason: LaTeX packages change so fast over time and we cannot do a release on each change.
    2. Extract `scientific-thesis-template-main.zip` to the directory you want to work. E.g., `c:\users\user\documents\thesis`.

2. Start texing

    - University of Stuttgart:
        - English: `main-english.tex`
        - German: `main-german.tex`
        - Without Python (see below): `main-basic-listings-english.tex`, `main-basic-listings-german.tex`
    - The text is in [`chapters-en/`](chapters-en/) (English) and [`chapters-de/`](chapters-de/) (German), one file per chapter (e.g., `chapters-en/10 - introduction.tex`), which the main files include.
      The numbers go in steps of 10, so a new chapter fits in between (e.g., `chapters-en/25 - my chapter.tex`).

3. Compile with "<%= reallatexcompiler %> + <%= bibrunner %>" in your TeX editor or with `latexmk <%= filenames.main %>` / `make` on the command line.

### Usage at Overleaf

See [docs/overleaf](docs/overleaf/).
<%  break; default: -%>
# LaTeX Document
<% break; }
} else if (documentclass == "mwe") { -%>
# LaTeX Document — Markdown Quick Start
<% } else { -%>
# LaTeX Document
<% } -%>
<% if (documentclass == "mwe") { -%>

This is a **minimal Markdown quick start**. Write your content as plain Markdown in [`<%= filenames.manuscript %>.md`](<%= filenames.manuscript %>.md); the thin wrapper [`<%= filenames.main %>.tex`](<%= filenames.main %>.tex) pulls it in with `\markdownInput` and LaTeX turns it into a PDF — no thesis scaffolding, just the essentials: headings, citations, footnotes, tables, figures, smart cross-references (`\zcref`), and acronyms (defined once in the wrapper, recognized automatically in the running text and collected in an acronym list). Keeping the prose in a real `.md` file means your editor treats it as Markdown and the spell-/prose-checkers below lint it directly.
<% } -%>
<% if (!(githubpublish && ["ustutt", "scientific-thesis"].includes(documentclass))) { -%>

<%- snippetsHint %>
<% } -%>
<% if (githubpublish) { switch (documentclass) { case "lncs": -%>

## Examples

- [paper.pdf](https://latextemplates.github.io/lncs-enhanced/paper.pdf) - normal paper.
- [paper-newtx.pdf](https://latextemplates.github.io/lncs-enhanced/paper-newtx.pdf) - paper typeset in Times Roman to save some space.
- [paper-basic-listings.pdf](https://latextemplates.github.io/lncs-enhanced/paper-basic-listings.pdf) - paper using the listings package (instead of minted) for source code.
- [paper-basic-listings-newtx.pdf](https://latextemplates.github.io/lncs-enhanced/paper-basic-listings-newtx.pdf) - paper using the listings package (instead of minted) for source code, typeset in Times Roman.
- [paper-anon.pdf](https://latextemplates.github.io/lncs-enhanced/paper-anon.pdf) - the same paper anonymized for a double-blind review (see [Anonymous submission](#anonymous-submission-double-blind-review)).
<% break; case "ieee": -%>

## Examples

- [paper.pdf](https://latextemplates.github.io/ieee-enhanced/paper.pdf) - regular conference paper.
- [paper-basic-listings.pdf](https://latextemplates.github.io/ieee-enhanced/paper-basic-listings.pdf) - the same paper using the listings package (instead of minted) for source code.
- [paper-anon.pdf](https://latextemplates.github.io/ieee-enhanced/paper-anon.pdf) - the same paper anonymized for a double-blind review (see [Anonymous submission](#anonymous-submission-double-blind-review)).
<% break; case "acmart": -%>

## Examples

- [paper.pdf](https://latextemplates.github.io/acm-enhanced/paper.pdf) - regular conference paper.
- [paper-basic-listings.pdf](https://latextemplates.github.io/acm-enhanced/paper-basic-listings.pdf) - the same paper using the listings package (instead of minted) for source code.
- [paper-anon.pdf](https://latextemplates.github.io/acm-enhanced/paper-anon.pdf) - the same paper anonymized for a double-blind review (see [Anonymous submission](#anonymous-submission-double-blind-review)).
<% break; default: -%>
<% break; } } -%>
<% if (githubpublish && isPaper) { -%>

The source code examples use the [minted] package, which highlights code best; it needs Python and [latexminted] (contained in the Docker image and on Overleaf).
The `-basic-listings` variants use the [listings] package instead and need no extra setup.

## Comparison with the publisher's template

<% const plainClass = { acmart: "acmart", ieee: "IEEEtran", lncs: "llncs" }[documentclass]; -%>
The same text rendered with the <%= plainClass %> class as distributed (left) and with this template (right).
The layout, the fonts, and the title block are the publisher's; this template adds microtype, hyperlinks, and DOIs in the references.
The sources are in [comparison/](comparison/); `comparison/build.sh` renders the images.
<% for (const page of ["first", "middle", "last"]) { -%>

![<%= page[0].toUpperCase() + page.slice(1) %> page: as distributed (left) and this template (right)](https://latextemplates.github.io/<%= templateRepo %>/comparison-<%= page %>.png)
<% } -%>
<% } -%>
<% if (!(githubpublish && ((documentclass == "ustutt") || (documentclass == "scientific-thesis")))) { -%>

## Quick start

<% if (githubpublish && isPaper) { const repo = { acmart: "acm-enhanced", ieee: "ieee-enhanced", lncs: "lncs-enhanced" }[documentclass]; -%>
- Click on `Download ZIP` or download [<%= repo %>-main.zip](https://github.com/latextemplates/<%= repo %>/archive/main.zip).
- Extract `<%= repo %>-main.zip` in the folder where you want to write your paper.
<% } -%>
<% if (documentclass == "mwe") { -%>
- Write your text in [`<%= filenames.manuscript %>.md`](<%= filenames.manuscript %>.md).
<% } else { -%>
- Edit [`<%= filenames.main %>.tex`](<%= filenames.main %>.tex).
<% } -%>
- Compile with "<%= reallatexcompiler %> + <%= bibrunner %>" in your TeX editor or with `latexmk <%= filenames.main %>` / `make` on the command line.
<% if (githubpublish && (documentclass == "lncs")) { -%>

As you see on GitHub actions, the paper compiles out of the box.
There is no need to adjust the packages or to remove some of them.
This might lead to undesired results such as hyperlinks not working any more or no good microtypographic features.
In case you think, a package needs to be altered or added, feel free to open an issue.
<% } -%>
<% } -%>
<% if (githubpublish) { -%>

### Advanced quick start

Instead of downloading the ZIP, let git fetch the template; later template updates then merge into your text (see the [FAQ](#q-how-can-i-synchronize-updates-from-the-template-to-my-repository)).
In an empty folder:

```shell
git init -b main
git remote add template https://github.com/latextemplates/<%= templateRepo %>.git
git fetch template
git merge template/main
```

Then edit and compile as above.
<% } -%>
<% if (isThesis) { -%>

## Writing your thesis

- Read [Student Thesis Projects](https://vdf.ch/product/student-thesis-projects-en.html) by Lichter, Ludewig, Deininger, and Schneider.
  The open-access book explains how to organize, conduct, write, and present a thesis.
- Before handing in, work through the [thesis checklist](docs/thesis-checklist.md).
<% } -%>

<% if (documentclass != "mwe") { -%>
## Benefits

Following features are enabled in this template:

<% if (documentclass == 'ustutt') { -%>
- Output format is A5
- Title page
- Nice chapter headings
- Most recent LaTeX packages and package configuration based on long-time experience.
<% } -%>
<% if (documentclass == 'ieee') { -%>
- Provides a skeletal [<%= filenames.main %>.tex](<%= filenames.main %>.tex) file
- Shows how IEEE copyright notice can be added.
- References follow the [IEEE Reference Guide](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE_Reference_Guide.pdf) (V 3.28.2025).
  Differences to the [IEEEtran package](https://ctan.org/pkg/ieeetran) on CTAN:
  - `IEEEtranN-doi.bst` is `IEEEtranN.bst` changed by [`IEEEtranN-doi.bst.patch`](https://github.com/latextemplates/generator-latex-template/blob/main/generators/app/templates/IEEEtranN-doi.bst.patch):
    references show the DOI (", doi: 10.xxx"), and repeated author names are written out instead of a dash.
    The entry formats follow the [IEEE Reference Guide](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE_Reference_Guide.pdf) (V 3.28.2025), checked example by example in [comparison-reference-guide-bibtex.pdf](https://latextemplates.github.io/<%= templateRepo %>/comparison-reference-guide-bibtex.pdf): dates with days, `urldate` as "Accessed:", `language` as "(in Russian)", `translator`, `eid` as "Art. no.", `part`, and the entry types `online` (web page), `video`, `dataset`, and `software`.
    For the original output, use `\bibliographystyle{IEEEtranN}`.
    `IEEEtran-doi.bst` is the same modification of `IEEEtran.bst` for a document without natbib: copy it next to your `.tex` file and use `\bibliographystyle{IEEEtran-doi}` with the plain `\cite`.
  - Citation ranges are written out: `[1], [2], [3]` instead of `[1]–[3]`.
    For ranges, use the natbib option `sort&compress` instead of `sort`.
<% if (font == "default" || githubpublish) { -%>
- The fonts IEEEtran intends (Times, Helvetica, Courier) with both engines; with LuaLaTeX, fontspec would otherwise fall back to Latin Modern (see the table below).
<% } -%>
<% } -%>
<% if (documentclass == 'lncs') { -%>
- Provides a skeletal [<%= filenames.main %>.tex](<%= filenames.main %>.tex) file
- Example to have an image being placed right to a text
<% if (githubpublish || (language == 'de')) { -%>
- Support for German documents (without broken headers):
  Contains a fix to increase compatibility with Babel.
  See <https://tex.stackexchange.com/a/441701/9075> for details.
<% } -%>
- Automatic setting of "Fig." and "Section"/"Sect." according to the LNCS style.
  Just use `<%- Cref %>{sec:xy}` at the beginning of a sentence and `<%- cref %>{sec:xy}` in the middle of a sentence.
  Thanx to [<%= crossref %>].
<% if (font == "default" || githubpublish) { -%>
- Sharper font (still compatible with Springer's requirements).
<% } -%>
<% } -%>
<% if (listings == "minted" || githubpublish) { -%>
- <% if (githubpublish) { -%>(Optional) <% } %>Typesetting of listings using advanced highlighting powered by the [minted] package.
  `minted` provides better output than [listings], but requires [latexminted] to be installed.
<% } -%>
<% if (isThesis) { -%>
- Each chapter compiles on its own, which is much faster than the whole thesis while writing: `latexmk "10 - introduction"` in `chapters-<%= githubpublish ? 'en' : language %>/`.
  This is enabled by the [subfiles](https://ctan.org/pkg/subfiles) package; see [chapters-<%= githubpublish ? 'en' : language %>/README.md](chapters-<%= githubpublish ? 'en' : language %>/README.md).
- Numbered research questions: `\defRQ` prints "Research Question 1 (RQ1)", `\refRQ` references it as "RQ1".
  This is enabled by the [refenums](https://github.com/koppor/refenums) package; `refenums.sty` is part of this repository, because TeX Live contains an older version.
<% } -%>
<% if (latexcompiler == "pdflatex" || githubpublish) { -%>
- Generated PDF allows for copy and paste of text without getting words with [ligatures](https://en.wikipedia.org/wiki/Typographic_ligature) such as "workflow" destroyed.
  With pdfLaTeX, this is enabled by `glyphtounicode`, which encodes ligatures (such as fl) using unicode characters; LuaLaTeX does this by itself.
<% } -%>
<% if ((reallatexcompiler.startsWith("lualatex")) || githubpublish) { -%>
- Ligatures are removed if they are typeset at the wrong place.
  This is enabled by the [selnolig](https://tex.meta.stackexchange.com/questions/2884/new-package-selnolig-that-automates-suppression-of-typographic-ligatures) package.
<% } -%>
- Support of hyperlinked references without extra color thanx to [hyperref].
- Better breaking of long URLs.
- Support for `\powerset` command.
<% if (todo == "zebra") { -%>
- TODOs (`\todo{...}`) as short notes in the text with a numbered symbol in the margin, and a list of all open notes at the end of the document.
  This is enabled by the [zebra](https://ctan.org/pkg/zebra) package.
<% } -%>
<% if (todo == "todonotes") { -%>
- TODOs (`\todo{...}`) in the margin.
  This is enabled by the [todonotes](https://ctan.org/pkg/todonotes) package<% if (latexcompiler != "pdflatex") { %>; with LuaLaTeX, [luatodonotes](https://ctan.org/pkg/luatodonotes) places the notes so that they do not overlap<% } %>.
<% } -%>
<% if (todo == "pdfcomment" || githubpublish) { -%>
- <% if (githubpublish && !isThesis) { -%>(Optional) <% } %>Support todos as pdf annotations. This is enabled by the [pdfcomment] package.
<% } -%>
- [microtypographic extensions](https://www.ctan.org/pkg/microtype) for a better look of the paper.
- Modern packages such as [microtype], [<%= crossref %>]<% if (enquotes == "csquotes" || githubpublish) { %>, [csquotes]<% } %><% if (documentclass != 'lncs') { %>, [paralist]<% } %>, [hyperref], [hypcap], [upquote]<% if (documentclass == 'lncs') { %>, [natbib]<% } %>, [booktabs].
<% if ((reallatexcompiler.startsWith("lualatex")) || githubpublish) { -%>
- <% if (githubpublish && !isThesis) { -%>(Optional) <% } %>LaTeX compilation using the modern [lualatex] compiler.
  For older systems, [pdflatex](https://en.wikipedia.org/wiki/PdfTeX) is still supported.
<% } -%>
<% if (bibtextool == "biblatex") { -%>
- [biblatex]+[biber] instead of plain [bibtex] to have a more intuitive `.bib` file:
  Unicode (UTF-8) is fully supported and commands such as `\citeauthor{...}` work out of the box. See also <https://tex.stackexchange.com/q/8411/9075>.
<% } -%>
- [latexmk] for easy compilation of the LaTeX document.
- Ready-to-go configuration for [latexindent].
- Proper hyphenation and microtype for English texts.
<% if (howtotext) { -%>
- Hints on writing an abstract and thesis by Dirk Fahland.
<% } -%>
<% if ((documentclass == "ieee") && (font == "default" || githubpublish)) { -%>

The fonts differ between the engines:

| Engine | Text | Sans | Code | Math |
| --- | --- | --- | --- | --- |
| pdfLaTeX | Nimbus Roman | Nimbus Sans | [newtxtt](https://tug.org/FontCatalogue/newtxtt/) | [Computer Modern](https://tug.org/FontCatalogue/computermodern/) |
| LuaLaTeX | [TeX Gyre Termes](https://tug.org/FontCatalogue/texgyretermes/) | [TeX Gyre Heros](https://tug.org/FontCatalogue/texgyreheros/) | [TeX Gyre Cursor](https://tug.org/FontCatalogue/texgyrecursor/) | [TeX Gyre Termes Math](https://www.gust.org.pl/projects/e-foundry/tg-math) |
<% } -%>

### Disabled features

Following features were not activated for this template.
You can <% if (!githubpublish) { %>re<% } %>run the [latex template generator] to enable the features.

<% var missingFeatures = false -%>
<% if (!howtotext) { missingFeatures = true; -%>
<% if (!githubpublish) { %>- <% } %>Hints on writing an abstract and thesis by Dirk Fahland.
<% } -%>
<% if (!githubpublish) { -%>
<% if (documentclass == 'lncs') { -%>
<% if (language != 'de') { missingFeatures = true; -%>
- Support for German documents (without broken headers):
  Contains a fix to increase compatibility with Babel.
  See <https://tex.stackexchange.com/a/441701/9075> for details.
<% } -%>
<% } -%>
<% if (listings != "minted") { missingFeatures = true; -%>
- Typesetting of listings using advanced highlighting powered by the [minted] package.
<% } -%>
<% if (todo == "none") { missingFeatures = true; -%>
- Support todos as pdf annotations. This is enabled by the [pdfcomment] package.
<% } -%>
<% if (enquotes == "plainlatex") { -%>
- Modern packages such as <% if (enquotes == "plainlatex") { missingFeatures = true; %>[csquotes]<% } %>.
<% } -%>
<% if (!reallatexcompiler.startsWith("lualatex")) { -%>
- LaTeX compilation using the modern [lualatex] compiler.
<% } -%>
<% } -%>
<% if (!missingFeatures) { -%>
Congratulations. You chose to use all available features.
<% } -%>

<% switch (documentclass) { case "lncs": -%>
Besides the default BibTeX setup (natbib + `splncs04nat`), biblatex is supported: generate with `--bibtextool=biblatex` to use the [biblatex-lncs](https://ctan.org/pkg/biblatex-lncs) style (numeric, mimicking Springer's `splncs04` look, processed with biber).

For **author-year citations** (this template's answer to `llncs`'s `citeauthoryear` option, whose Springer `.bst` files are not part of TeX Live), generate with `--authoryear=true`: this switches to biblatex with the `authoryear` style, so `\citep{key}` renders as "(Author, year)" and `\citet{key}` as "Author (year)".

<% break; case "ieee": -%>
There is currently no official biblatex support.
A first step towards that is done at the [biblatex-ieee package](https://ctan.org/pkg/biblatex-ieee).

<% break; default: -%>
<% break; } -%>
<% } -%>
<% if (documentclass != "mwe") { -%>
## Contained directories and files

### Directories

<% if (isThesis) { -%>
<% if (githubpublish) { -%>
- [chapters-en](chapters-en/), [chapters-de](chapters-de/) One file per chapter (English, German), included by the main file.
<% } else { -%>
- [chapters-<%= language %>](chapters-<%= language %>/) One file per chapter, included by the main file.
<% } -%>
<% if (markdown) { -%>
  The chapter on Markdown is a plain Markdown file (`.md`), included with `\markdownInput` (LuaLaTeX only).
<% } -%>
<% if (examples) { -%>
  The source code example of the LaTeX hints is a file of its own for each of the minted and listings packages.
<% } -%>
<% } -%>
- [figures](figures/) Directory containing the figures.
  By using LuaLaTex/PDFLaTeX it is possible to use PDF, JPG, and PNG files. We recommend to use PDFs to enable smooth scaling.

### Files

- `<%= filenames.main %>.tex` - The main `.tex` file loading all LaTeX packages and their configurations.
<% if (isThesis) { -%>
  - Add or remove chapters here
<% } else { -%>
  - Add text here
<% } -%>
  - Adjust title, … here
<% if (isPaper && markdown) { -%>
- [content-markdown.md](content-markdown.md) - A section written in plain Markdown, included with `\markdownInput` (LuaLaTeX only).
<% if (githubpublish && (documentclass == "lncs")) { -%>
  The German papers include [content-markdown.de.md](content-markdown.de.md).
<% } -%>
<% } -%>
- [bibliography.bib](bibliography.bib) - Bibliography. [biblatex] format. Manage it with [JabRef].
- [abbreviations.tex](abbreviations.tex) - Acronyms and abbreviations.
<% if ((documentclass == "scientific-thesis") && (githubpublish || (thesisvariant == "ustutt"))) { -%>
- <% if (githubpublish || (language == "en")) { %>[affirmation.tex](affirmation.tex)<% } %><% if (githubpublish) { %> and <% } %><% if (githubpublish || (language == "de")) { %>[affirmation-de.tex](affirmation-de.tex)<% } %> - The declaration at the end of the thesis<% if (githubpublish) { %> (University of Stuttgart variant, English and German)<% } %>. Adapt the text if your university requires another one.
<% } -%>
- [commands.tex](commands.tex) - Example LaTeX macros.

Following additional files are included, which do not need to be adapted:

- [localSettings.yaml](localSettings.yaml) - Settings for [latexindent](https://ctan.org/pkg/latexindent)
- [Makefile](Makefile) - The Makefile. Builds on latexmk.
- [Texlivefile](Texlivefile) - List of packages required for a minimal TeXLive installation.

<% } -%>
<% if (githubpublish) {
  switch (documentclass) {
    case "lncs": -%>
## Background

The official template is available at <https://www.springer.com/gp/computer-science/lncs/conference-proceedings-guidelines> --> "Templates, samples files & useful links" --> "LaTeX2e Proceedings Templates (zip)"

<% break; case "ieee": -%>
<% break; default: -%>
<% break; }
} else { -%>
<% } -%>
## LaTeX compilation

Compile either in a Docker container (recommended) or with a LaTeX distribution installed on your machine.

### Docker-based (recommended)

<% if (docker == "dante") { -%>
The [TeX Live docker image by DANTE e.V.](https://github.com/dante-ev/docker-texlive) works the same on Windows, macOS, and Linux.
It ships a complete TeX Live including `latexmk`, `biber`, `latexindent`, Python, and [latexminted], and additionally PlantUML (with Java and Graphviz) and the Mermaid CLI for UML diagrams.
<% } else { -%>
The [TeX Live docker image by the Island of TeX](https://gitlab.com/islandoftex/images/texlive#tex-live-docker-image) works the same on Windows, macOS, and Linux.
It ships a complete TeX Live including `latexmk`, `biber`, `latexindent`, Python, and [latexminted].
<% } -%>
Thus, `minted` works out of the box - also on Windows, without a separate Python setup.
<% if (((uml == "plantuml") || (uml == "mermaid")) && (docker != "dante")) { -%>
The image does not contain <%= (uml == "plantuml") ? "PlantUML" : "the Mermaid CLI" %>; the [image by DANTE e.V.](https://github.com/dante-ev/docker-texlive) (`<%= danteImage %>`) does. Use it instead in the commands below.
<% } -%>

1. Install [Docker](https://docs.docker.com/get-started/get-docker/) ([Docker Desktop](https://docs.docker.com/desktop/) on Windows and macOS).
1. Open a terminal in the directory of this document and compile in the container.
   The first run downloads the image (approx. 3 GB); its tag selects the TeX Live version of this template.

   Windows (PowerShell):

   ```powershell
   docker run --rm -v "${PWD}:/workdir" <%= dockerImage %> latexmk <%= filenames.main %>
   ```

   Windows (Command Prompt):

   ```cmd
   docker run --rm -v "%cd%:/workdir" <%= dockerImage %> latexmk <%= filenames.main %>
   ```

   Linux and macOS:

   ```shell
   docker run --rm -v "$PWD:/workdir" <%= dockerImage %> latexmk <%= filenames.main %>
   ```

1. Optional: Let VS Code compile in the container, see ["VS Code configuration"](#vs-code-configuration).

No Docker at hand? Open the repository in [GitHub Codespaces](https://github.com/features/codespaces) and compile in the browser.
<% switch (docker) { case "reitzig": -%>

Alternatively, use the generated `Dockerfile`, which is based on the [Dockerfile by reitzig](https://github.com/reitzig/texlive-docker).
It keeps the document sources separate from the output directory.
Build the image once with `docker build -t ltg .` and then compile:

```cmd
docker run --rm -v "c:\users\example\latex-document:/work/src" -v "c:\users\example\latex-document\out:/work/out" ltg work latexmk
```
<% break; case "iot": case "dante": -%>

If you need additional tools in the image, extend the generated `Dockerfile`, build it with `docker build -t ltg .`, and use `ltg` instead of the image name.
<% break; default: -%>
<% break; } -%>

### Traditional

Install a LaTeX distribution on your machine:

- Windows: Recent [MiKTeX](http://miktex.org/). MiKTeX installation hints are given at <http://latextemplates.github.io/scientific-thesis-template/#installation-hints-for-windows>.
- macOS: Recent [TeX Live](https://www.tug.org/texlive/) (e.g. through [MacTeX](https://tug.org/mactex/)) - Try `sudo tlmgr update --all` if you encounter issues with biblatex
- Linux: Recent TeX Live distribution
<% if (isThesis) { -%>

See <docs/latex-setup.md> for refined installation instructions.
<% } -%>
<% if (listings == "minted" || githubpublish) { -%>

To have `minted` running with a traditional installation, you have to do following steps on Windows (the Docker image already contains all of this):

1. Install python: `choco install python` - that uses [chocolatey](https://chocolatey.org/) to install Python
2. Install [latexminted]: `pip install latexminted` - that uses the Python package manager to install the minted library
<% if (requiresShellEscape) { -%>
3. When latexing, use `-shell-escape`: `pdflatex -shell-escape <%= filenames.main %>`.
   You can also just execute `latexmk <%= filenames.main %>`.
<% } -%>
<% } -%>

### latexmk hints

[latexmk] runs the LaTeX tools (e.g., <%= reallatexcompiler %> and <%= bibrunner %>) as often as needed to get the final PDF ([why `latexmk` is great](https://tex.stackexchange.com/a/249243/9075)).
It reads its configuration from `.latexmkrc` in the directory of the document.
<% if (overleaf) { -%>
Overleaf reads `.latexmkrc`, too, so the "Compiler" setting of the Overleaf project does not matter; select TeX Live <%= texlive %> there.
<% } -%>
To use the configuration for all your documents, put it at [the right place](http://tex.stackexchange.com/a/41149/9075).

Build the document:

```bash
latexmk <%= filenames.main %>
```

In the Docker-based setup, put the `docker run ...` part from ["Docker-based (recommended)"](#docker-based-recommended) in front, or just run `make`.
In the traditional setup, `latexmk` needs Perl (TeX Live ships it; with MiKTeX, install it, e.g., via `choco install strawberryperl`).

To recompile on every change and open the PDF, run:

```bash
latexmk -pvc <%= filenames.main %>
```

On Windows, the configuration opens the PDF in [Sumatra PDF], which reloads the PDF automatically.

## Tool hints
<% if (!isThesis) { -%>

### Editor and bibliography

Independent of the chosen setup:

- Grammar and spell checking is available at [TeXstudio].
  Please download [LanguageTool] (Windows: `choco install languagetool`) and [configure TeXstudio to use it](http://wiki.languagetool.org/checking-la-tex-with-languagetool#toc4).
  Note that it is enough to point to `languagetool.jar`.
  **If TeXstudio doesn't fit your need, check [the list of all available LaTeX Editors](http://tex.stackexchange.com/questions/339/latex-editors-ides).**
- Use [JabRef] to manage your bibliography (in 2026, install the latest [beta version](https://github.com/JabRef/jabref/releases): the stable version 5.15 is too old).
<% } -%>

### Advanced usage

On the command line, there are additional features:

<% if (dockerCompile) { -%>
- `make` builds the PDF in the Docker container; `make LOCAL=1` uses your local LaTeX distribution (this works for all `make` targets)
<% } else { -%>
- `make` builds the PDF
<% } -%>
- `latexmk -C` or `make clean` for cleaning up
- `make log` shows only the relevant messages of the last LaTeX run (using [texlogsieve](https://ctan.org/pkg/texlogsieve))
- `make format` to reformat the `.tex` files (one sentence per line and indent)
- `make chktex` checks the LaTeX sources for typographic and syntax issues with [ChkTeX](https://ctan.org/pkg/chktex); the `Check` workflow runs it as job `chktex`. Warnings to ignore are configured in `.chktexrc` (`chktex -l` lists all), a single line with `% chktex <number>` at its end.
- `make spellcheck` runs all spell checkers<% if (docker) { %> (in the [Docker image by DANTE e.V.](https://hub.docker.com/r/danteev/texlive), which contains them; `make LOCAL=1 spellcheck` uses local installations)<% } %>:
  - `make spellcheck-aspell` for interactive spell checking with aspell
<% if (documentclass != "mwe") { -%>
  - `make spellcheck-textidote` checks spelling, grammar, and style with [TeXtidote](https://github.com/sylvainhalle/textidote) (report in `textidote.html`<% if (isThesis) { %>, for the chapters in `chapters-*/*.textidote.html`<% } %>)
<% } -%>
- `make dictionaries` merges the word lists of the spell checkers (see the FAQ on adding words)
- `make stand`: Creates a new PDF with the current status of the document.
- `make view`: Opens the configured viewer
- `make mrproper`: Cleans up and removes also editor backup files.

Without `make` (e.g., on Windows), run a target with `make` in the [Docker image by DANTE e.V.](https://hub.docker.com/r/danteev/texlive), which contains `make` and all tools, e.g., `dictionaries`:

```powershell
docker run --rm -it -v "${PWD}:/workdir" -w /workdir <%= lintImage %> make LOCAL=1 dictionaries
```

```bash
docker run --rm -it -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:/workdir" -w /workdir <%= lintImage %> make LOCAL=1 dictionaries
```
<% if (documentclass != "mwe") { -%>

The `textlint` job of the `Check` workflow reports weakening words (e.g., "clearly", "just") in the English `.tex` files as annotations.
Run it locally with `npx` (needs Node.js; rules come from `.textlintrc.json`):

```bash
npx --yes --package textlint --package textlint-plugin-latex2e --package textlint-filter-rule-allowlist --package textlint-rule-terminology --package textlint-rule-write-good textlint <%= filenames.main %>.tex<% if (isThesis) { %> chapters-en/*.tex chapters-en/*.md<% } else { %> content-markdown.md<% } %>
```

The `textidote` job of the `Check` workflow checks spelling, grammar, and style of English documents with [TeXtidote](https://github.com/sylvainhalle/textidote) and reports its findings as annotations.
Its options are in `.textidote`.
Run it locally with `make spellcheck-textidote`: it writes the report `textidote.html`<% if (isThesis) { %> (for the chapters: `chapters-*/*.textidote.html`)<% } %>.
<% } -%>
<% if (documentclass == "mwe") { -%>

### Linting your Markdown

Because the prose is a plain Markdown file, the text linters run on it directly — no extraction, and the reported line numbers point straight at `<%= filenames.manuscript %>.md`. Two workflows lint it and post inline annotations: `check-markdown` runs [Vale](https://vale.sh) (spelling, repetition), and `check-textlint` runs [textlint](https://github.com/textlint/textlint) (`write-good` + `terminology`).

Run textlint locally with `npx` (needs Node.js; rules come from `.textlintrc.json`):

```bash
npx --yes --package textlint --package textlint-rule-terminology --package textlint-rule-write-good textlint <%= filenames.manuscript %>.md
```

For Vale, install it (`brew install vale` / `choco install vale`, or see <https://vale.sh/docs>) and point it at the file:

```bash
vale <%= filenames.manuscript %>.md
```
<% } -%>
<% if (uml != "none") { -%>

### UML diagram example

The "LaTeX Hints" chapter contains a UML example that needs extra setup.
It is skipped automatically when its prerequisites are missing, so the document always compiles.
<% if (uml == "tikz-uml") { -%>

`tikz-uml` is not part of TeX Live.
Add it as a git submodule and put it on the LaTeX search path via `TEXINPUTS`:

```console
git submodule add https://plmlab.math.cnrs.fr/tikzuml/tikzuml.git tikz-uml
TEXINPUTS="./tikz-uml:$TEXINPUTS" latexmk <%= filenames.main %>
```
<% } -%>
<% if (uml == "plantuml") { -%>

PlantUML renders only with LuaLaTeX, the `--shell-escape` flag, and a PlantUML installation (which needs Java and Graphviz).
The [Docker image by DANTE e.V.](https://github.com/dante-ev/docker-texlive) (`<%= danteImage %>`) contains all of this.
For a local installation, install PlantUML (for example `choco install plantuml` on Windows); `.latexmkrc` sets `--shell-escape`.
<% } -%>
<% if (uml == "mermaid") { -%>

Mermaid diagrams render only with LuaLaTeX, the `--shell-escape` flag, and the [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli) (`mmdc`, which needs Node.js and Chromium).
The [Docker image by DANTE e.V.](https://github.com/dante-ev/docker-texlive) (`<%= danteImage %>`) contains all of this.
For a local installation, run `npm install -g @mermaid-js/mermaid-cli`; `.latexmkrc` sets `--shell-escape`.
`puppeteer.json` lets the headless Chromium run without sandbox, which is needed in Docker.
<% } -%>
<% } -%>

<% if (githubpublish && isThesis && examples && (uml == "none")) { -%>
### UML diagrams with PlantUML or Mermaid

The "LaTeX Hints" chapter shows UML diagrams drawn with [MetaUML](https://ctan.org/pkg/metauml) and [pgf-umlsd](https://ctan.org/pkg/pgf-umlsd), which need no further tools.
PlantUML and Mermaid offer a more compact syntax and lay out the diagrams automatically, but need further tools: they are contained in the [Docker image by DANTE e.V.](https://github.com/dante-ev/docker-texlive).
To use them, generate an own copy of this template with the [latex template generator]:

```bash
npx -p yo -p generator-latex-template -c 'yo latex-template <%= regenerateOptions %> --uml=plantuml --docker=dante'
```

Use `--uml=mermaid` for Mermaid.
The generator asks for the remaining options<% if (documentclass == "scientific-thesis") { %> (institution, language, and package for source code)<% } else { %> (language and package for source code)<% } %>, which distinguish the `<%= filenames.main.replace(/-(english|german)$/, "") %>*.tex` files of this template.

<% } -%>
### VS Code configuration

Currently, following extensions are recommended:

- [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) to support LaTeX in VS Code and
- [LaTeX Utilities](https://marketplace.visualstudio.com/items?itemName=tecosaur.latex-utilities) to enhance LaTeX Workshop
- [LTeX+] to have a nice spell checker that also identifies grammar issues
- [JabRef 4 VSCode](https://marketplace.visualstudio.com/items?itemName=jabref.jabref-4-vscode) to use the language server and further features of [JabRef] in VS Code

With the settings below, LaTeX Workshop compiles with the recipe "lualatex ➞ <%= bibrunner %> ➞ lualatex × 2".
<% if (dockerCompile) { -%>
To compile in the Docker container (see ["Docker-based (recommended)"](#docker-based-recommended)), add the following lines to VS Code's `settings.json` (<kbd>Shift</kbd>+<kbd>Ctrl</kbd>+<kbd>P</kbd>, then "Preferences: Open Settings (JSON)"):

```javascript
    "latex-workshop.docker.enabled": true,
    "latex-workshop.docker.image.latex": "<%= dockerImage %>",
```

<% } -%>
The following settings are additionally recommended:

```javascript
{
    "editor.wordWrap": "on",                                          // enable soft line breaks
    "latex-workshop.view.pdf.viewer": "tab",                          // display the generated PDF in a separate tab
    "latex-workshop.view.pdf.color.light.backgroundColor": "#cccccc", // light theme: use a darker background in the PDF viewer to lift the pages off it
    "latex-workshop.view.pdf.color.dark.backgroundColor": "#121314",  // dark theme: same, with a dark gray matching the editor
    "latex-workshop.latex.autoBuild.run": "never",                    // never automatically build; alternative: "onSave" (on saving .tex files)
    "editor.renderWhitespace": "all",                                 // display all whitespaces
}
```

Alternatively, just copy and paste the contents of the [vscode.settings.json](vscode.settings.json) file to your VS Code settings file.

You can manually trigger compilation by hitting the green button in the extension or using other methods provided by LaTeX Workshop.

### LTeX+ tips and tricks

[LTeX+] is an offline grammar and spell checker with support for LaTeX and Markdown.

The main file starts with a magic comment that tells LTeX+ the language of the document, e.g., `% LTeX: language=en-US`.
Add the same comment to further `.tex` files.

<% if (githubpublish && (documentclass == "ieee")) { -%>
## Using the template for a THU term paper

If your seminar at the Technische Hochschule Ulm (THU) requires the IEEE conference format, adapt the template as follows (double check the requirements with your supervisor):

- Enable page numbers: uncomment `\pagestyle{plain}` after `\maketitle`.
- Use the THU affiliation in the author block:

  ```latex
  \author{\IEEEauthorblockN{Given Name Surname}
  \IEEEauthorblockA{\textit{Department of Computer Science} \\
  \textit{Ulm University of Applied Sciences (THU)}\\
  Ulm, Germany \\
  youremail@thu.de}}
  ```

Everything else (A4 paper, numeric citations with `natbib` and `IEEEtranN-doi`, `\citet`, links without colored boxes) is already set up.

<% } -%>
<% if (seminar) { -%>
## Seminar paper

`<%= filenames.main %>-seminar.tex` is the skeleton of a seminar paper: the same preamble as `<%= filenames.main %>.tex`, but with hints for students on the content of each section instead of the LaTeX examples, and with the appendix "Use of AI Tools" after the references.
Compile it with `latexmk <%= filenames.main %>-seminar`.
Before handing in, work through [docs/seminar-paper-checklist.md](docs/seminar-paper-checklist.md).
Double-check the rules of your institution, especially on the page limit and on the declaration of AI tools.

<% } -%>
<% if (isPaper) { -%>
## Anonymous submission (double-blind review)

<% if (documentclass == "acmart") { -%>
`<%= filenames.main %>-anon.tex` typesets `<%= filenames.main %>.tex` with acmart's class option `anonymous`: compile it with `latexmk <%= filenames.main %>-anon`.
It hides the authors and the acknowledgments; `\anon{...}` hides anything else that identifies you (it prints ANONYMOUS), and `\anon[an anonymous university]{...}` prints a replacement.
<% } else { -%>
`<%= filenames.main %>-anon.tex` typesets `<%= filenames.main %>.tex` with every `\anon{...}` replaced by a gray bar: compile it with `latexmk <%= filenames.main %>-anon`.
Wrap the authors, the affiliations, and the acknowledgments in `\anon{...}`; `\anon[an anonymous university]{...}` prints a replacement instead and `\anon[\anonbar{6cm}]{...}` a longer bar (same interface as acmart's `\anon`).
<% } -%>
Write self-citations in the third person ("Doe et al. [3] showed" instead of "in our previous work [3]") and link an anonymized copy of your repository, e.g., via <https://anonymous.4open.science/>.

<% } -%>
<% if (isPaper) { -%>
## Final submission

### arXiv

The first line of `<%= filenames.main %>.tex` is `\ifdefined\pdfoutput\pdfoutput=1\fi`.
Keep it when uploading to arXiv: arXiv scans the first lines for `\pdfoutput=1` to decide between `pdflatex` and DVI-producing `latex`.
Without the line, arXiv falls back to `latex`, which cannot build the modern fonts (they ship without Metafont sources) and aborts with an error such as `! I can't find file 'clmr28t10+20'`.
See [this question on TeX.SE](https://tex.stackexchange.com/q/584702/9075) for details.

<% } -%>
<% if (documentclass != "mwe") { -%>
## FAQs

<% if (listings != "minted" || githubpublish) { -%>
### Q: pdfLaTeX stops with "Invalid UTF-8 byte sequence (\lst@EC)" in a listing, or an umlaut is missing in it.

Under pdfLaTeX, the `listings` package reads a listing byte by byte, so a character outside ASCII has to be mapped to its LaTeX command.
The template does this for accented Latin letters and common punctuation with `literate=` in `\lstset` (search for `extendedchars` in `<%= filenames.main %>.tex`).
A character that is not in the table triggers the error and is dropped.
Add it with the same pattern, e.g., `{ő}{{\H{o}}}1` (the `1` is its width in characters).
LuaLaTeX reads UTF-8 directly and needs no table, which is why the table is inside `\ifpdftex`.
[listingsutf8](https://ctan.org/pkg/listingsutf8) helps with `\lstinputlisting` only, not with the `lstlisting` environment.

<% } -%>
### Q: How do I include an SVG file?

Convert it once to PDF with Inkscape (1.0 or later) and include the PDF with `\includegraphics`:

```bash
inkscape figure.svg --export-type=pdf --export-filename=figure.pdf
```

The [svg](https://ctan.org/pkg/svg) package automates this (`\includesvg{figure}` converts at every build), but it needs Inkscape on the machine that compiles and `--shell-escape`, so the conversion fails on Overleaf and in CI; the one-time conversion has neither constraint.
Text in the SVG stays as it is; the `--export-latex` option of Inkscape writes the text to a `.pdf_tex` file set by LaTeX in the document font instead (see the svg package manual for the `\includeinkscape` workflow).

### Q: How do I find the cause of a LaTeX error?

Run the compiler so that it stops at the first error instead of continuing with a damaged document:

```bash
<%= reallatexcompiler %> -halt-on-error --synctex=1 <% if (requiresShellEscape) { %>--shell-escape <% } %><%= filenames.main %>
```

The line starting with `!` in the output (and in `<%= filenames.main %>.log`) names the error, the following `l.<number>` line the line of the source.
`make log` shows only the relevant messages of the last run (using [texlogsieve](https://ctan.org/pkg/texlogsieve)).
For an interactive run, [texfot](https://ctan.org/pkg/texfot) wraps the compiler and prints only the lines that probably need a change in the source:

```bash
texfot <%= reallatexcompiler %> <% if (requiresShellEscape) { %>--shell-escape <% } %><%= filenames.main %>
```

Which tool fits which situation is compared in the [decision record on log filtering](https://github.com/latextemplates/gadr-latex-packages/blob/main/log-filtering.md).
Run `<%= bibrunner %> <%= filenames.main %>` to get the bibliography rendered (execute `<%= reallatexcompiler %>` afterwards).

If there is no PDF although the log shows only warnings, the compiler stopped on a missing file without an `!` line: search the end of the log for `not found`, `cannot find`, or `Fatal error`.
A missing font or encoding file is the usual cause (see the questions on `.enc` files and `LatinModernMath` below); warnings such as "THIS IS AN ALPHA VERSION" of a package are harmless.
<% if (githubpublish) { -%>
The `Check` workflow builds this template on every change, so a build that fails locally comes from the local TeX installation; compare with the PDF at <https://latextemplates.github.io/<%= templateRepo %>/> or build in the Docker image (see the Makefile).
<% } -%>

<% if (listings == "minted" || githubpublish) { -%>
### Q: I get `! Package minted Error: minted v3+ executable is not installed`

The complete output reads:

```text
! Package minted Error: minted v3+ executable is not installed, is not added to
 PATH, or is not permitted with restricted shell escape; or MiKTeX is being use
d with -aux-directory or -output-directory without setting a TEXMF_OUTPUT_DIREC
TORY environment variable.
```

The [minted] package needs Python and the Python package [latexminted].
The Docker image and Overleaf contain both.
For a local installation:

1. Install Python, e.g., `choco install python` on Windows.
2. Install or repair [latexminted]: `python -m pip install --force-reinstall latexminted` (see [minted#425](https://github.com/gpoore/minted/issues/425)).

<% if (githubpublish) { -%>
Without Python, use the `*-basic-listings*.tex` variant: it typesets source code with the [listings] package.
<% } else { -%>
Without Python, re-generate the template with `--listings=listings`: then, the [listings] package typesets source code.
<% } -%>

<% if (requiresShellEscape) { -%>
### Q: I cannot get minted to run. There is this `-shell-escape` warning.

Please ensure that your compilation command includes `-shell-escape`.
E.g., `lualatex -shell-escape -synctex=1 <%= filenames.main %>.tex`.
When compiling `<%= filenames.main %>.tex` with TeXStudio, you will see a dialog warning about overriding the compilation command.
Just answer "(a) allow for this document" and it will work.

<% } -%>
<% } -%>
### Q: How do I spell check a passage in another language?

Use the `\foreignlanguage{language}{text}` command.
LTeX+ will detect these elements and automatically switch the spell checker's language.
For example:

```latex
\foreignlanguage{english}{Therefore, our proposed approach will change the world.}
```

### Q: How do I add a word (e.g., the name of a tool) to the spell checkers?

Each spell checker reads its own word list; add the word as a new line:

| Spell checker | Word list |
| --- | --- |
| aspell (CI job `spell-check`, `make spellcheck-aspell`) | <% if (language == "en" || githubpublish) { %>`.aspell.en.pws`<% } %><% if (githubpublish) { %> (English), <% } %><% if (language == "de" || githubpublish) { %>`.aspell.de.pws`<% } %><% if (githubpublish) { %> (German)<% } %>; below the first line, no hyphenated words |
| [LTeX+] (VS Code) | <% if (language == "en" || githubpublish) { %>`.vscode/ltex.dictionary.en-US.txt`<% } %><% if (githubpublish) { %>, <% } %><% if (language == "de" || githubpublish) { %>`.vscode/ltex.dictionary.de-DE.txt`<% } %>; "Add to dictionary" in VS Code writes there |
<% if (documentclass != "mwe") { -%>
| TeXtidote (CI job `textidote`, `make spellcheck-textidote`) | `.textidote.dict` |
<% } -%>
| [typos](https://github.com/crate-ci/typos) (CI job `typos`) | `.typos.toml`, section `[default.extend-words]`, e.g., `Heros = "Heros"`; only needed if typos reports the word |

The word lists of aspell<% if (documentclass != "mwe") { %>, LTeX+, and TeXtidote<% } else { %> and LTeX+<% } %> contain the same words.
Instead of editing each of them, add the word to the aspell or the LTeX+ word list and run `make dictionaries`: it merges both and writes the word into all of them (hyphenated words not into aspell's).
On GitHub, the workflow `Dictionaries` does this after each push that changes one of these word lists and commits the result.
To remove a word, delete it from the aspell and the LTeX+ word list<% if (documentclass != "mwe") { %> and run `make dictionaries`<% } %>.
<% switch (documentclass) { case "lncs": -%>

### Q: Overleaf outputs a warning regarding the llncs class

Overleaf might output following warning:

> LaTeX Warning: You have requested, on input line 8, version
> 2018/03/10' of document class llncs, but only version 2004/08/17 v2.14
> LaTeX document class for Lecture Notes in Computer Science'
> is available.

The reason is that you did not use `llncs.cls` (included in your LaTeX distribution).
Please remove the file and update your LaTeX distribution.
<% break; case "ieee": -%>

### Q: I have questions on the IEEEtran class itself.

The author of the class offers a large FAQ at <http://www.michaelshell.org/tex/ieeetran/>.
Please read on there.
The other possibility is to execute `texdoc ieeetran` and read in the documentation.
For example, there is an explanation of how to typeset the affiliation information with four or more authors properly.

### Q: How are the two columns of the last page balanced?

The [flushend](https://ctan.org/pkg/flushend) package balances them automatically; no command in the text is needed.
An `\AtEndDocument` hook in the preamble (right after `\usepackage{flushend}`) activates flushend for the last page and, when the text ends in the first column, ends that column, so that flushend distributes the text over both columns.
If you do not want balanced columns, remove `\usepackage{flushend}` together with that hook.
If flushend produces odd spacing on the last page (IEEEtran's author warns about that for references), balance by hand instead: remove flushend and enable `\IEEEtriggeratref{N}` in front of `\bibliographystyle`, which starts a new column before reference `N`.

### Q: What does IEEE PDF eXpress need from the final PDF?

All fonts embedded, no Type 3 fonts, and the paper size of the call for papers.
The template meets the font requirements with both engines: pdfLaTeX embeds Type 1 fonts, LuaLaTeX embeds OpenType fonts (`pdffonts` lists them as "CID Type 0C").
The paper size is the `a4paper` or `letterpaper` option of `\documentclass`; most IEEE conferences want US letter.
Check with `pdffonts <%= filenames.main %>.pdf` (every row "emb yes", no "Type 3") and `pdfinfo <%= filenames.main %>.pdf` ("Page size").
<% break; case "ustutt": -%>

### Q: How to rename `thesis-example.tex`?

You probably don't want your document to be named `example`. In order to change this,
replace the term `thesis-example` by e.g., `thesis-topic-name` in the following locations:

| location                         | occurrence                                |
|----------------------------------|-------------------------------------------|
| `print-version--cover/cover.tex` | `\includegraphics{../thesis-example.pdf}` |
| `.gitignore`                     | `thesis-example.pdf`                      |
| `.gitignore`                     | `thesis-example*.png`                     |
| `Makefile`                       | `MASTER_TEX = thesis-example.tex`         |

### Q: The thesis is in English, but the title page and the Kurzfassung have to be in German. Which main file do I use?

`thesis-example-en.tex`: its title page is German anyway (the examination regulations prescribe it), the "Kurzfassung" is set in German with `\begin{otherlanguage}{ngerman}`, and everything else is English, including "Contents", "List of Figures", "Chapter", and "Figure".
To keep an existing German `thesis-example.tex` instead, put `\selectlanguage{english}` in front of `\tableofcontents`; all headings and captions from there on are English.

### Q: I get the error `Reload initiated (formats: otf,ttf,ttc); reason: Font "Inconsolatazi4" not found.`

Install package `inconsolata`
<% break; default: -%>
<% break; } -%>
<% if (isThesis) { -%>

### Q: How do I compile a single chapter?

In `chapters-<%= githubpublish ? 'en' : language %>/`, run `latexmk "10 - introduction"`; the result is `10-introduction.pdf`.
Each chapter file starts with `\documentclass[../<main file>]{subfiles}`, and the [subfiles](https://ctan.org/pkg/subfiles) package loads the preamble of that main file.
The `.latexmkrc` in the chapter directory takes the settings of the main directory and lets LaTeX find the packages, figures and the bibliography there.
References to other chapters show as `??` and the bibliography is not printed; the full document has them.
<% } -%>
<% if (githubpublish) { -%>

### Q: How can I synchronize updates from the template to my repository?

Set up the repository as described in the [advanced quick start](#advanced-quick-start): this template is the git remote `template`.
To get the latest template version, fetch and merge it:

```shell
git fetch template
git merge template/main
```

If you already have a repository, add the remote first: `git remote add template https://github.com/latextemplates/<%= templateRepo %>.git`.
Notes on syncing with the upstream repository [are available from GitHub](https://help.github.com/articles/syncing-a-fork/).
<% } -%>

### Q: I get the error `! pdfTeX error (font expansion): auto expansion is only possible with scalable fonts.`

Install the `cm-super` package using the MiKTeX package manager. Then, run `initexmf --mkmaps` on the command line. (Long description: <https://tex.stackexchange.com/a/324972/9075>)

### Q: I get `Package csquotes Error: Unbalanced groups or invalid nesting.` What can I do?

A: You have activated `\MakeOuterQuote{"}` and used some special babel command to allow hyphenation at other places as a dash. One example is writing `application"=specific`.
Now, you have to decide whether you want keep using plain quotes to enquote a word or use the special hyphenation command.
In other words: Do you want `"quote"` and `app\-lication\-specific` or `\enquote{quote} and  application"=specific`?

Note that this should not happen when the template is generated as the setting `tweakouterquote` ensures that these two options are mutually exclusive.

### Q: I need more space. What can I do?

The most simple solution to get more space is to exchange the font.

### Q: How can I reformat my `.tex` files?

Execute `latexindent -l -s -sl -w <%= filenames.main %>.tex`

Alternatively, execute `make format`.

### Q: How I want to obey the one-sentence-per-line rule. How to do?

See "How can I reformat my `.tex` files?"

<% if (documentclass == 'lncs') { -%>
### Q: Is it possible to have a footer indicating that the paper is intended to be submitted/submitted/published?

Activate the `llncsconf` package.
The possible options are listed in `<%= filenames.main %>.tex`.

<% } -%>
<% if (isPaper) { -%>
### Q: Is it possible produce a self-archiving version?

<% if (documentclass == "acmart") { -%>
Add the class option `authorversion` (see the comment at `\documentclass` in `<%= filenames.main %>.tex`).
<% } else { -%>
Use the [`authorarchive` package](https://ctan.org/pkg/authorarchive); `<%= filenames.main %>.tex` contains a commented example.
<% } -%>

### Q: How do I prepare the sources for arXiv?

arXiv publishes the uploaded sources, including all comments (such as TODOs and commented-out text).
[arxiv-latex-cleaner](https://github.com/google-research/arxiv-latex-cleaner) removes comments and unused files and can shrink images:

```bash
pip install arxiv-latex-cleaner
arxiv_latex_cleaner .
```

Upload the content of the created directory `../<name of this directory>_arXiv`.
See also ["arXiv"](#arxiv) above.

<% } -%>
### Q: Can I also write in German?

Yes. You can regenerate the template and choose "German" as language.

<% if (isThesis) { -%>
### Q: I was recommended the Harvard style

This template uses the alphabetic style.
That style is explained at the [biblatex documentation](http://texdoc.net/texmf-dist/doc/latex/biblatex/biblatex.pdf) on page 60:

> The alphabetic labels resemble a compact author-year
> style to some extent, but the way they are employed is similar to a numeric citation
> scheme. For example, instead of “Jones 1995” this style would use the label “[Jon95]”.
> “Jones and Williams 1986” would be rendered as “[JW86]”.

We are aware that the University of Stuttgart [recommends to use the Hardvard style](https://ilias3.uni-stuttgart.de/ilias.php?ref_id=12257&from_page=11895&obj_id=11896&cmd=layout&cmdClass=illmpresentationgui&cmdNode=dn&baseClass=ilLMPresentationGUI).
However, this style is not common in natural sciences and information science.

<% } -%>
<% if (githubpublish || (language == 'de')) { -%>
### Q: `ngerman-x-latest` is reported missing

Install the package `dehyph-exptl`.

<% } -%>
<% if (githubpublish) { -%>
### Q: I get ``! I can't find file `clmr28t10+20'.``

`latexmk` runs `latex`, which produces a DVI file (and not a PDF file), because it does not find its configuration.
Make sure that `.latexmkrc` is in the directory of the document.

<% } -%>
### Q: I get `Font "LatinModernMath-Regular" not found.`. What can I do?

Error message:

```text
luaotfload | db : Reload initiated (formats: otf,ttf,ttc); reason: Font "LatinModernMath-Regular" not found.
luaotfload | resolve : sequence of 3 lookups yielded nothing appropriate.

! Package fontspec Error: The font "LatinModernMath-Regular" cannot be found.
```

Install the package `lm-math` manually.

### Q: I get ``File `ushyphex.tex' not found.``

Install package `tugboat`.

<% if (isThesis) { -%>
### Q: I get `! Package fontspec Error: The font "LinuxLibertineO" cannot be found.`. What can I do?

Install the package `libertine` manually.

<% } -%>
### Q: I get `! Package fontspec Error: The font "TeXGyreTermes" cannot be found.`. What can I do?

Install the package `tex-gyre` and `tex-gyre-math` manually.

### Q: I get `! error:  (type 1): cannot find encoding file 'ntx-ot1-tlf.enc' for reading`. What can I do?

See <https://tex.stackexchange.com/a/240850/9075>: Install the packages `newpx` and `newtxsf` manually.

### Q: I get `! TeX capacity exceeded, sorry [main memory size=3000000].`. What can I do?

Follow the steps at <https://tex.stackexchange.com/a/548335/9075>

Try with following command

```bash
<%= reallatexcompiler %> -shell-escape --extra-mem-top=10000000 --synctex=1 <%= filenames.main %>.tex
```

See <https://tex.stackexchange.com/a/124206/9075> for details.

<% if (isThesis || feature.abbreviations) { -%>
### Q: `\glsunset{...}` or `\glsreset{...}` seem to do nothing. Why?

They only change the "already used" flag of an abbreviation; nothing is printed where they stand.
The effect shows at the next `\gls{...}` of that abbreviation: after `\glsunset{nlp}`, `\gls{nlp}` prints the short form; after `\glsreset{nlp}`, the long form.
Put them before that `\gls{...}` in the text, use the key from `abbreviations.tex` (`\newabbreviation{nlp}{NLP}{natural language processing}`), and compile twice (`latexmk` does), because the first-use information comes from the previous run.
`\glsresetall` after the abstract lets every abbreviation appear in its long form again in the main text.

<% } -%>
<% if ((documentclass == "scientific-thesis") && (githubpublish || (thesisvariant == "ustutt"))) { -%>
### Q: The thesis is in English, but the title page says "Masterarbeit" (or "Bachelorarbeit"). Why?

On the cover of the University of Stuttgart, the thesis type is the official German term of the examination regulations, also in an English thesis; see the [discussion at the cover package](https://github.com/latextemplates/scientific-thesis-cover/pull/10).
If your university wants it in English, set the type as free text in the options of `scientific-thesis-cover` in the main file: `type={Master Thesis}` instead of `type=master`.

### Q: I write my thesis at ISTE (University of Stuttgart). What do I set?

- Cover (options of `scientific-thesis-cover` in the main file): `institute=istesqa` prints the Institute of Software Engineering with the department Software Quality and Architecture, `institute=iste, department={Empirical Software Engineering}` another department; `type=forschungsprojekt` prints "Bachelor-Forschungsprojekt Informatik", `type=studienprojektse` "Studienprojekt Software Engineering", `type=bachelor` and `type=master` the theses.
  The [cover package](https://github.com/latextemplates/scientific-thesis-cover#options) lists all keys.
  Any other institute, department, or type is free text in curly braces, `\\` starts a new line: `institute={Institute of Software Engineering\\Empirical Software Engineering}`.
- Times as text font and roman page numbers for the front matter are generator options.
  Generate an own copy of the template with the [latex template generator]:

  ```bash
  npx -p yo -p generator-latex-template -c 'yo latex-template <%= regenerateOptions %> --font=times --pagenumbering=roman'
  ```

  The generator asks for the remaining options (institution: University of Stuttgart; language; package for source code).
- The German Kurzfassung stays the appendix at the end of the thesis.

<% } -%>
<% if (isThesis) { -%>
### Q: Why are the pages numbered continuously, without roman numerals for the front matter?

ISO 7144 ("Presentation of theses and similar documents") numbers the pages consecutively with arabic numerals from the title page on, and the doctoral regulations of the University of Stuttgart require that.
Furthermore, the page number in the PDF viewer then equals the printed one, and a page reference is unambiguous.
See the [decision record](https://github.com/latextemplates/generator-latex-template/blob/main/docs/decisions/0027-number-pages-continuously.md).
If your institution wants roman numerals for the front matter, put `\frontmatter` before the title page and `\mainmatter` before the first chapter of the main file, or generate an own copy of the template with the [latex template generator]:

```bash
npx -p yo -p generator-latex-template -c 'yo latex-template <%= regenerateOptions %> --pagenumbering=roman'
```

<% } -%>
<% if (documentclass == "scientific-thesis") { -%>
### Q: How do I change the font of the table of contents?

With KOMA-Script commands in the preamble of the main file (next to `\setkomafont{disposition}`); the `tocloft` package is not needed and does not go well with KOMA-Script.
The chapter entries use the font element `chapterentry`, the lower levels are set by `\DeclareTOCStyleEntries`:

```latex
\setkomafont{chapterentry}{\sffamily\bfseries\large}
\DeclareTOCStyleEntries[entryformat=\sffamily\large,pagenumberformat=\sffamily]{tocline}{section}
\DeclareTOCStyleEntries[entryformat=\sffamily,pagenumberformat=\sffamily]{tocline}{subsection,subsubsection}
```

The template sets all entries and their page numbers in the sans-serif font of the headings; see the KOMA-Script manual (`texdoc scrguide`, section on `tocbasic`) for `numwidth`, `indent`, `pagenumberformat`, and the other keys.

<% } -%>
### Q: How do I speed up compilation with a precompiled preamble?

With pdfLaTeX, the preamble of `<%= filenames.main %>.tex` can be dumped into a format file once ([mylatex](https://ctan.org/pkg/mylatex), part of TeX Live); later runs load the format instead of reading all packages, which saved 26 % per run for the example thesis.

```bash
pdflatex -ini "&pdflatex" mylatex.ltx <%= filenames.main %>
pdflatex "&mylatex" <%= filenames.main %>
```

Caveats: a run with the format skips the preamble of the `.tex` file, so after every change to the preamble, and after a TeX Live update, the first command has to be repeated; otherwise the change is silently ignored.
Additions placed after a line containing only `% mylatex` (put it right before `\begin{document}`) are read anyway, so new packages and macros can go there while writing.
`latexmk` does not rebuild the format, so this is for runs by hand while writing; `latexmk` builds the final version as usual.
The file `mylatex.fmt` (about 14 MB) is a build product and in `.gitignore`.
LuaLaTeX<% if (reallatexcompiler.startsWith("lualatex")) { %> (the default of this template)<% } %> cannot dump its preamble: Lua states and the loaded fonts are not part of a format.
The other ways to shorten the edit-compile loop, with measurements, are in the decision record [How to speed up compilation](https://github.com/latextemplates/gadr-latex-packages/blob/main/compilation-speed.md).

<% if (bibtextool == 'biblatex') { -%>
### Q: How do I change the citation style (APA, Chicago, IEEE, ...)?

The bibliography is typeset by [biblatex] with its built-in styles: `<%= authoryear ? "authoryear" : (documentclass == "lncs" ? "lncs" : "alphabetic") %>` here<% if (!authoryear && documentclass != "lncs") { %> (`--authoryear` at generation time switches to `authoryear`)<% } %>.
These styles are generic and complete; they follow no published style guide, which is fine unless a department or a journal prescribes one.
To switch to a prescribed style, replace the `bibstyle` and `citestyle` options in the `\usepackage[...]{biblatex}` block of `<%= filenames.main %>.tex` by the style's option, e.g., `style=apa` ([biblatex-apa](https://ctan.org/pkg/biblatex-apa)) or `style=ieee` ([biblatex-ieee](https://ctan.org/pkg/biblatex-ieee)); Chicago comes as its own package ([biblatex-chicago](https://ctan.org/pkg/biblatex-chicago)), which is loaded instead of biblatex.
The options `minalphanames` and `maxalphanames` belong to the `alphabetic` style and have to go.
Rendered examples of each style and the trade-offs are in the decision record [How to cite in a given citation style](https://github.com/latextemplates/gadr-latex-packages/blob/main/citation-styles.md).

<% } -%>
### Q: There is an output that biber/biblatex too old

See installation hints of how to update them at different systems.

### Q: MiKTeX complains about missing `.sty` files.

Use the [MiKTeX console](https://miktex.org/howto/miktex-console) to refresh the package index.
Then, automatic installation should work again.

### Q: How to include Excel charts properly?

1. Select the Excel chart you want to use.
2. Print to PDF with the option "Print Selected Chart".
3. Remove empty space of the created PDF page with `pdfcrop chart.pdf chart_cropped.pdf` (install via MikTeX first, if not available; check via `pdfcrop --version`).
4. Use [pdfscissors](https://sites.google.com/site/pdfscissors) to crop the borders and title (maybe you have to allow <https://sites.google.com> in the Java security center in the control panel).
5. Include the PDF in LaTeX via `\includegraphics{chart_cropped.pdf}`.

<% if (uml == "tikz-uml") { -%>
### Q: Overleaf complains about a missing `tikz-uml.sty`.

`tikz-uml` is not part of TeX Live; locally it is provided as a git submodule placed on the `TEXINPUTS` search path (see "UML diagram example" above).
Overleaf does not fetch git submodules, so `tikz-uml.sty` is unavailable there.
Download `tikz-uml.sty` from the [tikz-uml repository](https://plmlab.math.cnrs.fr/tikzuml/tikzuml) and upload it into your Overleaf project, next to your main `.tex` file; the UML example then compiles.
Without it, the example is skipped automatically and the rest of the document still builds.

<% } -%>
<%#
### Q: My Paderborn title page is strange. The boxes seem to be located arbitrarily.

Just run pdflatex again.
-%>
<% if (isThesis) { -%>
### Q: How do I change the appearance of chapter headings?

Look for `% Code for my fancy chapters.` in your main `.tex` file and play around with parameters.

### Q: How do I let section headings stick out into the left margin?

Add `\RedeclareSectionCommand[indent=-1cm]{section}` to the preamble; `indent` is the KOMA-Script option for that, the same works for `subsection`, `paragraph`, etc.
A negative `\hspace*` in `\addtokomafont{section}` achieves a similar effect, but belongs to the font setting and is not applied to all headings consistently.

### Q: Aren't there other templates?

Sure. The [Hagenberg Thesis Document Collection](https://github.com/Digital-Media/HagenbergThesis) seems to be the most promising.
However, they currently do not support microtype and not the cover of the University of Stuttgart.

We are collecting alternatives at the issue [#25](https://github.com/latextemplates/scientific-thesis-template/issues/25) and plan to add a comparison to each other template.

### Q: Do I have to do something special for the final version?

- If you included some version control statements, please remove them. Currently, the template does not support any, but it used to support SVN.
- By using `\largepage` and `\shortpage`, single lines at the bottom or at the top of the page can be manually fixed.
<% if (todo == "zebra") { -%>
- Check the list of notes at the end of the PDF. Then switch to `\usepackage[final]{zebra}` in your main `.tex` file (the line is there as a comment): this hides all notes and the list.
<% } else { -%>
- Search the PDF for "TODO" or similar things.<% if (todo == "todonotes") { %> Remove `\usepackage{<% if (latexcompiler != "pdflatex") { %>lua<% } %>todonotes}` in your main `.tex` file.<% } %>
<% } -%>
- Uncomment `\phfDisableCommentingCommands` in your main `.tex` file to hide all edits and comments made with `\FA{...}`.
- Ensure that you run `lualatex` at least three times and that there are no "undefined references".
- The margins are intended for good screen reading. **Do not change them** (or do exactly know what you are doing).

<% } -%>
<% if (uml == "plantuml") { -%>
### Q: `<%= filenames.main %>.tex` does not compile: ``File `<%= filenames.main %>-plantuml.latex' not found. \end{plantuml}``. What can I do?

You did not setup the [plantuml package](https://www.ctan.org/pkg/plantuml) correctly.
Please head to <https://koppor.github.io/plantuml/> for installation instructions.

<% } -%>
<% } -%>
<% if (documentclass == "mwe") { -%>
## FAQs

<% if (listings != "minted" || githubpublish) { -%>
### Q: pdfLaTeX stops with "Invalid UTF-8 byte sequence (\lst@EC)" in a listing, or an umlaut is missing in it.

Under pdfLaTeX, the `listings` package reads a listing byte by byte, so a character outside ASCII has to be mapped to its LaTeX command.
The template does this for accented Latin letters and common punctuation with `literate=` in `\lstset` (search for `extendedchars` in `<%= filenames.main %>.tex`).
A character that is not in the table triggers the error and is dropped.
Add it with the same pattern, e.g., `{ő}{{\H{o}}}1` (the `1` is its width in characters).
LuaLaTeX reads UTF-8 directly and needs no table, which is why the table is inside `\ifpdftex`.
[listingsutf8](https://ctan.org/pkg/listingsutf8) helps with `\lstinputlisting` only, not with the `lstlisting` environment.

<% } -%>
### Q: How do I include an SVG file?

Convert it once to PDF with Inkscape (1.0 or later) and include the PDF with `\includegraphics`:

```bash
inkscape figure.svg --export-type=pdf --export-filename=figure.pdf
```

The [svg](https://ctan.org/pkg/svg) package automates this (`\includesvg{figure}` converts at every build), but it needs Inkscape on the machine that compiles and `--shell-escape`, so the conversion fails on Overleaf and in CI; the one-time conversion has neither constraint.
Text in the SVG stays as it is; the `--export-latex` option of Inkscape writes the text to a `.pdf_tex` file set by LaTeX in the document font instead (see the svg package manual for the `\includeinkscape` workflow).

### Q: How do I find the cause of a LaTeX error?

Run the compiler so that it stops at the first error instead of continuing with a damaged document:

```bash
<%= reallatexcompiler %> -halt-on-error --synctex=1 <% if (requiresShellEscape) { %>--shell-escape <% } %><%= filenames.main %>
```

The line starting with `!` in the output (and in `<%= filenames.main %>.log`) names the error, the following `l.<number>` line the line of the source.
`make log` shows only the relevant messages of the last run (using [texlogsieve](https://ctan.org/pkg/texlogsieve)).
For an interactive run, [texfot](https://ctan.org/pkg/texfot) wraps the compiler and prints only the lines that probably need a change in the source:

```bash
texfot <%= reallatexcompiler %> <% if (requiresShellEscape) { %>--shell-escape <% } %><%= filenames.main %>
```

Which tool fits which situation is compared in the [decision record on log filtering](https://github.com/latextemplates/gadr-latex-packages/blob/main/log-filtering.md).
Run `<%= bibrunner %> <%= filenames.main %>` to get the bibliography rendered (execute `<%= reallatexcompiler %>` afterwards).

If there is no PDF although the log shows only warnings, the compiler stopped on a missing file without an `!` line: search the end of the log for `not found`, `cannot find`, or `Fatal error`.
A missing font or encoding file is the usual cause (see the questions on `.enc` files and `LatinModernMath` below); warnings such as "THIS IS AN ALPHA VERSION" of a package are harmless.
<% if (githubpublish) { -%>
The `Check` workflow builds this template on every change, so a build that fails locally comes from the local TeX installation; compare with the PDF at <https://latextemplates.github.io/<%= templateRepo %>/> or build in the Docker image (see the Makefile).
<% } -%>

### Q: How do I spell check a passage in another language?

Use the `\foreignlanguage{language}{text}` command.
LTeX+ will detect these elements and automatically switch the spell checker's language.
For example:

```latex
\foreignlanguage{english}{Therefore, our proposed approach will change the world.}
```

### Q: How do I add a word (e.g., the name of a tool) to the spell checkers?

Each spell checker reads its own word list; add the word as a new line:

| Spell checker | Word list |
| --- | --- |
| aspell (CI job `spell-check`, `make spellcheck-aspell`) | <% if (language == "en" || githubpublish) { %>`.aspell.en.pws`<% } %><% if (githubpublish) { %> (English), <% } %><% if (language == "de" || githubpublish) { %>`.aspell.de.pws`<% } %><% if (githubpublish) { %> (German)<% } %>; below the first line, no hyphenated words |
| [LTeX+] (VS Code) | <% if (language == "en" || githubpublish) { %>`.vscode/ltex.dictionary.en-US.txt`<% } %><% if (githubpublish) { %>, <% } %><% if (language == "de" || githubpublish) { %>`.vscode/ltex.dictionary.de-DE.txt`<% } %>; "Add to dictionary" in VS Code writes there |
<% if (documentclass != "mwe") { -%>
| TeXtidote (CI job `textidote`, `make spellcheck-textidote`) | `.textidote.dict` |
<% } -%>
| [typos](https://github.com/crate-ci/typos) (CI job `typos`) | `.typos.toml`, section `[default.extend-words]`, e.g., `Heros = "Heros"`; only needed if typos reports the word |

The word lists of aspell<% if (documentclass != "mwe") { %>, LTeX+, and TeXtidote<% } else { %> and LTeX+<% } %> contain the same words.
Instead of editing each of them, add the word to the aspell or the LTeX+ word list and run `make dictionaries`: it merges both and writes the word into all of them (hyphenated words not into aspell's).
On GitHub, the workflow `Dictionaries` does this after each push that changes one of these word lists and commits the result.
To remove a word, delete it from the aspell and the LTeX+ word list<% if (documentclass != "mwe") { %> and run `make dictionaries`<% } %>.

<% } -%>
<% if (githubpublish && (documentclass == "ieee")) { -%>
## `compsocconf` option is not needed any more

Some conferences distribute a `IEEEtran.cls` V1.7a dated 2007 and a parameter `compsocconf`.
**The parameter `compsocconf` was NEVER included in Michael Shell's `IEEEtran.cls` file. It is unclear, who did this patch and why it is around in the wild.**

The most recent version is V1.8b and automatically distributed over CTAN, because it is actively maintained by Michael Shell at <http://www.michaelshell.org/tex/ieeetran/>.
A full changelog is available at <http://mirror.ctan.org/tex-archive/macros/latex/contrib/IEEEtran/changelog.txt>.

```text
 2014/09/17 V1.8a (MDS) changes:

 1) Extensive rework of the compsoc mode to comply with the latest standards
    of the IEEE Computer Society.
```

The class parameter `compsocconf` never existed officially.
One has to use `conference, compsoc`, because the parameters are "orthogonal": Either "conference" or "journal", either "compsoc" or not.
With a modern IEEEtran.cls, you'll get

```text
LaTeX Warning: Unused global option(s):
    [compsocconf].
```

## `compsoc` option is not needed any more

IEEE distributes their templates at <https://www.ieee.org/conferences_events/conferences/publishing/templates.html>.
With the update of July 2017, the archive <https://www.ieee.org/documents/ieee-latex-conference-template.zip> contains both `bare_conf.tex` and `bare_conf_compsoc.tex`.
Thus, the conference should state which option to use.

All in all, the distributions of IEEEtran from 2007 are roughly equivalent to `\documentclass[conference]{IEEEtran}` (and version V1.8b), which **does not comply** with IEEE's rules for computer science conferences, because the `compsoc` option is missing.

Hence, **double check with your conference whether you have to use `compsoc` or not.**

Statement from IEEE:

> Please note that, as stated on the webpage <https://www.ieee.org/conferences_events/conferences/publishing/templates.html>. "IEEE does not require a specific format for their conference articles". Thus, we dot not purport that the "compsoc" is a requirement for publishing conference papers with us.

## Note on the reference style

[comparison-reference-guide-bibtex.pdf](https://latextemplates.github.io/<%= templateRepo %>/comparison-reference-guide-bibtex.pdf) shows every example of the [IEEE Reference Guide](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE_Reference_Guide.pdf) (V 3.28.2025) next to the output of `IEEEtranN-doi.bst`, so that the two can be compared.
[comparison-reference-guide-biblatex.pdf](https://latextemplates.github.io/<%= templateRepo %>/comparison-reference-guide-biblatex.pdf) does the same for `biblatex-ieee` as distributed by TeX Live.
The documents and the entries come from [biblatex-ieee](https://github.com/koppor/biblatex-ieee) (directory `ieee-reference-guide/`); the `reference-guide` job of `check.yml` builds them.

<% } -%>
## Further information

<% if (!isThesis) { -%>
- New to LaTeX? See the [LaTeX setup guide](https://github.com/latextemplates/scientific-thesis-template/blob/main/docs/latex-setup.md) for installing LaTeX and an editor.
<% } -%>
<% if (documentclass == 'lncs') { -%>
- tex.stackexchange.com questions regarding LNCS: <https://tex.stackexchange.com/questions/tagged/lncs>
- Original LNCS documentation (without the improvements): [llncsdoc.pdf](https://mirrors.ctan.org/macros/latex/contrib/llncs/llncsdoc.pdf) from the [llncs CTAN package](https://ctan.org/pkg/llncs). The old `llncs.dem` demonstration is no longer part of that package; the official sample paper (`samplepaper.tex`) is contained in Springer's [LaTeX2e Proceedings Templates (zip)](https://www.springer.com/gp/computer-science/lncs/conference-proceedings-guidelines).
<% } -%>
<% if (githubpublish) { -%>
- Why the templates use which packages: [decision records of the template generator](https://github.com/latextemplates/generator-latex-template/tree/main/docs/decisions)
<% } -%>
- Common questions of LaTeX beginners: the list of [often referenced questions on TeX.SE](https://tex.meta.stackexchange.com/q/2419/9075) and Barbara Beeton: [What every LaTeX newbie should know](https://tug.org/tug2023/files/fr-04-beeton-newbie/beeton-newbie-preprint.pdf) (TUG 2023).
- For German users, go to <https://texfragen.de/>.
- Frank Mittelbach with Ulrike Fischer: [The LaTeX Companion](https://www.latex-project.org/news/2023/03/17/TLC3/) is the ultimate guide for LaTeX: The authors went through all packages offered by [CTAN](https://ctan.org/), selected the most promising ones, described them, and provide minimal working example for each of it.
- Lutz Hering, Heike Hering: [How to Write Technical Reports](https://doi.org/10.1007/978-3-540-69929-3), Springer, 2010; also available in German [Technische Berichte - verständlich gliedern, gut gestalten, überzeugend vortragen](https://doi.org/10.1007/978-3-8348-8317-9). - Highly recommended, because it guides through all aspects of a report (such as a Master Thesis).
- Marcus Deininger et al.: [Studienarbeiten - Ein Leitfaden zur Erstellung, Durchführung und Präsentation wissenschaftlicher Abschlussarbeiten am Beispiel Informatik](https://vdf.ch/studienarbeiten.html?author_id=2877), vdf. - Recommended as guideline for planning and working on the whole thesis.
- Charles Lipson, [Cite Right, Second Edition: A Quick Guide to Citation Styles--MLA, APA, Chicago, the Sciences, Professions, and More](http://www.press.uchicago.edu/ucp/books/book/chicago/C/bo10702043.html), Chicago Guides to Writing, Editing, and Publishing, 2011. - Recommended in case you are unsure about how to correctly cite something.
- Other templates: <https://latextemplates.github.io/>

<% if (documentclass == "ustutt") { -%>
## Printing the dissertation

The dissertation is laid out for an A5 book: `paper=a5`, two-sided, with the inner margin narrower than the outer one.
We had good experiences with the print-on-demand service [BoD – Books on Demand](https://www.bod.de); its page [Buch gestalten](https://www.bod.de/buch/buch-gestalten) describes what the files need.

- **Front matter:** A book starts with four unnumbered pages, the [Titelei](https://www.bod.de/buch/buch-gestalten#c497): half-title (Schmutztitel), a blank page, title page, and imprint (Impressum, with the ISBN and the publisher). Check with the publisher and the doctoral regulations whether the title page of the submitted version can stay.
- **Interior:** One page per PDF page (not two pages side by side), no crop marks. Bleed (5 mm on each side) is only needed if a figure reaches the edge of the page. Images need at least 300 dpi, line art without gray values 1200 dpi; RGB images can stay RGB, the printer converts them.
- **Cover:** [`print-version--cover/cover.tex`](print-version--cover/) builds the cover (back, spine, front) with the [bookcover](https://ctan.org/pkg/bookcover) class. The front shows the first page of `thesis-example.pdf`, so cover and title page match.
  - `spinewidth` depends on the number of pages and the paper; take it from the cover calculator of the printer (BoD: "Coverberechnung"). `coverwidth=14.80cm` and `coverheight=21cm` are A5, `bleedwidth=0.50cm` is the bleed.
  - Replace `barcode.png` with the ISBN barcode you get from the publisher and `publisher-logo.pdf` with the publisher's logo (or use the commented variant without logo).
  - Adjust name, title, and year on the spine.
- **Spine only:** [`print-version--spine/spine.tex`](print-version--spine/) typesets the spine alone, e.g., for a bookbinder. For a print-on-demand book, the spine is part of `cover.pdf`.

<% } -%>
## License

The license of this work is [0BSD](https://spdx.org/licenses/0BSD.html) which corresponds to "public domain".
Any derived work can freely be relicensed and can omit original copyright and license information.
<% if (documentclass == "ustutt") { -%>

### Exceptions

- `ustutt-logo.pdf` is restricted. See section "Verwendung des Logos bei Abschlussarbeiten wie Dissertationen, Bachelor- und Masterarbeiten sowie Hausarbeiten" at <https://www.beschaeftigte.uni-stuttgart.de/uni-services/oeffentlichkeitsarbeit/corporate-design/logo-und-schrift/> for details.
<% } -%>
<% if (documentclass == "scientific-thesis") { -%>

### Exceptions

The logos are trademarks of the universities: use them only on the title page of a thesis submitted there, so that the thesis is not mistaken for a publication of the university.

- `figures/uhh-logo.pdf` is the logo of the Universität Hamburg, converted from [UHH Universität Hamburg Logo mit Schrift 2010 Farbe CMYK.svg](https://commons.wikimedia.org/wiki/File:UHH_Universit%C3%A4t_Hamburg_Logo_mit_Schrift_2010_Farbe_CMYK.svg) (public domain, via Wikimedia Commons).
- `figures/thu-logo.png` is [THU Logo Subline deutsch RGB.png](https://commons.wikimedia.org/wiki/File:THU_Logo_Subline_deutsch_RGB.png) by Hochschule Ulm, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), via Wikimedia Commons.
<% } -%>

<% if (bibtextool == "biblatex") { -%>
[biber]: https://www.ctan.org/pkg/biber
<% } -%>
[biblatex]: http://tex.stackexchange.com/tags/biblatex/info
<% if (bibtextool == "biblatex") { -%>
[bibtex]: https://www.ctan.org/pkg/bibtex
<% } -%>
[booktabs]: https://ctan.org/pkg/booktabs
[<%= crossref %>]: https://ctan.org/pkg/<%= crossref %>
[csquotes]: https://www.ctan.org/pkg/csquotes
[hypcap]: https://www.ctan.org/pkg/hypcap
[hyperref]: https://ctan.org/pkg/hyperref
[latexindent]: https://ctan.org/pkg/latexindent
[latexmk]: http://tex.stackexchange.com/tags/latexmk/info
[listings]: https://ctan.org/pkg/listings
[lualatex]: http://www.luatex.org/
[microtype]: https://ctan.org/pkg/microtype
[minted]: https://ctan.org/pkg/minted
<% if (documentclass == "lncs") { -%>
[natbib]: https://ctan.org/pkg/natbib
<% } -%>
[paralist]: https://www.ctan.org/pkg/paralist
[pdfcomment]: https://www.ctan.org/pkg/pdfcomment
[upquote]: https://www.ctan.org/pkg/upquote

[JabRef]: https://www.jabref.org
<% if (!isThesis) { -%>
[LanguageTool]: https://languagetool.org/
<% } -%>
[latex template generator]: https://www.npmjs.com/package/generator-latex-template
[LTeX+]: https://marketplace.visualstudio.com/items?itemName=ltex-plus.vscode-ltex-plus
[latexminted]: https://pypi.org/project/latexminted/
[Sumatra PDF]: https://www.sumatrapdfreader.org/free-pdf-reader
<% if (documentclass == 'lncs') { -%>

[llncs2e.zip]: ftp://ftp.springernature.com/cs-proceeding/llncs/llncs2e.zip
<% } -%>

<!-- disable markdown-lint rules contradicting our writing of FAQs -->
<!-- markdownlint-disable-file MD001 MD013 MD026 -->
