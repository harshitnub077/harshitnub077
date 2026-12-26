## Machine learning, LLMs and AI agent security

I build machine learning and LLM systems, and I find and fix security and reliability bugs in open source infrastructure.<br>
B.Tech CSE (AI/ML) at Newton School of Technology, graduating in 2028. **Open to AI/ML engineering internships.**

[Portfolio](https://portfolio-ftw.vercel.app) · [LinkedIn](https://linkedin.com/in/harshit-kudhial) · [Email](mailto:harshit.2024@nst.rishihood.edu.in)

### Experience

**WorldQuant BRAIN** · Research Consultant<br>
Submitted 205+ predictive equity signals and ranked in the top 1% of 16,175 entrants in CAC2026, with Gold level.<br>
Automated backtesting in Python, with a sealed two-year test that rejects overfit signals before submission.

**FlyRank AI** · Machine Learning Engineering Intern<br>
Built a five-stage search ranking pipeline in scikit-learn, from preprocessing and features to tuning and evaluation.<br>
Designed the evaluation gate that rejects any model that doesn't beat the baseline on the top results users see.

**PM Accelerator** · AI/ML Software Engineer Intern<br>
Built RAG workflows that ground LLM answers in retrieved sources, using embeddings and vector databases.<br>
Deployed models as FastAPI services in Docker with CI/CD, in a team of engineers, designers and data scientists.

### Open source

**100 merged PRs** · [66 in Kubescape](https://github.com/search?q=org%3Akubescape+author%3Aharshitnub077+is%3Apr+is%3Amerged&type=pullrequests), a CNCF Kubernetes security platform · [24 in Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr/pulls?q=is%3Apr+is%3Amerged+author%3Aharshitnub077), from the Linux Foundation

- **AI agent security:** built the check that finds [AI tool servers with no authentication](https://github.com/kubescape/regolibrary/pull/1014), including both in a default Kagent 1.0 install
- **Silent failures:** fixed a [test runner](https://github.com/kubescape/regolibrary/pull/1006) that passed security rules which could never find anything in a real scan
- **Cloud access:** added [passwordless Azure sign-in](https://github.com/kubescape/kubevuln/pull/1163), so private images can be scanned without stored pull secrets
- **Permissions:** closed a gap in FOSSology's API that let [read-only users change or delete](https://github.com/fossology/fossology/pull/3884) copyright findings
- **Crashes:** guarded [30+ Bluetooth functions](https://github.com/zephyrproject-rtos/zephyr/pull/117078) in Zephyr that could crash the device when no media player was registered
- **Concurrency:** fixed a [race in Zephyr's message queues](https://github.com/zephyrproject-rtos/zephyr/pull/117413) that let two threads create duplicate queues with the same name

### Projects

**[ToxGraph](https://github.com/harshitnub077/AML_DL-Project)** · Molecular toxicity prediction with graph neural networks and a random forest, built in a team of 5<br>
Reached 0.844 ROC-AUC on unseen scaffolds against a 0.792 baseline, and warns when a molecule is too unfamiliar to trust.

**[Cognify](https://github.com/harshitnub077/Cognify)** · Scores videos against your goals with RAG over their transcripts · [Live demo](https://cognify-beige.vercel.app)<br>
A semantic cache reuses answers to similar requests, and three LLM providers back each other up when one fails.

### Recognition

Shortlisted for Amazon ML Summer School 2026 · Finalist, top 8 nationally, at the IIT Roorkee Cognizance Hackathon

### Stack

`Python` `Go` `C` `TypeScript` `PyTorch` `scikit-learn` `LangGraph` `Qdrant` `FastAPI` `Docker` `Kubernetes`
