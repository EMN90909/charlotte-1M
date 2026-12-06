# Charlotte English and grammar datasets

This collection adds original English-language instructional examples for Charlotte. It is stored in the same six-column NQSV format used by the recent numbered Charlotte expansions.

## Files

| File | Focus | Records |
|---|---|---:|
| `set84.nqsv` | Grammar fundamentals: agreement, tense, articles, pronouns, comparison, verb patterns and conditionals | 35 |
| `set85.nqsv` | Sentence structure and punctuation: clauses, commas, apostrophes, colons, semicolons, modifiers and parallelism | 35 |
| `set86.nqsv` | Editing and usage: corrections, common learner errors, transformations, register and sentence revision | 35 |
| `set87.nqsv` | Vocabulary and English skills: word choice, collocations, phrasal verbs, idioms, reading and practical writing | 35 |
| `english.profile.json` | NQSV schema profile | — |
| `expansion_84_87.json` | Counts, provenance and validation notes | — |

**Total: 140 examples (112 train, 28 validation).**

## NQSV schema

Each file has the following header:

```text
id split category system user assistant
```

Each data row contains six quoted fields: a unique ID, the split, the category, the system message, the user prompt, and the assistant answer. Records use UTF-8, LF line endings, and one record per physical line. The system message is repeated in every row; there is no field inheritance.

## Dataset design

The examples are original instructional material, not copied from a third-party question bank. Grammar coverage includes subject-verb agreement, tense and aspect, articles, pronouns, countability, comparisons, prepositions, verb patterns, conditionals, and indirect questions. Writing coverage includes punctuation, sentence boundaries, modifier placement, parallel structure, editing, vocabulary distinctions, collocations, phrasal verbs, idioms, summaries, reading comprehension, and professional communication.

British and American English differences are identified where usage varies. Elsewhere, examples use broadly standard international English. A model should explain the rule behind a correction rather than merely replace a word.

## Splits and validation

Each set contains 28 training examples followed by 7 separately written validation examples. Keep validation rows out of training. The validation examples are held out from this collection, but they are not an independent benchmark.

The expansion manifest records structural checks for six fields, non-empty required values, valid split labels, unique IDs, and unique normalized prompts within this new collection. A full-corpus semantic deduplication pass, independent human review, and the upstream Noqeri validator have not yet been run. Review the answers before production training.

## Suggested validator commands

From a checkout of the Noqeri repository, use the NQSV validator if available:

```sh
node Tools/nqsv.mjs check ../charlotte-1M/datasets/english/set84.nqsv
node Tools/nqsv.mjs check ../charlotte-1M/datasets/english/set85.nqsv
node Tools/nqsv.mjs check ../charlotte-1M/datasets/english/set86.nqsv
node Tools/nqsv.mjs check ../charlotte-1M/datasets/english/set87.nqsv
```
