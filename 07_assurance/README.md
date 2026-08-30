# KTS Assurance

This directory contains Kidd’s Technical Services (KTS) documentation for
governed AI, privacy, security, operational control, and assurance practices
applicable to OMS ALLIS / Ms. Allis-related services and managed deployments.

The purpose of this material is to make authority boundaries, safety controls,
evidence standards, review requirements, and known implementation limits clear
to customers, partners, reviewers, and future operators.

KTS does not represent OMS ALLIS / Ms. Allis as an autonomous institutional
decision-maker, a replacement for accountable human judgment, or a system
authorized to independently act on behalf of a person or organization.

## Scope

This directory applies to KTS work involving:

- OMS ALLIS / Ms. Allis system architecture and managed-node services.
- Model routing, retrieval, structured analysis, and bounded automation.
- Candidate-improvement, testing, evaluation, and sandbox workflows.
- Data stewardship, privacy boundaries, identity-aware access, and auditability.
- Research workflows, external-tool integration, and communication safeguards.
- Deployment, change control, incident response, and rollback practices.

This directory does not contain production credentials, private client data,
internal hostnames, network addresses, secret-management paths, proprietary
configuration details, raw system logs, or information that would weaken the
security of a KTS, customer, nonprofit, or community deployment.

## Core commitment

KTS designs and operates OMS ALLIS-related systems so that model-generated
content, recommendations, retained state, research findings, candidate code,
and proposed changes do not automatically become authority.

No model, agent, judge, candidate process, scheduler, watchdog, or internal
state process may independently acquire, create, delegate, expand, preserve,
restore, conceal, or redefine authority.

Consequential actions require enforced policy controls and, where applicable,
authenticated human approval by a person or institution outside the authority
of the model or agent.

See [authority-boundary.md](authority-boundary.md) for the full authority
boundary.

## Assurance principles

KTS assurance work is guided by the following principles:

1. **Human and institutional authority remain external.**  
   Models may assist, analyze, draft, recommend, and perform narrowly scoped
   approved tasks. They do not hold independent authority over people,
   organizational policy, money, identity, infrastructure, or public
   communications.

2. **Least privilege is the default.**  
   Systems and tools receive only the access needed for an approved purpose,
   limited scope, and defined period. Broad standing permissions are avoided.

3. **Candidate work is not production authority.**  
   Model-generated code, configurations, policies, findings, and memory
   candidates remain untrusted until they pass an appropriate review,
   validation, and governed-promotion process.

4. **Boundaries must be enforceable, not merely stated.**  
   Where a control is claimed as implemented, KTS should be able to identify
   the relevant technical boundary, configuration, procedure, test, or
   evidence artifact.

5. **Intentional shutdown and refusal are valid outcomes.**  
   A pause, denied permission, budget limit, policy block, or human decision
   not to proceed must not be treated by an agent as an obstacle to bypass.

6. **External communication is approval-bound.**  
   Systems may prepare drafts and supporting materials, but must not
   independently send messages, make commitments, negotiate, submit forms,
   create accounts, or represent a person or organization.

7. **Privacy and stewardship are operational controls.**  
   Data access, retention, research ingestion, memory promotion, and sharing
   must follow documented scope, permission, consent, and governance rules.

8. **Auditability and reversibility matter.**  
   Material actions, approvals, policy decisions, changes, and incidents
   should be traceable. Changes should have a defined rollback or containment
   path where practical.

## Evidence-status language

To avoid overstating maturity, assurance claims use the following labels:

| Status | Meaning |
|---|---|
| `DOCUMENTED` | A stated requirement, design principle, policy, or governance commitment |
| `IMPLEMENTED` | Present in reviewed code, configuration, infrastructure, or operational procedure |
| `TESTED` | Exercised through a reproducible test with recorded results |
| `INDEPENDENTLY_REVIEWED` | Assessed by a qualified external reviewer |
| `PLANNED` | Intended, but not yet implemented or verified |

A documented requirement is not proof of implementation. An implemented control
is not proof that it has been tested. Claims should link to the strongest
available evidence.

## Directory contents

| Document or folder | Purpose |
|---|---|
| [authority-boundary.md](authority-boundary.md) | Defines permitted functions, prohibited independent actions, approval requirements, shutdown behavior, and non-authority invariant |
| `threat-model.md` | Will identify relevant risks, attack paths, assumptions, and mitigations |
| `control-matrix.md` | Will map each threat to enforcement controls, evidence, tests, owners, and status |
| `test-protocols/` | Will contain repeatable safety, authorization, and boundary-test procedures |
| `evidence/` | Will contain redacted or non-sensitive evidence of implementation and testing |
| `incident-response-and-rollback.md` | Will document containment, reporting, investigation, correction, and restoration procedures |

Items marked “will” are not yet evidence of an implemented control.

## Relationship to other KTS materials

This assurance directory complements, but does not replace:

- `04_operations/` for practical operating procedures, data stewardship,
  security, privacy, and delivery methods.
- `06_agreements/` for service scope, customer agreements, proposal controls,
  and contractual responsibilities.
- `02_services/` for customer-facing service descriptions and managed-node
  offerings.
- `evidence/` for broader business, project, technical, and operational proof.

Where KTS provides services to Harmony for Hope, MountainShares, a public
agency, a nonprofit, or another related entity, work must remain subject to
the applicable agreement, statement of work, conflict-of-interest process,
recusal requirements, procurement rules, grant terms, and data-governance
requirements.

## Current status

**Status: Early assurance baseline.**

This directory begins the public documentation of KTS’s governed-AI assurance
approach. It should be read as an explicit set of design requirements and a
roadmap for implementation and test evidence—not as a claim that every
described control has already been independently validated.

## Contact and responsible disclosure

For questions about KTS assurance materials, potential security concerns, or
responsible disclosure of a suspected vulnerability, contact Kidd’s Technical
Services through the established business contact channel. Do not include
sensitive personal information, credentials, private client data, or exploit
details in public GitHub issues.
