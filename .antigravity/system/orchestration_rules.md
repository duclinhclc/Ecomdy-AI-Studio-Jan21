# Orchestration Rules (The "Router")

This document defines the deterministic logic Antigravity uses to route tasks and inject context.

## 1. Routing Table
Logic: `NextAgent = LOOKUP(CurrentState, TriggerEvent)`

| Current State | Trigger Event | Next Agent | Required Context |
| :--- | :--- | :--- | :--- |
| `USE_CASE_DRAFT` | `PO_START` | **Product Owner** | `product_memory.md`, `template_use_case.json` |
| `USE_CASE_LOCKED` | `START_DESIGN` | **UX Designer** | `Use Case`, `product_memory.md` |
| `UX_DONE` | `REVIEW_FLOWS` | **Product Owner** | `UserFlows`, `Use Case` |
| `PO_APPROVED_FLOWS` | `START_UI` | **UI Designer** | `UserFlows`, `DesignSystem` |
| `UI_DONE` | `REVIEW_MOCKS` | **product Owner** | `VisualMocks`, `Use Case` |
| `PO_APPROVED_MOCKS` | `START_ARCH` | **Architect** | `Use Case`, `UserFlows`, `VisualMocks` |
| `ARCH_DONE` | `SPRINT_PLAN` | **Product Owner** | `Backlog`, `ADRs` |
| `SPRINT_ACTIVE` | `PICK_TASK_BE` | **Backend Dev** | `Task`, `ADRs`, `Use Case` (Read-only) |
| `SPRINT_ACTIVE` | `PICK_TASK_FE` | **Frontend Dev** | `Task`, `VisualMocks`, `API_Spec` |
| `DEV_DONE` | `SUBMIT_CODE` | **QA Engineer** | `Code`, `Use Case`, `TestPlan` |
| `QA_PASS` | `MERGE` | **Tech Lead** | `Code`, `QA_Report` |

## 2. Context Injection Rules
Antigravity enforces strict "Need to Know" context injection to prevent hallucination and contamination.

### 2.1 Product Owner Context
- **Writable**: `context/product_memory.md`, `artifacts/use_cases/`, `artifacts/sprints/`
- **Read-Only**: `artifacts/all/`

### 2.2 Developer Context
- **Writable**: `src/{backend|frontend}/`, `tests/`
- **Read-Only**: 
    - `artifacts/use_cases/active.json` (Strict Source of Truth)
    - `artifacts/adrs/*.json`
    - `artifacts/tasks/my_task.json`
- **Hidden**: 
    - `artifacts/budget.json`
    - `artifacts/other_agents_scratchpad/`

### 2.3 Validation Gates
Antigravity runs these checks *before* calling the Next Agent.

- **Schema Check**: `jsonschema.validate(instance=artifact, schema=role_schemas[artifact.type])`
- **Content Hash**: Verify `parent_use_case_id` matches the Hash of the Locked Use Case.
- **Dependency Check**: For `PICK_TASK`, ensure `dependencies` task status is `DONE`.

## 3. Error Handling
- **Validation Failure**: Return status `VALIDATION_FAILED` to the current agent with the Schema Error Log.
- **Context Missing**: If a required file is missing, the transition halts, and an alert is sent to the `Orchestrator Logs`.
