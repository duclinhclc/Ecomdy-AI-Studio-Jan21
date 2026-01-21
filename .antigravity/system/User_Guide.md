# Multi-Agent Framework User Guide

This guide provides step-by-step instructions for operating the Multi-Agent Framework.

## 1. System Overview

This system mimics a real software team structure. Work flows strictly from **Product Owner** -> **Architect/Designers** -> **Developers** -> **QA**, orchestrated by the CLI tool `ag`.

**Core Concept: Immutability**
- Once a **Use Case** is locked, it *cannot* be changed without starting over.
- Developers *cannot* change requirements.
- QA *cannot* write code.

---

## 2. CLI Quick Reference

The `ag` tool is your control panel.

| Command | Description | Example |
| :--- | :--- | :--- |
| `ag start-sprint` | Initialize a new Sprint | `ag start-sprint --use-case UC-001` |
| `ag assign-task` | Assign a task to an agent | `ag assign-task T-101 --role BACKEND_DEV` |
| `ag submit` | Submit work for review | `ag submit --artifact src/backend/api.ts` |
| `ag validate` | Check file against schema | `ag validate artifacts/use_cases/uc_1.json` |
| `ag status` | Show current state | `ag status` |

---

## 3. Workflow & Examples

### Phase 1: Product Definition (Product Owner)

**Goal**: Define *WHAT* we are building.

1.  **Draft a Use Case**: Create a JSON file in `draft/`.
2.  **Submit & Lock**:
    ```bash
    ./ag submit --artifact draft/uc_login.json
    ```

**Example Artifact: `use_cases/uc_001.json`**
```json
{
  "id": "UC-001",
  "title": "Email Login",
  "version": 1,
  "status": "LOCKED",
  "main_flow": [
    "User enters email and password",
    "System validates credentials",
    "System returns JWT token"
  ],
  "actors": ["User", "System"]
}
```

### Phase 2: Architecture & Design (Architect, UX/UI)

**Goal**: Define *HOW* it looks and works.

1.  **Assign Design Tasks**:
    ```bash
    ./ag assign-task T-001 --role UX_DESIGNER
    ./ag assign-task T-002 --role ARCHITECT
    ```
2.  **Output**: `UserFlow` diagrams and `ADR` (Architecture Decision) files.

**Example Artifact: `adrs/adr_001.json`**
```json
{
  "id": "ADR-001",
  "title": "Use Supabase Auth",
  "status": "ACCEPTED",
  "decision": "We will use Supabase Auth instead of custom JWT implementation."
}
```

### Phase 3: Sprint Planning (Product Owner)

**Goal**: Break the work into Tasks.

1.  **Create Sprint**:
    ```bash
    ./ag start-sprint --use-case UC-001 --duration "2 weeks"
    ```

**Example Artifact: `sprints/sp_001.json`**
```json
{
  "id": "SP-001",
  "use_case_id": "UC-001",
  "sprint_goal": "Implement basic login API and Page",
  "status": "ACTIVE",
  "tasks": ["T-101", "T-102"]
}
```

**Example Artifact: `tasks/t_101.json`**
```json
{
  "id": "T-101",
  "sprint_id": "SP-001",
  "assignee_role": "BACKEND_DEV",
  "title": "Implement Login API",
  "input_artifacts": ["UC-001", "ADR-001"],
  "status": "PENDING"
}
```

### Phase 4: Execution (Developers)

**Goal**: Write the code.

1.  **Pick Up Task**:
    ```bash
    ./ag assign-task T-101 --role BACKEND_DEV
    ```
    *System Note:* This commands injects `UC-001` (Read-Only) and `ADR-001` into the Developer's context.

2.  **Submit Work**:
    ```bash
    ./ag submit --artifact src/backend/auth_service.ts
    ```

### Phase 5: Quality Assurance (QA)

**Goal**: Verify the work.

1.  **Run QA**:
    ```bash
    ./ag assign-task T-102 --role QA_ENGINEER
    ```
2.  **Submit Report**:

**Example Artifact: `qa_reports/qar_001.json`**
```json
{
  "id": "QAR-001",
  "task_id": "T-101",
  "status": "PASS",
  "test_cases": [
    { "id": "TC-1", "description": "Valid Login", "result": "PASS" }
  ]
}
```

---

## 4. Troubleshooting

**"Permission Denied" Error**
> *Error: Agent FRONTEND_DEV tried to write to `backend/`*
- **Reason**: Strict role separation.
- **Fix**: Re-assign the task to `BACKEND_DEV`.

**"Validation Failed" Error**
> *Error: Property 'main_flow' missing in Use Case.*
- **Reason**: JSON Schema violation.
- **Fix**: Add the missing field matching `.antigravity/schemas/use_case.schema.json`.

---

## 5. Extending the System

To add a new role or artifact type:
1.  **Edit `agent_registry.md`**: Add the Role and Permissions.
2.  **Create Schema**: Add `schemas/new_artifact.schema.json`.
3.  **Update `orchestration_rules.md`**: Define when this agent is called.
