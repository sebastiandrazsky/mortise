# Using Mortise

## The envelope and check responses

For the deposit request in the README, `permitted` comes back as two intervals. Up to 1.5 months of rent is REQUIRE (no modeled constraint is violated, and duties attach), bounded by N.J.S.A. 46:8-21.2 and its words "one and one-half times one month's rent". Anything above is BLOCK. Drop `facts` and the unit count moves to `decides`: 1 to 3 units is REVIEW at any amount, 4 or more gives the range above. `timeline` covers all dates and splits where a rule event changes the outcome, such as a law taking effect or a figure stated for one year running out. The response also carries `obligations`, `review`, the quoted `evidence` and an `envelope_id` hashed from the request and the ruleset version, so the same question always gets the same id.

Permitted means no modeled constraint is violated within the represented coverage. It does not mean the action is legal. Conditional bans and coverage gaps stay REVIEW on every axis. Caller-supplied facts (`units`, `year_built`) are accepted only where the property record has none, and a value that contradicts the record is refused with a 400 error.

For a single decision, add `"properties": { "amount_months_rent": 2 }` to `action` and POST to `/api/v1/check`. That response carries `decision`, `permit` and a `decision_id` (a hash of the request and the ruleset version; it is not a stored log). It also lists the `determining` rules, `obligations`, `review` items naming what cannot be settled, `upcoming` law not yet in force, a per-rule `trace`, the quoted `evidence`, the `facts` used and where each came from, `coverage` with known gaps, and `change_points`, the dates on which the answer can change. `POST /api/v1/checks` runs one action over many properties, `GET /api/v1/actions` lists the actions and `GET /api/addresses` lists the property ids.

## The Ordinal command line

Ordinal's CLI is `npm run ordinal`. These commands rebuild every output from the committed store with no model call and no network:

```bash
npm run ordinal -- demo                 # compile, resolve, export, diff and selfcheck, with a short summary of each
npm run ordinal -- compile --offline    # replays the cached extraction (store/extraction)
npm run ordinal -- resolve --offline    # replays the cached geocoder responses (store/geocode)
npm run ordinal -- export               # out/rules.json, out/lookups.json, out/audit.json
npm run ordinal -- diff                 # out/changes.json
npm run ordinal -- selfcheck            # out/selfcheck.json; exits 1 if an invariant fails
npm run ordinal -- constrain --offline  # store/constraints.jsonl, replayed from store/constraints/
npm run ordinal -- apply --address A0002 --as-of 2026-10-01   # every rule at one address
npm run ordinal -- export --as-of 2027-07-02                  # another date; rewrites out/, so run export again after
```

To add a law the system has never seen (plain text, PDF through `pdftotext`, `.docx` or HTML), ingest it and regenerate. Ingesting calls the model. The jurisdiction, category, dates and conditions are read from the text, and `--case` adds a change case for the new document so that `diff` reports the addresses it affects. A converted file is stored as text with a line saying how it was made, and the original is kept beside it. No source change is needed.

```bash
npm run ordinal -- ingest path/to/new_ordinance.txt --case NEW1
npm run ordinal -- export && npm run ordinal -- diff && npm run ordinal -- selfcheck
```

`rehearsal/run.sh rehearsal/synthetic_cambridge_1.txt 2027-03-02` does the same with a synthetic ordinance in a throwaway copy of the store, so it also calls the model. It prints the extracted rule and the affected addresses.

Model calls use `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`, from the environment or from `.env.local` (see `.env.example`). The model defaults to `claude-sonnet-5-5`, or `gpt-6.1-sol` when only an OpenAI key is set. `ORDINAL_MODEL` overrides it for either provider, and `ANTHROPIC_MODEL` or `OPENAI_MODEL` set it for one. The constraint step uses Anthropic only. Extraction with no key at all, and the constraint step with no Anthropic key, call the `claude` command-line tool and use its login. To extract everything again:

```bash
npm run ordinal -- compile --force
```
