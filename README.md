# .github

Org-level defaults for **dcyfr-labs**: the profile README, and the reusable
workflows every repo calls instead of keeping its own copy.

It also holds the default community health files. Every dcyfr-labs
repository without its own copy inherits them:

| File | Purpose |
|---|---|
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Contributor Covenant 3.0. Do not add per-repo copies. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to report bugs, propose changes and open pull requests |
| [`SECURITY.md`](SECURITY.md) | Private vulnerability reporting and response targets |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask for help |
| [`FUNDING.yml`](FUNDING.yml) | The Sponsor button |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Bug, feature and question forms |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The pull request checklist |

A repository overrides a default by carrying its own file. Keep a
per-repo copy only when it says something the default can't (release
commands, a DCO requirement, a plugin security policy).

## Reusable workflows

| Workflow | Purpose |
|---|---|
| [`dependabot-auto-merge.yml`](.github/workflows/dependabot-auto-merge.yml) | Auto-merge Dependabot patch/minor bumps, gated on a supply-chain package-age cooldown |
| [`dependabot-auto-merge-sweep.yml`](.github/workflows/dependabot-auto-merge-sweep.yml) | Re-run auto-merge runs that withheld, so they merge once eligible |
| [`security-review-reusable.yml`](.github/workflows/security-review-reusable.yml) | Claude Code security review |

### Dependabot auto-merge: caller contract

Auto-merge is **two reusable workflows**, and each repo needs **two thin
callers**, one per file:

- **PR mode** (`dependabot-auto-merge.yml`) evaluates the PR in the event
  payload. It merges, withholds (age cooldown), or hands off for review.
- **Sweep** (`dependabot-auto-merge-sweep.yml`) re-runs the latest auto-merge
  run of each open Dependabot PR, so a withheld PR is looked at again. Without
  a sweep caller a withheld PR stays green, mergeable and stranded.

They are separate files because a reusable workflow may not request more
permission than its caller grants, and that ceiling applies to the whole called
file. Sweep needs `actions: write` for `gh run rerun`; while both modes lived in
one file, every PR-mode call died at `startup_failure` (2026-08-31 to
2026-09-05, 20 of 20 repos).

PR-mode caller, `.github/workflows/dependabot-auto-merge.yml`:

```yaml
name: Dependabot auto-merge

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    if: ${{ github.actor == 'dependabot[bot]' }}
    uses: dcyfr-labs/.github/.github/workflows/dependabot-auto-merge.yml@main
    permissions:
      contents: write
      pull-requests: write
```

A private caller adds three read scopes, in both `permissions` blocks. On a
private repo the token cannot read check results without them:

```yaml
      checks: read
      statuses: read
      actions: read
```

Sweep caller, `.github/workflows/dependabot-auto-merge-sweep.yml`:

```yaml
name: Dependabot auto-merge sweep

on:
  schedule:
    - cron: '6 6 * * 2'   # weekly; give each repo its own weekday AND minute
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write
  actions: write

jobs:
  sweep:
    uses: dcyfr-labs/.github/.github/workflows/dependabot-auto-merge-sweep.yml@main
    permissions:
      contents: write
      pull-requests: write
      actions: write
```

What bites if you shortcut this:

- **Never add a `permissions` block to `dependabot-auto-merge.yml`.** It has
  none, so each job runs with what its caller grants. A block that lists less
  than a caller grants takes the rest away (this is how the private callers
  lost their check results), and one that lists more than any caller grants
  breaks that caller. A step that needs more gets its own file.
- **The sweep caller must grant all three permissions.** Granting less fails
  at `startup_failure`, which is silent: no check, no annotation. Run a new
  sweep caller once with `gh workflow run "Dependabot auto-merge sweep"` and
  confirm the run reached a step.
- **The sweep caller must not trigger on `pull_request`**, and needs no actor
  gate: scheduled runs have no Dependabot actor.
- **Spread the sweep cron across the week, not just the hour.** Every repo
  competes for the same hosted runners; at most three per weekday, each on its
  own minute.
- **The PR-mode gate reads `github.actor`, the account behind the latest
  push.** A commit pushed onto a Dependabot branch with a personal token (a
  lockfile sync, say) makes that run's actor the token's owner, so the run is
  skipped, and so is every sweep re-run of it.

Inputs (all optional): PR mode takes `merge-method` (`squash`),
`timeout-minutes` (`45`), `min-package-age-days` (`7`), `review-assignee`
(`dcyfr`) and `review-label` (`needs-review`); sweep takes `sweep-max-prs`
(`50`). Sweep is safe on any cadence: a PR still inside its cooldown withholds
again, and a merged PR drops out of the list.

### Dependabot auto-merge: manual review hand-off

A PR that PR mode will not merge is assigned to `review-assignee` (default
`dcyfr`) and labelled `review-label` (default `needs-review`, created on first
use). That covers major or unclassified bumps, failed or cancelled checks,
checks that could not be read, a polling timeout, and an errored merge step. Withholds are not assigned (the
age cooldown, or CI still running on a branch with no required checks),
because sweep merges them later.

Merge races are not handed off either. Sweep re-runs withheld PRs back to
back, so one merge can move the base under the next. "Base branch was
modified" is retried up to three times. A merge conflict against a base commit
less than an hour old is withheld, because Dependabot rebases conflicting PRs
itself and the rebase re-runs PR mode. A conflict is assigned only once the
base is an hour old and Dependabot still has not rebased.

Find them org-wide with
`is:pr is:open assignee:dcyfr label:needs-review org:dcyfr-labs`, or GitHub's
"Assigned to you" filter. Pass either input as `''` to switch that half off
for one caller:

```yaml
    uses: dcyfr-labs/.github/.github/workflows/dependabot-auto-merge.yml@main
    with:
      review-assignee: ''
```

### Dependabot auto-merge: branches with no required checks

Native auto-merge waits for **required** checks only. On a branch that requires
none, `gh pr merge --auto` merges at once, before CI has started: that is how
dcyfr-labs/dcyfr-labs#957 to #965 merged on 2026-10-02 with Test still queued.
Rulesets are not enforced on private repos on the Free plan, so this is every
private repo in the org, plus any public repo without a ruleset.

The workflow therefore counts the base branch's required checks first
(rulesets plus classic branch protection; a lookup that fails counts as none).
With none, it never arms auto-merge and looks at the PR's checks once:

- all finished and green: merge now
- any failed or cancelled: hand off for review
- anything still running: withhold
- the read failed, or listed no check but this workflow's own: warn "Could not
  read checks" and hand off for review. On a private caller this usually means
  the three read scopes above are missing. It can also happen if the job runs
  before any other check has registered; the next sweep looks at that PR again

It does not poll. On a private repo a waiting job bills Actions minutes for as
long as CI runs. A withheld PR is merged by the next sweep, so **a repo whose
default branch requires no checks needs a sweep caller**
([`dependabot-auto-merge-sweep.yml`](.github/workflows/dependabot-auto-merge-sweep.yml)),
or its patch/minor PRs never merge.
