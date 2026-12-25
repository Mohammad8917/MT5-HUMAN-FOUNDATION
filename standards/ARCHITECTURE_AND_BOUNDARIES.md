# Architecture and Boundaries Standard

**Document ID:** MT5HF-STD-ARCH-001  
**Version:** 1.1.15  
**Status:** Alignment review against proposed Master Policy v1.3.44 is pending; Master Policy v1.3.25 remains the last accepted baseline. This header update records the current review target only; it does not assert semantic alignment, owner acceptance or implementation compliance.  
**Authority:** Canonical authority for detailed normative requirements and acceptance criteria within the declared domain, subject to applicable Master Policy requirements. Governance owns approval and conflict-resolution processes; the traceability register owns requirement IDs, statuses and evidence records.
**Document Owner:** Repository/Project Owner; delegation, if any, is recorded in the Governance ownership map (see Governance §9.0).
**Change history:** Authoritative history is maintained by Git commits; no parallel change log is maintained.  
**Normative-language legend (informative):** The terms `MUST` and `MUST NOT` denote mandatory controls; `SHOULD` and `SHOULD NOT` denote recommendations; `MAY` denotes optional behavior. Interpretation and deviation rules are governed by Governance §1.11.

## 1. Purpose and scope

This standard governs software structure, module boundaries, dependency direction, ownership, interfaces, and architectural change. It applies before implementation as well as during refactoring.

1.1 Architecture MUST follow verified product requirements, risk, deployment constraints and team capability rather than adopting a fashionable architecture by default.

### 1.2 Design simplicity and justified abstractions

1.2.1 Architecture SHOULD prefer the simplest design that satisfies verified requirements, risk, deployment constraints and team capability.

1.2.2 New abstractions, frameworks, generic layers and speculative extension points SHOULD NOT be introduced without a concrete requirement or demonstrated need.

## 2. Architecture decision record

2.1 Every material architectural choice MUST have an ADR containing context, problem, constraints, considered options, decision, positive and negative consequences, security/reliability implications, migration plan, review trigger, status (proposed, accepted, superseded or rejected) and decision owner.

2.2 Rejected options SHOULD be recorded when their trade-offs materially inform the decision.

## 3. Module responsibility and ownership

### 3.1 Module/package ownership metadata

3.1.1 Every maintained module/package MUST have one concise primary responsibility.

3.1.2 Every maintained module/package MUST have exactly one accountable owner, recorded as an individual or explicitly named role/team.

3.1.3 Every maintained module/package MUST declare its explicit public interfaces.

3.1.4 Every maintained module/package MUST declare its supported consumers.

3.1.5 Every maintained module/package MUST declare its upstream dependencies and prohibited dependencies.

3.1.6 Every maintained module/package that performs I/O, mutates shared state, acquires or releases resources, or interacts with an external system MUST document those side effects and lifecycle boundaries.

3.1.7 Every maintained module/package MUST identify the canonical component lifecycle-owner record where applicable; component lifecycle ownership and required lifecycle states are governed by §7.8 (ARCH-012), and resource acquisition/release ownership is governed separately by §3.1.8 (ARCH-050).

3.1.8 Every maintained module/package MUST document resource ownership where applicable. Resource ownership identifies which component is accountable for acquiring, using, releasing and cleaning up each resource; it is distinct from component/module lifecycle ownership under §3.1.7.

3.1.9 Every maintained module/package MUST declare its test boundary.

3.1.10 Every maintained module/package MUST declare the location of its architecture and verification evidence.

3.1.11 Each module/package MUST have a cohesive responsibility narrow enough for independent testing and change, and MUST NOT include unrelated responsibilities.

### 3.2 Component responsibility and cohesion

3.2.1 Every maintained class, function, method, service, and adapter MUST have one documented primary responsibility.

3.2.2 Every maintained class, function, method, service, and adapter MUST have exactly one accountable owner. Module/package ownership is governed separately by §3.1.

3.2.3 Every function and method MUST perform one coherent operation at one clear level of abstraction.

3.2.4 Every class, service, and adapter MUST encapsulate one cohesive concept, have a clear lifecycle, and expose a narrow public contract.

3.2.4.1 God objects, unbounded service classes, and classes used only as namespaces SHOULD be avoided.

3.2.5 Architecture review MUST verify actual component cohesion; the presence of a responsibility header alone is insufficient.

3.2.6 A component split MUST preserve semantic cohesion and MUST NOT create trivial wrapper layers.

3.2.7 A change that introduces mixed responsibilities in a class, function, method, service, or adapter MUST be rejected.

3.2.8 A change that duplicates authoritative logic in a class, function, method, service, or adapter MUST be rejected. Authoritative component ownership for the affected responsibility is governed by §11.1 (ARCH-021).

