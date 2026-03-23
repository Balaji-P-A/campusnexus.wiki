[[HOME]]

# System Architecture

## Architecture Style

Modular Monolith

## Core Components

- Frontend (Next.js)
- Backend API (NestJS)
- PostgreSQL Database
- Background Worker (queues)
- Object Storage (resumes)
- LLM Provider (drafts)
- Email Service

## Design Principles

- Deterministic matching
- Async processing for heavy tasks
- Provider abstraction
- Strong data consistency