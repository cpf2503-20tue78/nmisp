# IMPROVEMENTS.md

Learner-perspective review of `nmisp` (Numerical Methods in SciPy).

**Reviewer stance:** an engineer-in-training — comfortable with Python basics, has seen calculus and linear algebra in lectures, now using this repo to learn numerical methods hands-on. Trying to read in order, run the cells, and get unstuck without help.

**Coverage so far:** 2 of 72 notebooks deep-read.

- `00_introduction/00_introduction.ipynb`
- `50_ode/10_Forward_Euler.ipynb`

This is a seed file. Expand by adding sections for each topic folder as more notebooks get reviewed. Each item carries a priority hint: **H** = blocks learner / breaks runs, **M** = harms learning, **L** = polish.

---

## Repo-wide observations

### R1. `pylab` is deprecated and likely to break fresh installs (H)

Both notebooks I read open with `import pylab as py`. Matplotlib removed `pylab` from its public API in version 3.0 (Sept 2018). Distributions varies, but a learner doing a fresh `pip install matplotlib` in 2026 may hit `ModuleNotFoundError`. Even where it still resolves, `pylab` mixes numpy + matplotlib.pyplot into one namespace, hiding origins.

**What to do:**
- Replace `import pylab as py` with `import numpy as np` + `import matplotlib.pyplot as plt`.
- Replace all `py.<func>` call sites accordingly (`py.linspace` → `np.linspace`, `py.plot` → `plt.plot`, `py.deg2rad` → `np.deg2rad`).
- Likely a repo-wide migration. First check scope: `grep -l 'pylab' $(find . -name "*.ipynb")`.
- One-shot script possible: `pylab` → `plt`/`np` is a syntactic substitution if the namespace mapping is consistent.

This is the single largest learner-blocker. Surfacing it as item #1 because installation friction kills learners faster than any pedagogical gap.

### R2. No prerequisites stated (M)

README has a beautiful course-dependency flowchart but no entry checklist: *do I need calculus, linear algebra, basic Python, all three?* A learner choosing whether to commit to this resource needs that signal up-front.

**What to do:** Add a "Before you start" section to README listing assumed knowledge (one line each: "comfortable with derivatives", "have seen matrix multiplication", "can read a Python `for` loop"). Doesn't need to be long.

### R3. No verification path for exercises (M)

Both notebooks end with "도전 과제 / Try this" exercises (7 in intro, 4 in Forward Euler). Self-paced learners have no way to know if their answer is right. Even "expected output looks like this" with a screenshot, or a hidden cell with a sample solution, would close the loop.

**What to do for v1:** Add an "expected output" image / description below each Try-this. **For v2:** consider a `solutions/` directory or a hidden-by-default solution cell using nbgrader-style patterns. This grew out of seeing 11 unverified exercises in the two notebooks I read; it'll likely repeat across the other 70.

### R4. Bilingual format works for KR/EN students; consider toggle for others (L)

Every markdown cell duplicates KR-then-EN. Strong for KR/EN bilingual students who skim KR for first-pass and re-read EN for terminology. For pure-English learners (or pure-Korean), it doubles the visual noise. The current state is the best compromise without tooling.

**What to do (low priority):** In a future revision, evaluate side-by-side two-column layout (Markdown table syntax) or a `<details>` toggle. Don't break the current pattern without a concrete student-feedback signal — it serves its primary audience well.

### R5. Course flowchart not surfaced inside notebooks (L)

README has the dependency DAG but no notebook references "you're at node 50 (ODE), prerequisite 00". A breadcrumb in each notebook header — "Prerequisites: `00_introduction`, `40_linear_algebra_1`. Next: `15_optimization` or `30_num_int`." — would help learners self-orient in a 72-notebook collection.

**What to do:** Add a one-line breadcrumb just below the title cell of each notebook. Auto-generatable from the README flowchart.

---

## `00_introduction/00_introduction.ipynb`

### I1. `pylab` (H)

See R1.

### I2. Topic flow is choppy (M)

Sequence: "why computers" → "Python history" → "Anaconda" → "let's plot sine." The leap from motivation ("solve engineering problems") to the first concrete cell ("plot sin(θ)") has no bridge. As a learner I'd ask: *am I learning Python, plotting, or numerical methods?*

**What to do:** Add a one-paragraph bridge before the first code cell explaining: "This first notebook is environment verification + a tour. We're not yet doing numerical methods — we're checking that your matplotlib + numpy can plot something familiar." Sets correct expectations.

### I3. `len(dir(py))` cell has no narrative (L)

Cell shows the count of `pylab` members. A learner thinks "uh, why?" The next markdown cell is just KR/EN prose about *family of members*, but it doesn't tie back to numerical methods.

