# Overnight plan: make rootcause and litmus legit

Two cloud sessions run in parallel, one per repository. Each prompt below is standalone: paste it as the first message of a new cloud session with that repository attached. Do the "Before you start" steps first, or the sessions will stall.

```mermaid
flowchart LR
  subgraph Night["Overnight (two sessions)"]
    R["Session R: rootcause<br/>live ladder, mutation loop,<br/>audit sheet, distribution"]
    L["Session L: litmus<br/>promptfoo adapter, external suites,<br/>CI action, distribution"]
  end
  subgraph Morning["Morning (you, about 2 hours)"]
    A["Label audit<br/>40 cases, blind"]
    M["Merge PRs, add secrets,<br/>PyPI publishers, tags"]
    D["Dispatch backfill,<br/>file upstream issues"]
  end
  R --> M
  L --> M
  R --> A
  M --> D
  D --> W["Weeks 1-3: live numbers<br/>accumulate on public dashboards"]
```

## Before you start (10 minutes)

1. **Model access.** The cloud environment needs `api.anthropic.com` with an API key as a network secret (environment settings, Network secrets, Bearer). Without it, no model runs happen.
2. **Spend cap.** Set a hard monthly limit on the Anthropic key in the console. The prompts cap spend at $40 per session; the console limit is the backstop.
3. **Repositories.** Session R needs `OrenSegal/rootcause`. Session L needs `OrenSegal/litmus` and read access to `OrenSegal/rootcause`.
4. **Network.** Both sessions must clone public repositories over git. If a clone is blocked, the session says so in its report and carries on.

## Shared rules (already inside both prompts)

- Pre-register every experiment in a commit before its first run: question, data, metric, decision rule, kill criterion.
- Report nulls as nulls. A result that fails its rule is reported, not re-run until it passes.
- Write docs in ASD-STE100 Simplified Technical English, with a mermaid diagram where a flow needs one.
- No posting to third parties. Draft issues, posts and messages to files only. You send them.
- Work on `claude/` branches and open draft pull requests. Do not merge. Do not push tags.
- Keep tests, lint and type checks green.
- End with `MORNING_REPORT.md` on the branch: what ran, numbers, what failed, what was cut and why, the exact steps you must do, and proposed resume bullets with numbers that the committed results support.

---

## Session R prompt: rootcause

