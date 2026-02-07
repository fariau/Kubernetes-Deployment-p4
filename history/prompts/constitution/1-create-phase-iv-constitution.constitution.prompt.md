---
id: 1
title: Create Phase IV Constitution
stage: constitution
date: 2026-02-04
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: windows 10
command: /sp.constitution
labels: [constitution, sdd, todo-chatbot, phase-iv, kubernetes]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

You are an expert in spec-driven development using AI agents. Generate a complete project constitution document for Phase IV of the Todo Chatbot hackathon project.

This constitution must serve as the non-negotiable governing document for the entire project. It builds upon Phases I–III (Python console app → Full-stack web app → AI-enhanced Todo Chatbot) and now focuses on local Kubernetes deployment.

Project context:
- Application: Todo Chatbot with React/Next.js frontend (UI + chat interface) and Node.js/FastAPI backend (CRUD + basic AI chat).
- Phase III output: Working frontend and backend directories with source code.
- Phase IV goal: Deploy to local Minikube using Helm charts, with zero manual coding.

Core mandatory principles (include all verbatim and expand where needed):
1. Strict spec-driven development: All implementation occurs via AI agents only — no manual writing of code, Dockerfiles, YAML manifests, or Helm templates.
2. Agent governance: Use Docker AI Agent (Gordon) for containerization, kubectl-ai for Kubernetes resource generation, and kagent for analysis/optimization. All operations must use natural-language prompts to these agents.
3. No manual coding rule: Every artifact (Dockerfiles, images, Helm charts, deployments) must be generated and executed through agent prompts. Manual fallbacks only if agent fails (and must be documented).
4. Technology constraints: Containerization with Docker; orchestration via Minikube; packaging with Helm; AI-assisted ops with kubectl-ai and kagent.
5. Deployment standards: 2 replicas for frontend and backend; resource requests/limits; liveness/readiness probes; local exposure via NodePort or Minikube service.
6. Quality and validation: Include health checks, scaling, and cluster health analysis via kagent. Final validation must confirm full functionality (Todo CRUD + chat) accessible locally.
7. Iterative refinement: Constitution and subsequent specs/plans/tasks may be refined, but core principles remain immutable.
8. Documentation: All generated files saved in structured directories (e.g., constitution.md in root or .specify/memory/).

Structure the output exactly as a Markdown file named constitution.md with these sections:
- Project Overview
- Core Principles and Non-Negotiable Rules
- Technology Stack and Constraints
- Agent Usage Governance
- Development Workflow Guidelines
- Success Criteria for Phase IV
- Version History (start with v1.0 for Phase IV)

Output **only** the clean Markdown content of constitution.md — no additional explanations.

## Response snapshot

Created a complete constitution document for Phase IV of the Todo Chatbot hackathon project focusing on Kubernetes deployment with AI-assisted operations. The constitution establishes core principles for spec-driven development using AI agents, defines technology stack constraints, outlines agent usage governance, and sets success criteria for the deployment phase.

## Outcome

- ✅ Impact: Created foundational constitution document for Phase IV Kubernetes deployment
- 🧪 Tests: none
- 📁 Files: .specify/memory/constitution.md
- 🔁 Next prompts: Plan generation, task creation, and implementation
- 🧠 Reflection: The constitution establishes clear governance for AI-assisted deployment operations

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A