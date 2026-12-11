# Architecture context

Status: PLACEHOLDER. Owner: TBD. Source: SRC-2 in `docs/reference/sources.md`. Read on: never.
Purpose: a dated snapshot of the organisation's architecture that every design must respect. The architect reads this before writing `docs/design/<feature>.md` and cites the sections used. The security-engineer reads it for the threat model.

## How to fill this in
- Summarise, do not paste. Keep each section to what a designer needs to make a decision.
- Link the source page for every section. Where the page and this file disagree, the page wins.
- Re-read the source and update the "Read on" date at least monthly, or when the architect finds a conflict.
- Mark each item MUST (mandatory) or SHOULD (preferred) so designs can cite them.

## 1. Landscape
- Business domains and the systems that own them: TBD
- Systems the order-management app must integrate with (ERP, payments, shipping, POS, CRM, data platform): TBD
- Context diagram link: TBD

## 2. Platform and hosting
- Cloud provider, regions, approved landing zones: TBD
- Container and runtime platform (for example Kubernetes, managed services): TBD
- Environments (dev, test, staging, prod) and promotion rules: TBD

## 3. Approved technologies
| Area | Approved | Not allowed | Notes |
|---|---|---|---|
| Languages and frameworks | Java, Spring Boot, React (this project) | TBD | confirm against org list |
| Databases | PostgreSQL | TBD | TBD |
| Messaging | Kafka | TBD | topic naming, who runs the cluster |
| Identity | External OIDC identity provider | TBD | issuer, claims, client registration process |
| Observability | TBD | TBD | logging, metrics, tracing stack |

## 4. Integration rules
- API style and gateway: TBD
- Event and topic standards (naming, schema registry, retention): TBD
- Allowed data flows between zones: TBD

## 5. Data and compliance
- Data classification levels and handling: TBD
- Personal data and retention rules: TBD
- Payment-data scope (for example PCI): TBD
- Audit and logging requirements: TBD

## 6. Security baseline
- Authentication and authorisation pattern: TBD
- Secrets management: TBD
- Network and encryption requirements: TBD

## 7. Non-functional baselines
- Availability and recovery targets (SLO, RTO, RPO): TBD
- Performance and capacity expectations: TBD

## 8. Existing decisions (ADRs) that still apply
| ID | Decision | Status | Link |
|---|---|---|---|
| ADR-TBD | TBD | accepted | TBD |

## 9. Open questions
- Q1: TBD (owner)

## Checklist before a design cites this file
- The snapshot is less than a month old, or the architect re-read the source.
- Each constraint used in the design names its section here.
