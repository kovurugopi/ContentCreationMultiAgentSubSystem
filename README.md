# Content Creation Multi-Agent SubSystem

## Screenshots

Since this is a codelab, here are screenshots from the walkthrough:

![Screenshot 1](CCImage1.png)

![Screenshot 2](CCImage2.png)

![Screenshot 3](CCImage3.png)

![Screenshot 4](CCImage4.png)

![Screenshot 5](CCImage5.png)

![Screenshot 6](CCImage6.png)

## Introduction

### About this codelab

**Last updated:** May 14, 2026
**Written by:** Saoussen Chaabnia

In this codelab, you will build a **Content Creation Studio** - a full-stack AI application powered by:

- **Google ADK (Agent Development Kit)** for orchestrating a multi-agent pipeline
- **Gemini 2.5 Flash** as the foundation model across all agents
- **Gemini Enterprise Agent Runtime** (formerly Vertex AI Agent Engine) for managed agent deployment
- **FastAPI + React** served from a single Cloud Run container

This is not a chatbot demo. You will build, deploy, and access a real web application backed by a team of collaborating AI agents.

## What you'll build

You will build two layers of the same application:

### Layer 1 - The Agent Pipeline

A team of specialized agents that collaborate to produce a complete content package from a single topic request.

### Layer 2 - The Full-Stack App

A React frontend and FastAPI backend deployed as a single Cloud Run service, wired to your agents running on Agent Runtime, with real-time streaming via Server-Sent Events.

## What you'll learn

### ADK core concepts

- The ADK runtime: Runner, Session, SessionService, and the event model
- How session state flows between agents via `output_key` and `{key}` templating
- How to add callbacks for observability and content safety guardrails (optional)
- How artifacts provide persistent file storage across sessions (optional)
- How to add long-term memory that survives session boundaries (optional)

### Multi-agent design with ADK

- When to use LLM-Driven vs Workflow-Driven architectures
- How to chain agents with `SequentialAgent`
- How to build iterative quality loops with `LoopAgent` and `exit_loop`
- How to run tasks concurrently with `ParallelAgent`
- The two coordination patterns: `AgentTool` vs `sub_agents`

### Deployment

- Deploy agents to Agent Runtime (managed, scalable)
- Package a React + FastAPI app into a single Docker container and deploy to Cloud Run
- Integrate the frontend with Agent Runtime via the ADK `RemoteRunner`

## Prerequisites

- A Google Cloud project with billing enabled
- Basic Python familiarity (functions, classes, async/await)
- No frontend experience required - the React app is provided