```text
You work on OrenSegal/rootcause overnight, unattended. Goal: turn rootcause from a strong offline study into a project with live evidence, a closed eval-improvement loop, a credible label audit, and real distribution. If a part is thin or shallow after honest effort, cut it and say why in MORNING_REPORT.md. Do not dress it up.

Read first: README.md, docs/ci-benchmark.md, docs/monitor.md, docs/results.md (sections "Mutation testing the brief" and "The rule suite"), docs/actions.md, finetune/RESULTS.md on branch claude/finetune-triage, .github/workflows/monitor.yml and release.yml.

Rules:
- Branch: claude/legit-<topic> per work package. Open a draft PR per package. Do not merge. Do not push tags.
- Pre-register every experiment in a commit before its first run (question, data, metric, decision rule, kill criterion). The commit must precede the first run timestamp in runs.sqlite or the ledger.
- Report nulls as nulls. Do not re-run an experiment until it passes.
- Model spend cap: $40 for the whole session, tracked in a running total in MORNING_REPORT.md. Stop model runs at $35.
- Docs in ASD-STE100 Simplified Technical English with mermaid diagrams where a flow needs one.
- Never post to third parties. Drafts go to files.
- Tests, ruff and ty stay green. CI must pass on every PR.

Work packages, in this order:

R0. Merge housekeeping. Open a draft PR for claude/finetune-triage (results in finetune/RESULTS.md). Rebase or merge main into it if CI needs it. Do not merge.

R1. Close the eval loop (the litmus finding). Today the brief mutants survive: 0 of 12 killed on the 25-incident suite, 2 of 14 on the rule suite, both kills via the search step, none via the rule a scenario was built for. Make the suite able to catch a single-rule regression, measured with the same litmus mutants (sweeps/litmus-brief-rule-suite-*.yaml, results/litmus/).
  - Pre-register: target model Claude Haiku (weaker models lean on the brief), 3 runs per mutant per scenario, kill = mutant fails a scenario in at least 2 of 3 runs where the baseline passed 3 of 3. Primary metric: share of rule mutants killed by the scenario built for that rule. Decision: "loop closed" if at least half of the rule mutants die on their own scenario.
  - Design new or revised scenarios where Haiku's baseline is stable (3 of 3) and the rule decides the outcome. Use dev-only iteration on a separate scenario split; freeze before the scored run.
  - Kill criterion: if after two design rounds no rule mutant dies on its own scenario, stop, report the null, and write down why (strong models do the right thing without the rule; the grader already enforces some rules).
  - Deliverable: results/litmus/<date>-loop.md, docs update, before/after kill rate.

R2. Live ladder. The 10.8x cost result is a replay of logged runs. Make the ladder run live through the monitor.
  - Add a ladder provider to `rootcause monitor run` (rules, then Claude Haiku with the cite line, then Claude Opus when the lint flags), with a daily spend cap (default $1/day) and per-verdict cost in the ledger.
  - Add a `--since` backfill mode: triage breaks from the last 30 days that are not benchmark cases, then label them with the same label() rules. This gives out-of-benchmark live numbers as soon as labels exist.
  - Update monitor.yml: ladder provider when the ANTHROPIC_API_KEY secret exists, rules otherwise; a workflow_dispatch input for the backfill; MONITOR_REPOS documented with a starter panel of 20 active public Python repositories (choose by recent Actions activity; list them with the reason).
  - Publish a live dashboard to GitHub Pages from the ledger: labelled precision, coverage, abstention, cost per correct verdict, label backlog, each with its interval and n. No number without n.
  - If this session can read public repositories' Actions runs through api.github.com, run the backfill now on 5 of the panel repositories within the spend cap and commit the ledger. If it cannot, say so; the backfill runs from Actions after merge.
  - Pre-register the live readings now (ladder precision vs the commit-count rule on labelled live breaks, at the first 100 labelled verdicts), so the numbers that arrive later are confirmatory.

R3. Label audit kit. Labels come from one person; no agreement statistic exists.
  - scripts/audit_sheet.py: draw 40 cases stratified by class and split (seed fixed, committed before anyone labels), and write audit/sheet.html plus audit/blank.csv. The sheet shows the failing log excerpt, the commits under test and the fix diff, never the label, the class or the verdict notes. One row: case id, class (change / not_change / unsure), guilty commit, minutes spent.
  - scripts/audit_score.py: read the filled CSV and report Cohen's kappa on class with a bootstrap interval, commit agreement on change cases, and the disagreements as a table. Pre-register: kappa at least 0.8 counts as reliable; below 0.6 means the benchmark labels need a second review before any new claim.
  - Do not label anything yourself. The human fills the sheet in the morning.

R4. Distribution and actual use.
  - Make the README quickstart work from a clean machine in under a minute: one command, no key, a recorded example. Test it in a fresh venv and paste the real output.
  - Release prep for 0.4.0 (distribution rootcause-agent): CHANGELOG, version bump, release notes. Check release.yml trusted publishing; write the exact PyPI pending-publisher fields the human must enter. Do not tag.
  - GitHub Marketplace readiness for the triage action: branding, inputs documented, a usage example. Write the listing steps the human must click.
  - Dogfood: add the triage workflow (read-only, comment off) to OrenSegal/rootcause itself, and write the exact snippet for OrenSegal/litmus, so real failures on real repos get triaged from day one.
  - Draft, do not post: a 600 to 900 word write-up "What 2,000 graded runs taught me about evaluating CI triage agents" (results, the ladder, the shortcut baselines, the fine-tune null, the mutation finding) to docs/posts/draft-writeup.md, and a 3-line Show HN text.

R5. Thin-or-cut review. Read the whole repo as a hostile senior eval engineer. List every claim, page, script or feature that is thin, stale or unsupported. Fix what you can in the time left; for the rest, delete it or mark it clearly. Record each decision in MORNING_REPORT.md.

Finish: MORNING_REPORT.md on the last branch, linked from each PR: spend, what ran, numbers with n and intervals, nulls, cuts, the exact human steps (secrets, PyPI, Marketplace, merges, dispatch, audit), and proposed resume bullets (one or two, improvement-first, every number traceable to a committed file).
```

---

## Session L prompt: litmus

