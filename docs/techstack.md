# Tech Stack

This file defines the project's technical architecture, standards, and tools. AI agents MUST use the **Agent Harnessing** section to verify their work.

## Architecture
<<<<<<< HEAD
- [Describe high-level architecture here]
=======
See [architecture.md](architecture.md) for a detailed description of the project architecture.
>>>>>>> 7b556ec (feat(general-projects): Add full project sample.)

## Core Technologies
- [List languages, frameworks, databases]

## Agent Harnessing
This section defines the mandatory commands for AI agents. These commands ensure that every step of the development process is verified, ranging from static analysis to dynamic, runtime verification.

### Build
- **Command:** `[Your build command]`
- **Purpose:** Ensures the project compiles or transpiles correctly.

### Test (Static & Dynamic)
- **Unit Tests:** `[Command]` (Functional correctness of isolated units)
- **Integration Tests:** `[Command]` (Verifies interaction between components, often requires running dependencies)
- **E2E/System Tests:** `[Command]` (Validates full user flows; REQUIRES the application to be running)

### Lint & Format
- **Command:** `[Your lint command]`
- **Purpose:** Enforces code style and catches common errors.

### Security & Robustness
- **Dependency Audit:** `[Command]` (Scans for vulnerable dependencies)
- **Pentesting (DAST):** `[Command, e.g., owasp-zap]` (Dynamic scanning of the running application for vulnerabilities)
- **Fuzzing:** `[Command]` (Input stress testing)

### Performance & Efficiency
- **Benchmarking:** `[Command]` (Measures execution time and resource consumption under load)
- **Profiling:** `[Command]` (Identifies hotspots in a running application)

## Expandability
If an agent identifies a recurring verification task not listed here, it should propose an update to this section.
