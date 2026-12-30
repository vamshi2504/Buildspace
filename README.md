# Buildspace

**One workspace. From idea to production.**

Buildspace is an AI-powered development and DevOps platform designed to bring coding, Git workflows, collaboration, deployment, and monitoring into a single workspace.

> **Project status:** Early development / planning. The capabilities and architecture described below represent the proposed product vision.

---

## Why Buildspace?

Building software often means switching between code editors, AI assistants, Git hosting, CI/CD tools, and cloud dashboards. These tools are powerful, but managing the entire development lifecycle across them can slow down developers and teams.

Buildspace aims to simplify that experience by connecting the tools developers already use. Start a project, work with AI, review changes, manage releases, and deploy to your own infrastructure — all from one place.

## What we're building

| Capability | Description |
| --- | --- |
| **AI-assisted development** | Generate projects from natural-language prompts, understand existing code, propose changes, and assist with debugging and code reviews. |
| **Project workspaces** | Create or import projects, browse and edit files, use a terminal, run tests, and preview applications in isolated environments. |
| **Git management** | Connect GitHub repositories, explore commit history and branch graphs, inspect diffs, and manage branches, tags, and releases. |
| **Code reviews** | Create and review pull requests, comment on changes, request changes, approve, resolve conflicts, and merge in accordance with repository policies. |
| **Deployment automation** | Connect cloud accounts, configure environments, generate and validate CI/CD workflows, and deploy approved versions. |
| **Monitoring** | Track workflow runs, build results, deployment history, health checks, available logs, and supported rollbacks. |
| **Team collaboration** | Manage personal and organization workspaces, invite teammates, assign roles, share authorized integrations, and enforce repository policies. |

## How it works

```mermaid
flowchart TD
    A[Create or import a project] --> B[Prepare an isolated workspace]
    B --> C[Develop with AI and preview]
    C --> D[Review changes and run tests]
    D --> E[Commit and review changes]
    E --> F[Configure deployment]
    F --> G[Run GitHub Actions]
    G --> H[Deploy and monitor]
    H -. Iterate .-> C
```

Buildspace acts as the control and orchestration layer. **GitHub remains the source of truth** for committed code, branches, pull requests, and repository rules. **GitHub Actions** executes CI/CD workflows, while connected cloud providers run the deployed applications. This approach keeps projects portable and lets users retain control of their repositories and infrastructure.

## Architecture

The proposed architecture separates the web experience, backend services, AI processing, and workspace execution so they can evolve independently.

```mermaid
flowchart TD
    U[Developer or team] --> N[Nginx reverse proxy]
    N --> W[Next.js frontend and BFF]
    W --> G[Internal API gateway]
    G --> R[Rust backend services]
    G --> A[Python AI service]
    R <--> A
    R --> S[Data and background jobs]
    A --> S
    R --> X[Isolated workspace workers]
    R <--> GH[GitHub and GitHub Actions]
    R <--> P[Cloud provider integrations]
    GH --> P
```

### Backend services

| Service | Responsibility |
| --- | --- |
| User & organization | Authentication, membership, roles, access control, and audit events |
| Project | Project metadata, ownership, imports, and durable file storage |
| Workspace | Isolated execution, terminals, testing, and preview routing |
| AI | Code indexing, context retrieval, generation, editing, and AI-assisted reviews |
| Git integration | Repository operations, commit history, pull requests, rulesets, and webhooks |
| Plugin integration | Provider authentication, resource discovery, and secure configuration |
| Deployment | Workflow generation and validation, dispatch, status, logs, and deployment history |

## Proposed technology stack

| Layer | Technology |
| --- | --- |
| Frontend & backend-for-frontend (BFF) | Next.js, TypeScript |
| Backend services | Rust, Axum, Tokio |
| AI service | Python, FastAPI |
| API routing | Nginx reverse proxy and internal gateway |
| Database | PostgreSQL |
| Object storage | S3-compatible storage (Garage) |
| Caching | Redis |
| Background jobs | RabbitMQ or a comparable message queue |
| Code understanding | Tree-sitter, keyword search, optional Qdrant vector search |
| Workspace execution | Isolated containerized workers |
| Version control & CI/CD | Git, GitHub App, GitHub REST APIs, GitHub Actions, webhooks |
| Realtime updates | Server-Sent Events (SSE), WebSockets where needed |
| Observability | Prometheus, Grafana |
| Secrets & infrastructure | Secrets manager, provider-native identities, optional OpenTofu |

## Integrations

Buildspace is designed around a plugin architecture so users can connect their own cloud accounts and deployment targets.

| Provider | Planned integration |
| --- | --- |
| GitHub | Repository access, pull requests, rulesets, webhooks, and workflow orchestration through a GitHub App |
| Microsoft Azure | Resource discovery and deployments using federated identities |
| Amazon Web Services (AWS) | Deployments using scoped, federated IAM roles |
| Vercel | Project configuration, deployments, and status tracking |
| Private VPS | Deployments using authorized SSH access or deployment identities |

Provider features will depend on the permissions, APIs, and resources available to the connected account.

## Personal and team workspaces

- **Personal:** Private projects, AI sessions, independent Git and cloud connections, and direct deployments where repository policies allow.
- **Team:** Shared projects, owner/admin/developer/reviewer roles, individual working directories, feature branches, required reviews, and controlled releases.

GitHub continues to enforce repository rules, including required approvals and status checks. Buildspace surfaces those policies and respects them throughout the workflow.

## Security by design

- Enforce project and organization isolation with least-privilege access.
- Keep credentials out of source code, AI prompts, and model context.
- Prefer short-lived federated deployment identities and provider-managed runtime secrets.
- Isolate untrusted code execution with appropriate resource and network restrictions.
- Validate generated workflows and require approvals for protected deployments.
- Maintain audit events for access, reviews, policy changes, and deployments.

## Development roadmap

All items are **planned**; the roadmap will evolve as the project develops.

### Phase 1 — Foundation and MVP

- [ ] Authentication and personal project workspaces
- [ ] GitHub App integration and repository import
- [ ] Isolated workspace execution, terminal, and application previews
- [ ] AI-assisted code understanding and file editing
- [ ] Git history, branches, commits, and pull request workflows
- [ ] GitHub Actions workflow generation and status tracking
- [ ] First deployment integration: Azure App Service or private VPS

### Phase 2 — Collaboration and delivery

- [ ] Organization workspaces, membership, and role-based access
- [ ] Shared integrations, review policies, and deployment approvals
- [ ] Deployment history, health checks, and centralized logs
- [ ] Additional cloud provider plugins

### Phase 3 — Platform expansion

- [ ] Richer AI-assisted reviews and project understanding
- [ ] Advanced monitoring and provider-specific rollback controls
- [ ] Expanded workspace isolation, scaling, and operational tooling

## Getting started

Buildspace is currently in its initial development phase. Local environment setup, service configuration, and run instructions will be added as the repository and application services are established.

## Contributing

As the codebase develops, contributors are encouraged to use feature branches, keep changes focused, and submit pull requests for review. Setup instructions, coding conventions, and contribution guidelines will be documented alongside the implementation.

---

**Buildspace — Build together. Ship smarter.**
