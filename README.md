# agent-command-registry

> [!IMPORTANT]
> **AI-Assisted Development Disclosure:** This project is developed with the intensive assistance of Artificial Intelligence. While a human developer remains "in the loop" to guide the vision, review changes, and maintain architectural integrity, the vast majority of the documentation, command templates, and implementation logic is co-authored with AI agents.

This repository provides a standardized suite of commands for **Agentic Software Engineering**. It uses a **Markdown-based Reference Architecture** where the project's vision, requirements, and plans are stored as structured text files. This approach ensures that both human developers and AI agents have a clear, shared context for every step of the Software Development Life Cycle (SDLC).

## How to use this setup

### 1. Bootstrap the Vision
Start by creating a high-level `README.md` that captures the rough idea of your project. Don't worry about details yet—focus on the core problem you're solving.

### 2. Contextualize and Refine
Run the initialization command to help the agent understand your vision and refine the project's scope:
```bash
/sdlc:init-readme
```

### 3. Define the Architecture & Tech Stack
Collaborate with the agent to define Non-Functional Requirements (NFRs) and establish a `docs/techstack.md`. This file acts as the source of truth for the technologies, patterns, and standards the agents must follow during implementation.

### 4. Invention & Requirement Engineering
Translate high-level ideas into concrete features. You can either brainstorm new ideas or extract them directly from your refined README:
```bash
/sdlc:invent
# OR
/sdlc:invent_from_README
```
This process creates individual feature requirements in `docs/features/F-XXX/requirements.md`.

### 5. Architectural Planning
Break down each feature into atomic, actionable steps. This creates a plan file with status tracking:
```bash
/sdlc:plan F-XXX
```
This generates `docs/features/F-XXX/plan.md` with checklist items `[ ]`.

### 6. Autonomous Implementation
Let the coding agent execute the plan step-by-step. The agent will implement code, run tests, and verify success before marking steps as completed `[x]`:
```bash
/sdlc:implement F-XXX
```

### 7. Continuous Auditing & Review
Maintain high standards by running specialized audits at any time:
- `/sdlc:audit-security`: Deep dive into vulnerabilities.
- `/sdlc:audit-performance`: Identify bottlenecks.
- `/sdlc:audit-gdpr`: Compliance and data privacy check.
- `/sdlc:review F-XXX`: Code quality and idiomatic pattern check.

<<<<<<< HEAD
=======
## Status & Reliability
This project is continuously verified to ensure the commands work reliably across different environments. You can check the current testing status of each workflow in the [Verification Checklist](docs/VERIFICATION_CHECKLIST.md).

>>>>>>> 7b556ec (feat(general-projects): Add full project sample.)
## Core Philosophy
By maintaining the "brain" of the project in Markdown, we enable agents to reason effectively about dependencies, verify their own work, and provide meaningful status updates without the overhead of heavy-duty project management tools.
