<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Harshit Kudhial, AI/ML student and open source engineer" width="100%">
</picture>

<p align="center">
  <a href="https://portfolio-ftw.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/harshit-kudhial"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/WlKY4dkoJU/"><b>LeetCode</b></a> &nbsp;·&nbsp;
  <a href="mailto:harshit.2024@nst.rishihood.edu.in"><b>Email</b></a>
</p>

I'm a third-year CSE (AI/ML) student at Newton School of Technology, Delhi. I build retrieval and LLM applications, and I contribute to the open source projects that run and secure this kind of software. Right now I'm writing security checks for AI agent platforms on Kubernetes.

**Open to AI/ML engineering internships.**

## Open source

**100 merged pull requests across six projects** (December 2026). Each count links to the full list.

| Project | What it is | Merged | What I work on |
| :-- | :-- | :-: | :-- |
| **[Kubescape](https://github.com/kubescape)** | Kubernetes security platform (CNCF) | [66](https://github.com/search?q=org%3Akubescape+author%3Aharshitnub077+is%3Apr+is%3Amerged&type=pullrequests) | AI agent security controls, scan engine, registry auth |
| **[Zephyr](https://github.com/zephyrproject-rtos/zephyr)** | Real-time OS (Linux Foundation) | [24](https://github.com/zephyrproject-rtos/zephyr/pulls?q=is%3Apr+is%3Amerged+author%3Aharshitnub077) | POSIX threads and queues, logging, race conditions |
| **[FOSSology](https://github.com/fossology/fossology)** | License compliance (Linux Foundation) | [4](https://github.com/fossology/fossology/pulls?q=is%3Apr+is%3Amerged+author%3Aharshitnub077) | REST API permissions |
| **[Apicurio Registry](https://github.com/Apicurio/apicurio-registry)** | API and schema registry | [3](https://github.com/Apicurio/apicurio-registry/pulls?q=is%3Apr+is%3Amerged+author%3Aharshitnub077) | SQL storage, limits, UI |
| **[IntelOwl](https://github.com/intelowlproject/IntelOwl)** | Threat intelligence | [2](https://github.com/intelowlproject/IntelOwl/pulls?q=is%3Apr+is%3Amerged+author%3Aharshitnub077) | Data model, file handling |
| **[HAMi](https://github.com/Project-HAMi/website)** | GPU sharing on Kubernetes (CNCF) | [1](https://github.com/Project-HAMi/website/pulls?q=is%3Apr+is%3Amerged+author%3Aharshitnub077) | Interactive manifest generator |

### Selected work

**Securing AI agents on Kubernetes**
- Wrote two Kubescape controls for the [Kagent](https://github.com/kagent-dev/kagent) agent platform: one finds MCP servers that declare no authentication ([C-0327](https://github.com/kubescape/regolibrary/pull/1014)), the other finds upstream endpoints on plaintext HTTP ([C-0326](https://github.com/kubescape/regolibrary/pull/1132)). A third, for model credentials, is [in review](https://github.com/kubescape/regolibrary/pull/1164).
- Reworked the [design proposal](https://github.com/kubescape/designs-and-proposals/pull/43) behind them to match Kagent v1.0.

**Security and correctness**
- Fixed the rule test runner so a rule that [matches the wrong resources](https://github.com/kubescape/regolibrary/pull/1006) can no longer pass its tests and then find nothing in a real scan.
- Closed a gap in FOSSology's API that let [read-only users change copyright](https://github.com/fossology/fossology/pull/3884) and [license data](https://github.com/fossology/fossology/pull/3908).
- Added passwordless [Azure Container Registry sign-in](https://github.com/kubescape/kubevuln/pull/1163) to Kubescape's image scanner.

**Systems programming in C**
- Fixed a [race in Zephyr's `mq_open()`](https://github.com/zephyrproject-rtos/zephyr/pull/117413) and made [thread cleanup handlers run on exit](https://github.com/zephyrproject-rtos/zephyr/pull/117134), as POSIX requires.
- Fixed a [null pointer crash](https://github.com/zephyrproject-rtos/zephyr/pull/116926) when an interrupt handler writes a syslog message.

## AI projects

| Project | What it does | Built with |
| :-- | :-- | :-- |
| **[Cognify](https://github.com/harshitnub077/Cognify)**<br>[Live demo](https://cognify-beige.vercel.app) | Scores online content against your goals. Its retrieval step has an [evaluation script](https://github.com/harshitnub077/Cognify/blob/main/cognify-nlp/evaluate_rag.py) with 40 labelled goals and two baselines. | Gemini embeddings, Qdrant, FastAPI, Chrome extension |
| **[NotForgotten](https://github.com/harshitnub077/NotForgotten)** | A study tutor that retrieves what you're about to forget, not only what you asked. It combines semantic search with SM-2 spaced repetition, and re-teaches when you rate your understanding low. | LangGraph, ChromaDB, FastAPI, React |
| **[BidForge](https://github.com/harshitnub077/BidForge)**<br>[Live demo](https://bid-forge-one.vercel.app) | Drafts RFP responses from company documents. The model returns structured facts, and code builds the tables and diagrams from them. | Groq, pgvector, FastAPI, Next.js |
| **[Recto](https://github.com/harshitnub077/Recto)**<br>[Live demo](https://rectoo.streamlit.app) | Ranks 100,000 candidates in about 3 minutes on a laptop CPU, fully offline. Built by a team of two for a hackathon. | scikit-learn, pandas, Docker |

## Toolbox

| Area | Tools |
| :-- | :-- |
| **Languages** | Python · Go · C · TypeScript · Rego |
| **AI/ML** | RAG · embeddings · LangGraph · Qdrant · ChromaDB · pgvector · scikit-learn |
| **Cloud native** | Kubernetes · Helm · OPA · CEL admission policies · Docker |
| **Applications** | FastAPI · Next.js · React · PostgreSQL |
