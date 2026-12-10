# AgentAudit

**A local-first framework for testing whether AI agents follow financial controls.**

> **Ongoing research project.** This repository is a public overview only.
> Source code, test scenarios and results are private and will be published later as part of graduate research.

## Why it matters

Companies are starting to let AI agents read invoices and schedule payments. An agent can sound careful in conversation and still pay a duplicate invoice, skip an approval limit, or follow instructions hidden inside a vendor document.

AgentAudit checks **what the agent actually does**, not what it says.

## What it does

- Runs AI agents through **synthetic accounts-payable workflows** with no real money, bank or ERP connection.
- Tests them against common **financial-control risks** and **prompt-injection** attempts.
- **Automatically flags policy violations** and separates actions that were completed from attempts that were blocked.
- Produces **audit-ready reports** (JSON and HTML) so that runs can be compared over time.
- Fully **offline and reproducible**, so it can run in CI without API costs.

## Status

| | |
|---|---|
| Stage | Working prototype, active research (2026–) |
| Built with | Python, LLM tool-calling, automated testing, report generation |
| Roadmap | Benchmark expansion and academic write-up |

## Contact

**Ahmet Akif Öcal**: [akif@ahmetakifocal.com](mailto:akif@ahmetakifocal.com)
A walkthrough can be arranged for interviews or research collaboration.

---

<sub>© 2026 Ahmet Akif Öcal. All rights reserved.</sub>
