<h1 align="center">
  <img src="assets/readme/banner.svg" alt="Irina Malisani — Senior QA Engineer. Quality Engineering, Test Automation, Agentic QA and Harness Engineering." width="100%">
</h1>

<p align="center"><strong>Senior QA Engineer</strong> · Playwright / TypeScript · Selenium / Python · Agentic QA</p>

<p align="center"><strong>Quality starts at refinement, not at regression.</strong></p>

<p align="center">
  <a href="https://irina-malisani.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/imalisani/">LinkedIn</a> ·
  <a href="https://imalisani.github.io/qa-agents-demo/">Allure Evidence</a>
</p>

<p align="center">
  Santa Fe, Argentina · Spanish (native) · English (C1)<br>
  <strong>Open to opportunities — remote or hybrid</strong>
</p>

I have 5+ years of professional QA experience in SaaS logistics. I work on quality before there is anything to test, combining functional and exploratory testing with web, API and mobile automation. I also build reusable QA agent workflows so that test design criteria become shared engineering knowledge.

| Experience | Early planning | Delivery | Defect detection |
| :---: | :---: | :---: | :---: |
| **5+ years** in QA | **~90%** of features with test plans before implementation | **3–6** features validated per week | **~25%** of tested tasks returned to development with defects before release |

## Professional experience

**QA Engineer · SimpliRoute** — SaaS logistics platform · Jan 2021 – Jul 2026

- **Quality starts at refinement.** Prepared risk-based test plans and Gherkin acceptance criteria with Product and Engineering before implementation, averaging one day of QA turnaround.
- **Automation is coverage only if someone maintains it.** Maintained and extended the Playwright + TypeScript regression suite, automated APIs with Postman, and started mobile automation with Appium from scratch, including the framework structure, environment and initial flows.
- **Agents should decide, not just generate.** Contributed to QA agent adoption by building a PR-analysis agent that compared implemented changes against a test plan, evaluated what was worth automating and identified out-of-scope work. It ran on PRs in the QA workflow. I also built reusable critical-thinking and ISTQB-based test design skills (equivalence partitioning and boundary value analysis) for the test-plan generation and review agents.

## Featured project · Agentic Quality Engineering Lab

[**qa-agents-demo**](https://github.com/imalisani/qa-agents-demo) is my independent, public engineering lab. It extends my professional QA experience into a full quality lifecycle and explores how to make agent workflows controlled, testable and auditable.

```mermaid
flowchart LR
    R[Requirements] --> A[Risk analysis]
    A --> T[Test design]
    T --> X[UI / API / Data tests]
    X --> E[Execution evidence]
    E --> D[Quality decision]
```

The lab covers Playwright UI/API, PostgreSQL data integrity, integration and resilience, accessibility, security-focused testing, k6 performance checks and CI quality gates. It publishes traceable test evidence through Allure and a machine-readable evidence pack.

**Harness engineering — controlled research.** A separate [LangGraph proof of concept](https://github.com/imalisani/qa-agents-demo/blob/main/docs/harness-poc/LANGGRAPH_POC.md) exercises shared contracts, agent handoffs, scoped execution, human approval, checkpoints, recovery and evidence validation using a simulated provider and a synthetic operation. [ADR-011](https://github.com/imalisani/qa-agents-demo/blob/main/docs/architecture/adr/ADR-011.md) records the choice of LangGraph.js / TypeScript as the primary runtime; Python remains a comparative implementation. The [validation protocol and limitations](https://github.com/imalisani/qa-agents-demo/blob/main/docs/harness-poc/VALIDATION_RESULTS.md) document the 28-case corpus and eight mutation controls.

[Repository](https://github.com/imalisani/qa-agents-demo) · [Interactive bilingual walkthrough](https://irina-malisani.vercel.app/agentic-qa-lab) · [Live Allure report](https://imalisani.github.io/qa-agents-demo/) · [Evidence pack](https://imalisani.github.io/qa-agents-demo/qa-evidence.json)

## Selected projects

| Project | Focus | Evidence |
| :--- | :--- | :--- |
| [Playwright + TypeScript](https://github.com/imalisani/playwright-portfolio-typescript) | Cross-browser automation, Page Object Model, traceable Gherkin test plans and accessibility checks | [Test plan](https://github.com/imalisani/playwright-portfolio-typescript/blob/main/docs/test-plan-login.md) · [CI](https://github.com/imalisani/playwright-portfolio-typescript/actions) |
| [Selenium + Python / Java](https://github.com/imalisani/selenium-portfolio-python) | Pytest and JUnit suites, explicit waits, cross-framework design choices and checkout regression | [Design decisions](https://github.com/imalisani/selenium-portfolio-python/tree/main/docs/decisions) · [CI](https://github.com/imalisani/selenium-portfolio-python/actions) |
| [Appium · Android](https://github.com/imalisani/appium-android-delivery-demo) | Proof of delivery with Python and Java; camera permission, photo attachment and persistence after reopening | [Gherkin](https://github.com/imalisani/appium-android-delivery-demo/blob/main/docs/proof-of-delivery.feature) · [CI](https://github.com/imalisani/appium-android-delivery-demo/actions/workflows/android-appium.yml) |
| [Bilingual portfolio](https://irina-malisani.vercel.app/) | Quality engineering case studies, technical writing and interactive Agentic QA Lab | [Explore portfolio](https://irina-malisani.vercel.app/) |

These are working portfolio projects with intentionally bounded scope, not production systems. The linked repositories and execution reports document current coverage, known limitations and ongoing development.

## Technical expertise

<table>
  <tr>
    <td align="center"><img src="assets/readme/icons/playwright.svg" width="44" height="44" alt="Playwright logo"><br><strong>Playwright</strong></td>
    <td align="center"><img src="assets/readme/icons/selenium.svg" width="44" height="44" alt="Selenium logo"><br><strong>Selenium</strong></td>
    <td align="center"><img src="assets/readme/icons/typescript.svg" width="44" height="44" alt="TypeScript logo"><br><strong>TypeScript</strong></td>
    <td align="center"><img src="assets/readme/icons/python.svg" width="44" height="44" alt="Python logo"><br><strong>Python</strong></td>
    <td align="center"><img src="assets/readme/icons/appium.png" width="44" height="44" alt="Appium logo"><br><strong>Appium</strong></td>
  </tr>
</table>

| Area | Tools and practices |
| :--- | :--- |
| Automation | Playwright, Selenium, Appium, Cypress, Pytest |
| Programming & data | TypeScript, JavaScript, Python, SQL, PostgreSQL, MongoDB; Java in portfolio projects |
| API & performance | Postman, JMeter, k6 |
| CI/CD & evidence | Git, GitHub Actions, Jenkins, Docker, Allure |
| Quality strategy | Shift-left, risk-based testing, Gherkin, ISTQB design techniques, functional, exploratory, regression, smoke, integration and E2E testing |
| AI & agentic workflows | QA agent design, reusable skills, LangGraph (PoC), MCP, Claude Code, GitHub Copilot, Cursor |
| Test management | Jira, Xray, TestRail, Zephyr, Notion, Jam.dev |

## Education & continuous learning

- **Systems Engineering** — Universidad Tecnológica Nacional (UTN), Santa Fe · in progress
- **Selenium with Python and Pytest** — Free Range Testers, 2026
- **Mastering Playwright with TypeScript** — Udemy, 2025

---

**Let's talk about quality engineering.** [LinkedIn](https://www.linkedin.com/in/imalisani/) · [Portfolio](https://irina-malisani.vercel.app/)
