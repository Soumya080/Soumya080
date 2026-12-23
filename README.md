<h1 align="center">Hi, I'm Soumy 👋</h1>

<p align="center">
  <b>Undergraduate AI Researcher · B.Tech CSE, Manipal University Jaipur</b><br>
  I find evaluation artefacts: results that look like progress but aren't. Then I measure them with proper statistics.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/soumy-sawant-2841a6378/"><img src="https://img.shields.io/badge/LinkedIn-Soumy%20Sawant-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/SSawant70712"><img src="https://img.shields.io/badge/X-@SSawant70712-000000?style=flat&logo=x&logoColor=white" alt="X"></a>
  <a href="https://soumya080.github.io/metric-feature-leakage/"><img src="https://img.shields.io/badge/NeurIPS%202026-NewInML%20poster-6f42c1?style=flat" alt="NeurIPS 2026 NewInML poster"></a>
</p>

---

### 📄 Publication

**[Metric-as-Feature Leakage: A Feature-Side Failure Mode in Retriever Routing](https://soumya080.github.io/metric-feature-leakage/)**  
Soumy Sawant (first author), Chirag Joshi (faculty mentor) · *NewInML Workshop @ NeurIPS 2026, accepted poster*  
[Project page](https://soumya080.github.io/metric-feature-leakage/) · [Code](https://github.com/Soumya080/metric-feature-leakage)

- 4 of 61 router features were read from the evaluation metric. With that leak, a router **worse than a constant baseline** appears to capture ~70% of the oracle gap.
- With the leak removed, no method (REINFORCE, PPO, GRPO, supervised; 15 seeds; NQ, TriviaQA, HotpotQA) captured more than **0.4%**.
- On LLM routing (RouterBench, 11 LLMs), exposing model rewards inflates accuracy by +16.2 to +63.7 points.
- Released **leakcheck**, an open-source feature–reward leakage audit tool.

### 🤝 Research & collaborations

| Project | With | Status |
|---|---|---|
| **Evaluation work for an ICML 2027 paper** | Researchers at the London School of Economics | Ongoing, remote (since Dec 2026) |
| **[What does a failure on ObfusQA measure?](https://github.com/Soumya080/obfusqa-failure-analysis)** | Prepared at the suggestion of Prof. Kripabandhu Ghosh (LaRGo, IISER Kolkata) | Interim study (since Nov 2026) |
| **[Statistically valid acceptance of LLM prompt edits](https://github.com/Soumya080/harness-admission)** | Independent research | Ongoing (since Nov 2026) |
| **Humanoid hand computation architecture** | Researcher, Neuaurelius (robotics startup) | Part-time (since Aug 2026) |

**Highlights**
- **Self-improving prompts:** greedy keep-if-better acceptance logged **+66 points** where a held-out audit found **+1**. An anytime-valid gate (PACE) kept claimed gains in line with the audit.
- **ObfusQAte (LREC 2026):** a gold-answer formatting pitfall makes naive exact-match report ~12% accuracy instead of **53.9%**. A length-matched control attributes at most ~13% of the obfuscation drop to question length.

### 🛠️ Projects

- **[LLM agents from scratch](https://github.com/Soumya080/LLM-Agent-Architectures)**: ReAct, Reflexion, a hierarchical planner, and VerifyLoop (a planner with a separate verifier that breaks sycophancy loops). No LangChain or AutoGen.
- **[VARUNA](https://github.com/Soumya080/VARUNA)** (Smart India Hackathon 2026, NTRO SIH26143): oil-spill attribution from satellite radar and AIS. It says "not distinguishable" rather than blaming the nearest ship.
- **GPT-style transformer from scratch**: causal multi-head attention, a custom autograd backward pass, BPE vs. character tokenizers.
- **RL from DP to Atari**: SARSA, Q-learning, DQN / Dueling DQN, A2C, REINFORCE; DQN trained on Pong.

### 🧰 Toolkit

**Evaluation statistics:** paired tests (McNemar, bootstrap) · anytime-valid testing (e-processes) · power analysis · permutation nulls · leakage audits

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

### 🌱 Community

- Student Office Bearer (Junior Board), Student Research Forum, Directorate of Research, MUJ
- Open-source contributor, GirlScript Summer of Code

---

> **Philosophy:** If I can't implement it, I don't understand it.  
> Every result I report ships with its code and the statistical test behind it.

<p align="center"><i>Open to research collaborations and 2027 research internships.</i></p>
