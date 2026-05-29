# Vivriti Next

> Building the operating system for lending: domain software, platform foundations, decision intelligence, and production reliability.

## Ambition

Vivriti Next is building a compounding technology stack for modern lending operations.

We are not aiming for a single application. We are building a connected set of products that can move from product definition to platform execution, from operational insight to automated resilience.

```mermaid
flowchart LR
    A[OneLMS] --> B[OnePlatform]
    B --> C[Prism]
    C --> D[AIOps]
    B --> D
    A --> C
```

## What We Are Building

| Product | Role | Why it matters |
|---|---|---|
| **OneLMS** | Core lending system | Owns the lifecycle of loan booking, schedules, payments, servicing, co-lending, and reporting. |
| **OnePlatform** | Shared engineering platform | Standardizes identity, workflows, data movement, observability, deployment, and service foundations. |
| **Prism** | Insight and decision layer | Turns platform and product data into operational visibility, analytics, and decision support. |
| **AIOps** | Reliability and intelligent operations | Uses telemetry, automation, and machine intelligence to reduce operational load and improve system resilience. |

## How The Stack Grows

### 1. OneLMS establishes the system of record

OneLMS is the operational backbone for lending. It creates the core business facts: products, loan accounts, schedules, disbursements, collections, servicing events, and partner economics.

### 2. OnePlatform turns delivery into a repeatable capability

OnePlatform gives teams common rails to build and ship safely: service scaffolding, CI/CD, environments, security controls, observability, and integration patterns.

### 3. Prism converts operating data into clarity

Prism sits on top of product and platform signals to answer the questions that matter:

- What is happening across lending operations?
- Where are bottlenecks, risk signals, and anomalies emerging?
- Which product, partner, or process decisions need intervention?

### 4. AIOps closes the loop

AIOps uses the telemetry and operating context produced by the stack to automate detection, diagnosis, alert quality, and operational response across systems.

## Operating Principles

- **Docs before drift**: important product and architecture decisions are written down and reviewed.
- **Platforms over one-offs**: reusable capabilities win over isolated fixes.
- **Clear boundaries**: services, domains, and ownership should be explicit.
- **Observable by default**: every important workflow should be measurable.
- **Automation with control**: intelligence should reduce manual toil without hiding operational intent.

## Current Focus

| Area | Current direction |
|---|---|
| **OneLMS** | Defining product behavior, service boundaries, and implementation baselines for the next-generation LMS. |
| **OnePlatform** | Establishing deployment, runtime, security, and developer workflow foundations. |
| **Prism** | Shaping a future-ready analytics and decision surface on top of lending and platform events. |
| **AIOps** | Building toward proactive monitoring, operational intelligence, and automated remediation patterns. |

## Repositories

- [`OneLMS`](https://github.com/vivriti-next-ltd/OneLMS): next-generation loan management system
- [`GitOps`](https://github.com/vivriti-next-ltd/GitOps): infrastructure and delivery control plane
- `OnePlatform`: shared platform capability layer
- `Prism`: insight and decision intelligence layer
- [`AIOps`](https://github.com/vivriti-next-ltd/AIOps): intelligent operations and reliability automation

## Direction

Vivriti Next grows as these layers reinforce each other:

- better product systems create better operational data
- better platform foundations create safer and faster delivery
- better insight creates better decisions
- better operational intelligence creates better uptime and scale

That is the ambition: not a collection of disconnected repos, but a coherent technology platform for lending.
