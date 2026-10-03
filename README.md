# Hackathon Machine Starter

Prepared and locally tested on 3 October 2026. This is a generic preparation artifact, not a challenge submission. Check the actual event's pre-existing-code rules before using it.

## Start
```bash
npm ci
cp .env.example .env.local
npm run check
npm run build
npx playwright install chromium
npm run test:e2e
npm run dev
```
Open http://127.0.0.1:3000. The default is labelled sample replay, with no model cost. It rejects arbitrary input. No live functionality is implied by a replay test.

## Live mode
Enter server-side provider keys in .env.local using an editor; set APP_MODE=live and a random 32-character DEMO_ACCESS_TOKEN. Generate the code with openssl rand -hex 16 and store it privately; enter it once in the live browser. Run npm run live-check. This spends API money. Verify the primary and fallback separately by temporarily removing the other key locally. Exact model IDs: gpt-6.1-sol and claude-sonnet-5-5. Your ChatGPT/Claude subscription does not pay for these app calls.

The hero path has input/output validation, quote grounding, a shared 25-second provider deadline, and selected JSON telemetry. APP_MODE is server-side. No keys are exposed in browser code. The optional streaming/tool adapter is not wired into the hero path and must be live-tested before use.

## Optional backend
Create a dedicated Supabase cloud project. Set URL/publishable key and enable anonymous sign-ins. Apply supabase/migrations/001_private_runs.sql once. Visit /login and verify two-user record/storage isolation with separate browser profiles. Guest sessions do not verify real identity; use GitHub OAuth if the challenge needs it. Default Supabase email is restricted to team addresses and two messages/hour, so it is not the demo login path. server/data.ts provides save/upload adapters; the hero screen does not automatically persist reports. Realtime must be explicitly enabled for the needed table and exercised. The adapters/migration are supplied, but live auth, database, storage, and realtime are unverified.

## UI
Responsive native controls and Tailwind are included. components.json gives the shadcn registry configuration. Add an actual component only when the workflow needs it:
```bash
npx shadcn@4.21.1 add dialog
```
Review added dependencies, styles, and accessibility, then rerun gates. The current starter has no shadcn primitives installed and does not need a dialog.

## Security and cost
.env.local, logs, backups, and eval outputs are ignored. The local secret guard is basic; run gitleaks git --redact before publishing. The live endpoint requires a private demo access cookie and has no durable distributed per-user rate limiter. This blocks anonymous inference; distribute the demo access code privately and use account budgets plus the per-request token cap. Cost figures are short-context estimates, not invoices or enforced spending caps.

## Verification
npm run eval refuses replay mode; its two example cases are smoke tests, not a benchmark. Replace them with a labelled challenge-specific dev/holdout set.
