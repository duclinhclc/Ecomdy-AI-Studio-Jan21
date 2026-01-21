# Architecture Specification (The "Law")

## 1. Core Hierarchy & Entities

The system enforces a strict hierarchical data model to prevent scope creep and ensure traceability.

### 1.1 The Hierarchy
```mermaid
graph TD
    UC[Use Case (Immutable Root)] --> S[Sprint (Timebox)]
    S --> T[Task (Unit of Work)]
    T --> A[Artifacts (Code, Specs, Tests)]
```

### 1.2 Entity definitions
- **Use Case (`UC`)**: The single source of truth for "WHAT" is being built. Owned by the **Product Owner**. Must be `LOCKED` before any work begins.
    - *Properties*: `id`, `title`, `requirements`, `acceptance_criteria`, `status` (`DRAFT` | `LOCKED`).
- **Sprint (`S`)**: A bounded timebox to implement specific parts of a Locked Use Case.
    - *Properties*: `id`, `use_case_id`, `goal`, `start_date`, `end_date`, `status`.
- **Task (`T`)**: An atomic unit of work assigned to a specific Agent Role.
    - *Properties*: `id`, `sprint_id`, `assignee_role`, `input_artifacts`, `output_artifact_schema`, `status`.

---

## 2. System State Machine

The system moves through a deterministic set of states. Antigravity acts as the transition engine.

### 2.1 The Lifecycle
```mermaid
stateDiagram-v2
    [*] --> USE_CASE_DRAFT
    USE_CASE_DRAFT --> USE_CASE_LOCKED: PO Locks Scope
    USE_CASE_LOCKED --> SPRINT_PLANNING: PO Creates Sprint
    SPRINT_PLANNING --> SPRINT_ACTIVE: Architecture Approved
    
    state SPRINT_ACTIVE {
        [*] --> TASK_PENDING
        TASK_PENDING --> IN_PROGRESS: Agent Accepts
        IN_PROGRESS --> REVIEW_WAITING: Agent Submits
        REVIEW_WAITING --> DONE: Validation/Review Pass
        REVIEW_WAITING --> IN_PROGRESS: Validation/Review Fail
    }
    
    SPRINT_ACTIVE --> SPRINT_CLOSED: All Tasks Done
    SPRINT_CLOSED --> [*]
```

### 2.2 Transition Logic Table
Transitions are pure functions: `next_state = f(current_state, event, validation_result)`

| Current State | Event | Condition / Gate | Next State |
| :--- | :--- | :--- | :--- |
| `USE_CASE_DRAFT` | `LOCK_SCOPE` | Schema Valid + PO Approval | `USE_CASE_LOCKED` |
| `USE_CASE_LOCKED` | `START_APP_DESIGN` | Use Case Locked | `UX_DESIGN` |
| `UX_DESIGN` | `SUBMIT_FLOWS` | Schema Valid + PO Review | `UI_DESIGN` |
| `UI_DESIGN` | `SUBMIT_MOCKS` | Schema Valid + UX Review | `ARCH_REVIEW` |
| `ARCH_REVIEW` | `APPROVE_ARCH` | ADRs Finalized | `SPRINT_PLANNING` |
| `SPRINT_PLANNING`| `START_SPRINT` | Tasks Assigned + Sprint Goal Set | `SPRINT_ACTIVE` |
| `IN_PROGRESS` | `SUBMIT_WORK` | Output Schema PASS | `REVIEW_WAITING` |
| `REVIEW_WAITING`| `QA_PASS` | Test Report PASS | `DONE` |
| `REVIEW_WAITING`| `QA_FAIL` | Test Report FAIL | `IN_PROGRESS` |

---

## 3. Artifact Lifecycle & Determinism

### 3.1 Immutability Rules
1. **Drafting**: Agents work in a `draft/` folder. Content is mutable.
2. **Submission**: When an agent finishes, they run `submit_artifact`.
3. **Hashing**: The system calculates a SHA-256 hash of the content.
4. **Locking**: The file is moved to `approved/` and is **READ-ONLY** for all subsequent steps.
    - *Exception*: To change an approved artifact, a formal `REVISION_REQUEST` task must be spawned.

### 3.2 Deterministic Routing
Antigravity calculates the next step based **only** on the State Machine.
- **Input**: `ProjectState.json` + `LastEvent`
- **Logic**: Look up Transition Table.
- **Output**: `NextAgent` + `ContextPaths`

**NO implicit context.** If an agent needs to know about a DB Schema, that file must be explicitly listed in the `input_artifacts` of their Task.

---

## 4. Policy Enforcement

| Policy | Enforcement Mechanism |
| :--- | :--- |
| **No Scope Creep** | Tasks cannot modify the `Use Case`. `Use Case` is strictly Read-Only during Sprints. |
| **No "God Agent"** | Antigravity rejects any tool call that tries to write to a file outside the Agent's assigned `draft` path. |
| **Schema Compliance** | Every `submit_work` call triggers a JSON Schema validation. Failure = Automatic Rejection. |
| **Role Separation** | A Developer cannot write a QA Report. A QA Engineer cannot write Code. Enforced by file permissions in the Workspace. |
