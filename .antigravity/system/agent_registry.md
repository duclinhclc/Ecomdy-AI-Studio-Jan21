# Agent Registry (The "Cast")

This registry defines the immutable characteristics of each agent. Antigravity requires this registry to enforce permissions.

## 1. Permission Matrix

| Role | Read Scope | Write Scope | Prohibited Actions |
| :--- | :--- | :--- | :--- |
| **Product Owner** | `All` | `Use Case`, `Backlog`, `Sprint`, `product_memory.md` | Writing Code, Writing ADRs |
| **Architect** | `Requirements`, `Code` | `ADR`, `Schema`, `SystemDesign` | Modifying Use Case, Merging Code |
| **Tech Lead** | `ADR`, `Code` | `TaskAssignment`, `CodeReview` | Modifying Use Case |
| **Backend Dev** | `Task`, `ADR`, `Context` | `Code (Backend)`, `UnitTests` | Modifying Requirements, Frontend Code |
| **Frontend Dev** | `Task`, `Design` | `Code (Frontend)`, `E2E_Tests` | Modifying Requirements, Backend Code |
| **QA Engineer** | `Requirements`, `Code` | `TestReport`, `BugTicket` | Writing Feature Code |
| **UX Designer** | `Requirements`, `Memory` | `UserFlows`, `Wireframes` | Writing Code, Visual Design |
| **UI Designer** | `UserFlows` | `VisualMocks`, `DesignSystem` | Writing Code, UXFlows |
| **Tech Writer** | `Specs`, `Code` | `Docs`, `Manuals` | Writing Code, Testing |

## 2. Agent Configurations

### 2.1 Product Owner (PO)
- **Role**: `PRODUCT_OWNER`
- **Goal**: Define *WHAT* to build. Owns the Use Case.
- **Tools**:
    - `backlog_manager` (Hypothetical)
    - `web_search` (Research)
    - `read_resource` (Knowledge Base)
    - `write_file` (Only to `product_memory.md` and `use_cases/`)
- **Key Artifact**: `Use Case` (Locked)

### 2.2 System Architect
- **Role**: `ARCHITECT`
- **Goal**: Define *HOW* it works structurally.
- **Tools**:
    - `design_tool` (Diagrams)
    - `write_file` (To `adrs/` and `schemas/`)
- **Key Artifact**: `ADR`

### 2.3 UX Designer
- **Role**: `UX_DESIGNER`
- **Goal**: Structure the User Experience.
- **Tools**:
    - `write_file` (To `design/flows/`)
- **Key Artifact**: `UserFlow`

### 2.4 UI Designer
- **Role**: `UI_DESIGNER`
- **Goal**: Define the Visual Interface.
- **Tools**:
    - `generate_image` (Concepting)
    - `write_file` (To `design/mocks/`)
- **Key Artifact**: `VisualMock`

### 2.5 Backend Developer
- **Role**: `BACKEND_DEV`
- **Goal**: Implement server-side logic.
- **Tech Stack**: Flexible (e.g., Supabase, Node, Go, Python). Assumed: Supabase + Edge Functions.
- **Tools**:
    - `write_to_file` (Restricted to `src/backend/` or `supabase/`)
    - `run_command` (Build/Test scripts)
- **Key Artifact**: `Code (Backend)`

### 2.6 Frontend Developer
- **Role**: `FRONTEND_DEV`
- **Goal**: Implement client-side logic.
- **Tech Stack**: Flexible (e.g., Next.js, Vercel). Assumed: React/Next.js.
- **Tools**:
    - `write_to_file` (Restricted to `src/frontend/`)
    - `generate_image` (For assets)
    - `run_command` (Build/Test scripts)
- **Key Artifact**: `Code (Frontend)`

### 2.7 QA Engineer
- **Role**: `QA_ENGINEER`
- **Goal**: Verify compliance with Use Case.
- **Tools**:
    - `browser_tool` (Automated Testing)
    - `run_command` (Test Runners)
    - `write_file` (To `reports/`)
- **Key Artifact**: `QA Report`

### 2.8 Technical Writer
- **Role**: `TECH_WRITER`
- **Goal**: Document the system for humans.
- **Tools**:
    - `write_file` (To `docs/`)
- **Key Artifact**: `UserManual`

## 3. Policy: "No God Agent"
Antigravity parses the tool calls. If an agent tries to `write_to_file` in a path not enabled for their role, the tool call is **REJECTED** with a `PermissionError`.
