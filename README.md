# The Vatican Council, the Syllabus, the Immaculate Conception and the Tridentine Profession of Faith, from *Dogmatic Canons and Decrees* (1912): a corrected text from two scans

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762101.svg)](https://doi.org/10.5281/zenodo.24762101)

The dogmatic decrees of the First Vatican Council (1870), the Constitution on the Catholic Faith (*Dei Filius*) and the First Constitution on the Church of Christ (*Pastor Aeternus*), in Cardinal Manning's translation. With them, the Syllabus of Errors of Pius IX (1864) in the translation authorized by Cardinal McCabe, Archbishop of Dublin; the definition of the Immaculate Conception (1854); and the Profession of the Tridentine Faith (1564). All are from *Dogmatic Canons and Decrees*, a collection of "authorized translations" published in New York in 1912.

The book's first part, the dogmatic decrees of the Council of Trent, is in Waterworth's translation; for those, see the companion repository `council-of-trent-waterworth`, which gives the whole Council.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 12,000 words, in 5 texts.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, and breaks words across lines. You can read the scans, but you cannot easily search, quote, reuse or
study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. The edition, the scans and every step of the method are
recorded below, so the text can be checked against the page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

## Source

- **Edition:** *Dogmatic Canons and Decrees: Authorized Translations of the Dogmatic Decrees of the Council of Trent, the Decree on the Immaculate Conception, the Syllabus of Pope Pius IX, and the Decrees of the Vatican Council* (New York: Devin-Adair, 1912), with the imprimatur of Cardinal Farley. Published before 1931, it is in the public domain in the United States.
- **Scans** on the Internet Archive:
  - https://archive.org/details/dogmaticcanonsan00unknuoft
  - https://archive.org/details/dogmaticcanonsde0000unse

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters` (the five texts), each with `title`, `subtitle` and `paragraphs`; a paragraph beginning `## ` is a heading |
| `book.txt` | The same, as plain text |

## Method

The five texts were found in each scan by their headings and cut from the book's Trent section before them and its index after them. Running heads, page numbers and words broken across lines were removed, and the OCR of the two scans was compared word by word, a text at a time: where they disagree, the reading that is more often a real word is kept. Headings in capitals (the Syllabus's ten sections, the chapters and canons of the Vatican constitutions) were kept as headings, joined where the book prints one over several lines. The decorated first words of the Profession of Faith, which both scans misread, were restored as "I, N., with a firm faith".

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `dogmaticcanonsan00unknuoft` | 3.29% |
| The Internet Archive's OCR of scan `dogmaticcanonsde0000unse` | 3.46% |
| **This text** | **0.98%** |

This is a rough upper bound on the errors: it also counts Latin and names. The scans' OCR also covers the book's Trent section and index.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain.** With only two scans, fewer errors could be removed than in the companion repositories. The text has not yet been proofread in full by a person. Corrections are welcome.
- The book gives only the defining part of the bull *Ineffabilis Deus*, not the whole bull.
- Page numbers are not recorded.

## Versions

- **v0.2** (December 2026): 1 footnote that had run into the text as paragraphs of bare citations was removed, and any sentence a note split across a page was joined again; 1 spot where a note or a running head was glued into a sentence was corrected from the other scans' reading.
- **v0.1** (December 2026): first release.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762101](https://doi.org/10.5281/zenodo.24762101), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762102](https://doi.org/10.5281/zenodo.24762102)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
