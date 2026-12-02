# Hi, I'm Siwakon 👋

Backend / full-stack developer and IT student at **KMUTT** (Year 2), Bangkok. I build production-style systems through hackathons, team projects and side projects in **Go, Python and TypeScript**, and I care about the infrastructure around them: containers, CI pipelines that catch problems early, and deployments that are boring in the best way.

### What I work with

- **Backend:** TypeScript (Bun, Elysia, Fastify, Express), Go (Fiber), Python (FastAPI), REST APIs, Prisma, PostgreSQL
- **Frontend:** Next.js, React, Tailwind CSS, LINE LIFF
- **Containers & infra:** Docker (multi-stage, non-root, hardened Compose), nginx reverse proxy, TLS, Linux VMs
- **CI/CD & security:** GitHub Actions (incl. self-hosted runners), gitleaks, Trivy, Dependabot, least-privilege tokens, SHA-pinned actions
- **Cloud & AI:** Vercel, Neon, Railway, Google Gemini

### Featured

| Project | What it shows |
|---|---|
| [**PocketLinks**](https://github.com/Sionps/PocketLinks) | Bun + Elysia API with JWT auth, Next.js, Prisma + PostgreSQL schema for tag-based link organization. Hardened Docker images, Compose with one-shot migrations, CI that scans secrets and images and fails on fixable CRITICAL CVEs. [Live](https://pocketlinks.vercel.app) on Vercel + Neon. |
| **Farmruk** *(Tech Lead, team of 5, private)* | Multi-service platform turning drone imagery and soil-sensor data into per-field crop recommendations. Go/Fiber API gateway for auth, field management and async ingestion of GeoTIFF imagery and NPK readings; Python/FastAPI services computing the VARI vegetation index and clustering fields into health zones with K-means. |
| [**Lowest Carbon**](https://github.com/Sionps/lowest_carbon_core_backend) | LINE Mini App for tracking personal carbon footprints: Bun/Elysia/Prisma core API, Python/FastAPI AI service using Google Gemini for CO₂ estimates and lifestyle recommendations, Next.js frontend with LINE LIFF, each containerised. LINE Hackathon 2025 finalist. |
| **Sairahus** *(Frontend & DevOps, private)* | University mentor-reveal platform: Next.js/React frontend with clue viewing, flag-style answer submission and an animated reveal. CI/CD on a self-hosted GitHub Actions runner that rebuilds Docker containers and runs Prisma migrations for the Fastify backend on every push to main. |
| [**Noir SQL Mystery**](https://github.com/Sionps/noir-sql-mystery) | Detective game solved by writing SQL queries (Next.js). [Play it](https://noir-sql-mystery.vercel.app). |
| **Class scheduling system** *(team project, private)* | 4-person university project: Express + Prisma API (router → service → repo layers), PostgreSQL, vanilla JS frontend, nginx reverse proxy with TLS, Docker, deployed on a university Linux VM. |

### Hackathons & activities

- 🏆 **Hug Mae Hackathon 2026**: Tech Lead of "Zoda & Friend", Top 10 finish and THB 100,000 in prototype funding
- 🥈 **LINE Hackathon 2025**: Finalist, top 8% of 200+ teams with a carbon-tracking prototype
- 🥈 **OIC InsurTech Award 2025**: Finalist, Top 20 team for problem analysis and solution design
- 🎯 **YES Talent Camp GenAI Hackathon**: Selected participant, advanced to the final interview round
- 👨‍🏫 **KMUTT Teaching Assistant**: Mentored students in Data Representation workshops and lab sessions

### Find me

- Portfolio: https://github.com/Sionps/portfolio
