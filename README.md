## Oren Segal

Applied AI engineer. I build agents, the evals that show whether they work, and the checks that show whether the evals can fail.

> **Across 525 graded runs, switching models changed cost per solved incident 25x, and no accuracy gap could be detected.** [rootcause](https://github.com/OrenSegal/rootcause) · [write-up](https://orensegal.github.io/writing/rootcause-benchmark/)

### Forecasting and experiments

| Project | What it does | Result |
|---|---|---|
| [**ny-noise**](https://github.com/OrenSegal/ny-noise) ([live](https://ny-noise.vercel.app)) | 1.6M NYC 311 noise reports mapped block by block, with next week's forecast for 177 ZIPs | 78% deviance explained on held-out areas |
| [**nyc-business-survival**](https://github.com/OrenSegal/nyc-business-survival) ([live](https://orensegal.github.io/nyc-business-survival/)) | How many NYC business licenses lapse at each renewal date, with the 2027 models frozen before those dates | About 21% lapse; ranking who will lapse added little over contacting everyone due |
| [**nyc-congestion-pricing-dbt**](https://github.com/OrenSegal/nyc-congestion-pricing-dbt) | Did the congestion toll speed up Manhattan trips? dbt over about 858M taxi and rideshare trips, difference-in-differences with a placebo year | Speeds rose, but the placebo year says the design can't separate the toll from drift |
| [**ab-test-dbt**](https://github.com/OrenSegal/ab-test-dbt) | A/B test readout on 90,189 players of a mobile game, built as tested dbt models | Keep the first gate at level 30: 7-day retention was 18.2% with the later gate against 19.0%. The groups were not split evenly, and in the worst case the difference is borderline (p = 0.056) |
| [**nba-winning-factors**](https://github.com/OrenSegal/nba-winning-factors) | 57 pre-game factors screened over 26 seasons, scored once on held-out seasons | Only rest and home-court era held up out of sample |

### Agents and evals

| Project | What it does | Result |
|---|---|---|
| [**rootcause**](https://github.com/OrenSegal/rootcause) | Incident and CI root-cause agent: hand-written tool loop over MCP, approval gate, crash-recovery log, OpenTelemetry. CLI, MCP server, GitHub Action | 25x cost spread, 77-84% pass rate across 7 model settings |
| [**litmus**](https://github.com/OrenSegal/litmus) | Mutation testing for eval suites: breaks a prompt on purpose and finds graders that can't fail | rootcause's suite killed 0 of 12 mutants |
| [**cited**](https://github.com/OrenSegal/cited) | Re-fetches every source an LLM cites and flags claims the page doesn't support | 11 of 15 unsupported claims caught; 6 of 14 supported ones also flagged |
| [**sous**](https://github.com/OrenSegal/sous) | Guard hooks for Claude Code: blocks destructive commands, fails green runs that ran no tests, gates a merge on evidence. Also ships scoped, deuce, blast-shield, architecture-lint | Every rule has a block and an allow test |

**Also:** [codebase-audit](https://github.com/OrenSegal/codebase-audit) (a codebase review skill where a separate refuter challenges every serious finding), [rag-generation](https://github.com/OrenSegal/rag-generation) (BM25 against local embeddings on 55 labelled queries), [llm-gateway-kit](https://github.com/OrenSegal/llm-gateway-kit) (caching, circuit breakers and daily spend caps for Swift apps), [signal-scout](https://github.com/OrenSegal/signal-scout), [signal-skills](https://github.com/OrenSegal/signal-skills) and [visibility](https://github.com/OrenSegal/visibility) (agent skills for finding first customers, mining podcasts and reviews, and listing a product on agent marketplaces).

Intervals, sample sizes and limitations are in each repo's README.

**Merged upstream:** [career-ops](https://github.com/career-ops-hq/career-ops), `verify-all`: one command that runs the fact, ATS and voice checks on a CV, plus a dead-link check. [PR](https://github.com/career-ops-hq/career-ops/pull/7401)

**Building [Shelfie](https://shelfie.food)**, an iOS kitchen app, pre-launch. A camera walk through the kitchen becomes a live inventory.

**Before:** since 2025, part-time, the data side of a consumer transactions business: a BigQuery warehouse that loads daily and a sales forecast that flags unusual days. Before that, five years at Reshet 13, a national TV network, most of them as Senior Data Analyst, building its ad-pricing and forecasting models.

**Writing:** [The benchmark that didn't pick a winner](https://orensegal.github.io/writing/rootcause-benchmark/) · [Three checks that passed when they shouldn't have](https://orensegal.github.io/writing/checks-that-could-not-fail/) · [Getting a pricing model adopted at Reshet 13](https://orensegal.github.io/writing/reshet-pricing-model/)

## Recent

<!-- recent starts -->
**Releases**

- [rootcause v0.5.0](https://github.com/OrenSegal/rootcause/releases/tag/v0.5.0) (2026-12-17)
- [litmus v0.5.0](https://github.com/OrenSegal/litmus/releases/tag/v0.5.0) (2026-12-17)
- [litmus v0.4.0](https://github.com/OrenSegal/litmus/releases/tag/v0.4.0) (2026-12-17)
- [sous v0.4.0](https://github.com/OrenSegal/sous/releases/tag/v0.4.0) (2026-11-02)
- [signal-skills v1.0.2](https://github.com/OrenSegal/signal-skills/releases/tag/v1.0.2) (2026-11-02)
<!-- recent ends -->

Brooklyn, NY · Open to applied AI engineering roles · [Portfolio](https://orensegal.github.io) · [LinkedIn](https://www.linkedin.com/in/oren-segal) · [orenssegal@gmail.com](mailto:orenssegal@gmail.com)
