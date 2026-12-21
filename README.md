# Hi, I'm Pragati Gupta
**ML Engineer in progress · Privacy-aware deep learning · Open source contributor**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Opacus](https://img.shields.io/badge/Opacus-DP--SGD-blueviolet?style=flat)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![GSSoC](https://img.shields.io/badge/GSSoC-Contributor-orange?style=flat)

---# Hi, I’m Pragati Gupta 👋

**B.Tech Mathematics & Computing undergraduate at IIIT Raichur (class of 2028)**

I build machine learning projects in Python and PyTorch, with a focus on privacy, fairness and efficient models.

📫 [Email](mailto:guptapragati0208@gmail.com) · [LinkedIn](https://www.linkedin.com/in/pragati-gupta-0b9aa8366/)
🔎 Open to ML internships and collaborations

---

## 🚀 Projects

### [EfficientLM Lab](https://github.com/pragati-0208/efficientlm-lab) · Oct 2026
*Parameter-efficient fine-tuning, distillation and tool calling for transformers*

- Built LoRA from scratch and validated it against Hugging Face PEFT
- Compared LoRA ranks 4, 8 and 16 with full fine-tuning of DistilBERT on SST-2
- Distilled the fine-tuned teacher into a 4-layer BERT student, benchmarked it against cross-entropy training alone and exported it to ONNX Runtime
- Set up reproducible multi-seed experiments with saved configs and an untouched test set
- Built a function-calling agent and an RLHF-style demo (REINFORCE with a KL penalty) on distilgpt2

`PyTorch` `Hugging Face` `PEFT` `ONNX Runtime`

### [Differential Privacy in Deep Learning](https://github.com/pragati-0208/dp-ml-privacy) · Jun 2026
*Making it harder to tell whether a sample was in the training data*

- Cut membership inference attack AUC from 0.73 to 0.54 (0.5 is random guessing)
- Measured the privacy-accuracy trade-off across 6 privacy budgets (ε = 0.5 to ∞), with accuracy from 48% to 72%
- Designed a GroupNorm-based CNN that works with per-sample gradient clipping in Opacus

`PyTorch` `Opacus`

### [FairCart AI](https://github.com/pragati-0208/FairCart-AI) · Jan 2026
*Bias-aware e-commerce ranking* · [Live demo](https://faircart-ai-2djleyssiqbm6q9kgvib5f.streamlit.app/)

- Built a product ranking system that reduces bias in top-K recommendations
- Applied fairness metrics while keeping results relevant
- Created an interactive Streamlit dashboard to compare rankings

`Python` `Streamlit`

---

## 🛠️ Skills

| Area | Tools and topics |
| --- | --- |
| Languages | C, C++, Python, SQL |
| Core CS | Data Structures & Algorithms, OOP, DBMS, Design & Analysis of Algorithms |
| Machine learning | PyTorch, Hugging Face, PEFT, ONNX Runtime, scikit-learn, NumPy, Pandas, Opacus |
| Experimentation | Multi-seed evaluation, ablations, significance testing |
| Tools | Git, GitHub, Jupyter, Streamlit, Plotly, LaTeX |

---

## 🎓 Education

| Qualification | Institution | Year | Score |
| --- | --- | --- | --- |
| B.Tech, Mathematics & Computing | IIIT Raichur | 2028 (expected) | CGPA 7.33/10 |
| Class XII (MPBSE) | A.P. Narmada Higher Secondary School, Jabalpur | 2023 | 80.4% |
| Class X (CBSE) | Kendriya Vidyalaya No. 1 G.C.F., Jabalpur | 2021 | 97.40% |

---

## 🏆 Achievements

- Top 1.5% in CBSE Class X board examinations, Certificate of Academic Excellence (2021)
- Case Cataclysm, IIM Indore: qualified for Round 2 (2025)
- INCOG, IIM Amritsar: qualified for Round 3 (2025)

## 🎙️ Beyond code

**Podcast Host & Coordinator, deKode, IIIT Raichur** (Oct 2025)
Hosted 5+ episodes with industry leaders on entrepreneurship and technology.

## 🔒 Featured Project — Differential Privacy in Deep Learning
**[github.com/pragati-0208/dp-ml-privacy](https://github.com/pragati-0208/dp-ml-privacy)**

Implemented DP-SGD training on CIFAR-10 using PyTorch + Opacus. Measured the privacy-accuracy tradeoff across epsilon values and demonstrated membership inference attack resistance — showing that DP training reduces attacker advantage from AUC ~0.73 to near-random.

| Metric | Value |
|---|---|
| Baseline accuracy (no DP) | 74.29% |
| DP accuracy (ε=0.5, σ=2.46) | 39.93% |
| DP accuracy (ε=1.0, σ=1.41) | ~54% |
| Attack AUC without DP | ~0.73 |
| Attack AUC with DP | ~0.54 |

**Stack:** Python · PyTorch · Opacus · Scikit-learn · Matplotlib

---

## Skills
`Python` `PyTorch` `Opacus` `Pandas` `NumPy` `Scikit-learn` `Matplotlib` `Seaborn` `EDA` `Feature Engineering` `Git` `HTML` `CSS`

---

## Open Source Contributions

**GSSoC Contributor**

**INCF / knowledge-space-agent**
- Replaced `print()` calls with structured Python logging module · [PR #75](https://github.com/INCF/knowledge-space-agent/pull/75) · 4 comments received
- Fixed AgentState dunder keys · [PR #84](https://github.com/INCF/knowledge-space-agent/pull/84) · merged
- Added backend test suite and pytest configuration · PR #82

**NeurodataWithoutBorders / nwbwidgets**
- Fixed pandas FutureWarning in `infer_categorical_columns` · [PR #323](https://github.com/NeurodataWithoutBorders/nwbwidgets/pull/323)
- Eliminated test warnings across the codebase

**INCF / csa**
- Added Windows & Anaconda installation docs · [PR #27](https://github.com/INCF/csa/pull/27)
- Made project accessible to Windows users

  ---

*Open to internships · ML roles · open source collaborations*
