# Agent Readiness Score — razorpay/razorpay-woocommerce

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 29% | Not Ready |
| Testing | 0 | /27 | 0% | Not Ready |
| CI/CD | 2 | /14 | 14% | Not Ready |
| **Aggregate** | **6** | **/55** | **11%** | **Not Ready** |

> Note: T4-E2E is N/A (no Argo E2E runs in last 7 days — PHP WordPress plugin not on devstack); its 3 points are excluded from the Testing denominator (30 → 27).

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 18 failures (>12 threshold): no `.agents/skills/` directory, no extracted knowledge modules (core/boundaries.md, domain/, technical-patterns.md), no agentfill/symlinks. AGENTS.md and CLAUDE.md are present. |
| C2 | Codebase navigability | 4 | 4 | 5 dirs flagged by script with no AGENTS.md/CLAUDE.md: `razorpay-sdk/libs/Requests-2.0.4/src/` (×2 — 3rd-party WP HTTP library), `razorpay-sdk/src/` (vendored Razorpay PHP SDK), `tests/phpunit/includes/` and `tests/phpunit/tests/` (test support). All are 3rd-party, vendored, or test files — zero genuine domain gaps. Adjusted coverage = 100%. |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with `sources` + `extracted_at` frontmatter exist. Freshness Score: 0/4. |
| T1 (UT) | Unit test coverage | 0 | 3 | No SonarQube project found for razorpay-woocommerce. PHPUnit runs via `.github/workflows/unit-tests.yml` but no coverage gate or Sonar integration. |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No MCC/Coralogix SLIT data (Coralogix nonprod unavailable; no SLIT pipeline in GH Actions). |
| T1 (E2E) | E2E coverage | 0 | 5 | No MCC/Coralogix E2E data. No Argo E2E workflow. PHP WordPress plugin not a backend service. |
| T2 | API & gRPC contract docs | 0 | 5 | PHP WordPress plugin — no gRPC, no go.mod, no swagger/OpenAPI spec. REST API shape inferred only from handler code. |
| T3 | Devstack v2 readiness | 0 | 5 | No `dev/razorpay-woocommerce/` in kube-manifests. No `helmfile.yaml` in repo. PHP plugin not deployed as a k8s service. |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Not on devstack; no deployment uptime data available. |
| T4 (E2E SR) | E2E test success rate | N/A | ~~3~~ | No Argo E2E runs in last 7 days (PHP plugin, no devstack). Excluded from denominator. |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory. None of the 6 standard skills (code-review, pre-mortem, risk-assessment, log-volume-optimizer, baseline-observability, observability-log-optimization) wired to CI. Repo has `.agent/skills/` with domain skills but these are not the standard CI skills. |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3/ exact, app.json name, or generic grep). PHP WordPress plugin distributed via WordPress.org plugin repo, not Spinnaker. |
| D3 | CI speed & build hygiene | 2 | 3 | p50 wall-clock ~72s (<5 min); PHPUnit job with composer caching; no Docker build (PHP plugin); no path filters on workflow; single job (no split by build/test/lint). |
| D4 | Take-it-live config | 0 | 1 | No `take-it-live.yaml` found. PHP repo with no k8s deployment workflow. |
| D5 | Baseline-monitoring | 0 | 2 | D5 script detected "worker" surface — false positive from doc/third-party mentions (`queue` keyword in CLAUDE.md, `.agent/skills/add-webhook-handler.md`, third-party Requests library). No real PHP production metric surfaces found. No baseline dashboard in `vajra-iac/dashboards/prod/baseline/`. No baseline alert onboarding in `alert-rules/baseline-monitoring-inputs/`. |

## Summary

razorpay-woocommerce is a PHP WordPress plugin (not a backend microservice) that scores **11% (Not Ready)** overall. The repo has good human-readable context (AGENTS.md, CLAUDE.md, domain skills in `.agent/skills/`), which earns C2 = 4, but the agent-ready plugin scaffolding (`.agents/skills/`, extracted knowledge modules, agentfill) is absent (C1 = 0).

Testing scores are uniformly zero because the plugin has no SonarQube integration, is not deployed to devstack, has no SLIT/E2E pipeline, and no API contract documentation (being a PHP WordPress plugin rather than a Go/Ruby microservice).

CI is fast (< 2 min PHPUnit) but earns only D3 = 2 due to missing path filters. Spinnaker/spinacode, take-it-live, and baseline monitoring are all non-applicable for this plugin distribution model.

**Highest-leverage fixes:**
1. Install the agent-ready plugin (agentfill) to populate `.agents/skills/`, extracted knowledge, and agentfill symlinks (C1: 0 → up to 4)
2. Register a SonarQube project to track PHP unit test coverage (T1-UT: 0 → up to 3)
3. Wire standard CI skills (code-review, pre-mortem) to PR workflows (D1: 0 → 1–2)
4. Add path filters to the unit-tests.yml workflow (D3: 2 → 3)

---

*Cloned to `/tmp/agent-readiness-score-razorpay-woocommerce` — re-run after changes are pushed.*
