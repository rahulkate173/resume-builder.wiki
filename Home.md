Welcome to the resume-builder wiki!
# Welcome to the Resume Builder Wiki

**Resume Builder** is a full-stack, AI-powered resume tailoring and optimization platform built on a microservices architecture. It helps users craft ATS-friendly resumes using specialized AI workflows for bullet rewriting, job description parsing, ATS auditing, and professional summary generation.

---

## Quick Navigation

* **[System Architecture](System-Architecture)** — Overview of the FastAPI, React, and MongoDB microservices setup.
* **[Getting Started & Local Setup](Getting-Started)** — Prerequisites, environment variables, and running with Docker Compose.
* **[AI Agent Workflows](AI-Agent-Workflows)** — How the Bullet Rewriter, ATS Auditor, JD Parser, and Summary Generator work.
* **[API Reference](API-Reference)** — Core REST endpoints, authentication, and request/response payloads.
* **[CI/CD & Deployment](Deployment)** — GitHub Actions pipelines and container deployment configuration.

---

## Tech Stack Overview

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Tailwind CSS |
| **Backend** | Python, FastAPI, Uvicorn |
| **Database** | MongoDB (Async via Motor) |
| **Infrastructure** | Docker, Docker Compose, GitHub Actions |

---

## Contributing & Troubleshooting

* Encountered a setup issue? Check the **[Troubleshooting](Troubleshooting)** page.
* Want to contribute or review conventions? See **[Development Guidelines](Development-Guidelines)**.