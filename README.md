# Loan Default Prediction Model

**Domain:** AI & Machine Learning | **Difficulty:** Intermediate

Build **Loan Default Prediction Model** to apply feature engineering and compare multiple classification models to predict loan default.

---

## Project Overview

Lending risk analysts need to identify borrowers who may fail to repay their loans. Build a machine learning project that applies feature engineering and compares at least three distinct classification models on the same test set to predict loan default.

For the full specification, requirements, and allowed technology stacks, see **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

---

## Repository Structure

```text
├── notebooks/                 # Workspace for notebooks deliverables
├── src/                       # Workspace for src deliverables
├── data/                      # Workspace for data deliverables
├── models/                    # Workspace for models deliverables
├── reports/                   # Workspace for reports deliverables
├── DATA.md                    # Dataset source, licence, row count & column count
├── .github/workflows/         # Automated pre-flight deliverable & secret checks
├── REQUIREMENTS.md            # Mandatory functional & technical requirements
├── SUBMISSION.md              # Deliverables checklist, documentation & reflection template
├── setup.md                   # Tag @setup.md in your AI coding tool to load project context
├── AGENTS.md / CLAUDE.md      # Guided assistant rules & readiness check instructions
└── .gitignore                 # Excludes dependencies, local secrets, and build artifacts
```

---

## Step-by-Step Implementation Guide

### 1. Fork and Clone the Repository
Create your own **public** copy of this repository on GitHub, then clone it to your machine:

```bash
git clone <your-forked-repo-url>
cd <your-repo-folder>
```

### 2. Open in Your Development Environment
Open the cloned project folder in your preferred editor or terminal:
- **VS Code / Antigravity / Cursor:** `code .` (or open the folder via **File > Open Folder**)
- **Claude Code:** Navigate to the project root in your terminal and run `claude`

### 3. Review Project Requirements & Prerequisites
Read **[REQUIREMENTS.md](./REQUIREMENTS.md)** carefully and ensure your local runtime tools (matching your chosen stack) are installed before starting.

### 4. Initialize the Guided Engineering Assistant
No manual agent setup is required. Open your AI coding chat (Antigravity, VS Code Copilot, Claude Code, or Cursor), tag **`@setup.md`** (or `#file:setup.md`), and send:

> *"Let's start building this project."*

The assistant will load the project context, ask whether you want Python (scikit-learn + Jupyter) or R (Tidymodels/Caret) from [REQUIREMENTS.md](./REQUIREMENTS.md), and guide you step-by-step without dumping complete solutions.

### 5. Build by Milestones
1. **Dataset Selection & `DATA.md`:** Place your anonymized loan default dataset (2,000+ rows, 8+ features, no PII) in `data/` and fill in `DATA.md`.
2. **Feature Engineering:** Design and implement derived/transformed features in `src/` or `notebooks/` without data leakage.
3. **Multi-Model Training:** Train at least 3 distinct classifiers (e.g., Logistic Regression, Random Forest, Gradient Boosting) on the same train/test split.
4. **Comparison & Selection Report:** Commit the side-by-side metrics table and written model selection rationale in `reports/`.
5. **Documentation & Reflection:** Complete **Part 1 (Student Documentation)** and **Part 2 (Project Reflection)** in [SUBMISSION.md](./SUBMISSION.md). *(Part 2 must be written in your own words.)*

### 6. Run Pre-Submission Checks & Submit
1. Ask your coding assistant to **"check readiness"** or **"run pre-flight check"** to generate `SUBMISSION_CHECKLIST.md` with file-level verification.
2. Verify that `.env`, `.venv/`, `__pycache__/`, and `.ipynb_checkpoints/` (ensure your dataset or download script, `DATA.md`, notebooks, and reports ARE committed) are not staged for commit.
3. Commit and push your work to your **public** GitHub repository:
   ```bash
   git add .
   git commit -m "Complete Loan Default Prediction Model"
   git push origin main
   ```
4. Submit your public GitHub repository URL on the YAXORA platform.
