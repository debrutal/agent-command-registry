# Architecture

This document describes the high-level architecture of the project.

## Overview
This project serves as a centralized registry for Gemini CLI agent commands. It defines structured workflows for Software Development Life Cycle (SDLC) tasks, enabling AI agents to follow consistent processes for planning, implementation, auditing, and review.

## System Components
- **Command Registry (`.gemini/commands/`)**: A collection of TOML files defining agent commands. Each file contains a description and a prompt that guides the agent through a specific task.
  - `sdlc/`: General SDLC workflow commands (e.g., `plan`, `implement`, `review`).
  - `sdlc-rust/`: Rust-specific SDLC workflow commands.
- **Documentation (`docs/`)**: Technical specifications, requirements, and architectural guidance for the project and the features it manages.
  - `techstack.md`: Defines the technology stack and agent harnessing rules.
  - `architecture.md`: (This document) Describes the high-level system design. Micro and macro architecture

## Data Flow
1. **Command Invocation**: A user or agent invokes a [custom-command](https://geminicli.com/docs/cli/custom-commands/) command defined in the registry.
2. **Context Gathering**: The agent reads relevant project context (e.g., requirements, tech stack).
3. **Execution**: The agent performs the tasks defined in the command's prompt, interacting with the filesystem and external tools.
4. **Verification**: The agent uses defined harnessing commands to verify the changes.

## Infrastructure
[Describe the infrastructure and deployment strategy]
