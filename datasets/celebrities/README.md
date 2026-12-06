# Celebrity and public-figure datasets

Snapshot 2026-12-07. This is a starter collection, not a comprehensive list of every celebrity or a ranking. No private contact details, images, social handles or influence scores are included.

- public_figures_snapshot.nqsv: 219 source-derived public-figure rows, sorted by name. The pinned source is humans.top, https://github.com/dsfox-idea/humans-top/blob/9de2a5aa4c505f8d19f2ded09606127d965e3ec0/humans.jsonl, snapshot 2026-12-06, CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/). Includes people outside entertainment; the source's living-person selection and descriptions are not independently verified. Birth dates and citizenship are source fields, not assumptions. The import omits ranks, tiers, subjective editorial bios and political evaluations. Do not use this table as verified SFT or current-office evidence.
- celebrity_profiles.nqsv: 151 original brief factual profiles spanning 70 associated countries/territories and six inhabited continental regions. Geographic association is not necessarily birth country or citizenship and can reflect heritage or career (e.g. Dwayne Johnson's Samoan heritage). The lookup link is mechanically constructed from the name, not a verified citation; possible redirects/disambiguation. Facts are based on general knowledge and not independently checked row by row. Do not treat missing birth/death fields as proof of living status. Some people also appear in the separate source snapshot; counts must not be added as unique people.
- basic/set23.nqsv and set24.nqsv: one original QA per editorial profile, split by person within this batch; not an independent benchmark. Review before production use.

Further reference: Pantheon project https://pantheon.world/data/datasets (not imported); Wikidata https://www.wikidata.org/wiki/Wikidata:Data_access/en . Additional country-level representation, dates, filmographies, discographies and biographies remain to be added.

NQSV v0.1.1: full-width quoted string cells, LF, no inheritance; external profiles included. Unique first-column IDs and quote-aware round-trip checked, native validator not run.

## Biography expansion

All 151 existing editorial profiles and sets 23–24 were expanded to short biographies with added career or background context. Sets 41–42 add 47 further profiles across additional countries and fields. The numbered public-figure biography snapshot contains 219 source-derived mini biographies, with recorded birth year and source descriptions where available; it is separate from supervised training and does not imply independently verified current status. The numbered additional profiles table retains source lookup links. All editorial biographies require further row-by-row verification; country association is not necessarily citizenship. Original public-figure snapshot remains for compatibility; do not train on both copies.
