# How Mortise works

A rule is exported only if its quote is the literal slice `text[span_start:span_end]` of its source file. This is checked at extraction and again at export. Legal status is stored as enacted, pending or failed plus dates, and the status on any query date is derived from them. Coverage conditions are data (`requires` and `exempt_if` over year built, unit count and facts the dataset lacks), evaluated in three-valued logic, so a building year that straddles a certificate-of-occupancy cutoff is `unknown`.

A state rule that yields to a stricter local rule is `superseded` where the local rule applies. A state rule whose text bars conflicting local ordinances sets a conflict flag on both rules for human review. Explanations are template text, so no model output reaches a result or an explanation. No logic in `src/` names a test, an organizer rule id or an address id.

The decision layer is in `src/gate/`. Its `constrain` step asks the model, once per rule in the three action categories, for typed constraints: a ban, a limit with a figure, a duty, or a finding that the rule sets none. A constraint is kept only if its quote is a literal slice of the source, a ban's quote contains words that forbid, a duty's quote contains words that require, and a fixed parser can read every figure back out of the quoted words. A withheld constraint can only produce REVIEW. The store holds 33 verified records for 19 of the 21 rules in those categories: 29 constraints and 4 findings of none. Three more from the first pass were rejected on manual review; they are listed in `store/constraints.review.json` and withheld.

`check()` evaluates one request. `envelope()` runs the same function at every threshold already in the compiled rules (constraint bounds, coverage thresholds, rule dates) and merges neighbouring intervals that give the same answer. It enumerates those thresholds and does no symbolic reasoning. A unit test runs every fifth property with each action and samples the ends and middle of every reported interval. `check()` has to agree at each sample.

The web app is Next.js 16 with React 19, TypeScript and Tailwind 4, with no database. The model SDK (`ai`, `@ai-sdk/anthropic`, `@ai-sdk/openai`) is used only by `compile` and `constrain` (`src/ordinal/compile/provider.ts`, `src/gate/model.ts`), and no request handler imports either.

## Layout

| Path | Contents |
|---|---|
| `official/pack/` | The organizers' starter pack, unmodified |
| `supplemental/` | Pages captured for manifest rows that had no supplied text, each with its own source header |
| `store/` | Extraction and geocoder caches, candidates, consolidated rules, jurisdiction stacks, constraints, added documents |
| `out/` | Submission files and the audit and selfcheck reports |
| `src/ordinal/` | The pipeline; `contracts.ts`, `status.ts` and `corpus.ts` hold the types, status derivation and loaders every stage shares ([CONTRACTS.md](CONTRACTS.md)) |
| `src/gate/` | The decision layer: contract, constraint step, `decide()`, envelope, trace, coverage gaps |
| `src/app/`, `src/components/` | The web interface and the API (`/api/v1/*` for the decision layer, `/api/*` for the navigator) |
| `rehearsal/` | Two synthetic ordinances and the script that ingests one into a throwaway store |

## Known gaps

Jersey City's algorithmic-pricing ordinance could not be read: the city's document portal disallows automated access in robots.txt, and neither listed secondary source could be fetched. That action is REVIEW in Jersey City, change case T2 finds no Jersey City rule, and T3 flags no conflict there.

Many rows with no unit count have an assessor use description that states a unit count or range ("6B-20U-G" is 20 units). Reading it would cut `unknown` answers on 1 Oct 2026 from 1,748 to 1,079. The switch for it, `POLICY.unitBoundsFromUseDescription` in `src/ordinal/policy.ts`, is off because the participant guide says these rows have no unit count.

Known misreadings in the store include these two. San Francisco's rent rule has no coverage condition, so its 1979 certificate-of-occupancy cutoff is missing. The New Jersey law that exempts new multiple dwellings for 30 years is stored as if it applied to buildings at least 30 years old, the reverse of what it does.

## Notes on the supplied data

The manifest lists 87 sources: 54 with supplied text, 32 link-only and one (D056) that returned 403. Ten link-only pages were captured separately into `supplemental/`, each with its own source header. The Hoboken and Newark code pages (ecode360) and Justia refused scripted reads. The manifest's `sha256` values match none of the 54 supplied text files (raw, with CRLF line ends, or without the header), so `official/PACK_SHA256.txt` lists our own hashes of the pack as received.

Of the 500 addresses, 212 have no `year_built` and 242 have no `units`, and A0003, in Newark, carries ZIP 11219. All 110 Massachusetts addresses are in Boston or Cambridge. Every case in `changes.json` has `affected_address_ids`, `conflict_flag_address_ids` and `notes`, with an empty list where there is nothing, although the template leaves `conflict_flag_address_ids` out of T1. Exported records carry only keys the official schema names, so `penalty` stays internal, and a jurisdiction and category with no rule gets no record.
