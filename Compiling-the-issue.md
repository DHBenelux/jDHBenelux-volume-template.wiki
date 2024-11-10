The template currently does not compile the Volume as a whole, automatically. The table of contents needs to be generated manually, individual contributions need to be given the right page numbers, and PDFs of the individual contributions (+ paratext and front matter) need to be merged into a single PDF.

To edit the ToC, add the right page numbers to each of the essays, and generate the volume's full PDF, follow the following steps.

### Update the Table of Contents
In [`toc.tex`](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/main/toc.tex):
1. replace the [generic introduction information](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L21) with the actual title of the Volume's introduction 
2. replace the [dummy title and author information](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L29-L44) with the relevant information for the Volume's contributions (adding more if necessary)
3. Using `\\`, add line breaks wherever necessary (titles and authors)
4. If the Table of Contents itself (i.e., everything **before** the empty `\section{}` pages described in the Note below) has an **even** number of pages, add a blank page by [uncommenting lines 15-18](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/2da0936e844ab3aadb16520f540ddbbcd0ec9f8b/toc.tex#L15-L18). This ensures that every new paper starts on a recto page (given that the volume's cover page is considered a recto).

**Note** that after the Table of Contents proper, the `toc.tex` file creates pages for every item listed in the ToC itself. This is perfectly normal, and exactly what the `toc.tex` file is supposed to do. What we're doing in the `\begin{document}` ([from line 18 down](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L18-L44)) is using `\section{}` to create a page for every contribution that needs to be referenced in the Table of Contents, and giving that `\section{}` a pagenumber with `\MyCmd{}`. And that’s then what `\tableofcontents` uses ([line 9](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L9)) to generate the ToC itself. Of course: we don't need those extra pages in our volume, so they can be left out when marging the PDF (see below).

### Generate the right page numbers in each contribution
Going through the contributions one by one (from the Editors' Preface to the last essay), add the correct page number to each `main.tex` file:
1. Add `\setcounter{page}{}` right under `\begin{document}`, and write the contribution's starting page number in that function's {curly brackets}. E.g., when a contribution is supposed to start on page `3`, write: `\setcounter{page}{3}`
2. Check the contribution's last page number (`n`). 
   * **IF** the last page number is an **even** number, the next contribution will start at `n+1`
   * **IF** the last page number is an **uneven** number, add a blank page (see below). The next contribution will start at `n+2`
3. Move on to the next contribution, and restart at step 1.

For contributions that end in an uneven number, add an extra, blank page by pasting the following code right before `\end{document}`:
```
\clearpage
\thispagestyle{empty}
\hfill
\clearpage
```

**Note** that the front matter (preface, introduction) is page numbered [using roman numerals](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L10), while the body (essays) [uses arabic numerals](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L28), and that their respective `\pagenumbering{}` commands (in the [`toc.tex`](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L10)) reset the numbering. This means that both the preface and the first essay start at page 'one' (respectively numerals `i` and `1`). This also makes explicitly writing `\setcounter{page}{1}` redundant in for these specific contributions.

### Add the page numbers 
Next (or: in between editing individual contributions in the previous step), add the relevant page numbers to the [`toc.tex`](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/main/toc.tex) by replacing the number in the relevant `\MyCmd{}` command. This is the `MyCmd{}` that occurs right **before** the contribution's `\section{}`. 

For example: in the template, `MyCmd{1}` in [line 18](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L18) contains the page number for the preface referenced [in line 19](https://github.com/DHBenelux/jDHBenelux-volume-template/blob/60b0e9a2819cb1d16589b35bf6ad42518062e29b/toc.tex#L19)

### Merge the PDFs
When everything is done (all contributions copy edited; all front mater and other paratext completed; all page numbers and blank pages added), compile each individual document, and download the PDF. This is (in that order):

1. `front.tex` (title page, colofon)
2. `toc.tex` (table of contents)
3. `preface-editors > main.tex` (the editors' preface)
4. `preface-guest-editors > main.tex` (the introduction)
5. `[essay dir] > main.tex` (all essays)
  
Then, merge all PDF files. You can probably find dedicated software for this, but on Mac this is as easy as:
1. Open the first document in Preview, making sure that the `View > Thumbnails` option is checked
2. Open the next document in Preview (also with `Thumbnails`)
3. Select all thumbnails of that next document, and drag them to the (bottom of the) thumbnail section of the first document
4. Repeat steps 2-3 until all documents are processed
5. Save the first document.

When you reach the Table of Contents, be sure to **only** include the Table of Contents pages, and **not** the rest of the PDF's pages for the `\section{}`s. If you are using the Mac method above, you can **just select the relevant thumbnails** and drag those into the 'volume' document.
