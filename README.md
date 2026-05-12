# CallUthao

AI-powered voice receptionist infrastructure for Indian SMBs.

CallUthao is a real-time conversational voice platform that helps businesses automatically answer calls, handle customer inquiries, manage appointments/orders, and reduce missed business opportunities.

The system is designed as a generalized voice automation infrastructure that can later specialize into:
- salons
- clinics
- veterinary services
- bakeries
- grocery stores
- coaching centers
- other SMB workflows

---

# Vision

Build an AI employee layer for Indian SMBs.

Instead of forcing businesses to:
- hire more receptionists
- manually handle repetitive calls
- lose leads after business hours

CallUthao provides:
- AI call answering
- multilingual conversations
- booking automation
- FAQ handling
- WhatsApp follow-ups
- business workflow orchestration

---

# Core Product Goals

## Phase 1 Goals
- real-time AI call answering
- structured intent extraction
- appointment/order handling
- FAQ retrieval
- dashboard for businesses
- human escalation support

---

# Technical Goals

The platform is designed around:
- low-latency streaming voice pipelines
- deterministic workflow orchestration
- AI-assisted language understanding
- multi-business support
- modular vertical specialization

Target latency:
< 1.2 seconds total response time.

---

# Architecture Philosophy

The backend should behave like:

> a deterministic workflow engine with AI-assisted language understanding.

NOT:

> a fully autonomous AI agent.

This improves:
- reliability
- debugging
- consistency
- scalability
- safety

---

# Current Stack

## Frontend
- Next.js
- TypeScript
- TailwindCSS
- shadcn/ui
- Radix UI

## Backend
- FastAPI
- WebSockets
- Python

## AI Services
- Gemini Flash
- Deepgram
- ElevenLabs

## Infrastructure
- Supabase
- PostgreSQL

---

# Streaming Pipeline

Caller
→ Exotel/Twilio
→ Streaming STT (Deepgram)
→ FastAPI Orchestrator
→ Intent + Workflow Engine
→ Gemini Flash
→ ElevenLabs TTS
→ Audio Response

---

# Repository Structure

```text
backend/
├── api/
├── streaming/
├── logic/
├── services/
├── models/
├── schemas/
└── core/

frontend/

docs/

infra/

prompts/
```

---

# Work Completed

## Phase 0 — Validation
Completed:
- SMB interviews
- pain-point analysis
- workflow mapping
- willingness-to-pay validation
- multilingual requirement validation

Key findings:
- missed calls are a major operational problem
- repetitive customer questions are common
- businesses want automation more than "AI"
- multilingual support is essential in India

---

# Current Engineering Status

Completed:
- monorepo initialization
- FastAPI setup
- Next.js frontend setup
- shadcn/ui initialization
- git repository initialization
- architecture planning
- streaming workflow planning

---

# Immediate Next Steps

## Backend
- websocket streaming endpoint
- Deepgram integration
- intent extraction pipeline
- state machine implementation

## Frontend
- dashboard shell
- authentication
- call logs UI

## Database
- Supabase initialization
- schema migrations
- appointment tables

---

# Upcoming Milestones

## MVP
- one successful AI phone call
- booking workflow
- FAQ retrieval
- WhatsApp confirmation

## Pilot
- onboard first SMB
- collect real call transcripts
- optimize latency
- improve interruption handling

---

# Long-Term Direction

The system is intentionally designed as:
- generalized voice infrastructure

before:
- vertical specialization

Future vertical modules:
- healthcare
- salons
- grocery
- education
- logistics

---

# Key Engineering Constraints

## Must Prioritize
- latency
- interruption handling
- streaming reliability
- deterministic workflows

## Must Avoid
- over-engineered agents
- autonomous workflows
- prompt-only logic
- unnecessary complexity

---

# Development Philosophy

Build:
- reliable systems
- structured workflows
- operational automation

Not:
- flashy demos
- generic AI wrappers

---

# Status

Current Phase:
> Engineering Foundation Setup

Next Milestone:
> First successful real-time AI call