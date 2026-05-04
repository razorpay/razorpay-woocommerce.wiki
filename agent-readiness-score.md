# Agent Readiness Score — razorpay/razorpay-woocommerce

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

---

## Score Summary

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0.0% | Not Ready |
| Testing | 3 | /28 | 10.7% | Not Ready |
| CI/CD | 2 | /12 | 16.7% | Not Ready |
| **Aggregate** | **5** | **/54** | **9.3%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs detected in last 7 days; excluded from denominator)`

---

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 18 failures (>12 threshold): `.agents/` structure absent, repo-skill missing, agentfill not installed; AGENTS.md and CLAUDE.md present but .agents/ scaffold missing |
| C2 | Codebase navigability | 0 | 4 | 0% adjusted coverage; genuine gap: `razorpay-sdk/src/` (32 files, PHP SDK domain entities); `razorpay-sdk/libs/Requests-2.0.4/` excluded as third-party; `tests/phpunit/` excluded as test infrastructure |
| C3 | Context freshness | 0 | 4 | No repo-skill docs found; no `sources`/`extracted_at` frontmatter anywhere |
| T1 (UT) | Unit test coverage | 3 | 3 | UT: 81.7% (SonarQube project: WoocRazorpay) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | PHP WooCommerce plugin; no go.mod, no buf.yaml, no swagger.yaml/openapi.yaml; no API contract CI checks |
| T3 | Devstack v2 readiness | 0 | 6 | No dev/razorpay-woocommerce/ in kube-manifests; no helmfile.yaml; no devstack support (plugin, not service) |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A — service not deployed on devstack |
| T4 (E2E SR) | E2E test success rate | N/A | — | No E2E runs in last 7 days |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; no agent skills (code-review, pre-mortem, etc.) wired to CI |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3/razorpay-woocommerce/ or app.json name match) |
| D3 | CI speed & build hygiene | 2 | 3 | p50: ~70s across PRs that ran repo-owned `test` job (<5 min); no path filters; no docker builds (PHP plugin, not a containerized service) |
| D4 | Take-it-live config | 0 | 1 | No take-it-live.yaml found |

---

## Summary

`razorpay-woocommerce` is a PHP WooCommerce plugin — not a containerized service — which explains the zeroes on T3 (Devstack), T2 (API contracts), and D2 (Spinacode), as these signals don't apply to a WordPress plugin distribution model. Its standout strength is excellent unit test coverage at 81.7% (SonarQube: WoocRazorpay) and a well-crafted `AGENTS.md`/`CLAUDE.md` pair. The weakest pillar is Context (0/14): the `.agents/` plugin scaffold is entirely absent — installing the `agent-ready` plugin to generate `.agents/skills/repo-skill/` with frontmatter would immediately unlock C1, C3, and eventually D1, adding ~10 points to the aggregate. Adding SLIT/E2E coverage via MCC onboarding would be the next highest-impact improvement.

---

*Cloned to `/tmp/agent-readiness-score-razorpay-woocommerce` — re-run `/agent-readiness-score razorpay-woocommerce` after changes are pushed.*
