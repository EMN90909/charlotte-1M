# Charlotte training dataset

This directory contains a small, human-readable starter dataset for **Charlotte**, the AI browser-assistant project created by **Emmanuel Nasongo**.

## Files

- `charlotte_identity.nqonl` is the canonical identity and behavior profile. It defines Charlotte's name, creator, mission, workflow, honesty requirements, privacy principles, and safety boundaries.
- `charlotte_sft.nqonl` contains 107 supervised conversation examples. Each physical line is one NQONL record with an `id`, a `split`, a `category`, and a `messages` array containing system, user, and assistant turns.

## Format rules used here

These files follow the existing Noqeri format specifications, not a new dataset syntax:

- NQONL: one UTF-8 record per physical line; top-level object braces are omitted; nested objects use braces; arrays use square brackets; values are separated by whitespace; multiword strings are quoted.
- NQSV: one header row followed by fixed-width scalar rows; cells are whitespace-separated; multiword strings are double-quoted; commas are not delimiters.
- Both files use LF line endings, no blank records, no comments, and no byte-order mark.

## Validation

Run the Noqeri validators from a checkout of the `Noqeri` repository:

```sh
node Tools/nqonl.mjs check ../charlotte-1M/datasets/charlotte_identity.nqonl
node Tools/nqonl.mjs check ../charlotte-1M/datasets/charlotte_sft.nqonl
node Tools/nqsv.mjs check ../charlotte-1M/datasets/charlotte_sft_index.nqsv
```

Adjust the relative path if the repositories are in different directories.

## Training notes

The conversation file is a compact **supervised fine-tuning (SFT) starter set**, not a trained model, a tokenizer, or a complete training pipeline. The validation split is held out from training. A trainer must parse the NQONL records and map each `messages` array into the chat template expected by the chosen base model. The numbered NQSV collections contain direct six-column question-and-answer records; their per-collection READMEs and profiles describe their schemas and intended use.

The repeated system message intentionally anchors every example to Charlotte's identity and operating rules. The identity profile is the canonical reference for future dataset expansion. Keep examples grounded in the actual runtime: Charlotte must never claim tools, permissions, browsing results, or completed actions that are not available and verified.

## World history expansion

`basic/set6.nqsv` through `basic/set10.nqsv` contain 100 supervised world-history examples. See [world history dataset notes](basic/WORLD_HISTORY.md) and the [NQSV parsing profile](basic/world_history.profile.json) for schema, split and review details.

## Country and continent expansion

`basic/set11.nqsv` through `basic/set17.nqsv` add 507 country and continent question/answer records. The [country reference collection](countries/README.md) includes 250 entities and seven regional summaries, along with explicit NQSV profiles, source attribution and ODbL license. Keep these source-derived files under their documented license.

## Historical leadership

See [historical leadership datasets](leaders/README.md) for the global candidate index and detailed presidential histories in sets 18–22. Unreviewed candidate tables must not be used for training.

## Celebrity and world sports expansion

See [celebrity profiles](celebrities/README.md) (basic sets 23–24) and [world sports](sports/README.md) (basic sets 25–29). Imported public-figure snapshots are separate from editorial Q&A; all new factual profiles need independent review before production training.

## Global leadership, sports history and biographies

Sets 30–36 cover 195 core countries and 55 other geographic entities; sets 37–40 cover historical sporting achievements, measured streaks and legends; sets 41–42 extend celebrity biographies. Existing sets 23–24 now contain longer biographies. Reference tables in leaders, sports and celebrities also have numbered set filenames starting at 43; see each directory README for schemas, source limitations and exclusions. Do not automatically ingest duplicate compatibility files or unreviewed leadership claims into factual SFT.

Numbered sets 66–71 add detailed presidential histories for six further countries; their reference tables are leaders/set72.nqsv–set77.nqsv. Reference table and basic set numbering are globally unique; basic sets are not a contiguous sequence after 42. Use file discovery, not a stop-on-first-missing-number loop.

## Browser skills, reasoning and science expansion (sets 78–83)

Adds 140 original synthetic supervised examples (124 train, 16 validation) in the existing six-column NQSV format. Coverage: browser workflows, privacy and authorization, engineering and data handling, science and environment, numerical reasoning, and logical reasoning. See [expansion manifest](basic/expansion_78_83.json) for provenance, counts and validation limitations. Keep validation records out of training. These are hypothetical scenarios and foundational explanations, not tool execution logs. Human review, full-corpus deduplication and upstream format validation remain necessary before production ingestion.


## English and grammar expansion (sets 84–87)

The [English collection](english/README.md) adds 140 original instructional examples (112 train, 28 validation), focused on grammar fundamentals, sentence structure and punctuation, editing and usage, vocabulary, reading comprehension, and practical writing. See the [expansion manifest](english/expansion_84_87.json) for counts and validation limitations. Keep validation rows out of training. Full-corpus semantic deduplication, human review, and the upstream Noqeri validator remain pending.
