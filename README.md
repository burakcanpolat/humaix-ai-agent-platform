<div align="center">

# Humaix

**Multi-tenant AI agent platform where businesses build, configure, and deploy their own AI agents through a web interface.**

Co-founded with one backend developer. January 2026 to present, live at [humaix.co](https://humaix.co).

*Source code is proprietary. This document describes the architecture and my contributions.*

<br/>

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Claude SDK](https://img.shields.io/badge/Claude_Agent_SDK-CC785C?style=for-the-badge&logo=anthropic&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

<br/>

![Agents](https://img.shields.io/badge/Active_Agents-10-blue?style=for-the-badge)
![Skills](https://img.shields.io/badge/Skills-15%2B-brightgreen?style=for-the-badge)
![MCP Integrations](https://img.shields.io/badge/MCP_Integrations-11-orange?style=for-the-badge)
![Tests](https://img.shields.io/badge/Tests-1%2C706%2B-success?style=for-the-badge)

</div>

---

<details>
<summary><kbd>Table of Contents</kbd></summary>

- [Context](#context)
- [Results](#results)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Key Decisions](#key-decisions)
- [My Role](#my-role)

</details>

## Context

Most businesses that want to use AI agents face a recurring problem: every agent needs its own codebase, its own auth layer, its own memory system. If you want ten agents for ten different use cases, you end up building ten separate applications. The alternative is a platform that treats agents as configuration rather than code, so a single system can host and manage all of them.

Humaix is that platform. It is a multi-tenant SaaS where businesses configure AI agents through a web interface. Each agent gets its own set of skills, MCP integrations, memory files, and permission boundaries, all stored in PostgreSQL. The Claude Agent SDK handles the reasoning layer; everything else (what the agent can do, what it remembers, who can use it) is defined in the database and enforced at runtime.

The platform currently runs 10 active agents across use cases like sales research, content creation, customer support, SEO analysis, and meeting intelligence. Each agent connects to external services (Gmail, Slack, HubSpot, Google Calendar, and others) through 11 MCP integrations, with credentials managed through a self-hosted Nango instance.

## Results

| Metric | Detail |
|:-------|:------:|
| **Active agents** | 10 configured, deployed |
| **Skills** | 15+ built-in capabilities |
| **MCP integrations** | 11 external services |
| **Test coverage** | 1,706+ tests across 82+ files |
| **Alembic migrations** | 45 schema versions |
| **Status** | Soft launch, live in production |

## How It Works

The system is built around a DB-first principle: PostgreSQL holds all agent configuration, and the runtime assembles each agent session from that configuration on the fly.

- **DB-first agent config.** Agent definitions, skills, integrations, and relationships all live in PostgreSQL. When a user starts a chat, the system assembles an ephemeral session from the database. No redeployment needed to create or modify agents.
- **Multi-layer permission system.** Every tool call passes through a layered security pipeline that covers allowlisting, path safety, auto-approval for safe operations, and human-in-the-loop approval for sensitive ones. The layers are independent, so new safety rules can be added without rewriting existing checks.
- **Hybrid memory.** Each user gets persistent memory organized into tiers with different access patterns. Search combines vector similarity with keyword matching, merging results to handle both semantic queries and exact term lookups.
- **SSE streaming.** Chat responses stream token-by-token. Permission requests and tool approvals flow through the same channel, so the frontend handles everything in a single connection without polling.
- **Multi-tenant RBAC.** Role-based access control with granular permissions. Tenant clients see only agents assigned to their organization, with department-scoped boundaries for shared knowledge.

## Architecture

```mermaid
flowchart LR
    subgraph Client
        A[Next.js 16<br/>React 19]
    end

    subgraph Backend
        B[FastAPI<br/>SSE Stream]
        C[Permission System]
        D[Session Manager]
        E[Claude Agent SDK]
    end

    subgraph Data
        F[(PostgreSQL<br/>pgvector + tsvector)]
        G[Nango<br/>OAuth credentials]
    end

    subgraph Integrations
        H[11 MCP Servers<br/>Gmail, Slack, HubSpot...]
    end

    A -->|SSE| B --> C --> D --> E
    E <--> F
    E <--> H
    H <--> G
    B <--> F
```

## Tech Stack

- [**FastAPI**](https://fastapi.tiangolo.com) + SQLAlchemy 2.0 (async) for the API layer and database operations
- [**Claude Agent SDK**](https://docs.anthropic.com/en/docs/agents-and-tools/claude-agent-sdk) for agent reasoning, tool execution, and sub-agent orchestration
- [**Next.js 16**](https://nextjs.org) + React 19, TypeScript 5, Tailwind CSS v4, shadcn/ui for the frontend
- [**PostgreSQL 16**](https://www.postgresql.org) with pgvector for embeddings and tsvector for full-text search
- [**Nango**](https://www.nango.dev) (self-hosted) for OAuth credential management across MCP integrations
- [**Vexa**](https://github.com/vexaai/vexa-lite) for meeting bot recording and transcription
- [**Docker Compose**](https://docs.docker.com/compose/) for local development (6 services) and production deployment via Coolify on Hetzner

## Key Decisions

<details>
<summary><strong>DB-first over filesystem agent config</strong></summary>
<br/>

Early prototypes used file-based configuration. This worked for a single developer but broke down with multi-tenancy: atomic updates, access control, and audit logging are hard to do on flat files. Moving to PostgreSQL meant agents could be created, modified, and versioned through the admin UI without redeploying.

</details>

<details>
<summary><strong>Hybrid memory with Reciprocal Rank Fusion</strong></summary>
<br/>

Pure vector search misses keyword-exact matches (product names, acronyms). Pure BM25 misses semantic similarity. I designed a hybrid approach that runs both in parallel and merges results using Reciprocal Rank Fusion. This consistently outperformed either method alone, particularly for queries mixing natural language with domain-specific terms.

</details>

<details>
<summary><strong>5-layer permission hook instead of simple allowlists</strong></summary>
<br/>

A flat allowlist cannot handle the nuance of real agent permissions. The same tool can be safe or dangerous depending on context. A layered approach lets each check handle one concern independently, so adding a new safety rule means adding one layer rather than rewriting the whole system.

</details>

<details>
<summary><strong>SSE with inline permission push</strong></summary>
<br/>

SSE is simpler to deploy behind reverse proxies than WebSockets. The challenge was handling permission requests mid-stream without opening a second channel. I designed the protocol so that permission events flow inline with the token stream, keeping the architecture stateless on the transport layer while still supporting interactive approval workflows.

</details>

## My Role

Co-Founder. I share the project with one co-developer (Onur Polat, Backend Lead and DevOps). My responsibilities span product, architecture, and frontend.

I designed the agent harness architecture (how agents are configured, instantiated, and secured), the permission system, and the hybrid memory architecture. I also lead the context engineering approach that determines what information each agent receives at runtime.

I built the complete frontend in Next.js 16 with React 19: the 3-panel agent chat interface with SSE streaming, the admin panel for agent and user management, and the settings hub for credentials and integrations. On the product side, I handle feature prioritization, wave planning (the project is organized into development waves), and overall product strategy.
