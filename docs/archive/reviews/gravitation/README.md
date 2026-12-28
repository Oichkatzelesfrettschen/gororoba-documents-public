# Gravitation intake review

The T3 diff against a2eda2f adds two arXiv preprints and their text
layers. The first pass covers 4,008 changed lines and two binary files.
The direct document route has no pull request or hosted round.

## Brief

Check the four rows against their files, version stamps, license scope,
byte counts, PDF digests and page headings. Challenge the Figure 5
labels and equation fidelity. Use `git diff --check a2eda2f HEAD`,
`pdfinfo`, `pdftotext`, SHA256 and local arithmetic. Restrict the readers
to the public intake. The second pass tests the changes from 71cb3b4
and searches the full diff for missed defects.

## Findings and disposition

The acting review at 17:29 UTC on December 28, 2026 precedes independent
reports. Neon high times out without a report. Sonnet 5.5 high through
agy takes the same brief. DeepSeek v4.1 Flash high through OpenCode Go
reads the corrected head under the existing plan allowance.

| Reader and head | Finding | Disposition |
|---|---|---|
| Acting, Sonnet 71cb3b4 | Image sampling and the fidelity header disagree. | Fixed in f3b9f29 and 3887152. The header distinguishes the label inspection from whole-page verification. Page 13 recovers the Secondary Caustic label in a note. |
| Sonnet 71cb3b4 | The PDFs do not establish article-wide licenses. | Fixed in f3b9f29. The manifest identifies the version-specific rights links, dated HTML hashes, journal citations, DOI and image exceptions. The unchanged PDFs retain the original credits. |
| Sonnet 71cb3b4 | A.18 through A.20 fragment in extraction. | Boundary. The page 34 warning directs readers to the PDF. |
| Sonnet 71cb3b4 | Poppler reconstructs an object reference. | The diagnostic is reproducible. The upstream PDF has the same bytes and passes qpdf. The header records the diagnostic without inferring damage. |
| DeepSeek 37d3e41 | Extraction separates copyright symbols and reorders credits. | Fixed in 5d543e9. All eleven symbols and the displaced credits follow the layout reading. |

The acting reconciliation checks the two arXiv downloads and exact-version
abstract pages, Crossref citations, caption restrictions and the affected
text against `pdftotext -layout`. The two lists of page headings run
from 1 through 47 and 1 through 14. Display-math lint finds only page
furniture in this pair. Both transcriptions pass the machine gate.
No transcription carries a whole-page verification claim. Image reuse
follows the original caption terms.

The full checkout at 5d543e9 matches all 2,079 manifest rows
(4,144,606,110 bytes). A premature read during checkout reported a
mismatch on an unchanged file. The completed copy matches the base and
the manifest. The four new rows add distinct digests without replacing
a previous row. Only the administrative review follows that content check.
