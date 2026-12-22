# Gotthold Eisenstein, mathematical papers (1844–1852) — original texts and English translation

All 54 papers, notes and letters, from their first printings (787 pages): Crelle's *Journal für die reine und angewandte Mathematik*, volumes 27–44, the *Bericht* of the Berlin Academy for 1850 and 1852, and
Liouville's *Journal de mathématiques pures et appliquées*, volume 17. They treat cubic forms, the reciprocity laws, the division of the circle, elliptic functions, ternary quadratic forms and algebraic power
series. The letters to Charles Hermite and Friedrich Julius Richelot, Hermite's note and Richelot's reply stand at the end. AI models transcribed the German, French and Latin texts and translated them into English.

**Reader, 19 December 2026:** [PDF](pdf/Eisenstein_Mathematical_Papers_Original_and_English.pdf) (1,221 pages) · [LaTeX source](tex/). The same edition is
[2612.04506 on Hexagon](https://hexagonmath.org/2612.04506).

The original stands first and the English after it, in the same order. A page number of the journal in the margin opens the same place in the other language. A glossary gives the historical terms with their English
equivalents, and an index, "Potential slips", the places where the journals corrected themselves and one where two copies differ.

## Completeness and checks

- Every page of the 54 items is there in both languages, with the tables and the plate to the sixth paper on elliptic functions.
- The English was compared with the transcription, and the scans were consulted, on all 787 pages; how closely varies by page. Selected readings were checked against the scans once more.
- The checks concern the text and the translation. Nobody has certified the proofs. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/eisenstein-mathematical-papers/issues).

## How it was made

- Transcription: Claude Opus 5.5 (Anthropic), 735 pages at high effort and 52 pages with tables at maximum effort, December 2026.
- English, comparison of the languages and of the scans: GPT-6.2 Sol (OpenAI) at maximum effort.
- Selected readings against the scans, editing of both parts and typesetting: GPT-6.3 Astra (OpenAI) at maximum effort.
- Coordination: Floris Alderliefste.

The scans of Crelle's journal are those of the [Göttingen library](https://gdz.sub.uni-goettingen.de/id/PPN243919689), those of the *Bericht* of the Berlin-Brandenburg Academy, those of Liouville's journal of
[Numdam](https://www.numdam.org/item/JMPA_1852_1_17__473_0/). The people who wrote the letters, answers and neighbouring notices are named on page 6 of the reader.

## Building

Run `pdflatex main.tex` in `tex/` until the references settle (three to five runs).

## To translate it into another language

Start from `tex/eisenstein_original.tex`. Make a glossary from standard works in the target language first. Give a translation model short sections together with that glossary, for example through a
batch API, and have the prose in displays, tables and notes translated too. Keep the formulas, labels, citations and page marks. Give the new links a prefix of their own. Compile
until the references settle, then compare the two texts and test the links.

## Rights

The texts are in the public domain in the European Union and in the United States. The transcription, the translation, the corrections and the typesetting were made by AI. Any rights we hold in them are dedicated to the public domain under
[CC0 1.0](LICENSE). The edition is published for educational, non-profit purposes, and we claim no rights we do not hold.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
