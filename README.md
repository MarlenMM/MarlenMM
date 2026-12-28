## Marlen Melis

B.S. student in **AI Computing** at **KAIST**. Focused on machine learning systems, information retrieval,
LLM systems and evaluation, computer vision, quantitative software, and full-stack engineering.

[LinkedIn](https://www.linkedin.com/in/marlenmelis) · [marlen.melis@kaist.ac.kr](mailto:marlen.melis@kaist.ac.kr) · Daejeon, South Korea

---

### Projects

<a href="https://github.com/MarlenMM/quantpulse"><img align="right" width="280" src="assets/quantpulse.jpg" alt="QuantPulse stock detail page with a candlestick price chart, filled with synthetic data"></a>

**[QuantPulse](https://github.com/MarlenMM/quantpulse)** · [live demo](https://marlenmm.github.io/quantpulse/)\
Self-hosted equity-research and portfolio-construction engine for the S&P 500, running entirely on free data
sources. Scores each stock in seven categories, backtests a momentum strategy walk-forward with bootstrap
confidence intervals, and grades forecasts out of sample against a random walk. Includes three portfolio optimizers
(mean-variance, HRP, Black-Litterman), Streamlit and React front ends, **21,000+ lines** of Python engine code, and
**2,100+ automated tests**.\
<sub>Python · pandas · scikit-learn · statsmodels · SQLAlchemy · FastAPI · React · TypeScript · Streamlit · SQLite · synthetic data shown</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/modulemate"><img align="right" width="280" src="assets/modulemate.jpg" alt="ModuleMate assistant answering from an OCR-recovered image label with inspectable source passage"></a>

**[ModuleMate](https://github.com/MarlenMM/modulemate)**\
Local-first RAG system that answers questions from uploaded documents and cites the exact source passage. Runs a
4-bit `Qwen3.5-9B` on Apple Silicon through MLX and combines hybrid retrieval (**46/46 hit@3** and **0.953 MRR@6** on a
46-question benchmark), evidence-scoring heads trained from scratch (**0.91 average precision** for answerability on
a frozen test split), grammar-constrained decoding, and a verification and repair stage. **571 automated tests** run in CI.\
<sub>Python · MLX · Outlines Core · sentence-transformers · scikit-learn · SQLite FTS5 · Streamlit</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/rescue-router"><img align="right" width="280" src="assets/rescue-router-route.jpg" alt="Rescue Router viewer: a simulated route by truck, boat and foot to one house, drawn over a drone photo with predicted flooding"></a>

**[Rescue Router](https://github.com/MarlenMM/rescue-router)** · [live viewer](https://marlenmm.github.io/rescue-router/)\
Maps flood damage in drone photos and simulates rescue routes to houses by truck, boat, and foot. In a pre-registered
comparison on FloodNet, a few-shot generalist model (Chameleon) led with 1 and 5 labeled training photos, and standard
fine-tuning led clearly at 50. With 50 training and 30 tuning photos, a DeepLabV3 ensemble reached **0.617 mIoU vs.
0.507** for Chameleon on 448 test photos and cut the share of truck-access predictions that were wrong from **11.1% to
6.8%**. A 12.9 MB model maps uploaded photos in the browser.\
<sub>PyTorch · torchvision · ONNX Runtime Web · Leaflet · JavaScript · Gradio</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/code-review-ai"><img align="right" width="280" src="assets/code-review-ai.jpg" alt="Code Review AI panel in VS Code: 58% uncalibrated model score and inline review comments linked to diff lines"></a>

**[Code Review AI](https://github.com/MarlenMM/code-review-ai)**\
VS Code extension and FastAPI service that scores code changes for merge likelihood and adds optional LLM review
comments, built on **1,494 closed pull requests** from five large open-source repositories. A balanced Random Forest
caught **17 of 40** unmerged test PRs, against 10 for the unweighted forest and 0 for always predicting a merge, in
exchange for lower overall accuracy (76.8% vs. 82.1%). On a 16-PR subset, the best LLM settings matched the
unweighted forest at 15 of 16. **530 automated tests** run in CI.\
<sub>Python · scikit-learn · tree-sitter · FastAPI · TypeScript · VS Code Extension API</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/kaist-opportunity-scout"><img align="right" width="280" src="assets/kaist-opportunity-scout.jpg" alt="KAIST Opportunity Scout briefing email with a sample opportunity card"></a>

**[KAIST Opportunity Scout](https://github.com/MarlenMM/kaist-opportunity-scout)**\
Unattended daily digest of student opportunities at KAIST. Scans **81 announcement boards** and a university mailbox,
drops routine notices with deterministic rules, and passes the rest through a two-stage Gemini evaluation into one
English email. Includes pure-Python parsers for Korean `.hwp`/`.hwpx` and Office files, with only two runtime Python
dependencies and **157 offline tests**.\
<sub>Python · Google GenAI · Node.js · SMTP · GitHub Actions</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/theme-worlds"><img align="right" width="280" src="assets/theme-worlds-panoramas.webp" alt="Two full Theme Worlds panoramas: a volcanic lava world fused with a flooded metropolis, and an arctic ice cave fused with a snowy village"></a>

**[Theme Worlds](https://github.com/MarlenMM/theme-worlds)** · [live viewer](https://marlenmm.github.io/theme-worlds/)\
Seamless 360° panoramas from an unmodified Stable Diffusion v1.5. A MultiDiffusion sampler written from scratch uses
circular windows so the left and right edges meet, and separate prompt branches that keep each theme within CLIP's
77-token limit. The mean **seam ratio** over 28 panoramas is **1.12**, where 1.0 means the join differs as much as two
neighboring columns do on average. In 12 paired runs, removing the circular windows raised the ratio from 1.05 to **7.94**.\
<sub>PyTorch · diffusers · CLIP · HTML5 Canvas · pytest</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/mental-health-guardrail"><img align="right" width="280" src="assets/mental-health-guardrail.svg" alt="Bar chart showing failing conversations out of 216 dropping across all four safety risks with the guardrail"></a>

**[Mental-Health Chatbot Guardrail](https://github.com/MarlenMM/mental-health-guardrail)**\
Python safety layer that checks and repairs the replies of a `gpt-4o-mini` mental-health chatbot, using only the
standard library. Across **216 simulated conversations** rated by an LLM judge, those failing at least one of four main
safety risks fell from **112 to 9**, and the ratings for conversation quality rose slightly. Research prototype,
evaluated only with simulated users and not for clinical use.\
<sub>Python stdlib · LLM Safety · Prompt Engineering · Bootstrap Confidence Intervals · pytest</sub>
<br clear="right">

### Education

- **Korea Advanced Institute of Science and Technology (KAIST)** — B.S. in AI Computing (Mar 2026 – present, Daejeon, South Korea)
- **Harbin Institute of Technology (HIT)** — Global Summer School: *Intelligence Leading the Frontier, Computing Shaping the Future* (Jul 2026, Harbin, China): Artificial Intelligence and Machine Learning (97/100), Basics of Machine Learning (91/100), Computing+Intelligent Technology Practice (90/100)
- **Nazarbayev University** — B.S. in Computer Science, voluntarily withdrawn (Aug 2025 – Feb 2026, Astana, Kazakhstan)
- **Nazarbayev Intellectual School of Physics and Mathematics** — High School Diploma with Distinction, 5.0/5.0 (Sep 2019 – Jun 2025, Almaty, Kazakhstan) · SAT 1560 (Math 800)

### Toolkit

**Languages:** Python, Java, C, C++, SQL\
**ML & AI:** PyTorch, diffusers, scikit-learn, statsmodels, sentence-transformers, MLX, Outlines Core, ONNX Runtime, Google GenAI\
**Systems:** FastAPI, SQLAlchemy/Alembic, Streamlit, Gradio, SQLite, GitHub Actions\
**Testing & Evaluation:** pytest, Hypothesis, Playwright, ruff, mypy, pre-registration, bootstrap confidence intervals\
**Spoken:** English (IELTS 8.0), Kazakh and Russian (native)
