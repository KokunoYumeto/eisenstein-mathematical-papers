# Gotthold Eisenstein, mathematical papers (1844–1852) — original texts and English translation

The 54 papers, problems and letters that Eisenstein published, from their first printings: Crelle's *Journal für die reine und angewandte Mathematik*, volumes 27–44, the *Bericht* of the Berlin Academy for 1850 and 1852, and
Liouville's *Journal de mathématiques pures et appliquées*, volume 17. They treat the cubic, biquadratic and higher reciprocity laws, cubic and ternary quadratic forms, the division of the circle and of the lemniscate, elliptic functions,
and the series of algebraic functions. His inaugural address to the Academy and his letters to Charles Hermite and Friedrich Julius Richelot are here as well, with the answers of Johann Franz Encke and Richelot and Hermite's notes.
AI models transcribed the German, French and Latin texts and translated them into English.

**Reader, 24 December 2026:** [PDF](pdf/Eisenstein_Mathematical_Papers_Original_and_English.pdf) (1,113 pages) · [LaTeX source](tex/). The edition is also
[2612.04506 on Hexagon](https://hexagonmath.org/2612.04506).

**For the phone:** [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Eisenstein_Mathematical_Papers_original_and_English.epub) (EPUB, 2.5 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Eisenstein_Mathematical_Papers_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

The original stands first and the English after it, in the same order. The contents lead to both languages, and a page number of the print in the margin opens the same place in the other language. The appendix has a guide to the notation,
a glossary with references, a table that says paper by paper what the letters mean, and the list of misprints. The glossary is also here as a table: [glossary.tsv](glossary.tsv).

**The words, side by side.** The glossary of this book is not a list for it alone: the German and French words of all our books side by side ([German](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/german.md) · [French](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/french.md)) show where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 those tables are also the common lists from which our translations start: one English word for one meaning, and the authors' own words kept with a note. Where this book has another English word for the same meaning, its next version takes the common one: 5 words (Functionaldeterminante: Jacobian; Reciprocitätsgesetz: law of reciprocity; Zahlentheorie: theory of numbers, and others). All our glossaries stand together in [one collection](https://github.com/KokunoYumeto/mathematical-glossaries), where you can [look up a word](https://kokunoyumeto.github.io/mathematical-glossaries/) in all of them.

**New on 24 December 2026.** The first English version was accurate, but often stiff. The running text and the notes are now unstiffened and revoiced: they were translated again from the originals, so that Eisenstein is heard with his own voice,
and Encke and Richelot with theirs. [Fourteen passages before and after](pdf/Eisenstein_Mathematical_Papers_Before_and_After.pdf) stand side by side with the originals.
The misprints of the print that were noticed, 345 of them, are marked with a small circle and listed with the reasons: the originals keep them, the English has the reading that is meant.
Some thirty errors of our own in the originals are corrected, most of them single letters or signs. What others published on the same pages is left out, and Encke's answer, which broke off before, is complete.

## Completeness and checks

- All 54 items are there in both languages, with the notes, the tables and the plate to the sixth paper on elliptic functions (E37).
- A program compared all words of the originals, about 168,000, with two machine readings of the scans; what neither of them confirmed was looked up on the page. Twelve pages drawn at random were read sign by sign beside the scan, and no error that
  changes the sense was found on them. The formulas as a whole were not compared with the print a second time.
- Somebody once corrected the Göttingen copy of Crelle's journal with a pen, on ten pages so neatly that it can be taken for print. These places were found by laying the pages of two copies over each other; the text has what was printed.
- The 1,262 reduced ternary forms and the tables of E46, the values in E48 and the substitutions in E50 were calculated again.
- All of the new English was read beside the originals by ten readers. Of 70 changes of meaning that had been planted in it they found 66.
- Nobody has certified the proofs. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/eisenstein-mathematical-papers/issues).

## How it was made

- Transcription: Claude Opus 5.5 (Anthropic), 735 pages at high effort and 52 pages with tables at maximum effort, December 2026.
- First English version, comparison of the languages and of the scans: GPT-6.2 Sol (OpenAI) at maximum effort. Selected readings against the scans and the first reader: GPT-6.3 Astra (OpenAI) at maximum effort.
- The English of the running text and the notes: GPT-6.2 Sol at maximum effort (Batch API, $6.68).
- Misprints in two copies, reading of the new English beside the originals, table of symbols, random pages against the scan: Claude Opus 5.6 (Anthropic) at high effort. Comparison of all words, accounts of how Eisenstein, Encke and Richelot talk,
  glossary, decision on every finding, typesetting: Claude Opus 5.6 at maximum effort.
- The instructions, what we tried and what did not work, and a guide for doing the same with another book are in [how_it_was_made.yaml](how_it_was_made.yaml); the method is described
  [here](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/METHOD.md).
- Coordination: Floris Alderliefste.

The scans of Crelle's journal are those of the [Göttingen library](https://gdz.sub.uni-goettingen.de/id/PPN243919689), with a second copy on microfilm at the
[Internet Archive](https://archive.org/details/sim_journal-fuer-die-reine-und-angewandte-mathematik_1844_28); those of the *Bericht* are the Academy's own, those of Liouville's journal of
[Numdam](https://www.numdam.org/item/JMPA_1852_1_17__473_0/).

## Building

Run `pdflatex main.tex` in `tex/` until the references settle (three to five runs).

## To translate it into another language

Start from `tex/original.tex`. Build a glossary from standard works in the target language first; the one in the appendix can serve as a guide. Translate the prose in parts of some fifty pages with that glossary, for example through a batch API,
including headings, notes and the words inside formulas. A program can set the formulas aside and put them back, so that the model returns only the words. Leave the mathematics, the page marks and the marks of misprints as they are.
Give the new links a prefix of their own, compile until the references settle, then compare the two texts and test the links.

## Rights

The texts are in the public domain in the European Union and in the United States. The transcription, the translation, the corrections and the typesetting were made by AI. Any rights we hold in them are dedicated to the public domain under
[CC0 1.0](LICENSE). The edition is published for educational, non-profit purposes, and we claim no rights we do not hold.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
