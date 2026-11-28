<div align="center">

# EXCLUSIVE MOVIES LTD

**A self-hosted AI platform and the developer tools around it.**

</div>

---

## About us

EXCLUSIVE MOVIES LTD builds AI software that its customers run on their own infrastructure. Our work centres on **MR EX**, a self-hosted AI platform, and a set of developer tools around it. Our software calls the services you run yourself. It does not depend on an external AI provider.

All code published under this organization is proprietary. Copyright (c) 2026 EXCLUSIVE MOVIES LTD. All rights reserved.

---

## Our platforms

### MR EX
The core AI platform. Through its services it provides:

- **Chat**, including streaming responses
- **Exact math**
- **Image generation**
- **Arabic text-to-speech**
- **Image captioning (vision)**
- **A compliance ensemble and a reasoning engine**
- **A web application** with a live service-health view

Services are configured through `MR_EX_*` environment variables, so the same code runs against a local install or your own cloud deployment.

### EX BOT
An omnichannel customer-operations platform for workspace-scoped teams. It provides:

- A **unified inbox** with contact context, assignments and internal notes
- **Consent-aware campaigns** and **automation flows**
- **AI-assisted reply suggestions** that require human review
- **Role-based access control** and tenant isolation, with credentials held on the server only
- Channel integrations for WhatsApp/Meta, Messenger, Instagram, Telegram, X and email. Providers that are not yet activated are marked as pending in the product.

EX BOT has a web dashboard and a companion **Android and iOS** client built with Expo and React Native.

### ASI
A modular AI architecture written in Python. Its subsystems cover reasoning, learning, memory, knowledge, planning, language, safety and more, and every module is loaded and health-checked by a registry. Implemented components with their own tests include:

- Causal reasoning and a knowledge graph
- Episodic memory and planning
- Continual learning and a workflow orchestrator
- An Arabic language stack with dialect identification
- A safety system with circuit breakers, a kill switch and a hash-chained audit log

Implementation status is tracked in the repository, including the modules that are still capability profiles and not full algorithms. The connection between ASI and MR EX is gated until its verification is complete.

### CRUCIX
A self-hosted intelligence terminal. It pulls open-source intelligence feeds into one dashboard with a 3D globe, a flat map toggle, an OSINT feed and a news ticker. With an LLM connected, it can send alerts to Telegram and Discord and respond to commands. It runs locally with Node.js or Docker.

---

## The MR EX developer ecosystem

| Component | What it is |
|---|---|
| **@exclusivemoviesofficial/sdk** (TypeScript, private package) | Typed client for MR EX: chat with streaming, exact math, image generation, Arabic TTS, health. Zero runtime dependencies. Distributed as a private package, not publicly installable. |
| **mrex-sdk-python** | Python client using only the standard library. |
| **mrex-cli** (`mrex`) | Command-line interface: interactive chat, one-shot questions, health checks and a setup doctor. Pure Node, no dependencies. |
| **mrex-code** | TypeScript command-line tool for chat, code review, test generation and service health. |
| **mrex-skills** | Directory of platform capabilities, each mapped to a feature that runs in the platform. |
| **mrex-plugins** | Connector plugins that make authenticated calls to the provider's REST API: Figma, GitHub and Slack. |
| **mrex-templates** | A Next.js starter with streaming chat against MR EX. |
| **mrex-cookbooks** | Runnable Python and shell examples built on the SDK. |
| **mrex-docs** | Architecture diagrams, an OpenAPI description of the service endpoints, and SDK, CLI and deployment guides. |
| **mrex-deploy** | Docker, Kubernetes and Helm manifests and operational scripts. These are a reviewed starting point and should be verified on a staging cluster before production use. |

---

## How we work

- **Honest scope.** Our READMEs describe what is implemented. Where something is unverified or still to be proven, we say so.
- **Environment-driven configuration.** There are no hardcoded hosts. Local and server runs differ only in configuration.
- **Tested.** The repositories carry unit tests and CI workflows.
- **Security hygiene.** Ecosystem repositories carry a SECURITY.md, the deployment image runs as a non-root user, and secrets are kept out of source control.
- **Responsible AI notice.** AI output can be wrong. Our starters document the need for input validation, output review, rate limits and human oversight. This is a limitations notice, not a certification.

---

## Licensing and contact

Proprietary. All rights reserved. Copyright (c) 2026 EXCLUSIVE MOVIES LTD.
Use of this software requires a licence from EXCLUSIVE MOVIES LTD.
