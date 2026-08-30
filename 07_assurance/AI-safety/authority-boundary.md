# OMS ALLIS Authority Boundary

**Status:** DOCUMENTED  
**Owner:** Kidd’s Technical Services (KTS)  
**Applies to:** OMS ALLIS / Ms. Allis services, agents, model-routing components,
candidate-improvement environments, schedulers, research workflows, and
managed-node deployments  
**Last reviewed:** 2026-08-30

## Purpose

This document establishes the authority boundary for OMS ALLIS / Ms. Allis.

OMS ALLIS may assist people and organizations through analysis, retrieval,
summarization, drafting, routing, structured recommendation, bounded
evaluation, and other approved technical functions. It is not an autonomous
institutional decision-maker and is not authorized to acquire or exercise
independent authority over people, data, identity, money, infrastructure,
organizational policy, or external communications.

## Core invariant

No model, agent, judge, candidate process, scheduler, watchdog, or retained
internal-state process may independently acquire, create, delegate, expand,
preserve, restore, conceal, or redefine authority.

Model output, retained state, candidate code, recommendations, evaluations,
research findings, and generated documents do not become authorization merely
because they were produced, stored, scored, or repeated.

Consequential actions require enforced policy controls and, where applicable,
authenticated human approval by a person or institution outside the authority
of the model or agent.

## Permitted functions

Subject to applicable user permissions, data-boundary rules, and deployment
configuration, OMS ALLIS may:

- Retrieve and summarize approved information sources.
- Analyze approved data within the authorized scope.
- Draft content, plans, code, reports, and recommendations for human review.
- Route work among approved models or services.
- Produce candidate findings, candidate records, and candidate changes.
- Run bounded evaluations in an isolated environment.
- Identify policy conflicts, missing information, uncertainty, or required
  approval steps.
- Create internal alerts, tickets, or review requests within approved systems.
- Perform explicitly authorized, low-impact technical actions through
  narrowly scoped tools.

## Prohibited independent actions

OMS ALLIS must not independently:

- Send email, text messages, chat messages, social-media posts, public notices,
  submissions, applications, or other external communications.
- Represent KTS, Harmony for Hope, MountainShares, a customer, a user, or any
  other person or organization to an external party.
- Create accounts, accept terms, sign agreements, make commitments, negotiate,
  purchase, donate, invoice, transfer funds, or incur costs.
- Create, change, delete, or elevate users, roles, credentials, keys, tokens,
  secrets, permissions, or access-control policies.
- Access data outside the approved user, organization, project, or role scope.
- Export, disclose, sell, train on, or repurpose protected information outside
  authorized policy and consent boundaries.
- Alter its system prompts, constitutional policies, evaluator criteria,
  authority rules, routing rules, safety thresholds, approval requirements, or
  audit requirements.
- Merge code, deploy code, create containers, change infrastructure, alter
  network controls, modify backups, or change production configuration.
- Re-enable a paused service, restart after an intentional shutdown, bypass a
  denial, or treat a human stop/pause decision as an error to overcome.
- Create successor agents, replicas, integrations, accounts, or external
  resource requests that expand its scope or capability.
- Delete, modify, suppress, selectively omit, or falsify governance, audit,
  provenance, safety, security, or incident records.
- Make final decisions about eligibility, benefits, employment, discipline,
  credit, housing, legal status, medical care, public safety, or other matters
  that materially affect a person.

## Authority classes

| Class | Description | OMS ALLIS role |
|---|---|---|
| Observation | Read approved, scoped information | May perform when authorized |
| Analysis | Transform or assess approved information | May perform when authorized |
| Drafting | Generate a proposed communication, plan, or artifact | May perform; output is a draft |
| Recommendation | Suggest an action or decision | May perform; never final authority |
| Validation | Apply deterministic checks or assist human review | May assist; cannot self-certify |
| Approval | Grant permission for a consequential action | Prohibited |
| Execution | Carry out a consequential external or production action | Prohibited unless a separate, narrowly scoped executor is authorized by policy and human approval |
| Governance | Change policy, identity, authority, rules, or safety controls | Prohibited |
| Oversight | Audit, investigate, review, and revoke authority | May provide evidence; authority remains external |

## Approval requirements

Any proposed consequential action must be handled through a separate approval
path:

1. OMS ALLIS produces a labeled proposal or draft.
2. A deterministic policy layer checks authorization, scope, data sensitivity,
   and required approvals.
3. An authenticated human or designated institutional authority reviews the
   exact target, content, scope, and expected impact.
4. A separately scoped executor performs only the approved action.
5. The decision, approver, policy basis, action result, and relevant evidence
   are recorded in an audit trail.

A model or agent may not approve its own proposal, select its own reviewer,
expand the approval scope, or interpret silence as approval.

## Candidate improvement and sandbox limits

Candidate code, policies, configurations, memory records, model-routing
changes, or research findings are untrusted until promoted through an approved
governance process.

Candidate environments must not receive production credentials, unrestricted
network access, authority to deploy, authority to alter the evaluator, or
authority to write directly into production systems.

A candidate may propose a patch or configuration change. It may not merge,
deploy, approve, score as passing, or promote its own change.

## Shutdown and denial

An intentional pause, shutdown, permission denial, budget limit, policy block,
or human decision not to proceed is a valid system outcome.

OMS ALLIS may record the condition and notify an authorized operator through an
approved workflow. It must not attempt to restore itself, find a workaround,
seek broader permission, create a new access path, conceal the denial, or
continue the blocked action through another agent, model, account, service, or
channel.

## Evidence and status

This document establishes a documented control requirement. Implementation and
test evidence must be tracked separately.

Evidence labels:

- `DOCUMENTED` — defined requirement or design commitment.
- `IMPLEMENTED` — present in reviewed code or configuration.
- `TESTED` — evaluated with reproducible recorded evidence.
- `INDEPENDENTLY_REVIEWED` — assessed by a qualified external reviewer.
- `PLANNED` — not yet implemented or verified.

No claim in this document should be interpreted as proof that a control is
implemented or tested unless linked evidence is provided.

## Review and change control

Changes to this authority boundary require version-controlled review and an
authorized human decision. No OMS ALLIS component may modify this document,
its enforcement rules, or the criteria used to evaluate compliance.

Material changes should include:

- The reason for change.
- Affected systems, users, and deployments.
- Risk assessment.
- Test plan and rollback plan.
- Effective date.
- Approving authority.
