# Agent Readiness Score — razorpay/razorpay-woocommerce

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 29% | Not Ready |
| Testing | 0 | /27 | 0% | Not Ready |
| CI/CD | 2 | /12 | 17% | Not Ready |
| **Aggregate** | **6** | **/53** | **11.3%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs on devstack in 7d)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 3 passed (AGENTS.md, .claude/, CLAUDE.md), 18 failed — .agents/skills/repo-skill/ and extracted knowledge docs absent; fail count >12 → 0 |
| C2 | Codebase navigability | 4 | 4 | 5 dirs flagged; 0 genuine gaps — razorpay-sdk/libs/ is vendor (Requests library), razorpay-sdk/src/ is documented as vendored SDK in CODEBASE_OVERVIEW.md, tests/ dirs are test scaffolding |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with sources/extracted_at frontmatter; Freshness Score: 0/4 (note: .ai/context/ docs exist but lack required frontmatter) |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project key; PHPUnit tests present but not hooked to Sonar |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | PHP/WordPress plugin; no gRPC, no REST API spec; plugin exposes WP hooks not REST endpoints |
| T3 | Devstack v2 readiness | 0 | 5 | No helmfile.yaml in repo; no dev/razorpay-woocommerce/ in kube-manifests (plugin not a service) |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (not a deployed service; WordPress plugin) |
| T4 (E2E SR) | E2E test success rate | N/A | — | No devstack E2E runs in 7d |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no skills referenced in workflows |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (WordPress plugin distributed as release artifact, not a Spinnaker-deployed service) |
| D3 | CI speed & build hygiene | 2 | 3 | p50: ~69s (~1 min) for PHPUnit tests (PRs that triggered tests); actions/cache@v4 used for composer/wp-cli; no path filters; no Docker build (PHP plugin) |
| D4 | Take-it-live config | 0 | 1 | absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker surface is false positive — "queue" keyword appears only in docs/.agent/vendor, not production code); dashboard: no; alert: no |

## Summary

`razorpay-woocommerce` is a PHP/WordPress plugin with the strongest context setup of the three repos scored — it has a well-written AGENTS.md, CLAUDE.md, and a rich `.ai/context/` directory with CODEBASE_OVERVIEW, PAYMENT_FLOW, WEBHOOK_FLOW, and more. However, the fail count of 18 (>12 threshold) places C1=0 because the full agent-ready plugin infrastructure (.agents/skills/repo-skill/ and extracted knowledge docs) is absent. Testing and CI/CD are the weakest pillars (both 0 and 2/12 respectively): PHPUnit tests exist and run quickly (~1 min) but are not hooked to SonarQube, and the plugin is not a deployed service so Devstack/spinacode don't apply. The single highest-leverage fix is bootstrapping `.agents/skills/repo-skill/` with the core extracted docs and repo-skill SKILL.md — this would unlock C1 scoring and bring the Context pillar from 4 to potentially 9+ points.
