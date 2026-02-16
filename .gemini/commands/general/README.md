# General SDLC Commands

This directory contains language-agnostic commands for **Agentic Software Engineering**. These templates are designed to guide AI agents through the standard Software Development Life Cycle (SDLC) using a Markdown-based reference architecture.

## Overview

These commands facilitate the transition from a high-level vision to a fully implemented and audited feature. They rely on structured documentation in the `docs/` directory to maintain shared context between humans and agents.

## Included Commands

- **Initialization**: `init-readme`, `init_ux-spec`
- **Requirement Engineering**: `invent`, `invent_from_README`
- **Project Management**: `plan`, `scaffold`
- **Implementation**: `implement`, `bug`
- **Quality Assurance**: `review`, `audit`, `audit-security`, `audit-performance`, `audit-gdpr`
- **Lifecycle**: `release`

## Usage

These commands are invoked via the Gemini CLI using the `general` prefix:
```bash
/general:<command_name>
```
