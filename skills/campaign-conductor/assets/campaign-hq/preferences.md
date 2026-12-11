# Worker Routing Preferences
<!-- Precedence: user's live instruction > this file > skill defaults.
     Update this file whenever the user states a preference. -->
- Conductor: Claude Fable 5.2 at high effort, or Opus 5.5 at high when Fable is unavailable or the user chooses it
- Implementation, tests, debugging, refactors: Codex CLI on gpt-6.3-astra at high; the worker runs alone or fans out one leaf per disjoint file group
- Leaves (role files in .codex/agents/): feature (gpt-6.3-astra, high) for bounded judgment work; critic (gpt-6.3-astra, high, read-only) for a second opinion on a sibling's diff; grunt (gpt-6.3-astra, medium) for mechanical work
- UI/UX, design review, squad leads: Claude Opus 5.5 at high, or xhigh for hard calls; an Opus squad lead dispatches its own Astra workers
- Consultation and review of Claude diffs: Codex CLI on gpt-6.3-astra at high, read-only (xhigh for a very hard question). Bake-off judging and arbitration: gpt-6.3-astra at xhigh, read-only
- Read-only surveys and research scouts: Claude Sonnet 5.5 at high (xhigh for hard tasks), or one gpt-6.3-astra scout at medium read-only (high for one deep survey)
- Quick lookups (definitions, call sites, event-stream errors): Claude Haiku 5.5 at high, read-only
- Bulk read-only sweeps: many gpt-6.3-astra scouts at medium in parallel, one per package, file group, or question
- Other-family second opinions (optional, read-only): agy on gemini-3.8-flash-high, grok on grok-4.7 at xhigh, muse on muse-spark-1.3-contributor at max
- Implementation when Codex is unavailable: Claude Sonnet 5.5 at high or xhigh; Opus 5.5 at high or xhigh for design and for tasks that fail twice on Sonnet
- Verification: conductor reads high-risk diffs and reruns verification on every integrated result; routine branches go through a non-author integration or verifier worker
- Effort range: Codex runs at medium, high, or xhigh, with medium only for grunt leaves and scouts; Claude subagents run at high or xhigh; max, ultra, or persistent runs only on an explicit request
- Model/effort overrides: user's live request wins; record requested worker, model, and reasoning level before dispatch
- Check-in cadence: phase boundaries and plan-changing surprises
- Permission envelope: record Codex sandbox/network/approval policy, Codex project trust, and Claude worker edit permissions at kickoff
- Preflight: record CLI versions, login status, reachable Codex models, and the verification command result at kickoff
