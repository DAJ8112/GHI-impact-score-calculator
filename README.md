# HIV 2015 Impact Build

## What we have done
- Built a fresh 2015 treatment-impact pipeline in `Hiv_2013_entity_map copy.ipynb`.
- Implemented for each drug:
  - `3TC`, `ABC`, `AZT`, `ddl`, `d4T`, `EFV`, `FTC`, `LPV/r`, `NVP`, `TDF`, `ATV/r`.
- Generated computed columns:
  - `Computed Impact Score 2015 (<drug>)`
  - `Computed Overall Treatment Impact 2015` (sum of computed drug impacts).

## Validation / quality
- Added `Actual / Computed / Diff` comparison outputs.
- Applied tolerance-based zeroing for tiny floating-point noise.
- Kept exports clean with computed columns positioned next to their corresponding drug columns.

## Output files
- `updated_HIV2015.csv` — full 2015 dataset with computed fields.
