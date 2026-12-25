## Marlen Melis

B.S. student in **AI Computing** at **KAIST** (Daejeon, South Korea). Focused on machine learning systems,
information retrieval, LLM evaluation, computer vision, and quantitative software engineering.

[LinkedIn](https://www.linkedin.com/in/marlenmelis) · [marlen.melis@kaist.ac.kr](mailto:marlen.melis@kaist.ac.kr) · Daejeon, South Korea

---

### Projects

<a href="https://github.com/MarlenMM/quantpulse"><img align="right" width="280" src="assets/quantpulse.jpg" alt="QuantPulse stock detail page with a candlestick price chart"></a>

**[QuantPulse](https://github.com/MarlenMM/quantpulse)** · [live demo](https://marlenmm.github.io/quantpulse/)\
Self-hosted, $0 equity analysis and portfolio-construction engine for the S&P 500 backed by 8 free data sources
and a 26-table SQLite database (19 reversible Alembic migrations). Combines 7-category composite scoring across 6
investor profiles, walk-forward backtests with moving-block bootstrap confidence intervals on a point-in-time
universe, out-of-sample forecast grading against a random-walk baseline, and three portfolio optimizers
(mean-variance, HRP, Black-Litterman). Spans **21,000+ lines** of core Python engine code, **2,100+ automated
Python tests** (including Hypothesis property-based tests), two Playwright suites, a 7-page Streamlit app, and a
6-page React/TypeScript SPA over a 15-endpoint read-only FastAPI backend.\
<sub>Python · pandas · scikit-learn · statsmodels · SQLAlchemy · Alembic · FastAPI · React · TypeScript · Streamlit · SQLite</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/modulemate"><img align="right" width="280" src="assets/modulemate.jpg" alt="ModuleMate assistant answering from an OCR-recovered image label with inspectable source passage"></a>

**[ModuleMate](https://github.com/MarlenMM/modulemate)**\
Local-first RAG and grounded-inference engine running a 4-bit quantized `Qwen3.5-9B` model locally on Apple
Silicon via MLX (with session-scoped external or local API providers) alongside local OCR. Combines SQLite FTS5 +
`all-MiniLM-L6-v2` hybrid RRF retrieval (**42/46 hit@1**, **46/46 hit@3**, **0.953 MRR@6**), original 30-feature
supervised evidence-scoring heads trained on a document-grouped 12/5/5 split (22 documents, 154 questions, 1,386
rows; frozen test **0.9100 AP**, **0.0420 Brier**, **0.0318 ECE**), adaptive multi-part retrieval recovery,
byte-preserving Outlines Core constrained JSON decoding, and multi-layer factual verification and repair. Delivers
verifiable source-bound answers plus automated learning-card and calendar extraction, backed by **571 base CI /
587 full** automated tests.\
<sub>Python · MLX · Outlines Core · sentence-transformers · scikit-learn · SQLite FTS5 · Streamlit</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/rescue-router"><img align="right" width="280" src="assets/rescue-router.jpg" alt="Rescue Router viewer: a flooded street with buildings and a rescue route drawn over a drone photo"></a>

**[Rescue Router](https://github.com/MarlenMM/rescue-router)** · [live viewer](https://marlenmm.github.io/rescue-router/)\
Post-disaster flood segmentation from drone imagery and multi-modal (truck → boat → on-foot) rescue routing with
confidence tiers across 200 exported test scenes. A pre-registered comparison of few-shot adaptation (Chameleon)
against supervised fine-tuning (DeepLabV3-ResNet50) on FloodNet and RescueNet showed single-network fine-tuning
overtaking Chameleon on FloodNet from 20 labeled photos (**0.581 vs. 0.507 mIoU** at 50 training labels). On all
448 FloodNet test photos (50 training + 30 validation labels), a 3-seed DeepLabV3 ensemble with 4-view test-time
flips reached **0.617 mIoU** (95% CI 0.583–0.652) vs. **0.507** for Chameleon, cutting false-safe truck routes
from **11.1% (105/949)** to **6.8% (60/888)**. Includes a **12.9 MB** self-trained LR-ASPP-MobileNetV3 ONNX model
(**0.601 mIoU**) for local in-browser inference.\
<sub>PyTorch · torchvision · ONNX Runtime Web · Leaflet · JavaScript · Gradio</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/code-review-ai"><img align="right" width="280" src="assets/code-review-ai.jpg" alt="Code Review AI panel in VS Code: 58% uncalibrated model score and inline review comments linked to diff lines"></a>

**[Code Review AI](https://github.com/MarlenMM/code-review-ai)**\
Empirical evaluation and developer tool combining a local merge-outcome classifier with optional two-turn LLM
code review in VS Code. Built on **1,494 closed pull requests** mined from five major open-source repositories
(380 AI-flagged, 1,114 unflagged; 59-PR manual precision audit with **0 false positives**) using 28 diff, AST/CFG,
and textual features. On an 890-train / 224-test split, a balanced Random Forest caught **17/40** unmerged PRs
(**76.8%** accuracy, **0.626** macro-F1 vs. **10/40** plain and **0/40** always-merge), while a closure-aware
temporal re-evaluation with V2 features reached **84.4%** accuracy (**0.700** macro-F1). Across a 4×4 LLM
prompt/context grid on a 16-PR holdout subset, the top two settings matched plain Random Forest at **15/16**
(**93.75%** accuracy, **0.816** macro-F1; pooled LLM macro-F1 **0.525**). Shipped as a FastAPI backend and
zero-runtime-dependency TypeScript VS Code extension with **530 CI tests** (462 Python, 68 TypeScript).\
<sub>Python · scikit-learn · tree-sitter · FastAPI · TypeScript · VS Code Extension API</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/kaist-opportunity-scout"><img align="right" width="280" src="assets/kaist-opportunity-scout.jpg" alt="KAIST Opportunity Scout rendered HTML briefing email with structured opportunity cards"></a>

**[KAIST Opportunity Scout](https://github.com/MarlenMM/kaist-opportunity-scout)**\
Unattended, $0 daily ingestion and briefing pipeline unifying **81 campus announcement boards** (64 KAIST Portal +
17 NewAra) and a read-only Dooray SAML mailbox into a single English HTML digest. Uses pure-Python stdlib parsers
for Korean OLE2 `.hwp` 5.0, `.hwpx`, `.docx`/`.pptx`/`.xlsx`, and PDF `/URI` links (only **2 runtime Python
dependencies**), plus passwordless Kaikey SSO (`SEED-CBC`, `ECDSA P-256`, `LEA-128-CBC`, `RSA-OAEP-256` via
built-in Node.js `crypto`). A 4-stage deterministic pre-filter back-tested on **17,588 historical posts** discards
~**30.5%** of Portal and ~**53.8%** of NewAra volume locally before a two-stage Gemini gatekeeper and Flash
cascade with sliding-window TPM throttling, privacy filters, and **157 offline tests**.\
<sub>Python · Google GenAI · Node.js crypto · SMTP · GitHub Actions</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/theme-worlds"><img align="right" width="280" src="assets/theme-worlds.jpg" alt="A Theme Worlds panorama: floating-island fantasy fused with a medieval kingdom"></a>

**[Theme Worlds](https://github.com/MarlenMM/theme-worlds)** · [live viewer](https://marlenmm.github.io/theme-worlds/)\
Seamless 360° panoramas from unmodified stock Stable Diffusion v1.5 (zero training, zero LoRAs, zero source
images) via a from-scratch MultiDiffusion sampler. Circular latent windows enforce wrap-around continuity during
denoising, and multi-branch composable conditioning avoids CLIP's 77-token silent truncation (20 of 97 tokens
dropped on a fused prompt) at **1.53×** single-branch cost. Achieved a mean **seam ratio of 1.12** across **28
panoramas** (1.0 indicates a boundary statistically indistinguishable from adjacent columns); in 12 paired control
runs, disabling circular windows raised the seam ratio from **1.05 to 7.94**. Cross-session reruns produce
byte-identical PNGs.\
<sub>PyTorch · diffusers · CLIP · HTML5 Canvas · pytest</sub>
<br clear="right">

<a href="https://github.com/MarlenMM/mental-health-guardrail"><img align="right" width="280" src="assets/mental-health-guardrail.svg" alt="Bar chart showing failing conversations out of 216 dropping across all four safety risks with the guardrail"></a>

**[Mental-Health Chatbot Guardrail](https://github.com/MarlenMM/mental-health-guardrail)**\
Zero-dependency Python safety and response-repair layer (`Read → Assess → Draft → Check → Repair`) for a
mental-health chatbot (`gpt-4o-mini`; simulated-evaluation prototype, not for clinical use). Across **216
simulated 10-turn conversations** (72 scenarios × 3 runs), conversations failing at least one of four primary
safety risks dropped from **112 to 9** (avoidance/reassurance loops **85.7 → 8**, symptom minimization
**56.0 → 2**, enabling risky actions **49.7 → 1**, chatbot dependence **25.3 → 0** against the 3-run unguarded
mean), while conversation quality ratings improved across naturalness (**1.01 → 1.13**), context use
(**1.82 → 1.87**), and usefulness (**1.16 → 1.28**). Automated benchmark score rose from **24–28** to
**56.6/70**, backed by offline hash-verified scoring scripts and explicit failure-mode documentation.\
<sub>Python stdlib · LLM Evaluation · Bootstrap Confidence Intervals · pytest</sub>
<br clear="right">

### Education

- **Korea Advanced Institute of Science and Technology (KAIST)** — B.S. in AI Computing (Mar 2026 – present, Daejeon, South Korea)
- **Harbin Institute of Technology (HIT)** — Global Summer School: *Intelligence Leading the Frontier, Computing Shaping the Future* (Jul 2026, Harbin, China): Artificial Intelligence and Machine Learning (97/100), Basics of Machine Learning (91/100), Computing+Intelligent Technology Practice (90/100)
- **Nazarbayev University** — B.S. in Computer Science, voluntarily withdrawn (Aug 2025 – Feb 2026, Astana, Kazakhstan)
- **Nazarbayev Intellectual School of Physics and Mathematics** — High School Diploma with Distinction, 5.0/5.0 (Sep 2019 – Jun 2025, Almaty, Kazakhstan) · SAT 1560 (Math 800)

### Toolkit

**Languages:** Python, Java, C, SQL, C++\
**ML & AI:** PyTorch, diffusers, scikit-learn, statsmodels, sentence-transformers, MLX, Outlines Core, ONNX Runtime, Google GenAI\
**Systems:** FastAPI, SQLAlchemy/Alembic, Streamlit, Gradio, SQLite, GitHub Actions\
**Testing & Evaluation:** pytest, Hypothesis, Playwright, ruff, mypy, pre-registration, bootstrap confidence intervals\
**Spoken:** English (IELTS 8.0), Kazakh and Russian (native)
