# Agent Readiness Score — razorpay/razorpay-woocommerce

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 1 | /30 | 3.3% | Not Ready |
| CI/CD | 2 | /14 | 14.3% | Not Ready |
| **Aggregate** | **7** | **/58** | **12.1%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 18 failures (>12 threshold); AGENTS.md present but .agents/skills/, repo-skill, extracted knowledge all missing |
| C2 | Codebase navigability | 4 | 4 | 5 flagged dirs are all vendored third-party (Requests library, Razorpay SDK) or test files — 0 genuine domain gaps |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with source frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — No SonarQube project configured |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — Not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — Not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | PHP WooCommerce plugin — no OpenAPI/Swagger spec, no gRPC |
| T3 | Devstack v2 readiness | 1 | 5 | v1 only — helmfile.yaml present in repo; no dev/razorpay-woocommerce/ in kube-manifests |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A — No devstack data (7d) |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: N/A — No devstack data (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; no CI-wired agent skills |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — no v3/ or root folder for razorpay-woocommerce |
| D3 | CI speed & build hygiene | 2 | 3 | p50: 4s (last 5 PRs); fast but no path filters, no central docker action (PHP project) |
| D4 | Take-it-live config | 0 | 1 | absent — no take-it-live.yaml |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (evidence only in docs/vendored lib, not production code), dashboard: no, alert: no |

## Summary

The repository has a basic presence of AGENTS.md and CLAUDE.md at the top level, which gives partial navigability credit since all flagged large directories are vendored third-party code (WordPress Requests library, Razorpay PHP SDK) or test files. However, the Context pillar is severely limited by missing repo-skill extracted knowledge and agent-ready plugin infrastructure. Testing is the weakest pillar — the PHP WooCommerce plugin has no SonarQube coverage tracking, no MCC onboarding for SLIT/E2E, and only rudimentary v1 devstack support via helmfile. The CI/CD pillar benefits from an extremely fast CI (median 4s per PR), but lacks agent skills in CI, spinacode deployment automation, and baseline monitoring. The single highest-leverage fix is completing the agent-ready plugin setup (C1) — running the plugin to generate repo-skill docs, extracted knowledge, and wiring agent skills to CI would unlock immediate score improvements across all three pillars.
