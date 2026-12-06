# Context and depth expansion (sets 78–82)

60 original English-language synthetic supervised examples extending the existing reference and Q&A collections. The six-column NQSV schema, canonical Charlotte system prompt, UTF-8 LF, full quoted cells and no inheritance are preserved. The external profile is context_depth.profile.json.

| Set | Category | Train | Validation | Mean answer words |
| --- | --- | ---: | ---: | ---: |
| 78 | history_society | 9 | 3 | 56 |
| 79 | science_environment | 9 | 3 | 56 |
| 80 | quantitative_reasoning | 9 | 3 | 56 |
| 81 | digital_information | 9 | 3 | 54 |
| 82 | culture_sport_media | 9 | 3 | 53 |

Total: 45 train, 15 validation; 3290 answer words excluding questions and system prompts; shortest answer 45 words. Answers explain mechanisms, context, comparisons, examples and uncertainty. Quantitative scenarios are hypothetical. No existing records or licenses are changed.

The final three prompts of each set are marked validation, a prompt-level holdout only. Exclude validation rows from fitting. No independent benchmark or cross-corpus semantic deduplication guarantee is claimed.

## Provenance and review

Original editorial explanations from general knowledge, with selected background sources checked during authoring. These references are review starting points, not row-level verification:

- OpenStax history: https://openstax.org/books/world-history-volume-1/pages/12-1-the-indian-ocean-world-in-the-early-middle-ages ; https://openstax.org/books/world-history-volume-1/pages/12-2-east-west-interactions-in-the-early-middle-ages
- OpenStax biology: https://openstax.org/books/biology-2e/pages/44-1-the-scope-of-ecology ; https://openstax.org/books/biology-2e/pages/8-chapter-summary ; https://openstax.org/books/biology-2e/pages/46-2-energy-flow-through-ecosystems
- MDN HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview
- UNESCO cultural heritage: https://ich.unesco.org/en/intangible-cultural-heritage-00053

Checks before commit: six-cell quote-aware round-trip, unique IDs and normalized prompts within batch, nonempty cells, no embedded line breaks and split counts. Native NQSV execution, cross-corpus semantic duplicate review, independent factual review and model training remain outstanding. Do not include unreviewed candidate imports or validation data in SFT.
