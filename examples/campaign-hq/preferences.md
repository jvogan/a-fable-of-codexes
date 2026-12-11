# Worker Routing Preferences
<!-- Precedence: user's live instruction > this file > skill defaults.
     Update this file whenever the user states a preference. -->
- Conductor: Fable 5.2 at high, or Opus 5.5 at high when Fable is unavailable or the user chooses it
- Implementation and tests: codex on gpt-6.3-astra at high; fan out to leaves only when the task splits
- Leaves: feature (astra, high) for the ranking engine; grunt (astra, medium) for fixtures and mechanical edits; critic (astra, high) on the engine diff
- Consultation: codex on gpt-6.3-astra at high, read-only; used for the index layout question
- UI/UX, design: claude opus 5.5, high effort; xhigh for hard design calls
- Read-only surveys: claude sonnet 5.5, high effort
- Quick lookups: claude haiku 5.5, high effort; used to scan worker event streams
- Bulk read-only sweeps: codex astra at medium, one scout per docs section for the heading-anchor audit
- Arbitration: codex on gpt-6.3-astra at xhigh, read-only; not used this campaign
- Other-family review: agy on gemini-3.8-flash-high, read-only; used on the ranking diff
- Integration: opus 5.5 at high for UI-adjacent merges, sonnet 5.5 at high for mechanical merges
- Verification: conductor reads the ranking and UI diffs itself; mechanical branches verified by the integration worker
- Effort range: codex at medium, high, or xhigh, with medium only for grunt leaves and scouts; claude subagents at high or xhigh; max, ultra, or persistent only on an explicit request
- Model/effort overrides: user's live request wins; record requested worker, model, and reasoning level before dispatch
- Check-in cadence: phase boundaries; ping immediately if the index size budget fails
- Permission envelope: codex workspace-write with network on (npm installs) and approval_policy=never; project trusted in codex; claude workers with edits pre-accepted
- Preflight: codex-cli 0.177.1, login ok; gpt-6.3-astra reachable; agy and gh ok; `npm test` passes on main
