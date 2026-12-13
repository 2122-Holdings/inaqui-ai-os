# Operating Company: Governance-First, Agent-Built Case Study

This case study shows the architecture applied inside an operating company, where I took responsibility for a customer-financing line of business and the system that runs it, working mostly with AI coding and analysis agents.

It is deliberately abstracted. The company is described only as a mid-sized operating company. This file does not describe its data, customers, people, vendors, contracts, metrics, system names or current state.

## The operating challenge

The line of business ran on spreadsheets and an internal app that published straight to production with no test environment. Balances for the same customer could differ between tools. Decisions lived in chat threads. The mandate covered collections, the product portfolio, asset recovery, an operating model for the team, a portfolio data tape and the sales funnel — with one accountable person.

## Governance before code

Before building anything, the engagement got its own project OS, following the same architecture as the rest of this repository:

- a canonical model: every piece of data has exactly one home;
- a five-level confidence scale for findings;
- an **integrate → improve → invent** gate: reuse what exists before writing new code;
- escalation levels that bound what an agent may do on its own;
- a decision matrix: who proposes, who approves, who signs — which surfaced contradictions in the engagement terms early.

## Versioned requirements as the source of truth

Requirements were written as a versioned document, each requirement with an ID and a label (decided, open, future). They went through many versions in roughly a month, and code changes were checked against them. The requirements, not the conversation with the agent, said what "done" meant.

## Building with agents

After a short evaluation of three possible foundations, the decision was to build on a single existing backend instead of running three. From there:

- I wrote and merged most changes with a coding agent, in small pull requests against a development branch;
- an external developer owned the base platform and infrastructure;
- repository rules for agents (`CLAUDE.md` / `AGENTS.md`) required pull requests, one branch per task and no direct database access from agents — added to a legacy repository whose main branch was not protected.

The new system went into daily use for parts of the operation, including automated notifications, while other modules were still being built.

## Migration with reconciliation to the cent

Replacing the legacy app followed a strict sequence:

```text
Copy the legacy data into a separate schema
→ match entities on natural keys
→ review every difference with the operations team
→ reconcile balances between old and new system
→ declare the new system the official source from a fixed date
→ legacy read-only
→ legacy switched off
```

In parallel, the portfolio was reconciled against external accounting, using electronic invoicing records and payment-processor data as independent sources.

## A read-only knowledge service for agents

The company already offered a shared knowledge service to its AI clients, built and owned by its platform team. I used it as a client — rule first, then the number, citing the source and its freshness.

On the new system I started a separate **read-only tool server for agents** over curated views, designed around:

- explicit approval per person, with revocable tokens stored only as hashes;
- a log of every query;
- blocked sensitive columns, plus row, time and request limits;
- a short "what it does and what it doesn't" card for each function.

At the time of writing it is code under review, not deployed.

## Analysis with explicit hypotheses

A workforce-retention study was structured as five hypotheses, each with two questions and two indicators, on several months of governed data, and its indicators were reconciled against a previous written report. The factor everyone assumed explained departures did not predict them; a different one did — a reminder to write the hypothesis down before looking at the data.

## Lessons

- **A decision log only works if someone keeps it.** Ours stopped in the first week, when the work moved into the system. The system's own history became the de facto record, which is weaker.
- **Building fast with agents displaces the commitments that are not software:** written targets, approved rules and regular reporting to the approver. They need their own cadence.
- **Deliverables should live in the client's accounts from day one,** not be "migrated at the end".
- **Attribution matters.** Working inside an organization's AI tooling makes it easy to blur what you built and what you used. This case study separates them on purpose.

## Relationship to the wider architecture

This case exercised [Engineering Execution and Verification](../CAPABILITIES.md#engineering-execution-and-verification), [Source-of-Truth and Confidence Governance](../CAPABILITIES.md#source-of-truth-and-confidence-governance), [System Migration and Reconciliation](../CAPABILITIES.md#system-migration-and-reconciliation), [Governed Operational Analytics](../CAPABILITIES.md#governed-operational-analytics) and an early implementation of an [Organizational Knowledge Service](../CAPABILITIES.md#organizational-knowledge-service).
