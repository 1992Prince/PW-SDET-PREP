Treat this as a **3-Layer Cumulative Pyramid**, not 3 separate syllabuses. He keeps the **same 1 Telecom Project and 5 Real Memories** across all three phases—and **never moves to Phase 2 until he can speak Phase 1 without looking at notes.**

This solves the forgetting problem completely: Phase 1 builds immediate interview confidence (since he already knows 80% of it), Phase 2 adds only **10 judgment/scenario upgrades** for Visa/Adobe/Mastercard/JPM, and Phase 3 adds **8 system-depth & Amazon-LP upgrades** for FAANG. *(Coding/DSA from the PDF stays parked for the technical track later.)*

---

## Phase 1: Service-Based Companies *(Foundation — Clear First)*

**Target:** TCS, Infosys, Cognizant, Wipro, Capgemini, HCL, EPAM, LTIMindtree.

**What they test:** Process ownership, Agile execution, estimation/tracking, release sign-off, stakeholder reporting, and clean testing fundamentals.

### Questions to Lock in Phase 1 *(12 Questions — 9 already practiced in his notes)*

1. **Intro, Career Journey & Dual Role** *(30% E2E Lead / 70% TCoE + biggest E2E challenges)* — *Ready*
2. **Project Architecture, Team Size, STLC & Tools** *(Monthly release, Jira Epic → Feature → Story, OpenText ALM Octane)* — *Ready*
3. **Smoke vs. Sanity vs. Regression — and WHERE each sits in a release cycle** *(Upgraded from textbook: smoke after deploy, sanity on fresh fix build, regression pre-release + what to do when time is short)* — *Quick upgrade*
4. **Core Manual Fundamentals & Test Design Techniques** *(Verification vs. Validation, QA vs. QC, Exploratory vs. Ad-hoc, EP, BVA, Decision Tables, State Transition — tied to telecom PIN-code & order lifecycle)* — *Short answer needed*
5. **Defect Lifecycle, Ownership & Severity vs. Priority** *(Who moves each state, Reopen vs. New bug, Deferred/Rejected, telecom Sev/Pri examples)* — *Short answer needed*
6. **Test Strategy vs. Test Plan & Building Both for a New Project** *(Including Entry Criteria, Exit Criteria, RTM, and Release Sign-Off email components)* — *Ready*
7. **Shift-Left, Three Amigos, Testing Unclear Requirements & Sprint Retrospectives** — *Mostly ready (add 3 lines on Retro)*
8. **Priority/Risk-Based Testing & What NOT to Automate** *(P1/P2/P3 backlog, cost-per-run vs. change frequency, one-off flows, unstable UI)* — *Ready*
9. **Estimation, Capacity Formula (6 hrs/day), Work Allocation & Deliverable Tracking** — *Ready*
10. **Go/No-Go Sign-Off, Early Risk Escalation (RAG) & Non-Technical Reporting** — *Ready*
11. **Production Hotfix Process, Blameless RCA (ETWiki), Defect Triage, 24-hr TAT & Aging** — *Ready*
12. **People & Stakeholder Basics** *(KT/onboarding, mentoring juniors, underperformers, pushing back on management, scope creep, developer/architect conflict)* — *Ready*

> **Phase 1 Gate:** When he can speak all 12 in 60 seconds each without reading notes, he is ready to attend Service-Based Automation Lead interviews immediately.

---

## Phase 2: Tier-1 Product & Fintech GCCs *(Upgrade Layer)*

**Target:** Visa, Mastercard, Adobe, JP Morgan, Amex, PayPal.

**What changes:** They skip textbook definitions and test **real engineering scars, live test-case design, payment/checkout rigor, and safe production rollouts**.

### Questions to Add in Phase 2 *(10 Questions — built on top of Phase 1)*

13. **The 6-Bucket Live Scenario Test Design Framework:** *"How will you test a Checkout / Payment / Login-OTP / Search / File Upload page?"* *(Functional, Negative, BVA/EP, UI/UX, Security, Performance/Concurrency — covering promo expiry, inventory lock, double-charge prevention, OTP lockout, magic-byte file checks)*


14. **Fintech & High-Scale Edge Cases:** Idempotency (retries without duplicate orders/billing), cross-app data reconciliation, multi-currency/tax rounding, PCI-DSS/PII masking, and API testing depth (status codes, schema, IDOR, 429 rate limiting, contract testing with Pact)


15. **Modern Safe Deployments:** Canary Releases, Feature-Flag deployments, Phased Rollouts (10,000+ users), Roll-off/Rollback vs. Hotfix decision criteria, and post-deploy synthetic/Kibana monitoring
16. **Pressure Trade-Off:** *"You have 2 hours before release and 400 tests—what do you run?"* AND *"90% of testing is done, delivery is in 2 days, and Dev wants to push new changes—how do you handle it?"* *(Risk-based cuts + 3 structured options to leadership)*


