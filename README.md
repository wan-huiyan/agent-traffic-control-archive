# Agent Traffic Control

A focused toolkit of 4 [Claude Code](https://claude.com/claude-code) skills for **the squash/merge gotchas that bite when multiple PRs converge on the same branch** — auto-close limits, stranded follow-up commits, stacked-PR base-branch cascades, and post-squash sync.

[![license](https://img.shields.io/github/license/wan-huiyan/agent-traffic-control)](LICENSE)
[![last commit](https://img.shields.io/github/last-commit/wan-huiyan/agent-traffic-control)](https://github.com/wan-huiyan/agent-traffic-control/commits)
[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-orange)](https://claude.com/claude-code)

## When to reach for this toolkit

- You ship **multiple PRs against the same branch in close succession** — typically from parallel Claude Code sessions, an audit-driven fix-bundle flow, or a fast-moving solo-contributor repo.
- You've been bitten by GitHub's quieter merge mechanics: only one issue auto-closes, follow-up commits land on a closed branch, a stacked PR's base disappears mid-review, or a `git pull` after a squash leaves you ahead+behind on the same logical change.
- You want **mechanical recipes** for each of these that don't depend on remembering the gotcha at the right moment.

If your problem is upstream — **preventing parallel sessions from colliding on the same issue in the first place** — see the sister marketplace **[agent-squad-hr](https://github.com/wan-huiyan/agent-squad-hr)**.

## The four plugins

| Plugin | Role |
|---|---|
| [**gh-squash-merge-closes-only-one-issue**](plugins/gh-squash-merge-closes-only-one-issue/) | GitHub squash-merge auto-closes only ONE issue per PR — the rest stay OPEN even with `Closes #X, #Y, #Z`. Path A prevents (one keyword per issue: `Closes #X. Closes #Y.`); Path B recovers (find + close the orphans). |
| [**pr-followup-commit-stranded-after-squash**](plugins/pr-followup-commit-stranded-after-squash/) | Pushing a follow-up commit to a PR branch *after* the squash-merge lands the commit on a closed branch — never reaches main. Verify PR state before pushing; recover via fresh PR. |
| [**git-pull-after-squash-merge**](plugins/git-pull-after-squash-merge/) | After your PR squash-merges, `git pull` on the local feature branch leaves you in a confusing ahead+behind state. Reset to upstream main; don't try to reconcile. |
| [**stacked-pr-base-branch-deletion-auto-closes-dependent**](plugins/stacked-pr-base-branch-deletion-auto-closes-dependent/) | When a stacked PR's base branch is deleted (or auto-deleted by GitHub on merge), the dependent PR auto-closes — even if it had unmerged code. Re-target before the base disappears. |

These four cover the squash-merge mechanics that show up over and over in parallel-PR contexts. Each is a small, self-contained recipe.

## Installation

```bash
# Add the marketplace
/plugin marketplace add wan-huiyan/agent-traffic-control

# Install the plugin — one shot, gets all 4 skills
/plugin install agent-traffic-control@wan-huiyan-agent-traffic-control
```

This is a single multi-skill plugin (modeled on `superpowers`), not a marketplace of individual plugins. One install gets you all four squash/merge gotcha recipes. If you only want one of them, copy it directly into `~/.claude/skills/<skill-name>/` instead.

The marketplace name is `wan-huiyan-agent-traffic-control` (with the username prefix). The repo on GitHub is just `agent-traffic-control`.

## Note on overlap

The first plugin, **`gh-squash-merge-closes-only-one-issue`**, also ships in the [dashboard-audit-toolkit](https://github.com/wan-huiyan/dashboard-audit-toolkit) marketplace because it's the operational gotcha that surfaces when shipping audit fix-bundles at scale. Both marketplaces wrap the same canonical skill at `~/.claude/skills/gh-squash-merge-closes-only-one-issue/` — install from whichever toolkit you reach for first. The skill itself is identical.

## Related

- **[agent-squad-hr](https://github.com/wan-huiyan/agent-squad-hr)** — sister toolkit covering parallel-session coordination upstream of these merge mechanics (issue claim, worktree isolation, parallel-PR recovery, subagent integrity).
- **[dashboard-audit-toolkit](https://github.com/wan-huiyan/dashboard-audit-toolkit)** — also bundles `gh-squash-merge-closes-only-one-issue` in the audit-shipping context.

## License

MIT — see [LICENSE](LICENSE).
