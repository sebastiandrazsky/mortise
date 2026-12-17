# Mortise

Mortise tells software what the law allows before it acts on a rental property. You ask about an action at a property on a given date. The answer says what is permitted (for a deposit or a fee, the allowed range of amounts), which missing facts would change it, and the dates on which it changes. Each part comes with the rule and the quoted sentence of law behind it. Ask about one specific amount and you get a single decision: PASS, BLOCK, REQUIRE or REVIEW.

Three actions are modeled: setting rents with a pricing algorithm that uses non-public competitor data, collecting a security deposit, and charging an application fee. It was built on the law corpus and the 500 sample properties of Hack-Nation 7, Challenge 02 (RealPage Rental Housing Law Navigator). A language model reads the law at compile time, and its answers are cached in `store/`. Fixed code makes every decision. No model runs when a request is answered.

Underneath is Ordinal, the navigator the challenge scores. For any of the 500 addresses it says which rental-housing rules apply on a given date, with the exact source sentence. The code keeps that name (`src/ordinal/`, `npm run ordinal`).

Live: https://hack-nation-machine-rehearsal.vercel.app

Method note: [one page, PDF](docs/Mortise-Method-Note.pdf) ([source](docs/METHOD.md)). Submission files: [out/](out/).

Not legal advice. This is a prototype that reads public law. Check the cited source before acting on an answer.

## Install

Needs Node 22 (`>=22.12.0 <23`) and Python 3 for the check scripts.

```bash
git clone https://github.com/sebastiandrazsky/mortise.git
cd mortise
npm ci
```

## Usage

```bash
npm run build && npm run start    # http://127.0.0.1:3000
```

The web app has a Check screen at `/` plus `/portfolio`, `/record`, `/changes` and `/system`. The same answers come from the API. This asks what deposit is allowed at A0008 (1065 Summit Avenue, Jersey City) in a 24-unit building:

```bash
curl -s -X POST https://hack-nation-machine-rehearsal.vercel.app/api/v1/envelope \
  -H 'content-type: application/json' -d '{
  "subject":  { "type": "software_agent" },
  "action":   { "name": "collect_security_deposit" },
  "resource": { "type": "property", "id": "A0008" },
  "context":  { "as_of": "2026-10-01", "facts": { "units": 24 } }
}'
```

The same request works against a local server at `http://127.0.0.1:3000`.

The answer gives the permitted deposit as two intervals. Up to 1.5 months of rent is REQUIRE, bounded by N.J.S.A. 46:8-21.2 and its words "one and one-half times one month's rent". Anything above is BLOCK. To get one decision for one amount, add `"properties": { "amount_months_rent": 2 }` to `action` and POST to `/api/v1/check`.

| Decision | Meaning |
|---|---|
| BLOCK | A rule in force prohibits the action, or caps it below the requested value. |
| REQUIRE | Nothing in force is violated, and duties attach (a receipt, a separate account, a notice). |
| REVIEW | The answer cannot be settled: a fact is missing, a ban depends on something the system cannot observe (an agreement, coercion), a cap needs a figure the data lacks, a rule has no verified constraint, a conflict is flagged, or the sources for that place and category are a known gap. |
| PASS | No modeled constraint is in force, or the request is within the modeled limits. It does not mean "legal". |

[docs/USAGE.md](docs/USAGE.md) covers the response fields, the Ordinal command line, adding a new law and the model settings.

## How it works

```
official/pack (54 supplied texts) + supplemental/ (captured pages) + store/ingested
  -> compile      a model proposes structured rules; each quote must be found character for character in its source
  -> consolidate  one rule per law per jurisdiction and category; disagreements between documents are flagged
  -> resolve      each address is placed in the legal city the U.S. Census Geocoder returns
  -> apply        fixed code tests dates, jurisdiction and building facts; a missing fact gives "unknown"
  -> export       out/rules.json, out/lookups.json, out/changes.json, out/audit.json, out/selfcheck.json
```

A rule is exported only if its quote is the literal slice `text[span_start:span_end]` of its source file. The decision layer in `src/gate/` turns those rules into typed constraints once, and fixed code evaluates every request against them. [docs/PIPELINE.md](docs/PIPELINE.md) has the details and the repository layout.

## Limits

Rules exist only where a readable source exists. The pack has no text for Hoboken or Newark, and code-publisher pages refuse scripted reads, so those cities are thin. When the dataset has no unit count or year built, every rule that depends on it is `unknown`. Extraction is one model pass with one quote-repair attempt. A verified quote proves the sentence is in the source. It does not prove the sentence was read correctly. Rent increases, eviction and screening appear in the property record but are not gated, because their rules are formulas or procedures. Nobody has reviewed the corpus or the output with counsel. [docs/PIPELINE.md](docs/PIPELINE.md#known-gaps) lists the known gaps in the data and the extracted rules.

## Tests

```bash
npm run check                         # typecheck, unit tests (vitest), secret scan, submission verifier
npx playwright install chromium       # once, for the browser tests
npm run build && npm run test:e2e     # Playwright tests against the production build
npm run verify                        # the submission verifier alone, with its report
```

`scripts/verify-submission.py` checks the three submission files against the official schema and the source texts. It shares no code with the pipeline.

## License

All rights reserved.
