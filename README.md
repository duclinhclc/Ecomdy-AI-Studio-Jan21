# Antigravity Multi-Agent Framework

A distinct, deterministic, and production-ready Multi-Agent System architecture orchestrated by Antigravity.

## 🚀 Overview
This framework allows multiple AI Agents to collaborate like a real software team (Product Owner, Architect, Developers, QA) to build software. It enforces strict separation of concerns, immutability of requirements, and deterministic state transitions.

**Key Features:**
- **No God Agent**: Antigravity acts purely as a router/orchestrator.
- **Role-Based Permissions**: Agents cannot modify artifacts outside their scope.
- **Multi-Project Workspaces**: Completely isolated environments for different projects.
- **Auditability**: Every step is hashed and traceable.

## 🛠️ Quick Start

### 1. Setup
Ensure the CLI script is executable:
```bash
chmod +x ag
```

### 2. Create a Project
Initialize a new workspace for your app:
```bash
./ag create-project my_awesome_app
```

### 3. Start a Sprint
Trigger the workflow (simulated):
```bash
./ag start-sprint --project my_awesome_app --use-case UC-001
```

## 📂 Repository Structure

- **`.antigravity/`**: The System Kernel.
    - `schemas/`: JSON contracts enforcing strict inputs/outputs.
    - `system/`: Core Logic (Rules, Registry, User Guide).
- **`projects/`**: Isolated workspaces for your applications.
    - `projects/demo/`: Default demo project.
    - `projects/<your_app>/`: Your custom projects.
- **`ag`**: The Mock CLI entry point.

## 📚 Documentation
- **[User Guide](.antigravity/system/User_Guide.md)**: Detailed instructions and workflows.
- **[Architecture Spec](.antigravity/system/architecture_spec.md)**: The "Law" of the system.
- **[Agent Registry](.antigravity/system/agent_registry.md)**: Role definitions and permissions.

## 🤝 Contributing
1. Define new Roles in `agent_registry.md`.
2. Add new Artifact Schemas in `.antigravity/schemas/`.
3. Update `orchestration_rules.md` to handle new events.
