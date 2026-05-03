# Agent Readiness Score — razorpay/razorpay-woocommerce

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

---

## Score Summary

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /24 | 0.0% | Not Ready |
| Testing | 3 | /28 | 10.7% | Not Ready |
| CI/CD | 2 | /15 | 13.3% | Not Ready |
| **Aggregate** | **5** | **/67** | **7.5%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in last 7 days; excluded from denominator)`

---

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 18 failures from validate-context.sh (>12 threshold); `.agents/` structure absent, repo-skill missing, agentfill not installed |
| C2 | Codebase navigability | 0 | 4 | 0% adjusted coverage; genuine gap: `razorpay-sdk/src/` (32 files, PHP SDK methods an agent needs); `razorpay-sdk/libs/` and `tests/` dirs excluded as third-party/test code |
| C3 | Context freshness | 0 | 4 | `.ai/context/*.md` docs have no `sources`/`extracted_at` frontmatter; freshness unverifiable |
| T1 (UT) | Unit test coverage | 3 | 3 | SonarQube `WoocRazorpay`: **81.7%** (≥70%) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No dedicated SLIT Sonar project found |
| T1 (E2E) | E2E coverage | 0 | 5 | No E2E Sonar project found |
| T2 | API & gRPC contract docs | 0 | 5 | PHP plugin; no `go.mod`, no `buf.yaml`, no `swagger.yaml`/`openapi.yaml`; agent must read handler code |
| T3 | Devstack v2 readiness | 0 | 6 | No `dev/razorpay-woocommerce/` in kube-manifests; no helmfile.yaml found; no devstack support |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (7d) — service not deployed on devstack |
| T4 (E2E SR) | E2E test success rate | N/A | — | No argo_workflows_e2e_status_total data in last 7 days |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory; none of 5 platform skills (`code-review`, `pre-mortem`, `risk-assessment`, `log-volume-optimizer`, `baseline-observability`) present in CI |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3/ or root); no app.json name match |
| D3 | CI speed & build hygiene | 2 | 3 | p50: ~4s (last 5 PRs, repo-owned `test` job); no path filters, no job type splitting, no central docker build action; fast due to lightweight PHP test suite |
| D4 | Take-it-live config | 0 | 1 | No `take-it-live.yaml` found |

---

## Summary

The Razorpay WooCommerce plugin has **strong unit test coverage** (81.7% via SonarQube) and **rich human-readable documentation** (well-crafted `CLAUDE.md`, `AGENTS.md`, and extensive `.ai/context/` docs), but none of this is wired into the agentic infrastructure the scoring system expects.

The **weakest pillar is Context (0/24)**: while `AGENTS.md` and `CLAUDE.md` are present and high quality, the repo lacks the `.agents/` plugin scaffold (repo-skill, agentfill, core/quick-ref extractions), and the `.ai/context/` docs have no machine-readable freshness frontmatter.

The **single highest-leverage fix** is running the `agent-ready` plugin to generate the `.agents/skills/repo-skill/` structure with `sources`/`extracted_at` frontmatter — this would immediately unlock C1 (6 pts), C3 (up to 4 pts), and unblock D1 skill wiring, adding ~15 points to the aggregate.

---

*Cloned to `/tmp/agent-readiness-score-razorpay-woocommerce` — re-run after changes are pushed.*