```text
You work on OrenSegal/litmus overnight, unattended. Goal: make litmus a tool agent engineers actually use, with evidence from eval suites its author did not write. Today its findings are on the author's own suites, and its only adapter is `claude plugin eval`, which few teams use. If a part is thin or shallow after honest effort, cut it and say why in MORNING_REPORT.md.

Read first: README.md, SPEC.md, docs/SCOPE.md, docs/decisions.md, litmus/adapters/base.py and claude_plugin_eval.py, litmus/operators.py, litmus/vacuity.py, docs/scores/.

Rules:
- Branch: claude/legit-<topic> per work package. Draft PR per package. Do not merge. Do not push tags.
- Pre-register every experiment in a commit before its first run: which suites, which operators, what counts as a kill, runs per mutant, the decision rule and the kill criterion.
- Report nulls as nulls. A robust suite is a valid result.
- Model spend cap: $40 for the whole session, running total in MORNING_REPORT.md. Stop at $35. Prefer Claude Haiku for target runs.
- Docs in ASD-STE100 Simplified Technical English with mermaid diagrams where a flow needs one.
- Never post to third parties: no issues, PRs or comments on other repositories. Drafts go to files.
- Tests, lint and type checks stay green. CI must pass on every PR.

Work packages, in this order:

L1. promptfoo adapter. promptfoo is the most widely used open eval config format. Add litmus/adapters/promptfoo.py behind the existing adapter interface:
  - Read promptfooconfig.yaml (prompts inline or from files, tests, assertions). Mutate the prompts with the existing operators. Run `npx promptfoo eval` per mutant with a JSON output file, and map results back to cases.
  - Offline vacuity checks for promptfoo assertions that cannot fail (for example `not-contains` on text the output never has, a `javascript` assertion that always returns true, `llm-rubric` with no failing criterion). These need no model and no spend: make them the free first step.
  - Tests with recorded outputs, so CI needs no key.
  - Kill criterion: if the adapter cannot run end to end on at least 2 real third-party configs by 04:00 session time, stop, keep the offline vacuity checks if they work, and report.

L2. External evidence, pre-registered. Find 3 to 5 public repositories by other authors with real promptfoo configs or Claude Code plugin evals (not tutorials with one test). Clone over git. Record why each qualifies (stars, recent commits, number of tests).
  - Pre-register in a commit before the first run: the list, the operators, 3 runs per mutant, kill = fails in at least 2 of 3 where the baseline passes 3 of 3, mutation score with a Wilson interval, plus the offline vacuity scan.
  - Run the free vacuity scan on all of them first. Then mutation runs within the spend cap, smallest suites first.
  - Deliverable: docs/scores/external-<date>/ with report.json and report.md per suite, a summary table, and for each suite a drafted, polite upstream issue in docs/drafts/upstream-<repo>.md that names the untested prompt lines and the vacuous assertions with a reproduction command. Do not file them.

L3. CI gate. Add a GitHub Action (action.yml at the repository root or litmus/action) that runs the offline vacuity scan on every PR for free and, when an API key is configured, a mutation run with a minimum-score threshold that fails the job. Document inputs and a copy-paste workflow. Use it on this repository's own example suite in CI.

L4. Distribution. litmus-ci is installed from git today.
  - Release prep: version bump, CHANGELOG, trusted publishing workflow for PyPI if missing, and the exact pending-publisher fields the human must enter. Do not tag.
  - README: lead with the promptfoo path (most users), keep the Claude plugin path second. One command quickstart with no key that shows a real finding on a bundled third-party-style example. Test it in a fresh venv and paste the real output.
  - Marketplace readiness for the action: branding, listing steps for the human.
  - Draft, do not post: a short write-up "Your evals pass. Can they fail?" built on the external results, to docs/posts/draft.md.

L5. Thin-or-cut review. Read the repository as a hostile senior engineer. The shelfie_substitution adapter, the npm package litmus-skills, the Gemini extension and the BUSINESS.md file are candidates: keep each only if it works and serves a user today. Fix, mark or delete, and record each decision.

Finish: MORNING_REPORT.md on the last branch, linked from each PR: spend, what ran, numbers with n and intervals, nulls, cuts, the exact human steps, the drafted upstream issues to review, and proposed resume bullets (one or two, improvement-first, every number traceable to a committed file).
```

---

## Morning checklist (you, about 2 hours)

1. Read both `MORNING_REPORT.md` files. Reject any claim without a committed file behind it.
2. **Label audit (45 to 60 minutes).** Open `audit/sheet.html` from Session R's branch. Label the 40 cases blind, fill `audit/blank.csv`, then run `scripts/audit_score.py`. Do this before you look at the benchmark labels again.
3. **Merge** the PRs you accept, in this order: rootcause finetune, rootcause R1 to R4, litmus L1 to L4.
4. **Secrets and variables.** In rootcause: `ANTHROPIC_API_KEY` secret (spend-capped key), `MONITOR_TOKEN` (read-only fine-grained token for public repos), `MONITOR_REPOS` variable from the report's panel. Enable GitHub Pages for both repos.
5. **PyPI.** Add the pending trusted publishers for `rootcause-agent` and `litmus-ci` with the exact fields from the reports. Then push the tags the reports name.
6. **Marketplace.** List both actions using the steps in the reports.
7. **Dispatch** the rootcause monitor backfill once from the Actions tab.
8. **Upstream issues.** Edit and file the drafted litmus issues yourself, one per repository, from your own account. These are the first real users: maintainers who fix a finding are evidence.
9. **Write-ups.** Post later, once live numbers exist (week 2 or 3), not on day one.

## What "legit" looks like in 3 weeks

| project | evidence today | evidence after this plan |
|---|---|---|
| rootcause | offline study, one labeller, replayed ladder | label agreement statistic, live ladder precision and cost on out-of-benchmark failures with n, public dashboard, on PyPI and the Marketplace, triaging its own repos |
| litmus | findings on the author's own suites | promptfoo support, pre-registered findings on 3 to 5 third-party suites, upstream issues filed (some fixed), free CI gate, on PyPI |

If after the night either project still has nothing beyond its own suites and replays, cut it from the resume rather than inflate it. Shelfie and the Reshet work carry the experience section; one strong project beats two thin ones.
