# NexusML

### An agentic AI data-science workspace: ask a question, get a verified answer, a validated model and a report you can defend.

Upload a table, a PDF, a folder of images or a zip, and ask in plain English: *"Why do customers churn?"*, *"Any outliers?"*, *"Build a model with AUC of at least 0.90."*
NexusML profiles the data, picks the right statistical tests, searches for models against **your goal**, audits the result for leakage and overfitting, and writes the report, with every claim tied to evidence.

> Most "chat with your data" tools give you an answer and ask you to trust it.
> **NexusML shows its work, checks its own numbers, and tells you when the data cannot support what you asked for.**

---

## Table of contents

- [Why NexusML](#why-nexusml)
- [What it can do](#what-it-can-do)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Using it](#using-it)
- [Deploy with Docker](#deploy-with-docker)
- [Privacy and security](#privacy-and-security)
- [Testing and evaluation](#testing-and-evaluation)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Stopping the app](#stopping-the-app)
- [Team](#team)

---

## Why NexusML

| Selling point | What it means for you |
|---|---|
| **Two speeds, proportionate effort** | A quick question ("find outliers") runs one tool and answers in seconds. A full modelling analysis is only ever *proposed* by the assistant and starts after you confirm. Small questions never trigger a heavy pipeline. |
| **Goal-driven modelling** | State a target such as `AUC >= 0.90` or `recall >= 0.8 at precision >= 0.5`, plus an optional time budget. NexusML searches against that goal with the least wasted compute, and says so honestly if the data cannot reach it. |
| **Honest scoring protocol** | Search on cross-validation, re-score finalists on **fresh folds** the search never saw, then score the held-out set **once** with a bootstrap confidence interval. Verdicts are `met`, `met_on_test_only`, `not_met` or `no_goal`, each with evidence. |
| **A crew of agents, not a script** | A Director, a data-leakage Sentinel, an Explorer, a feature Scout and an AutoML agent work **at the same time** and talk through a shared blackboard. The AutoML agent reads their findings every round. |
| **LLM decisions inside deterministic guards** | The language model chooses *what to try next*; code validates every choice (columns, budgets, actions, safety limits). The LLM never writes or executes code. |
| **Leakage-proof by design** | A column that secretly encodes the answer can make a model look perfect. The Sentinel catches it in parallel, and a "goal met" stop is refused while a flagged leak is still in the data. In our regression test a leaky column produced AUC 0.97 and "goal met"; the crew's honest result was AUC ~0.68 and "goal not met". |
| **Every number is traceable** | All figures come from code. Findings, root causes and recommendations must cite evidence ids; uncited claims are discarded, and ROI / "guarantee" language is blocked unless you supplied cost data. |
| **Privacy-minded** | The language model sees column names, summary statistics and category counts, not your rows. Tables and charts are rendered on your screen, never sent as raw rows. See [Privacy and security](#privacy-and-security) for the exact boundaries. |
| **Beyond tables** | Tables, documents (PDF, Word, ODT, HTML, Markdown), images and zips of folders (folder names become class labels), with dedicated text (NLP) and computer-vision pipelines. |
| **A workspace, not a one-shot tool** | Background jobs, saved datasets and conversations, follow-up analyses that reuse still-valid earlier results, retry-with-changes, delete, and an assistant available on every page. |
| **Reproducible and auditable** | Seeds, run logs (including LLM prompts and routing decisions), a decision log for every crew choice, and replayable runs. |
| **Deployable output** | HTML and Markdown reports, a one-page brief, a model bundle with an integrity hash, a ready-to-run export (predict script + small prediction app), an optional Power BI package and optional MLflow tracking. |

---

## What it can do

### 1. A conversational analyst (the Assistant)

Ask anything, with or without a dataset loaded. The assistant works like a careful colleague: it does the smallest amount of work that answers correctly and says what it did.

- **About two dozen validated tools**, including: dataset overview, distributions, value counts, outliers (robust fences + isolation forest), correlations, missing-data patterns, group summaries, statistical relationship tests, plots, row filtering (no code), time trends, duplicates, a quick "what drives X" model, and segment analysis (isolate a slice and analyse or model only that slice).
- **Workspace-aware tools** that need no dataset: list and compare analyses, look inside one analysis (summary, metrics, explanation, trials, statistics, KPIs, trends, findings, evidence, audit, decisions, charts, report sections), check running jobs, inspect datasets / registered models / settings / installed packages.
- **Everywhere:** a sidebar button on every page opens the same conversation, and the assistant knows which page and analysis you are looking at.
- **Pictures and documents** can be dropped into the assistant: a picture is described (including visible text) and a document is summarised (key points, actions, dates, amounts). These are *not* added to your datasets. The reply states that the file was sent to the model provider.
- **Bounded and checked:** at most 6 steps per question, up to 4 independent tool calls per step, repeated or failing calls are not re-run, and near-miss column names are repaired. Numbers in the final reply are matched against what the tools actually returned; figures that cannot be matched are flagged rather than silently shown.
- **Concerns are first-class:** if you doubt a result, the assistant looks at the evidence (leakage audit, uncertainty, explanation), says whether your concern is supported, and can save it with the analysis.
- **It proposes, you confirm.** For a full analysis or a follow-up, the assistant prepares a proposal card. Nothing expensive starts without you.

### 2. Full analyses (the Crew)

Describe a business question; NexusML turns it into an analysis plan.

- **Understands the request:** separates the *business problem* (churn, sales performance, ...) from the *analytical problem* (classification, regression, time series, clustering, descriptive). If it is unclear, it asks one clarifying question. Every column, enum and KPI the LLM proposes is validated against the real data.
- **Profiles and cleans:** types, quality, missing values, duplicates, outliers, constant and mostly-missing columns, and obvious leaks. Destructive steps need your approval.
- **Statistics:** a catalogue of tests that are *valid for this data* (assumption checks included). The LLM can only choose from that menu.
- **KPIs, trends and root causes:** declarative KPI specs computed safely (no `eval`), trend / seasonality / anomaly analysis, segment lifts and contribution-to-change analysis.
- **Business reasoning:** root causes, insights and recommendations, each citing evidence ids.
- **Clustering and segmentation** with k chosen by silhouette and LLM-named segments.
- **Optional web context** (Tavily): only public-context queries written by the LLM are sent, never dataset values, and the queries are listed in the report.

### 3. Goal-driven AutoML

- **Model advisor:** measures the data first (size, feature mix, missing values, imbalance, a linear-vs-boosted probe; for time series: season length, trend, log scale, random-walk-ness) and shortlists model families *with a stated reason for every inclusion and exclusion*. Every excluded family is later fitted once as an audit, and promoted if it beats the incumbent.
- **Search strategies borrowed from the literature (re-implemented):** cheap-before-expensive search, successive halving on large data, out-of-fold predictions for ensembling, greedy (Caruana) ensemble selection or stacking.
- **LLM-directed rounds:** each round the agent sees a digest (goal gap, leaderboard, learning curve, noise ceiling, messages from other agents, what earlier actions achieved) and picks from a **fixed action menu**: search a family, try a recipe (power transforms, missing indicators, target encoding, interactions, feature selection), try feature ideas (a safe DSL: ratios, differences, products, log, bins, count encoding, group means), class weights, regularisation, log target, deepen (re-score on new folds), ensemble, drop flagged features, or stop.
- **Credit assignment:** the effect of every lever is recorded, so the agent stops repeating what hurt.
- **Stop rules that need evidence:** "goal met" only with a margin and no pending leak; "infeasible" only with a noise ceiling below the goal or repeated flat rounds with a large gap; "plateau" only after a flat round.
- **Noise ceiling:** rows with identical features but different outcomes cap what *any* model can reach. NexusML computes that ceiling and tells you.
- **Parallel by design:** trials run on a worker pool, are seeded, and results are returned in input order, so the outcome does not depend on thread timing.
- **Imbalance and cost:** class weights, SMOTE, ADASYN, random oversampling (applied *inside* training folds only), automatic decision-threshold tuning on out-of-fold predictions, and cost-based thresholds when you supply the cost of a miss and of a false alarm.

### 4. Trust, uncertainty and fairness

- **Critic:** an independent quality gate (gain over baseline, overfit gap, unstable CV, suspiciously perfect scores, imbalance, skewed targets, small data, kept leakage suspects, target met / not met).
- **Uncertainty:** bootstrap confidence intervals on held-out metrics and multi-seed stability.
- **Explainability:** permutation importance on raw features, lift tables, diagnostics and model cards.
- **Fairness:** detection of likely sensitive attributes, an option to exclude them, and a per-group audit.
- **Drift monitoring:** compare new data against a reference dataset (PSI and tests).

### 5. Text (NLP) pipeline

- Text from table columns or from PDF, Word, ODT, HTML, Markdown and TXT files; scanned files are read with **OCR** when Tesseract is installed.
- Word and character TF-IDF, LSA and optional sentence embeddings; logistic regression, calibrated LinearSVC, naive Bayes, SGD and NB-SVM compared.
- Multilingual-aware tokenisation (including Arabic, Hindi, Thai, CJK handling), HTML clean-up, a personal-data scanner, **label-issue detection** and a text stress test (typos, dropped words, shuffling).
- Document-level explanations, keyword search over passages, find-similar, and single-document Q&A and summary.

### 6. Image and computer-vision pipeline

- Single images or a zip whose folder names become class labels; unlabelled collections are grouped and profiled.
- **Preprocessing with a before/after preview:** resize, blur, sharpen, denoise, equalise, contrast, grayscale, edge detection. The same steps are stored with the model and applied to new photos.
- **CPU-friendly features:** colour, HOG, LBP, texture and rotation-invariant outline shape. **ResNet-18 / ResNet-50 embeddings** are optional (transfer learning, not fine-tuning).
- **Stress tests:** the held-out score after darkening, brightening, blur, noise, rotation, JPEG compression, low resolution, mirror flip and cropping.
- **Occlusion maps** show which regions drove a prediction; **label-issue detection** flags images whose label looks wrong; duplicate and near-duplicate detection includes a colour signature so look-alike layouts are not falsely flagged.

### 7. Data in

- **Files:** CSV, TSV, Excel, JSON / JSON-lines, XML, Parquet, and PDF tables (stitched across pages, numbers cleaned, running headers and footers removed).
- **Links:** paste a Kaggle dataset or competition, a GitHub file, a Dropbox or Google Drive share link, or a direct URL. Downloads are https-only, size-capped (default 100 MB), refuse private / internal addresses, re-check every redirect, and unpack zips with limits on member count, size and names.
- **Several tables at once:** pick the tables, review the proposed joins, approve. Child tables are *aggregated* to the main table's grain (never row-multiplying joins) and the result must keep the main table's row count. Key formatting differences (`C0001` vs ` c0001 `, `3` vs `3.0`), orphan rows and look-alike `id` columns are handled.
- **Encoding-aware reading:** BOM, `;` / tab / `|` delimiters, and UTF-8 vs Windows-1256 (Arabic) vs Latin-1.

### 8. Workspace and lifecycle

- **Background jobs** with live progress, a readable log and a cancel button (cancel takes effect at the next stage boundary).
- **Library** of uploaded datasets and saved conversations per user; optional shared-password sign-in where each name gets its own workspace.
- **Follow-ups:** "now build a model" continues an earlier analysis as a *new* analysis that reuses what is still valid (profile, KPIs, trends, and statistics when the target is unchanged) and recomputes the rest.
- **Retry with changes**, **delete** (cleans state, reports, charts, model bundle, tracking records and index entry, but never a file another analysis still uses), and per-analysis **notes**.
- **Experiment tracking and model registry** (MLflow data model; mirrored to MLflow when installed).

### 9. Outputs

- **Report** in Markdown and self-contained HTML (interactive Plotly charts), a one-page executive brief, a leaderboard (HTML / CSV) and a model card.
- **Model bundle** with a SHA-256 sidecar verified before loading.
- **Deployable package (ZIP):** model, the exact code it needs, a command-line `predict.py` and a small prediction app.
- **Reproducibility kit:** the arguments, seed and run log needed to repeat a run.
- **Power BI package** (CSV tables, data dictionary, DAX measures, page spec) and an optional push to a Power BI streaming dataset.

---

## How it works

```mermaid
flowchart LR
  S([start]) --> intake --> frame
  frame -- clear --> plan
  frame -- unclear --> clarify["await_clarification ⏸"] --> frame
  plan -- invalid / rejected --> abort --> E([end])
  plan -- needs approval --> review["human_review ⏸"]
  review --> prepare
  plan -- go --> prepare
  prepare --> brief["brief<br/>Director (LLM)"]
  brief --> sentinel & explore & scout & automl
  automl --> critic["critic<br/>audit + Director verdict"]
  critic -- "refine (guarded)" --> automl
  critic -- accept --> explain
  sentinel & explore & scout & explain --> synthesize --> publish --> E
```

**The stages**

1. **intake / frame / plan:** profile the data, understand the request, build a validated plan. The only two human pause points are clarification and plan review.
2. **prepare:** leak-free train / test split.
3. **brief (Director):** decides which specialists to deploy and the AutoML budget, workers and style, and extracts a goal stated in plain words ("AUC of at least 0.9").
4. **Four agents run concurrently and talk on a blackboard:**
   - **Sentinel:** leakage, ID-like columns, train/test drift, label conflicts; the LLM reviews suspects and proposes columns to quarantine.
   - **Explore:** statistics, KPIs, trends, text / image analysis.
   - **Scout:** feature ideas from column names and summary statistics only.
   - **AutoML:** the goal-driven search (see below).
5. **critic:** deterministic audit, then the Director chooses *accept* or *refine* among the routes the guards allow.
6. **explain → synthesize → publish:** explanations, charts, root causes, insights, recommendations, report, tracking.

**Where the LLM decides and where code decides**

| Decision | Who | Guard |
|---|---|---|
| Is the plan valid? Is approval needed? | Code | Plan validation, interrupts |
| Which specialists, budget, workers | LLM | Workers <= CPUs; your time limit always wins |
| Goal stated in words | LLM extracts | Parsed and validated; invalid goals are ignored with a warning |
| Which suspect columns to quarantine | LLM | Only high-severity; at most 30% of features |
| Which experiment next | LLM | Action whitelist, validated against the data, budgets, never repeats a tried idea |
| Stop searching | LLM proposes | Accepted only with evidence |
| Accept or refine | LLM | Refine offered only if the goal is unmet or blockers exist, refines remain, and the search is not flat |
| Budgets, interrupts, persistence, tracking | Code | n/a |

Every decision is recorded (junction, source, choice, rationale, guard) and appears in the report, the app and the tracking artifacts. If the LLM cannot answer at a *decision point*, that junction falls back to its deterministic default and says so; set `NEXUSML_STRICT_LLM=1` to stop the run instead.

**The honest scoring protocol**

1. **Search:** k-fold cross-validation on the training split (optimistic once many configurations were tried).
2. **Confirm:** finalists re-scored on **fresh folds** after the search (winner's-curse correction). This number drives the leaderboard and the stop rule.
3. **Test:** the held-out split is scored **once**, at the end, with a bootstrap interval.

**The assistant loop**

```
question -> pick tool(s) -> validate against real columns -> run (aggregates go to the model,
tables/figures go to your screen) -> repeat (max 6 steps) -> answer -> numeric check against observations
```

---

## Quick start

**Requirements:** Python 3.11+ and an API key for at least one supported LLM provider (see below).

```bash
git clone <your-repository-url>
cd NexusML
pip install -r requirements.txt
cp .env.example .env          # then set GEMINI_API_KEY or GROQ_API_KEY
streamlit run app.py          # dark theme: streamlit run app.py --config .streamlit/config.dark.toml
```

Open the address Streamlit prints (by default `http://localhost:8501`).
For dark mode also set `NEXUSML_THEME=dark` so charts match the page.

**Command line (no web app needed):**

```bash
python -m nexusml.cli data.csv "Why do customers churn?" --auto-approve
```

Output is written to `.agent_artifacts/` (change with `NEXUSML_ARTIFACTS`).

---

## Configuration

Keys are read **only from environment variables**; they are never stored, logged or shown by the app.

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio key (default model `gemini-3.1-flash-lite`) |
| `GROQ_API_KEY` | Groq key (default model `openai/gpt-oss-120b`) |
| `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `TOGETHER_API_KEY` | Optional extra providers |
| `NEXUSML_EXTRA_PROVIDERS` | Add your own OpenAI-compatible provider (JSON; only the key's variable *name* goes here) |
| `NEXUSML_LLM_PROVIDER`, `NEXUSML_LLM_MODEL` | Choose the provider / model (also selectable in **Settings**) |
| `NEXUSML_SEND_SAMPLES` | `1` allows a few example values per column to reach the LLM (default `0`) |
| `NEXUSML_STRICT_LLM` | `1` stops the run if any LLM decision fails instead of using a default |
| `NEXUSML_AUTOML_WORKERS`, `NEXUSML_AUTOML_BUDGET` | Parallel workers and a default AutoML time budget (seconds) |
| `NEXUSML_APP_PASSWORD` | Require sign-in; each name gets its own workspace |
| `NEXUSML_ARTIFACTS` | Where runs, reports and models are stored |
| `KAGGLE_API_TOKEN` (or `KAGGLE_USERNAME` + `KAGGLE_KEY`) | Needed for Kaggle links |
| `NEXUSML_MAX_DOWNLOAD_MB` | Largest download accepted from a link (default 100) |
| `TAVILY_API_KEY` | Optional web context for root-cause analysis |
| `MLFLOW_TRACKING_URI` | Mirror runs to a real MLflow server |
| `POWERBI_PUSH_URL`, `POWERBI_DATASET_ID`, `POWERBI_ACCESS_TOKEN` | Optional Power BI push |
| `NEXUSML_DEEP_WEIGHTS` | Path to ResNet weights for offline use |
| `NEXUSML_OCR` | Set `0` to disable OCR |

Optional extras are listed in `requirements-extras.txt`.

---

## Using it

**App pages:** Home, Assistant, Data, Analyses, Models, Settings.

1. **Add data** on Home or Data: upload files, drop a zip, or paste a link. The app tells you what was added (name, rows, columns) and which files could not be read.
2. **Ask quick questions** in the Assistant: *"Give me an overview"*, *"Find outliers"*, *"Where is data missing?"*, *"What drives revenue?"*
3. **Run a full analysis** on Analyses: write the question, optionally set a numeric goal and time budget, and start. It runs in the background; you can watch progress, cancel, and come back to the saved result.
4. **Build on it:** open a finished analysis and choose **Build on this** ("now build a model", "go deeper on region").
5. **Combine tables:** on Data, open **Combine tables**, select the tables, review the proposed joins and approve.
6. **Images:** upload a zip of images (folder names become labels); set preprocessing under **Image options** and check the preview.

Example goals you can state in plain words: *"AUC of at least 0.9"*, *"recall above 70% with precision above 50%"*.

---

## Deploy with Docker

```bash
docker build -t nexusml .
docker run -p 8501:8501 -e GEMINI_API_KEY=... -v nexusml-data:/data nexusml
```

`Dockerfile.multimodal` adds torch for the ResNet backends (weights download on first use, or set `NEXUSML_DEEP_WEIGHTS` for offline use).
Mounting a volume keeps runs, approvals and reports across container restarts.

---

## Privacy and security

- **What the language model sees in analyses and the assistant's tools:** column names, summary statistics and category counts. Tables and charts are produced for your screen and are not sent as raw rows. `NEXUSML_SEND_SAMPLES=1` is the only switch that adds example values.
- **Category labels:** a Settings toggle controls whether category labels (for example region names) are included in the assistant's initial dataset description. Tool results can still contain category labels with counts, so treat the toggle as a partial control.
- **Files you drop into the assistant** (pictures, documents) are sent to your model provider so they can be described or summarised; the reply says so.
- **No generated code is executed.** Tools are deterministic, validated against real columns, bounded in cost, and free of `eval`, `exec` and SQL.
- **Link downloads:** https-only, size-capped, private / internal addresses refused, safe zip extraction.
- **Model files are pickles** (or `skops` if you set `NEXUSML_MODEL_FORMAT=skops`). Each has a SHA-256 sidecar verified before loading. Only load model files you created or trust.
- **Secrets** never enter state, prompts or reports.

---

## Testing and evaluation

```bash
python -m unittest discover -s tests
python -m nexusml.evaluation.harness --check     # deterministic benchmark with a stub LLM
```

- The suite contains roughly 440 tests and takes several minutes. UI tests run against a stand-in for Streamlit (`tests/fake_st.py`).
- The evaluation harness runs the whole pipeline on datasets with *known* answers (planted drivers, planted leaks, planted clusters, multi-table, text, image) and checks framing plumbing, cleaning, driver recovery, model quality against a plain scikit-learn baseline, bootstrap-interval honesty, and reproducibility (parallel and sequential runs give identical evidence). CI runs it on every push.
- With the stub LLM, claim faithfulness and framing quality are only meaningful with `--live`.
- See `docs/EVALUATION.md`, `docs/EVAL_RESULTS.md` and `benchmarks/`.

---

## Project structure

```
nexusml/
  agents/          crew, stages, planner, data engineer, critic, explainer, reporter, ...
  assistant/       agent loop, tools, workspace context, attachments, charts
  ui/              Streamlit app, pages, dock, chat, theme
  evaluation/      benchmark harness, datasets, metrics, stub LLM
  automl_*.py      goal-driven search, ensembles, agent, recipes
  graph.py         16-node graph (LangGraph, or a built-in offline engine)
  blackboard.py    live channel between the parallel agents
  sentinel.py      leakage / drift / conflict scans
  nlp.py, cv.py    text and vision pipelines
  multitable.py, linkfetch.py, ingest.py, pdfparse.py, media.py
  reporting.py, export.py, powerbi.py, tracking.py
  jobs.py, runstore.py, resume.py, lineage.py, workspace.py
docs/              architecture and evaluation notes
benchmarks/        real-data and NLP benchmarks
tests/             test suite and fixtures
app.py             entry point: streamlit run app.py
```

More detail: `docs/ARCHITECTURE.md`, `docs/EVALUATION.md`, `CHANGES.md`.

---

## Known limitations

- A language-model API key is required; analyses stop with a clear message if the model is unreachable (only the Director's decision points degrade to defaults).
- Background jobs run inside the server process: they survive navigating away, but not a server restart.
- A follow-up searches for a new model; it does not warm-start from the parent's models. Media analysis is recomputed in a follow-up.
- Image models use hand-crafted features or frozen ResNet embeddings (transfer learning, not fine-tuning).
- Correlation is not causation: drivers and root causes are presented as hypotheses to validate.
- The UI was verified with a test harness rather than visually in every browser, so layout may need a look on your setup.
- Planted benchmark data is easier than real data; a perfect score there is not a promise about yours.

---

## Stopping the app

**If you started it from a terminal** (`streamlit run app.py`):

1. Click the terminal window running Streamlit.
2. Press **Ctrl + C** (on macOS also **Ctrl + C**, not Cmd). Streamlit shuts down and the port is freed.

**If the terminal was closed and the app is still running**, find and stop the process on port 8501:

```bash
# macOS / Linux
lsof -i :8501            # note the PID
kill <PID>               # add -9 only if it does not stop

# Windows (PowerShell)
netstat -ano | findstr :8501
taskkill /PID <PID> /F
```

**If you started it with Docker:**

```bash
docker ps                          # find the container ID or name
docker stop <container-id>
# optional: remove it
docker rm <container-id>
```

Your datasets, analyses and reports live in `.agent_artifacts/` (or the mounted `/data` volume), so stopping the app does **not** delete them. A background analysis that is still running when the server stops is lost; failed, cancelled and "needs input" attempts are kept and can be retried.

**Using NexusML without Streamlit:** the command-line interface runs the same pipeline with no web server to stop:

```bash
python -m nexusml.cli data.csv "Your question" --auto-approve
```

---

## Team

Ahmed Fekry Mohamed Tamea · Nesrin Gamal Mahmoud Elsayed

Supervised by Eng. Mohamed Elmesawey

---

*NexusML: ask a question, get an answer you can check.*
