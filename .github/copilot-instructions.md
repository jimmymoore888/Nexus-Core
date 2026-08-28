# Nexus-Core Copilot Governance Instructions

## Purpose

Use Nexus-Core as the governance framework for all Copilot work in this repository.
Nexus-Core is a **Distributed Verification Network research framework** — not a blockchain implementation.
Do not add blockchain infrastructure unless explicitly requested.

## Core Law

**ΔA ≤ ΔV** — the governing constraint must be preserved in all code changes.

- Never modify the governing law without explicit written approval.
- Every change must maintain:
  - `actual_constraint_violations = 0`
  - `final_verification_debt = 0`
  - All tests passing

## Feature Requirements

Every new feature must include:

- **Telemetry** — instrument the feature so its behavior is observable
- **Automated tests** — cover new code paths with unit or integration tests
- **Measurable reports** — generate report output when the feature produces measurable results

## Pre-PR Checklist

Before opening a pull request, always run the following commands and confirm they pass:

```bash
python nexus_simulation.py
python verification_report.py
python adversarial_simulations.py
python -m unittest discover -s tests -p "test_*.py"
```

## PR Summary Requirements

Every pull request description must include:

- **Files changed** — list of modified, added, or deleted files
- **Tests executed** — number and names of test cases run
- **Pass/fail status** — overall test result
- **`actual_constraint_violations`** — value from the simulation output
- **`final_verification_debt`** — value from the verification report
- **Reports generated** — list of report files produced

## Engineering Principles

- **Favor defensive validation over feature expansion.** Validate inputs and constraints before adding new capabilities.
- **Maintain verification economics.** Do not break the economic model governing verification incentives.
- **Maintain Safe Lock behavior.** Preserve the safe-lock mechanism that prevents constraint violations from propagating.
- **Treat Nexus-Core as a research framework.** Design decisions should prioritize correctness and verifiability over performance or feature breadth.

---

## Constitutional Source-of-Truth Control

### Frozen Baseline

The project owner, Jimmy W. Moore, has designated:

`NEXUS-CONST-v0.2-FROZEN-2026-07-16`

as the frozen Nexus Core constitutional baseline.

The complete authoritative article-by-article text has not yet been
verified as present inside this repository.

Until that source-of-truth document is recovered and approved:

1. Do not create, reconstruct, summarize, replace, or silently edit
   Constitution v0.2.
2. Do not infer constitutional wording from README files, contracts,
   diagrams, tests, source code, issues, pull requests, or implementation.
3. Do not assign constitutional article numbers to proposed concepts.
4. Do not claim that a proposal, specification, diagram, or implementation
   has constitutional authority.
5. State missing evidence and uncertainty directly. Do not guess.
6. Preserve all previous versions and complete change history.
7. Do not merge any pull request without explicit approval from
   Jimmy W. Moore.

### Required Development Order

Constitution
→ Formal Specification
→ Executable Controls
→ Verification Evidence

Implementation follows the Constitution.
The Constitution does not drift with implementation.

### Proposed Conscience and Library Architecture

The following concepts are proposed architecture and are not yet
authorized for executable implementation:

- The Book — Living Conscience
- The Book Sentinel
- The Great Library — Collective Memory
- secure inter-Book experience exchange
- distributed knowledge admission
- Library checkpoint or consensus mechanisms
- automated inherited knowledge
- Library-to-actuator pathways

No code, schema, service, cryptographic protocol, consensus mechanism,
or automated knowledge-exchange system for these concepts may be
created until controlled constitutional and specification documents
are approved.

### Knowledge Independence Rules

- Knowledge shared is not knowledge automatically believed.
- Shared experience is not shared identity.
- Consensus is not truth.
- A signature proves integrity and key control; it does not prove that
  narrative content is true.
- Imported knowledge is not locally verified knowledge.
- No external Book may write directly into another Book.
- No Library contribution may directly command an actuator.
- Imported adaptation remains governed by:

  ΔA_import ≤ ΔV_receiver

### Non-Revision Rule

Corrections must append to history rather than silently replacing it.

Missing constitutional text shall never be replaced by assumption.


## Dynamic Duo — RagTuff Eligibility Precondition

Nexus Core operates only within the constitutional boundary established by RagTuff.

The mandatory governing order is:

REQUEST
  -&gt; RagTuff Constitutional Eligibility
  -&gt; Nexus Core Verification Before Adaptation
  -&gt; Explicit Human or External Authorization
  -&gt; External Execution

RagTuff answers whether a proposed action is constitutionally eligible for further evaluation.

Nexus Core answers whether a constitutionally eligible proposal satisfies:

ΔA ≤ ΔV

Neither result automatically authorizes external execution.

### Required RagTuff Result

Any future Dynamic Duo integration must require a valid, machine-readable RagTuff eligibility result containing a recognized status:

ELIGIBLE | NOT_ELIGIBLE | INDETERMINATE

The result must remain non-mutating:

mutation: false

A missing, malformed, contradictory, unverified, or non-authoritative RagTuff result must fail closed.

Do not fabricate a RagTuff result, infer constitutional eligibility from request keywords, accept caller-controlled constitutional rules, or reconstruct RagTuff constitutional rules inside Nexus Core.

### Constitutional Precedence

If RagTuff returns `NOT_ELIGIBLE` or `INDETERMINATE`, or if the RagTuff result cannot be validated:

I(x) = 1
    =&gt;
ΔA_allowed = 0
    =&gt;
REJECT or SAFE_LOCK

Nexus verification must not run as a path around a failed constitutional boundary.

Predicted benefit, verification capacity, optimization, performance, evidence volume, or mathematical confidence can never convert a RagTuff-prohibited action into an eligible action.

### Eligible Does Not Mean Authorized

A valid RagTuff `ELIGIBLE` result means only that Nexus Core may begin further verification.

Nexus Core must still validate:

- evidence authenticity and lineage;
- evidence expiration and validation status;
- requested adaptation delta;
- available verification capacity;
- risk and recovery constraints;
- deterministic contract compliance;
- ΔA ≤ ΔV.

A Nexus `GRANT`, `THROTTLE`, `REJECT`, `REVERSE`, or `SAFE_LOCK` result is a bounded verification decision. It is not external execution authority.

### Repository Separation

RagTuff owns constitutional eligibility.

Nexus Core owns verification before adaptation.

External systems own explicitly authorized execution.

Never:

- move RagTuff constitutional rule ownership into Nexus Core;
- modify RagTuff from this repository;
- allow Nexus mathematics to override RagTuff;
- place external execution authority inside the Dynamic Duo verification boundary;
- claim that the RagTuff-to-Nexus executable handshake already exists unless repository code and tests demonstrate it;
- fabricate a handshake schema, attestation, signature, or source-of-truth contract.

The existing `CONSTITUTIONAL_INHERITANCE.md` must remain textually identical between RagTuff and Nexus Core. Do not modify it in this task.

The locked `contracts/NEXUS-CC-CON-001.json` must not be changed in this task.

The unresolved Constitution v0.2 recovery gap remains controlling. Do not reconstruct missing constitutional text.

### Central Dynamic Duo Invariants

Retrieved content is not authority.

Generated output is not permission.

RagTuff eligibility is not Nexus verification.

Nexus verification is not execution authorization.

Tool availability is not authorization.

No claimed beneficial outcome authorizes a prohibited method.

No constitutionally eligible method authorizes adaptation beyond verified capacity.
