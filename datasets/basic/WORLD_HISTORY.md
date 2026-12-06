# World history datasets (sets 6–10)

These are 100 original, synthetic, English-language supervised question/answer examples, not excerpts from historical source texts. They use the six-column schema from sets 2–4. Each set has 16 training and 4 validation rows. Validation is a prompt-level holdout, not an independently sourced benchmark; keep it out of training. Chronological ranges are approximate and overlap across regions.

| File | Coverage |
| --- | --- |
| set6.nqsv | Early humans and ancient civilizations |
| set7.nqsv | Classical and medieval societies and exchange |
| set8.nqsv | Early modern empires and global exchange |
| set9.nqsv | Revolutions, industrialization and imperialism |
| set10.nqsv | Twentieth-century and contemporary history |

## NQSV parsing

Use ASCII space, LF records, header enabled, quotes enabled, inheritance disabled, and string columns. Every row explicitly contains all six cells, including split and the existing Charlotte system prompt. Empty quoted cells are literal empty strings in NQSV v0.1.1, not inheritance markers. These new files do not depend on the empty-cell conventions of earlier sets. The external profile is stored in world_history.profile.json; it is not a payload preamble. Structural checks performed before commit: row width, quote round-trip, nonempty cells, unique IDs and unique questions within this batch, and split counts. Native NQSV execution and independent historical review have not been performed.

## Further reading and review references

- OpenStax, *World History, Volume 1: to 1500*, https://openstax.org/books/world-history-volume-1/pages/b-world-history-volume-1-to-1500-maps-and-timelines
- OpenStax, *World History, Volume 2: from 1400*, https://openstax.org/books/world-history-volume-2/pages/b-world-history-volume-2-from-1400-maps-and-timelines
- UNESCO, *General History of Africa*, https://www.unesco.org/en/general-history-africa
- NQSV specification, https://github.com/EMN90909/NQSV/blob/main/SPEC.md

The history answers are newly composed summaries from general knowledge; these references provide contextual review resources, not row-level citations or proof of individual verification. Review factual accuracy and coverage before using in production training.
