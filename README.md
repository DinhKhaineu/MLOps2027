# MLOps — From Models to Production Systems

Course materials for the 15-week MLOps unit.

**Lecturer:** Dr. Nguyen Manh Toan · [toannguyen@swin.edu.au](mailto:toannguyen@swin.edu.au)
**Office hours:** Wednesday 13:00–15:00
**Format:** 15 × 150 minutes — 120 min lecture + 30 min tutorial

---

## What this course is about

Most machine learning courses end when the model scores well on a test set. This one starts
there.

You will build **one system** across the semester: a model that is versioned, tested, served,
monitored, and able to retrain itself — and that a stranger can clone and run. By week 10 you
demonstrate it working. The remaining weeks cover what separates a working model from one anybody
should trust in production.

**Prerequisites.** Supervised learning (train/test splits, overfitting, basic metrics);
probability and statistics; Python with `pandas` and `scikit-learn`; some comfort at a command
line. We fix the last one in week 1.

---

## Quick start

You need **Python 3.11**, **[uv](https://docs.astral.sh/uv/)**, and **git**. Full instructions
are in the week 1 tutorial slides; the short version:

```bash
# 1. Install uv (it will fetch Python for you)
curl -Ls https://astral.sh/uv/install.sh | sh     # macOS / Linux
# Windows PowerShell:  irm https://astral.sh/uv/install.ps1 | iex

uv python install 3.11

# 2. Tell git who you are — commit will refuse to run otherwise
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"   # the address on your GitHub account

# 3. Get the reference project
git clone https://github.com/NguyenMToan/house-price-predictor.git
cd house-price-predictor
uv venv .venv --python 3.11
source .venv/bin/activate          # Windows: .venv\Scripts\activate
uv sync

# 4. Check it runs
uv run python src/train.py
```

If step 4 works, you are ready for week 1.

> **One rule for the whole course:** if it is not in the repository, it does not exist.
> No files on your desktop, no "I'll add it later", no screenshots of results.

---

## Schedule

| Wk | Lecture (90 min) | Tutorial (30 min) |
|---:|---|---|
| 1 | Why MLOps: lifecycle, technical debt, DevOps vs MLOps, feedback loops | Toolchain, git, template, baseline run |
| 2 | The training step: baselines, splits, leakage, metrics that match the decision | Notebook → parameterized training script |
| 3 | Reproducibility: environments, lock files, tracking, model registry | MLflow — log params, metrics, artifacts |
| 4 | Data: contracts, validation, labels, versioning | DVC — version a dataset; schema checks |
| 5 | Features and pipelines: training/serving skew, feature stores | `scikit-learn` pipeline; reproduce a skew bug |
| 6 | Packaging and serving: containers, REST, batch vs online, latency | Docker image + FastAPI endpoint |
| 7 | Testing and CI/CD: data tests, model tests, pipelines as code | GitHub Actions — test and build on push |
| 8 | Orchestration and automated retraining; MLOps maturity levels | Prefect — schedule a retraining run |
| 9 | Scale and efficiency: quantization, ONNX, latency and cost | *Project clinic* — integration and rehearsal |
| **10** | **Project demonstrations (40%)** | — |
| 11 | Monitoring and drift: delayed labels, data / concept / label shift, KS, PSI, MMD | Evidently — detect injected drift |
| 12 | Adversarial robustness: evasion and poisoning, adversarial training | Attack your own model, then defend it |
| 13 | LLMOps and ML security: prompts as artifacts, evals, RAG; extraction, supply chain, prompt injection | Evaluate an LLM pipeline; add a guardrail |
| 14 | Responsible MLOps and synthesis: fairness, xAI, model cards, governance | SHAP; write a model card |
| **15** | **Final examination (50%)** — paper-based, covering weeks 1–14 | — |

Weeks 1–9 build one system. Week 10 you show it working. Weeks 11–14 are assessed by the exam.

---

## Assessment

| Component | Content | Week | Weight |
|---|---|---|---:|
| Participation | Attendance, homework, class discussion | 1–15 | 10% |
| Project | MLOps pipeline, demonstrated live | 10 | 40% |
| Final exam | Paper-based, weeks 1–14 | End of course | 50% |

Detailed rubrics are published separately on the course page.

---

## The project

Teams of 4–6. You build **one** system, growing it week by week out of the tutorials — not a
separate thing you start in week 8.

**Teams and a one-paragraph dataset proposal are due in week 2.** The paragraph says: the
dataset, the prediction task, and who the user of the prediction would be.

### What is assessed in week 10

- [ ] A repository anyone can clone and run from a clean machine
- [ ] Versioned data and versioned models
- [ ] Tracked experiments, with a **defensible** model choice
- [ ] A served model — an HTTP endpoint or a batch job
- [ ] Automated tests running in CI
- [ ] A pipeline that can retrain itself
- [ ] A short live demo and Q&A

### What is *not* assessed

Accuracy leaderboards. **A mediocre model in a reproducible, tested, deployed pipeline scores far
higher than a brilliant notebook nobody else can run.**

### Tracks

Pick one; both are marked against the same rubric, the track only changes the emphasis.

- **Industry-focused** — deployment, monitoring, scalability; production tooling; a practical
  business or engineering use case.
- **Research-focused** — experimentation, evaluation, reproducibility; analysis of model
  behaviour and failure modes.

---

## Repository layout

```
.
├── slides/              # lecture decks (LaTeX Beamer source + PDF)
│   ├── 01_Intro.tex
│   ├── 02_Training.tex
│   ├── 03_Reproducibility.tex
│   └── Figs/
├── tutorials/           # the 30-minute exercises, one folder per week
├── notebooks/           # demo notebooks used in lectures
├── rubrics/             # project and participation rubrics
└── README.md
```

Building a deck:

```bash
cd slides && pdflatex 01_Intro.tex
```

---

## Weekly workflow

This is how you are expected to work from week 1, and it is part of the participation mark.

```bash
git switch -c week03-tracking      # branch, never commit straight to main
# ... do the work ...
git add src/train.py configs/baseline.yaml
git commit -m "feat: log params and metrics to MLflow"
git push -u origin week03-tracking
```

Then open a pull request against your own `main`. Conventional prefixes: `feat:`, `fix:`,
`docs:`, `chore:`, `exp:` for an experiment.

**Never commit:** datasets, model weights, `.venv/`, `mlruns/`, `.env`, API keys. Data and models
have their own homes — a registry from week 3, DVC from week 4.

**Always commit:** `pyproject.toml`, `uv.lock`, config files, tests, workflow files, and a README
that says how to run your project.

---

## Troubleshooting

Errors that stop people in the first three weeks, and what they actually mean.

| Error | Cause | Fix |
|---|---|---|
| `Please tell me who you are` | git has no identity | `git config --global user.name` / `user.email` |
| `Authentication failed` on push | GitHub has not accepted account passwords since 2021 | `gh auth login`, or add an SSH key |
| `externally-managed-environment` | Debian/Ubuntu refusing `pip install` outside a venv | Correct behaviour, not a bug — activate your environment first |
| `command not found: uv` | installer finished but the shell has not reloaded | Open a new terminal, or `source ~/.bashrc` |
| PowerShell blocks `activate` | execution policy | `Set-ExecutionPolicy Bypass -Scope Process -Force` |
| Wrong Python version inside the project | environment not activated | Activate, then check `python --version` — the one that counts is inside the project |
| `ModuleNotFoundError` after `uv add` | running outside the environment | `uv run python ...`, or activate first |

If none of these fit, open an issue on this repository with the command you ran and the full
error text. Screenshots of a terminal are harder to help with than pasted text.

---

## Reading

Core:

- Treveil, Mark, et al. *Introducing MLOps*. O'Reilly, 2020.
- Gift, Noah, and Alfredo Deza. *Practical MLOps*. O'Reilly, 2021.
- Sculley et al. "Hidden Technical Debt in Machine Learning Systems." *NeurIPS*, 2015. —
  **read this in week 1**
- Google Cloud. *MLOps: Continuous Delivery and Automation Pipelines in Machine Learning*
  (whitepaper).

By topic:

- **Leakage** — Kaufman, Rosset & Perlich. "Leakage in Data Mining." *KDD*, 2011.
- **Metrics** — Saito & Rehmsmeier. "The Precision–Recall Plot Is More Informative than the ROC
  Plot on Imbalanced Datasets." *PLOS ONE*, 2015.
- **Data work** — Sambasivan et al. "Everyone wants to do the model work, not the data work."
  *CHI*, 2021.
- **Data validation** — Polyzotis et al. "Data Validation for Machine Learning." *SysML*, 2019.

Documentation you will live in: [uv](https://docs.astral.sh/uv/) ·
[MLflow](https://mlflow.org/docs/latest/) · [DVC](https://dvc.org/doc) ·
[Docker](https://docs.docker.com/) · [scikit-learn](https://scikit-learn.org/stable/user_guide.html)

---

## Course policies

**Attendance.** You are responsible for attending all scheduled classes. Absence through force
majeure needs documented justification. Each unexcused absence deducts 1 attendance point.
Missing more than **3 classes**, with or without reason, means failing to complete the unit and
re-registering. An attendance score of 5 or more is required to sit the final exam.

**Participation.** Constructive questions and comments earn additional participation points.

**Punctuality and conduct.** Entry is refused more than 10 minutes late. Laptops and tablets are
for coursework only.

**Submissions.** Late work is penalised per day of delay. A team that does not submit required
work scores zero for it. Follow the published guidelines and rubrics.

**Academic integrity.** You may use AI assistants, and you will be expected to say where you did.
You may not submit work you cannot explain. In the week 10 demo you will be asked to justify
design decisions; "the tool generated it" is not an answer that earns marks.

---

## Contact

Questions about course content: ask in class, in the tutorial, or open an issue here — other
students usually have the same question.

Anything personal or administrative: [toannguyen@swin.edu.au](mailto:toannguyen@swin.edu.au).
