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

## How the development agents work today

The system is built by a small team of humans and AI agents with deliberately different lanes. No agent has authority by itself; each lane is bounded by repository rules, CI and a human reviewer.

```text
Issue (why)
→ coding agent works in its own branch, one task per branch
→ pull request against the development branch, using a template
→ CI on every PR: build, lint, types, unit tests, end-to-end tests on throw-away infrastructure
→ full CI run on the server, result pasted into the PR
→ human review and merge (nobody merges their own PR)
→ deployment by a separate agent lane, only with explicit authorization
```

**Lanes**

- **Coding agent (Claude Code).** Writes code, tests and documentation in short-lived branches and opens pull requests. It co-signs its commits, so every change is traceable to an agent session.
- **Deployment agent (Codex).** Runs deployments and database migrations, only when a pull request is labelled as carrying a migration and a human has authorized it, with the rollback ready.
- **External developer.** Owns the base platform and infrastructure. Infrastructure changes proposed by agents are labelled as proposals for that person to decide.
- **Me.** Write the requirements, direct the agents, review and merge.

**The repository is the agent's constitution.** A single `AGENTS.md` tells any agent, from any provider, how the system is layered, which boundaries it may not cross, and what "done" means. Some examples of the rules it enforces:

- every endpoint change ships four synchronized surfaces: implementation, API documentation, an executable request collection and end-to-end tests — a backend change is not finished while its contract is incomplete;
- the API documentation is coupled to the runtime, so an undocumented endpoint fails instead of silently shipping;
- end-to-end tests refuse to run unless the database and storage names mark them as disposable;
- destructive database commands are blocked by the tooling itself, not just by instruction;
- authorization lives in the backend; hiding a screen is never treated as permission.

**Capability cards.** Each module has a short card per function: what it does, **what it does not do** (mandatory), who uses it, which files own it, which flags switch it on and where its results can be seen. CI checks the cards' format and fails a pull request that changes a module without touching its card, unless it is explicitly labelled as not changing behaviour. The cards are what the read-only knowledge service uses to answer "can the system do X?" without guessing.

**Guardrails on a free plan.** The hosting plan does not enforce branch protection, so the rules are backed by detection: a workflow opens an issue assigned to the reviewer whenever a commit reaches a protected branch without a pull request. It warns; it does not block or revert. The ownership file is guidance, not a lock — and the case study says so rather than claiming a control that does not exist.

**The team uses agents too.** Team members ask the read-only knowledge service for context (state, governing rule, owning file) before filing an issue, and can open issues or pull requests from their own coding agent. The issue and PR rules forbid personal data and secrets, and refer to records only by internal IDs.

**Next lane, designed but not built:** a customer-facing messaging agent that answers inbound questions using read-only functions of the system, with no human working the inbox in real time; people review conversations afterwards to correct and improve it.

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
- **Agents need lanes, not just prompts.** Separating who writes, who reviews, who deploys and who decides infrastructure did more for safety than any single instruction.
- **Building fast with agents displaces the commitments that are not software:** written targets, approved rules and regular reporting to the approver. They need their own cadence.
- **Deliverables should live in the client's accounts from day one,** not be "migrated at the end".
- **Attribution matters.** Working inside an organization's AI tooling makes it easy to blur what you built and what you used. This case study separates them on purpose.

## Relationship to the wider architecture

This case exercised [Engineering Execution and Verification](../CAPABILITIES.md#engineering-execution-and-verification), [Source-of-Truth and Confidence Governance](../CAPABILITIES.md#source-of-truth-and-confidence-governance), [System Migration and Reconciliation](../CAPABILITIES.md#system-migration-and-reconciliation), [Governed Operational Analytics](../CAPABILITIES.md#governed-operational-analytics) and an early implementation of an [Organizational Knowledge Service](../CAPABILITIES.md#organizational-knowledge-service).