3.2.9 A change that creates ambiguous ownership for a class, function, method, service, or adapter MUST be rejected.

3.2.10 A component that cannot be described by one concise responsibility statement MUST be decomposed before acceptance.

**Non-normative navigation summary:** Exclusive ownership, duplicate authoritative logic, shared-library boundaries and overlap consolidation are governed by Architecture §§11.1–11.5 and Master Policy §§23.1–23.7. The directly relevant canonical controls are [MT5HF-ARCH-021](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L205), [MT5HF-ARCH-062](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L73), [MT5HF-ARCH-018](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L207), [MT5HF-ARCH-045](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L209), [MT5HF-ARCH-002](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L33), [MT5HF-ARCH-078](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L53), [MT5HF-ARCH-055](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L217), [MT5HF-ARCH-048](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L219), [MT5HF-ARCH-019](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L211), [MT5HF-ARCH-020](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L221), [MT5HF-ARCH-046](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L213) and [MT5HF-ARCH-047](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ARCHITECTURE_AND_BOUNDARIES.md#L223); the repository-search, overlap-review, same-change update, canonical-owner selection, consumer/evidence migration and deprecation processes are [MT5HF-GOV-019](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L163), [MT5HF-GOV-021](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L175), [MT5HF-GOV-022](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L179), [MT5HF-GOV-023](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L189), [MT5HF-GOV-072](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L181), [MT5HF-GOV-113](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L183), [MT5HF-GOV-073](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L185), [MT5HF-GOV-074](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L187), [MT5HF-GOV-112](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L191) and [MT5HF-GOV-114](https://github.com/Mohammad8917/MT5-HUMAN-FOUNDATION/blob/e3e32c0e210f35e0d0b16f465c84dc23ab832f30/docs/standards/ENGINEERING_GOVERNANCE_AND_EVIDENCE.md#L193). This summary creates no additional requirement or acceptance criterion.

## 4. Dependency direction

4.1 The architecture MUST define allowed dependency directions as a graph.

4.2 Dependencies MUST point toward stable policy/domain abstractions rather than from core domain logic into volatile delivery, GUI, terminal, network, or persistence details.

4.3 Boundary adapters SHOULD implement interfaces owned by the appropriate policy/domain layer where that ownership is coherent.

4.4 Each dependency edge MUST state why it exists and which contract it uses.

4.5 Transitive reachability MUST be reviewed, not only direct imports.

4.6 Cycles in the static import/dependency graph MUST NOT exist unless a formally approved exceptional design proves they are unavoidable.

4.7 Runtime event-flow cycles MUST be modeled separately from import cycles.

## 5. Interfaces and contracts

5.1 A boundary contract MUST define its input schema, units, encoding, identity and validation rules where applicable.

5.2 A boundary contract MUST define its output schema and invariants where applicable.

5.3 A boundary contract MUST define its error taxonomy and retryability where applicable.

5.4 A boundary contract MUST define its side effects and state transitions where applicable.

5.5 A boundary contract MUST define timeout, cancellation and idempotency behavior where applicable.

5.6 A boundary contract MUST define thread, process and event-loop affinity where applicable.

5.7 A boundary contract MUST define versioning and compatibility guarantees where applicable.

5.8 A boundary contract MUST define security and authorization requirements where applicable.

5.9 A boundary contract MUST define its meaningful preconditions and postconditions.

5.9.1 The implementation SHOULD select contract mechanisms according to the contract's shape: function signatures for simple contracts; dataclasses, TypedDict or validated schema models for data; and Protocol or ABC for behavioral interfaces.
5.9.2 The implementation MUST select a contract mechanism according to semantics, not habit.

## 6. Layering and isolation

6.1 Domain logic MUST remain independent of infrastructure-specific APIs unless the architecture explicitly identifies that integration as the domain's responsibility.

6.2 Adapters MUST isolate third-party, operating-system, GUI, terminal, and network behavior.

6.3 Composition roots MUST own construction and wiring; the prohibition on modules secretly instantiating global service graphs is governed by §6.4 (ARCH-054).

6.4 Modules MUST NOT secretly instantiate global service graphs; broader hidden-dependency guidance is governed by Master §6.7 (ARCH-093).

6.5 Importing a module MUST NOT perform meaningful work, including application/runtime startup, I/O or network access, terminal connections, persistent-state mutation, background thread/task/process creation, or user interaction. Such work MUST occur only through explicit entry points or explicit lifecycle methods; import-time registration side effects are prohibited here, while broader hidden-dependency guidance is governed by Master §6.7 (ARCH-093).

## 7. State, events and lifecycle

7.1 Every authoritative state MUST have one owner.

7.2 State transitions MUST be explicit and validated.

7.3 Event schemas MUST be versioned where they cross independently deployed or persisted boundaries.

7.4 Event ordering MUST be defined when relevant.

7.5 Duplicate event delivery MUST be defined and handled when relevant. Duplicate delivery means unintended or transport-level redelivery of the same logical event; it is distinct from intentional replay of retained event history under §7.7.

7.6 Stale-event handling MUST be defined when relevant.

7.7 Replay semantics MUST be defined when relevant. Replay means intentional reprocessing of retained or reconstructed event history under an explicit replay operation; it is distinct from unintended or transport-level duplicate delivery under §7.5.

7.8 Lifecycle ownership MUST cover startup, readiness, operation, degraded state, shutdown, cancellation, and recovery.

7.9 A component MUST NOT leave background work or external resources without an owner; module-level resource acquisition, use, release and cleanup documentation is governed by §3.1.8 (ARCH-050).

## 8. Architecture fitness functions

8.1 Each architecture rule that can be checked deterministically SHOULD have an automated fitness function; every rule that cannot be automated SHOULD have a documented review control and evidence path.

8.2.1 The project SHOULD use import-linter or an equivalent dependency checker to validate declared architecture dependency boundaries.
8.2.2 The project SHOULD use package-level tests to verify package contracts and isolation.
8.2.3 The project SHOULD use schema and contract tests for maintained public boundaries.
8.2.4 The project SHOULD use dependency-graph validation where the architecture and tooling make it applicable.

8.3.1 CI MUST fail on prohibited dependency edges once the corresponding architecture is implemented.

8.3.2 CI MUST fail on prohibited static import/dependency cycles once the corresponding architecture is implemented.

8.3.3 CI MUST fail when an implemented component or module lacks required ownership metadata.

8.3.4 CI MUST fail on invalid boundary imports.

8.4.1 A manually maintained diagram MUST NOT be accepted as proof of actual imports.

8.4.2 Generated dependency graphs and source-based checks MUST be used to validate implementation.

## 9. Architecture readiness gate

9.0.1 A component MUST NOT be designated architecture-ready unless all seven criteria below are satisfied and the required architecture evidence is linked to the exact reviewed commit. Where criterion 6 relies on a manual method, that method MUST be documented and approved by the accountable Architecture Domain Owner under Governance §9.0.


1. Responsibility and owner are unambiguous.
2. Allowed and forbidden dependencies are declared.
3. Public contracts and side effects are documented.
4. No prohibited cycle or dependency inversion violation exists.
5. Construction and lifecycle ownership are explicit.
6. Architecture tests or the approved manual evidence method validate the design.
7. ADRs exist for material decisions.

## 10. Evidence and exceptions

10.1 Architecture evidence MUST include the ownership register, dependency matrix/graph, ADRs, boundary contract definitions, architecture-test results and review records.

10.2 Each architecture exception MUST identify the affected edges and components.

10.3 Each architecture exception MUST record its risk assessment.

10.4 Each architecture exception MUST record its compensating controls.

10.5 Each architecture exception MUST identify its accountable owner.

10.6 Each architecture exception MUST record its approval by the authorized decision owner.

10.7 Each architecture exception MUST record an expiry date or review trigger.


## 11. Exclusive ownership and overlap prevention

11.1 Each business capability, rule, lifecycle, transformation and decision MUST have one authoritative component owner. Two components MUST NOT independently implement or maintain the same rule; authoritative state-store/value ownership is governed by §7.1 (ARCH-008). The change-rejection gate for duplicate authoritative logic is governed by §3.2.8 (ARCH-062).

11.2.1 A component MUST NOT absorb a neighboring component's responsibility merely because it can technically access the relevant data or dependency.

11.2.2 Cross-component behavior MUST be expressed through the owning component's published contract. Consumers MUST depend on that contract and MUST NOT copy or reimplement the same rule.

11.3.1 Before introducing a component or capability, the design MUST include an overlap check against the ownership register, existing contracts, dependency graph, and current implementation.

11.3.2 If equivalent responsibility exists, the design MUST extend or replace the canonical owner instead of creating a parallel implementation.

11.4.1 Non-normative cross-reference: shared libraries are maintained packages and their primary-responsibility and cohesion requirements are governed by §§3.1.1 and 3.1.11 (ARCH-002/ARCH-078).

11.4.2 Every shared library MUST have one named accountable owner.

11.4.3 A shared library MUST NOT become a second home for domain rules already owned by a domain component.

11.5.1 Review evidence MUST identify duplicate logic, duplicate state, competing interfaces, and responsibility leakage.

11.5.2 Any existing overlap MUST have one designated canonical owner and a tracked consolidation/deprecation plan.
