---
title: LaTeX Typesetting
permalink: /LaTeX_Typesetting/
---

Usage Details
-------------

### Bibtex vs Biber

Are you still having trouble with special characters?

My setup: OS: Ubuntu (14.04 LTS) IDE: TexMaker (4.1) Bib front-end: biblatex Bib back-end: biber (from Universe repo via apt-get) bib(la)tex config: "biber %" Quick-Build config: "latex, bib(la)tex, latex (x2), view pdf" and I'm not having any problems.

This will fail if I use the obsolete bibtex backend, as it is pretty much ASCII-only (any UTF-8 in the \*.bib makes it explode).

Biber hasn't been packaged for Precise, so you'll need to compile from source, retrieve through tug.org, or find a backport (sourceforge) if you're using 12.04.

On 12.04, apt-cache show biblatex yields: Config-Version: 1.7-1 Recommends: biber (\>= 0.9.6)

From the biber documentation:

-   <http://i.stack.imgur.com/4O4Gx.png>
-   <http://sourceforge.net/projects/biblatex-biber/files/biblatex-biber/1.0/documentation/biber.pdf/download>

...so this should do it: <http://sourceforge.net/projects/biblatex-biber/files/biblatex-biber/0.9.9/binaries/Linux/>

<http://tex.stackexchange.com/questions/25701/bibtex-vs-biber-and-biblatex-vs-natbib>

<http://tex.stackexchange.com/questions/37095/compatibility-of-bibtex-and-biblatex-bibliography-files>

<http://tex.stackexchange.com/questions/8411/what-is-the-difference-between-bibtex-and-biblatex>

<http://tex.stackexchange.com/questions/5091/what-to-do-to-switch-to-biblatex>

<http://biblatex-biber.sourceforge.net/>

<http://en.wikipedia.org/wiki/Biber_(LaTeX)>
