# Squads

Read this only when a phase contains a cohesive sub-goal that needs nested
delegation.

## When To Use A Squad

An Astra worker's leaf fan-out is not a squad: it runs inside one worktree and
ends as one commit, and the conductor dispatches it like any worker.

Use a squad when several Astra workers must integrate with each other before the
conductor needs the result, when the sub-goal needs design judgment or
mid-flight steering, or when verification is expensive enough that it should
run once at the sub-goal boundary.

Use flat dispatch when tasks can land directly on the campaign main line.
Without intermediate integration, a squad only adds reporting overhead.

## Shape

A squad is one lead, by default Claude Opus 5.5 at high or xhigh, that:

1. Receives a sub-goal and namespace from the conductor.
2. Dispatches Astra workers with `codex exec`, one worktree each. Each Astra
   worker may fan out a leaf team inside its own worktree.
3. Commits each Astra worker's reported changes, then integrates the Astra
   branches into one squad integration branch.
4. Runs the squad verification command.
5. Reports one structured result to the conductor.

The conductor merges the squad integration branch later. The squad never merges
to main.

Any worker that can dispatch, integrate, and verify can lead. Opus 5.5 is the
default because squad leads make integration and design calls; a Sonnet 5.5
lead suits a mechanical sub-goal.

## Hard Rules

- Depth caps at three below the conductor: conductor -> Opus lead -> Astra
  workers -> leaves. An Astra worker the conductor dispatches directly has two
  levels: worker -> leaves.
- Only Astra workers spawn leaves. The sandbox blocks nested `codex exec`
  processes but not the native spawn tools every Codex worker carries, so leaf
  briefs and role files must forbid further spawning.
- Every lead brief states how many Astra workers run at once, and every Astra
  brief assigns each leaf a disjoint file group.
- Branches and worktrees stay inside the squad namespace.
- The squad lead verifies the integrated branch before reporting.
- The conductor reruns verification when merging the squad branch.
- One conductor fleet-table row tracks the squad integration branch.
- The squad report must list every Astra worker with status, commit sha, leaf
  count, and verification evidence, then end with the `worker-result` JSON
  block for the integration branch.
- Squads live for one wave and clean up worker worktrees before reporting.

## Namespaces

Assign an exclusive prefix:

- Squad integration branch: `campaign/<squad>/integration`
- Astra worker branches: `campaign/<squad>/<subtask>`
- Astra worker worktrees: `../wt-<squad>-<subtask>`

The brief must forbid branches or paths outside the prefix. Git cannot create
`campaign/<squad>` beside `campaign/<squad>/<subtask>`, so no branch takes the
bare prefix.

## Squad Lead Brief

Include:

- Sub-goal
- Sibling squads and file boundaries
- Base commit
- Namespace prefix
- Decomposition, or explicit authority to decompose
- Astra worker count, and the leaf file split each Astra brief must carry
- Astra brief requirements (the Codex dispatch brief contract)
- Verification command
- Stop-at-integration-branch rule
- Worktree cleanup requirement
- Report schema

Squad leads may resolve small merge conflicts but must not write feature code.
