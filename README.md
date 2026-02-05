# AET_TaskOps — AI-Driven Project Management Orchestration Platform

## Overview

AET_TaskOps is an intelligent project management platform that leverages artificial intelligence to autonomously orchestrate, decompose, and track complex software projects. The system replaces traditional manual project management workflows with an AI-native architecture where multiple specialized agents collaborate to plan, execute, validate, and deliver work units.

The platform draws inspiration from Kanban methodology but extends it significantly through AI automation. A central AI Project Manager maintains visibility over the entire project lifecycle, segmenting work into manageable units that flow through an automated pipeline until completion.

This is an internal tool designed for technical teams who require intelligent automation of project management overhead while maintaining human oversight where necessary.

## Architecture

The platform consists of five primary components that work in concert:

### AI Project Manager

The central coordinator responsible for high-level project decomposition. This agent takes a project objective and segments it into logical phases and milestones. It maintains the overall project state, monitors progress across all active contracts, and makes prioritization decisions based on dependencies and resource availability.

The Project Manager operates at the strategic level, answering questions such as:
- What are the major phases of this project?
- What dependencies exist between work units?
- Which contracts should be prioritized given current resources?
- When should human intervention be requested?

### AI Agent Orchestrator

The orchestrator bridges strategic planning and tactical execution. It takes high-level tasks from the Project Manager and decomposes them into granular "contracts" — self-contained units of work with clear objectives, acceptance criteria, and context boundaries.

Each contract specifies:
- The work to be accomplished
- Success criteria and validation requirements
- Context boundaries (what the agent should and should not consider)
- Dependencies on other contracts
- Estimated complexity and resource requirements

The orchestrator manages the contract lifecycle from creation through completion, ensuring that work flows efficiently through the system.

### AI Agent Dispatcher

The dispatcher is responsible for assigning individual tasks to specialized execution agents. It maintains a registry of available agent containers, each configured with specific capabilities and context limits.

When a task requires execution, the dispatcher:
1. Evaluates task requirements against available agent capabilities
2. Selects the appropriate container based on skill matching
3. Constructs the task context (limited to what the agent needs)
4. Dispatches the task and monitors for completion
5. Handles retries, timeouts, and failure recovery

The dispatcher enforces strict context isolation — each agent receives only the information necessary for its specific task.

### Specialized Agent Containers

Agent containers are Dockerized execution environments, each tailored for a specific type of work. The architecture supports unlimited container types; examples include:

| Container ID | Purpose | Context |
|--------------|---------|---------|
| container-001 | Frontend UI/UX (React, Shadcn) | Design specs, component requirements, design system |
| container-002 | API Development (TypeScript/Bun) | Endpoint specifications, data models, integration points |
| container-003 | Database Schema (PostgreSQL) | Entity relationships, migration requirements |
| container-004 | Documentation (Markdown) | Content requirements, formatting standards |
| container-NN | [Specialized purpose] | [Task-specific context] |

Each container runs a lightweight agent runtime capable of accepting tasks, executing work, and returning results. Containers are ephemeral — they are created on demand and destroyed after task completion.

### Validator-Reviewer Agent

Before any work is marked complete, the Validator-Reviewer examines the output against contract requirements. This agent:
- Verifies that acceptance criteria are met
- Checks code quality against established standards
- Ensures completeness and consistency
- Identifies obvious defects or regressions
- Either approves the work or returns it to the dispatcher with specific feedback

The Validator serves as a quality gate that prevents incomplete or substandard work from flowing downstream.

## Core Concepts

### Contracts

A contract is the fundamental unit of work in AET_TaskOps. Unlike a simple task list item, a contract contains everything needed for an agent to complete a unit of work autonomously:

- **Objective**: What needs to be accomplished
- **Acceptance Criteria**: How completion is measured
- **Context Bundle**: Relevant information (documentation, specifications, code snippets)
- **Constraints**: Boundaries and limitations
- **Dependencies**: Other contracts that must complete first
- **Human Tags**: Any items requiring human review

Contracts flow through the Kanban board states: Backlog → In Progress → Review → Blocked → Done.

### Tasks

Tasks are atomic work items dispatched to agent containers. A contract may contain multiple tasks that execute sequentially or in parallel. Each task is:
- Self-contained (no external references beyond the provided context)
- Time-bounded (with configurable timeout)
- Reproducible (can be re-executed if needed)

### Human Tags

Certain items in the Kanban board can be tagged for human attention. When an item carries a human tag:
- AI agents will not modify or complete it
- It appears in a dedicated human queue
- Humans can provide input that becomes part of the context for AI work
- The system waits for human action before proceeding past the tag

### Dependencies

The system enforces dependency ordering between contracts. A contract cannot enter "In Progress" until all its dependencies are in "Done" state. The AI Project Manager analyzes dependency graphs to identify critical paths and optimize execution order.

## Technology Stack

### Frontend

- **React**: UI framework for the Kanban interface
- **Shadcn/ui**: Component library for consistent, accessible design
- **Bun**: Runtime and package manager for the frontend application

### Backend Services

- **Pending**: To be determined — requires architecture decision

### Infrastructure

- **Docker**: Containerization for agent execution environments
- **Container Orchestration**: Pending — requires architecture decision

## Project Status

AET_TaskOps is in the early design phase. The following components require definition and implementation:

| Component | Status |
|-----------|--------|
| Project Manager Agent | Designed, implementation pending |
| Agent Orchestrator | Designed, implementation pending |
| Agent Dispatcher | Designed, implementation pending |
| Docker Container Templates | Designed, implementation pending |
| Validator-Reviewer Agent | Designed, implementation pending |
| Kanban Frontend | Designed, implementation pending |
| Backend API | Pending — architecture decision required |
| Authentication | Pending — architecture decision required |
| Database Schema | Pending — architecture decision required |
| Agent Runtime | Pending — technology evaluation required |

## Getting Started

This project is not yet ready for deployment. When ready, setup instructions will be provided.

## Development

### Prerequisites

- Bun 1.0 or later
- Docker and Docker Compose
- Access to LLM API (provider to be determined)

### Project Structure

```
AET_TaskOps/
├── frontend/                 # React + Shadcn application
│   ├── src/
│   │   ├── components/      # UI components
│   │   ├── lib/             # Utilities
│   │   └── ...
│   └── ...
├── containers/              # Docker container definitions
│   ├── container-001/       # Frontend agent template
│   ├── container-002/       # API agent template
│   └── ...
├── backend/                 # Backend services (pending)
├── docs/                    # Documentation
└── ...
```

## Contributing

As an internal tool, contribution guidelines will be established as the project matures.

## License

Internal use only.
