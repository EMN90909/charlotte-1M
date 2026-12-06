# Country and continent reference and training data

Snapshot prepared 2026-12-07. Includes 250 geographic entities: 193 UN members, two entries associated with non-member observer states (Palestine and Vatican City/Holy See), and 55 other entities, including dependencies, self-governing associated states, disputed or limited-recognition entities and Antarctica. Not a claim that there are 250 sovereign countries. Seven-continent grouping is a convention; transcontinental countries and subantarctic territories have explanatory notes. Cyprus is grouped geographically in Asia; Russia in Europe; Türkiye and Kazakhstan in Asia. Oceania is used for the Australia/Oceania grouping.

## Data and license

Adapted from [mledoze/countries](https://github.com/mledoze/countries/tree/5d15c0ff8c87ef2f1f8e944093522d4b2de2dd5b) (source file countries.json, commit 5d15c0ff8c87ef2f1f8e944093522d4b2de2dd5b). The adapted reference tables and derived Q&A sets 11–17 are distributed under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/); see LICENSE-ODbL.txt. Attribution: mledoze/countries contributors. The license applies to these derived datasets, not to unrelated Charlotte files. No flags or flag images are copied. Changes: selected fields, normalized dialing codes, status correction, continent grouping, generated facts and Q&A, selected corrections below. Source data and code lists may contain errors; this is not a verified official register.

## Files

- world_countries.nqsv: 250 rows, 20 columns. One row per entity, including names, continent, region, capital/seat, currency names and codes, calling codes, routing prefixes, ISO identifiers, internet domains, languages, source area, landlocked status, listed neighbors, and facts.
- continents.nqsv: seven regional overview rows.
- The profile JSON files enable quotes and disable inheritance; every row is full width, UTF-8 LF, all columns are strings. Multiple values are semicolon-separated within a quoted cell. Missing/not applicable source values are explicitly labeled rather than guessed. Listed languages are not an exhaustive or authoritative statement of official languages. Area and border figures follow source conventions and are not independently verified; they do not imply a position on disputed territory.

## Supervised Q&A

| File (../basic/) | Region | Entities | Core 195 | Train | Validation |
|---|---|---:|---:|---:|---:|
| set11.nqsv | Africa | 59 | 54 | 97 | 22 |
| set12.nqsv | Asia | 51 | 48 | 83 | 20 |
| set13.nqsv | Europe | 52 | 44 | 85 | 20 |
| set14.nqsv | North America | 42 | 23 | 69 | 16 |
| set15.nqsv | South America | 14 | 12 | 25 | 4 |
| set16.nqsv | Oceania | 27 | 14 | 45 | 10 |
| set17.nqsv | Antarctica | 5 | 0 | 9 | 2 |

Two templated Q&A examples per entity plus one regional overview per set: 507 records. Both Q&A rows of an entity belong to the same split; every fifth entity within a region is validation. This is only a within-batch entity holdout, not an independent benchmark: earlier sets and the reference data can contain those facts. Do not include validation rows or held-out entity reference rows in training if evaluating entity-level generalization. Q&A answers are generated from the reference and are not independently authored or manually reviewed in full.

## Corrections and review sources

- UN membership and observer status: https://www.un.org/en/about-us/non-member-states and https://www.un.org/en/model-united-nations/un-glance .
- Bulgaria euro adoption: https://economy-finance.ec.europa.eu/euro/what-euro-area_en .
- Equatorial Guinea's capital change: https://www.guineaecuatorialpress.com/noticias/decreto_ley_por_el_que_se_declara_la_ciudad_de_la_paz_djibloho_capital_de_la_republica_de_guinea_ecuatorial .
- Country dialing plans, including shared +1 and +7: https://www.itu.int/ITU-T/inr/nnp/ . Vatican uses +39; +379 is assigned but not in use. Routing prefixes are not phone numbers or distinct country codes; no actual private numbers are included. Prefix lists are not complete national numbering plans. Always check official numbering sources before use.
- ISO currency updates and code reference: https://www.six-group.com/en/products-services/financial-information/data-standards.html . XK/XKX are user-assigned identifiers, not official ISO country codes. Unofficial local currency codes KID and TVD are omitted from the ISO currency code field. Multiple currencies can circulate without all being national legal tender.

Structural validation performed using an independent quote-aware round-trip parser matching the NQSV quote rules: column widths, UTF-8-compatible text, unique entity codes, unique Q&A IDs and prompts, and coverage counts. Native Noqeri NQSV validator not executed. No current population figures, exchange rates, live political officeholders, postal address formats, or full national telephone numbers are included because they need separate sourced snapshots and maintenance.
