# Contracts

Code is the contract. Modules import these files and none redefines them:
`src/ordinal/contracts.ts` (types, zod schemas) · `status.ts` (`deriveStatus`) · `corpus.ts` (loaders, file locations, rule store, stacks, unit bounds) · `dates.ts` (how a document words a date) · `policy.ts` (judgement switches) · `entrypoints.ts` (module signatures) · `cli.ts`.

## Pipeline
`official/pack` + `supplemental/` + `store/ingested` → compile → `store/rules.jsonl` (InternalRule) → resolve → `store/stacks.json` → apply (pure) → export → `out/rules.json`, `out/lookups.json`, `out/changes.json`.

The LLM extracts and deterministic code decides. No model output reaches a result or an explanation.

## Rules that bind every module
1. Quotes are verified. `assertRuleInvariants` rejects a store where `verified` contradicts the method or offsets, and export re-checks every quote against the document with `quoteMatchesSource`. A rule is `verified` only if `quoted_span === doc.text.slice(span_start, span_end)` for the stored file. Matching may normalize whitespace, quote marks, dashes and `§`; the exported span is always the literal slice. One repair attempt, then `verified=false`. Unverified rules stay in the store and never export as an affirmative answer.
2. `source_url`, `source_doc_id` and `retrieved_at` come from file and manifest metadata. `citation_in_source` records whether the citation's identifying tokens occur in the document.
3. The jurisdiction of a rule is the document's manifest jurisdiction or its parent state (a city page may describe a state law). For an ingested document without a manifest row it is extracted and must be `ST` or `City, ST`.
4. Status is never stored. Store `legal_status`, `enacted_date`, `effective_date`, `repeal_date`; call `deriveStatus(rule, asOf)`. Before its enactment date an enacted law is `pending`. No effective date means in force (the official sample record has `effective_date: null`, `status: in_force`).
5. Coverage is `CoverageSpec`: `requires` (all) and `exempt_if` (any group). Three-valued. A missing fact is unknown, never false. Year-only facts are intervals: if `[Y-01-01, Y-12-31]` straddles a cutoff, the condition is unknown. `unavailable` is always unknown; `caveat` never changes a result. `caveat` is only for tenancy-, unit- or special-housing wording (seasonal lets, dormitories, subsidised units): the official lookups template answers `applies` for a rule whose exemptions include seasonal rentals. Any property-level fact the data lacks is `unavailable`.
6. Results: outside the rule's jurisdiction → `not_applicable` (omitted on export). If the stack's method is `unresolved`, city membership is not known: every city rule of that state is `unknown` with `missing_facts: ['legal_city']`, never `not_applicable`. `failed` → `not_applicable`. `pending` / `not_yet_effective` → that result for every address in jurisdiction whose coverage is not definitely false. In force: coverage true → `applies`, unknown → `unknown`, false → `not_applicable`.
7. Precedence can change only a state result of `applies` or `unknown`: with `yields_to_stricter_local` it is `superseded` where a city rule of the same category `applies`, and `unknown` where that city rule is `unknown`. A state rule that is not applicable, pending or not yet effective keeps its result. A state rule with `preempts_local` sets `conflict_flag` on itself and on the city rule of the same category at addresses both cover, at any status. A rule's own `conflict_flag` propagates to its lookups.
8. Nothing is hardcoded: no test IDs, organizer rule IDs, address IDs, expected sets or jurisdiction-specific branches in `src/`. T1 to T5 appear only in tests and in `official/pack/dev/change_tests.json`.
9. Output is deterministic: sorted, with a stable `team_rule_id` (jurisdiction + category + normalized citation), and reruns from the same store are byte-identical.
10. Explanations are template text built from `reason_code`, `missing_facts` and `caveats` in `src/ordinal/apply`. Every interface says "Not legal advice".
11. Candidates of one jurisdiction and category are grouped by law in a model call that returns ids only. The merge is code: a verified quote from the supplied corpus is the primary; `pending` plus a dated `enacted` is enacted, `pending` plus `failed` is failed, `enacted` against `failed` is flagged; headline values of co-documents are kept beside the primary's; coverage is taken from a co-document only when the primary states none.
12. An effective date is rejected when every mention in the document is an amendment note or the start of a rate period (`dates.ts`), at compile and again in selfcheck; a code page's note on the section's current text is accepted. A date is borrowed from a co-document only when the rule states its own enactment date and the lender's is compatible, or when the primary text states that same date itself. Two documents giving effective dates less than a year apart set a conflict flag.
13. `corpus.ts` reads the unit bounds a use description states; `POLICY.unitBoundsFromUseDescription` (off) decides whether they settle unit conditions. Explanations report the bounds either way.
14. A change-case selector that matches no rule is a warning, shown in the notes and the interface; it does not fail the run.

## Tests
Unit tests never call a model. They use a fake model client and hand-written fixtures, which live under `tests/`, never in `store/`.

## CLI
```
npm run ordinal -- compile [--docs D065,D066] [--force] [--offline]
npm run ordinal -- ingest PATH [--jurisdiction "City, ST"] [--case ID] [--title "..."] [--force]
npm run ordinal -- resolve [--ids ..] [--offline]
npm run ordinal -- apply [--as-of DATE] [--address A0001]
npm run ordinal -- export [--as-of DATE]
npm run ordinal -- diff [--as-of DATE]
npm run ordinal -- selfcheck
npm run ordinal -- demo
npm run ordinal -- constrain [--offline] [--force] [--rules ID,ID]
```
