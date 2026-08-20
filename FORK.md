# Kela fork of `claude-code-action`

This is **Kela-Systems' fork** of [`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action).
It carries a small set of **tag-mode prompt** changes that our internal CI workflows
depend on. The fork is otherwise a straight copy of upstream — we deliberately keep
the diff tiny and localized so syncing with upstream stays cheap.

## Branch & tag conventions

- **`kela-main`** — the long-lived branch holding our changes on top of upstream `main`.
- **`kela-v1`, `kela-v2`, …** — release tags. Consuming workflows pin the action as
  `Kela-Systems/claude-code-action@kela-v1`. Bump to a new tag (don't silently move an
  existing one) when behaviour changes, and update the ref in the consuming workflow.
- Upstream `main` is left untouched so we can fetch/merge from it.

## Why we maintain this fork

In **tag mode** (the mode used by an `@claude` mention, with no `prompt:` input), the
action auto-generates a large user prompt that the calling workflow can't control.
Two of its built-in instructions conflicted with our requirements, and
`--append-system-prompt` (which only adds to the _system_ prompt) could not reliably
override them — so we changed the source instead.

### Change 1 — open a real PR instead of emitting a "Create a PR" link

Upstream, when Claude works on a new branch (issue trigger, or a closed PR), the
prompt tells it to **provide a manual compare-link** (`[Create a PR](…/compare/…?quick_pull=1…)`)
for a human to click. We want Claude to **actually open the PR itself** via
`gh pr create --base <base> --head <branch>` (our runners have `gh` + a token and run
with `--permission-mode bypassPermissions`). The point of our workflow is that
`@claude` finishes with a real, reviewable PR — not a link.

### Change 2 — no "Generated with Claude Code" signature

Our contribution policy forbids AI-attribution lines ("Generated with Claude Code",
"Co-Authored-By: Claude") in commits and PRs. Upstream injects
`Generated with [Claude Code](https://claude.ai/code)` into the PR body it suggests.
We strip it.

## What we changed (keep this list current when syncing)

| File                                     | Change                                                                                                                                                                                                                                                                 |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/create-prompt/index.ts`             | `generateDefaultPrompt`: the `eventData.claudeBranch` block in "B. For Straightforward Changes" now instructs `gh pr create …` instead of the compare-link, and drops the signature. "5. Final Update" line now says "include the URL of the pull request you opened". |
| `src/create-prompt/index.ts`             | `generateSimplePrompt` (only used when `USE_SIMPLE_PROMPT=true`): same compare-link → `gh pr create` swap.                                                                                                                                                             |
| `src/entrypoints/update-comment-link.ts` | The post-run step's auto-appended PR link no longer puts `Generated with [Claude Code]` in the prefilled `body=`.                                                                                                                                                      |
| `test/create-prompt.test.ts`             | Assertions updated to match (`gh pr create --base …`, "the head branch is the current branch '…'", "your comment must include the URL of the pull request you opened").                                                                                                |

Everything else is upstream. We intentionally **did not** change: the comment-only
communication model (`mcp__github_comment__update_claude_comment`), the "push to the
existing PR branch when triggered on a PR" behaviour (that's what we want), or the
"cannot modify `.github/workflows`" capability note (a real GitHub App permission
limit, not a prompt issue).

Any repo-specific guidance (build/test commands, conventions, extra MCP servers) is
supplied by the **consuming workflow** through `--append-system-prompt` and
`--mcp-config`, **not** here — this fork stays generic and reusable.

## How the action runs (no build step)

`action.yml` is a composite action that runs `src/` directly via bun
(`bun install --production` then `bun run src/entrypoints/run.ts`). There is **no
`dist`/bundle** — editing `src/` is sufficient, and changes take effect when the
action is referenced. So a sync is just: update source + tests, verify, retag.

## Syncing with upstream

```bash
git remote add upstream https://github.com/anthropics/claude-code-action.git  # once
git fetch upstream
git switch kela-main
git merge upstream/main            # or rebase; resolve conflicts in the files above
bun install
bun test test/create-prompt.test.ts
bun run typecheck                  # tsc --noEmit
# then publish a new release tag and bump the ref in the consuming workflow:
git tag kela-vN && git push origin kela-main kela-vN   # next tag after the newest in 'Sync state'
```

The conflict surface is the prompt strings in `src/create-prompt/index.ts` — if
upstream reworks the prompt structure, re-apply Change 1 and Change 2 by intent
(real `gh pr create`, no signature) rather than by literal patch.

## Sync state

| Synced to upstream            | `CLAUDE_CODE_VERSION` | Tag       |
| ----------------------------- | --------------------- | --------- |
| `main` @ 2026-08-20 (2.1.237) | 2.1.237               | `kela-v2` |
| `main` @ 2026-06-16 (2.1.178) | 2.1.178               | `kela-v1` |

`base-action/action.yml` pins an exact `CLAUDE_CODE_VERSION`, and neither this fork
nor the consuming workflows pass `--model` — so the pinned CLI's _default_ model is
what actually runs. A stale tag therefore silently keeps running a superseded model
(`kela-v1` was still on Opus 4.8 two months after upstream had moved on). Check this
table against upstream when a sync feels overdue, and pin `--model` in the consuming
workflow if it must not drift.
