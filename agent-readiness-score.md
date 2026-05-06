# Agent Readiness Score — razorpay/razorpay-woocommerce

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 29% | Not Ready |
| Testing | 0 | /30 | 0% | Not Ready |
| CI/CD | 2 | /14 | 14% | Not Ready |
| **Aggregate** | **6** | **/58** | **10%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 18 failures (>12): no .agents/skills/, no extracted knowledge, no agentfill — AGENTS.md + CLAUDE.md exist; .agent/skills/ has 8 domain skills but plugin scaffolding absent |
| C2 | Codebase navigability | 4 | 4 | All 5 flagged dirs are third-party (Requests-2.0.4), vendored SDK, or test files — zero genuine domain gaps; adjusted coverage = 100% |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter; Freshness Score: 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no Sonar project found for razorpay-woocommerce |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — no MCC logs in Coralogix (30d), no wiki history |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — no MCC logs in Coralogix (30d), no wiki history |
| T2 | API & gRPC contract docs | 0 | 5 | PHP WordPress plugin — no gRPC, no swagger/openapi spec |
| T3 | Devstack v2 readiness | 0 | 5 | No dev/razorpay-woocommerce/ in kube-manifests; no helmfile.yaml; PHP plugin with no k8s deployment |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A — not on devstack |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: N/A — no argo_workflows data (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | 8 domain skills in .agent/skills/ (add-payment-method-variant, add-webhook-handler, etc.) but none of the 5 standard skills (code-review, pre-mortem, risk-assessment, log-volume-optimizer, baseline-observability); none wired to CI |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — PHP WordPress plugin not in Spinnaker |
| D3 | CI speed & build hygiene | 2 | 3 | p50: ~74s (< 5 min); single PHPUnit job with composer caching; no path filters; no Docker build (PHP plugin) |
| D4 | Take-it-live config | 0 | 1 | absent — PHP repo, no take-it-live.yaml found |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker surface is false positive from docs/third-party; no real PHP production surfaces detected); dashboard: no; alert: no |

## Summary

razorpay-woocommerce is a PHP WordPress plugin with a rich AGENTS.md and 8 domain-specific agent skills, making the codebase navigable for agents (C2 = 4). However, the repo scores near zero on Testing and CI/CD because it lacks a Sonar project for UT coverage, has no SLIT/E2E coverage data, and uses no Spinnaker deployment pipeline. The CI is fast (< 2 min PHPUnit) but has no path filters or standard agent skills in CI. The highest-leverage fix is registering a SonarQube project to track PHP unit test coverage, followed by wiring standard CI skills (code-review, pre-mortem) to pull requests.

---

*Cloned to `/tmp/agent-readiness-score-razorpay-woocommerce` — re-run after changes are pushed.*
