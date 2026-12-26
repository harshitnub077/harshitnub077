### Harshit Kudhial

Machine learning engineer and open source contributor. I build ML and LLM systems, and I find and fix security and reliability problems in widely used open source infrastructure.

B.Tech CSE (AI/ML), Newton School of Technology, 2028 · **Open to AI/ML engineering internships**

[Portfolio](https://portfolio-ftw.vercel.app) · [LinkedIn](https://linkedin.com/in/harshit-kudhial) · [Email](mailto:harshit.2024@nst.rishihood.edu.in)

#### Experience

- **WorldQuant BRAIN** · Research Consultant<br>Submitted 205+ predictive equity signals and ranked in the top 1% of 16,175 entrants in CAC2026. Automated backtesting with a sealed two-year test to reject overfit signals.
- **FlyRank AI** · Machine Learning Engineering Intern<br>Built a five-stage search ranking pipeline with an evaluation gate that rejects any model that doesn't beat the baseline.
- **PM Accelerator** · AI/ML Software Engineer Intern<br>Built RAG workflows that ground LLM answers in retrieved sources, and deployed models as FastAPI services in Docker.

#### Problems I've solved in open source

100 merged pull requests, including [66 in Kubescape](https://github.com/search?q=org%3Akubescape+author%3Aharshitnub077+is%3Apr+is%3Amerged&type=pullrequests) (CNCF, 12k stars) and [24 in Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr/pulls?q=is%3Apr+is%3Amerged+author%3Aharshitnub077) (Linux Foundation, 17k stars).

- **Exposed AI agent tools.** Wrote the Kubescape control that finds [MCP servers with no authentication](https://github.com/kubescape/regolibrary/pull/1014). It flags both servers in a default Kagent 1.0 install.
- **Security rules that passed tests but found nothing.** Fixed the [test runner](https://github.com/kubescape/regolibrary/pull/1006) that let broken rules through, and repaired a TLS rule it had missed.
- **Private Azure images that couldn't be scanned.** Added [passwordless registry sign-in](https://github.com/kubescape/kubevuln/pull/1163), so Azure clusters using managed identity no longer need stored pull secrets.
- **Read-only users who could edit data.** Closed a [permission gap in FOSSology's API](https://github.com/fossology/fossology/pull/3884) that let them change or delete copyright findings.
- **Crashes and races in a real-time OS.** Guarded [30+ Bluetooth functions](https://github.com/zephyrproject-rtos/zephyr/pull/117078) against null pointer crashes, and fixed a [race that created duplicate message queues](https://github.com/zephyrproject-rtos/zephyr/pull/117413).

#### Projects

- **[ToxGraph](https://github.com/harshitnub077/AML_DL-Project)** · Predicts molecular toxicity and warns when a molecule is too unfamiliar to trust the result. 0.844 ROC-AUC against a 0.792 baseline. Team of 5.
- **[Cognify](https://github.com/harshitnub077/Cognify)** · Scores videos against your goals with RAG. A semantic cache avoids repeat LLM calls, and three model providers back each other up. [Demo](https://cognify-beige.vercel.app)

#### Recognition

Amazon ML Summer School 2026, shortlisted · IIT Roorkee Cognizance Hackathon, top 8 nationally

<sub>Python · Go · C · TypeScript · PyTorch · scikit-learn · LangGraph · FastAPI · Docker · Kubernetes</sub>
