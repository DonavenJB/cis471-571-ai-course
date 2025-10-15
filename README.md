# CIS 471/571 — Introduction to Artificial Intelligence

This repository tracks my work for CIS 471/571: Introduction to Artificial Intelligence (University of Oregon). I’m using it to document what I learn, show how I think, and keep deliverables organized and reproducible.

---

## Focus

- **Search & Problem Solving** — uninformed/informed search, heuristics, CSPs  
- **Adversarial Reasoning** — minimax, expectimax, utilities  
- **Sequential Decision Making** — MDPs, value/policy iteration  
- **Reinforcement Learning** — model-free methods (e.g., Q-learning), exploration  
- **Uncertainty & Inference** — probability, Bayes nets, sampling, HMMs, particle filters  

**Text:** *Artificial Intelligence: A Modern Approach* (Russell & Norvig, 3e)  
**Class:** CHI 128 — Wed/Fri 4:00–5:20 pm

---

## Projects

Each project folder includes a short report.

- **Project 1 – Search** — problem formulations, heuristics, performance comparisons  
- **Project 2 – Multi-Agent Search** — minimax/expectimax, evaluation design, depth trade-offs  
- **Project 3 – Reinforcement Learning** — policy learning under uncertainty, exploration strategies

---

## Homework

- **HW1:** Search  
- **HW2:** CSPs & Games  
- **HW3:** MDPs & RL  
- **HW4:** Bayes Nets

---

## How I Work

- **Reproducibility:** isolated Python env, pinned deps, clean data/figures separation  
- **Evidence over vibes:** small experiments & metrics before conclusions  
- **Clarity:** highlight assumptions, design decisions, and limitations

---

## Environment

- **Python:** 3.10+ (I’m using 3.13)  
- **Stack:** `numpy`, `scipy`, `matplotlib`, `jupyter`

### Quick Start

```bash
# clone and enter the repo
# git clone https://github.com/DonavenJB/cis471-571-ai-course.git
# cd cis471-571-ai-course-starter

# after activating your environment (see below)
pip install -r env/requirements.txt
```

---

## Setup — Windows (PowerShell)

I keep the venv **outside the repo** so tools find it reliably and paths stay stable.

```powershell
# 1) Create a neutral folder for virtual envs (safe to re-run)
mkdir C:\pyenvs -ErrorAction SilentlyContinue

# 2) Create the venv (adjust the Python path if needed)
& "C:\Python313\python.exe" -m venv C:\pyenvs\cis471 --upgrade-deps

# 3) Activate it (PowerShell)
& C:\pyenvs\cis471\Scripts\Activate.ps1
# (CMD also works: C:\pyenvs\cis471\Scripts\activate.bat)

# 4) Sanity checks — these should point to the venv
where.exe python
python -c "import sys; print(sys.executable)"
python -m pip -V

# 5) Install deps
python -m pip install -r .\env\requirements.txt

# (optional) 6) Jupyter kernel for notebooks
python -m ipykernel install --user --name cis471 --display-name "Python (cis471 venv)"
```

> If PowerShell blocks activation:  
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

### VS Code workspace settings

Create `.vscode/settings.json` **in this repo**:

```json
{
  "python.defaultInterpreterPath": "C:\\pyenvs\\cis471\\Scripts\\python.exe",
  "python.terminal.activateEnvironment": true,
  "python.analysis.typeCheckingMode": "basic",
  "editor.formatOnSave": true,
  "files.exclude": {
    "**/__pycache__": true,
    "**/.ipynb_checkpoints": true
  }
}
```

Now **Reload Window** in VS Code and open a **new terminal**.  
If the `(cis471)` prompt doesn’t appear, run:

```powershell
& C:\pyenvs\cis471\Scripts\Activate.ps1
```

For notebooks, select kernel **Python (cis471 venv)**.

---

## Setup — macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r env/requirements.txt

# optional: Jupyter kernel
python -m ipykernel install --user --name cis471 --display-name "Python (cis471 venv)"
```

In VS Code: **Command Palette → Python: Select Interpreter** → choose `.venv/bin/python` (or pick the `cis471` Jupyter kernel in notebooks).

---

## Jupyter

```bash
jupyter lab
```
Select kernel **Python (cis471 venv)**.

---

## Troubleshooting

**Am I in the right env?**
```powershell
where.exe python
python -c "import sys; print(sys.executable)"
python -m pip -V
```
Expect paths under `C:\pyenvs\cis471\...`.

**PowerShell execution policy error**
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```
Re-run activation:
```powershell
& C:\pyenvs\cis471\Scripts\Activate.ps1
```

**VS Code not using the venv**
- Check `.vscode/settings.json` → `python.defaultInterpreterPath`
- Command Palette → **Python: Select Interpreter** → pick `C:\pyenvs\cis471\Scripts\python.exe`
- For notebooks, pick kernel **Python (cis471 venv)**

**Pip installing to the wrong place**
```powershell
python -m pip install -r .\env\requirements.txt
```
(Using `python -m pip` ensures you install into the *active* interpreter.)

**Interpreter path in workspace**
- If I ever move the venv, I’ll update `.vscode/settings.json` accordingly.

---

## Repository Layout

```
projects/
  project1-search/
  project2-multi-agent-search/
  project3-reinforcement-learning/
homework/
  hw1-search/
  hw2-csps-and-games/
  hw3-mdps-and-rl/
  hw4-bayes-nets/
notes/
  lectures/   # personal lecture notes
  readings/   # citations, paper notes
docs/
  syllabus/   # course info, schedule, grading
  figures/    # generated plots/diagrams
templates/    # report/readme templates
env/          # requirements.txt
```

---

## Notes to Myself

- The `(cis471)` prompt is my quick check that I’m in the right environment.  
- If imports differ between the terminal and VS Code, re-select the interpreter or the Jupyter kernel.  
- Keep data/figures separate from code; use seeds/configs for reproducibility.  
- Small experiments > big guesses. Log results and compare before drawing conclusions.