17. **Suite Value vs. Activity:** *"Your automation suite is green every day, yet bugs still escape to production—what is wrong?"* *(Shallow assertions, stable-path bias, silent skips, env parity, test data gaps)*
18. **Measuring True Test Suite Quality & ROI:** Looking beyond coverage % — Escaped-defect rate, First-pass/Flake rate, Time-to-detect, Pre-merge regression catches, and corrected manual-effort ROI
19. **CI Debugging Method:** *"A test passes on your machine and fails in CI—walk me through your debugging order"* *(Reproduce with exact CI inputs → diff env/versions/data/timing/parallelism/network → inspect traces/DOM/Kibana before touching code + 1 real telecom scar)*
20. **Flaky Tests (Personal Scars):** *"What makes a test flaky? Name 2 causes you personally fixed"* *(Quarantine process + real fixes: brittle locators, shared data, waits, AI failure-RCA agent → ES/Grafana)*
21. **Testing Pyramid & Microservices Strategy (Web + Mobile):** Unit vs. Integration vs. Contract Testing (Pact/Testcontainers), API-heavy logic, thin E2E UI, and mocking unavailable downstream services


22. **Lead-Level Quality Engineering:** Optimizing a slow 3–4 hour suite (tiered PR smoke vs. nightly K8s, Test Impact Analysis), refactoring a poor framework incrementally, and proving leadership influence (tool resistance, disagree-and-commit, delegation)



> **Phase 2 Gate:** Once Phase 1 + these 10 answers are locked (22 questions total), he is fully competitive for **Visa, Mastercard, Adobe, and JP Morgan**.

---

## Phase 3: FAANG / Amazon QAE II Level *(Peak Depth)*

**Target:** Amazon, Google, Microsoft, Meta.

**What changes:** Deep **gray-box system troubleshooting**, **distributed/non-functional scale**, **unusual object test design**, and strict **Leadership Principle (STAR-L)** behavioral probing (separate from the mandatory DSA/coding rounds in the PDF).

### Questions to Add in Phase 3 *(7 Questions — purely additive from the Amazon QAE guide)*

* **Gray-Box System Debugging:** *"A web page is not opening in a browser—walk me through your debugging order"* (DevTools → DNS/ping/traceroute → server logs, **502 Bad Gateway vs. 504 Gateway Timeout**, SSL/CDN) plus Unix log one-liners (`grep`, `tail -f`, `awk`, `sort | uniq -c`)


* **Non-Functional & Scale Architecture:** Performance testing types (Load, Stress, Spike, Soak) and percentiles (**p50/p95/p99** over averages), Security (OWASP Top 10: SQLi, XSS, CSRF, IDOR), Cloud ephemeral PR environments, and **Chaos Engineering / failover**


* **CS & Distributed Systems for QA:** **FIFO queues** (Kafka/SQS ordering & Dead Letter Queues), race conditions/deadlocks, eventual consistency, and **Mutation Testing** (verifying tests actually catch injected bugs)


* **Ambiguous & Unusual Real-World Test Design:** Using **SFDPOT** heuristic for undocumented systems, plus non-web scenarios like **QR Codes, Google Maps (tunnel/offline), Messaging sync, Incognito privacy, and Hardware/IoT** (power loss, emergency overrides)


* **Amazon STAR-L Deep Behavioral Set:** Framing his existing telecom/TCoE stories specifically for *"Favorite Bug"* (Dive Deep + financial/customer impact), *"Big Problem Solved With a Small Solution"* (Invent & Simplify — e.g., port-9000 `browserReuse` or AI RCA agent), *"Working Out of Comfort Zone"* (learning Kubernetes/Docker), and *"Disagree and Commit"*


* **Separate Technical Track (Parked for Later):** DSA/Coding from the PDF (Strings, Arrays, HashMaps, Linked Lists, Flatten/Unflatten JSON, Log Parser, Regex) + Playwright/JS/TS internals



---

## Preparation Summary & Why This Protects His Confidence

| Phase | Target Companies | New Questions to Write | Time to Lock | Ready to Interview? |
| --- | --- | --- | --- | --- |
| **Phase 1** | Service-Based (TCS, Infy, Cognizant, EPAM, etc.) | **Only 3–4 short answers** *(rest already practiced)* | **2–3 days** (30 mins/day) | Yes — Service-Based Lead rounds |
| **Phase 2** | Adobe, Visa, Mastercard, JP Morgan, Amex | **10 crisp answers** *(reusing his 5 memories)* | **4–5 days** (30–40 mins/day) | Yes — Tier-1 Product & Fintech GCCs |
| **Phase 3** | FAANG / Amazon QAE II | **5 conceptual + LP reframes** *(coding separate)* | **3–4 days** *(only when targeting FAANG)* | Yes — FAANG QAE / SDET Lead |

### Recommended Starting Move

Do **not** touch Phase 2 or Phase 3 today. First, let's finish the **4 missing short answers in Phase 1** (Smoke/Sanity/Regression release timing, Test Design Techniques, Defect Lifecycle/Sev-Pri, and Retrospectives) in ultra-simple 4–5 bullet telecom lines—so he locks Phase 1 completely and immediately feels confident revising it.

Want me to write those **4 missing Phase 1 answers** now so Phase 1 is 100% done?