**What to do:** Either delete the cell (it doesn't earn its place) or wrap it: "SciPy stack is large. Here's a quick way to see how many functions a library exposes. We won't use most of them in this course."

### I4. 7 unverified exercises (M)

See R3.

### I5. Final cell is empty (L)

`<cell id="cell-57"></cell id="cell-57">` is empty. Either delete or fill with a "Next: open `10_floating_point.ipynb`" pointer.

---

## `50_ode/10_Forward_Euler.ipynb`

### F1. `pylab` AND `numpy` both imported (M)

The notebook opens `import pylab as py` AND `import numpy as np`. Then uses both inconsistently: `py.linspace(0, 10)` in one cell, `np.arange(0, 1 + delta_t*0.5, delta_t)` in another. As a learner I'd ask: *are these the same? when do I pick which?*

**What to do:** Pick one and use it throughout. After R1 lands (pylab → np/plt), this resolves automatically.

### F2. `euler()` function defined twice (M)

Cell 50 defines `euler()` with rich KR/EN docstring. Cell 110 redefines `euler()` with a typing-aliases hierarchy (`Scalar = Union[float, int]`, `Time = Scalar`, etc.). The notebook's section heading "예상 자료형 / Type hints" frames the second one as a typing demo, but the body is a full redefinition that *replaces* the first.

This confused me as a learner. Two questions: *which definition is canonical?* and *if it's a type-hint demo, why redefine the function instead of decorating the existing one?*

**What to do:** Either:
- Move the second `euler()` to a separate "Adding type hints" sub-notebook so it's not silently shadowing the original, or
- Add a sentence: "The function below is the same as `euler()` above, just annotated. It's the version we'll use going forward."

Lean toward the second — it's smaller surgery and keeps the type-hints exposition where ODE context is fresh.

### F3. Old-style typing imports (L)

Cell 110 uses `from typing import Union, List, Tuple, Callable`. As of Python 3.9 you can write `list[int]`, `tuple[float, ...]`. Python 3.10 added `X | Y` for `Union[X, Y]`. The notebook teaches the older style as if it's current.

**What to do:** Update to modern syntax where the target Python version supports it. Check `tests/environment.2023.09.yml` to see what Python is assumed. If 3.9+, switch to `list[Time]` etc. If 3.10+, switch to `float | int`. Keep one mention of `Union`/`List` for awareness — but lead with the modern form.

### F4. Stability concept absent (M)

The whole notebook progressively shows that smaller `Δt` reduces error. Strong pedagogy. **But** it never plants the seed for *stability* — the fact that for stiff ODEs, a too-large `Δt` doesn't just make the answer inaccurate, it makes it qualitatively wrong (oscillating, diverging). Learners moving on to RK4 and implicit methods later need this concept already half-formed.

**What to do:** Add one exercise: "Try `delta_t = 4.0` for the equation `2 dx/dt + x = 0` with `x(0) = 4.5`. The exact solution decays to 0; what does Forward Euler do? Why?" Even one cell with the result inline would do it. The seed grows naturally when implicit methods come up.

### F5. `np.arange(0, 1 + delta_t*0.5, delta_t)` idiom uncommented (M)

Used throughout the notebook. The `+ delta_t*0.5` is a workaround for `np.arange`'s floating-point endpoint behavior: without it, the upper bound sometimes gets included and sometimes doesn't depending on rounding. Learners will copy the idiom blindly.

**What to do:** First place this idiom appears, add a callout: "We add `delta_t*0.5` to the endpoint so floating-point rounding doesn't drop the last point. `np.linspace(start, end, num)` avoids this issue if you know the count." This is a real numerical-methods teaching moment (FP arithmetic) that the notebook glances past.

### F6. Closure section drifts off-topic (L)

The "Nested function and Closure" section starts at cell 111 and runs to the end. Conceptually it's relevant — closures are a clean way to parameterize ODE slope functions — but a learner expecting *more numerical methods* finds *Python language deep-dive*.

**What to do:** Either:
- Move closures to a Python-review notebook (one already exists: `00_introduction/30_python_review_2.ipynb`), or
- Keep here but add a section banner: "The next section is a Python language detour useful for parameterizing slope functions. Skip if you already know closures."

### F7. `os.system("printf '\a'")` final bell (L)

Won't work in JupyterLab, often won't work in Colab. Quirky but harmless.

**What to do:** Replace with a markdown "End of notebook" cell, or a `IPython.display.Audio()` if a sound is genuinely wanted. No big deal.

### F8. `ode_plot` is a black box (L)

`import ode_plot; ode_plot.ode_slope_1state(...)` produces beautiful direction-field plots, but a curious learner who wants to understand *how* the plot is made can't see it without leaving the notebook to read `ode_plot.py`.

**What to do:** First-time `ode_plot` usage gets a footnote: "We use a helper module `ode_plot.py` to keep this notebook focused on ODE concepts, not matplotlib boilerplate. See [link to `ode_plot.py`] if you want to see how the direction field is actually drawn." One-line mitigation, no surgery.

---

## Cross-reference to other initiatives

- **claude-group #5** (nmisp scheduled-agent loop) — proposes a daily villa-side agent that pulls from `IMPROVEMENTS.md` and ships small commits. This file is the seed for that queue. R1 (`pylab` migration) is a multi-notebook task that doesn't fit "one small daily commit" — it's a single coordinated PR. Items I2/I3, F2/F4/F5 are agent-sized.
- **Reviewer pool:** I covered 2 of 72 notebooks. Topics not yet reviewed: 10 root_finding, 15 optimization, 20 probability, 28 interpolation, 30 num_int, 35 sympy, 40 linear_algebra_1, 60 linear_algebra_2, plus the rest of 50_ode. Adding a learner-perspective review of one notebook from each topic would give better coverage of repo-wide vs notebook-specific findings.

## Suggested sequencing

1. **First:** R1 — `pylab` migration. Single-PR repo-wide. Unblocks future learners. Don't start daily-agent work until this lands; the agent will trip over it.
2. **Then:** R2 + R5 — README prerequisites + per-notebook breadcrumbs. Cheap, discoverability win.
3. **Then:** notebook-specific items as candidate daily-agent commits, ordered by impact (F4 stability seed, F2 double-`euler` clarification, F5 arange idiom callout, ...).
4. **Continuous:** as more notebooks get reviewed, append sections here. Aim for one notebook per topic folder before declaring "review pass complete."
