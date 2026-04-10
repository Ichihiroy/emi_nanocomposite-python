# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projects

This repository contains two independent Python projects:

- `emi_nanocomposite_project/` — EMI shielding simulation (physics + ML + Streamlit UI)
- `stress_test_project/` — Hardware stress tester (CPU / RAM / Disk)

---

## Run Commands

### EMI Nanocomposite Project

```bash
cd emi_nanocomposite_project

# Install dependencies (once)
pip install -r requirements.txt --break-system-packages   # Pop!_OS / Ubuntu 23+ / Debian 12+

# CLI simulation — runs all 6 modules sequentially (~60 s), saves plots to outputs/figures/
python3 main.py

# Web UI — opens at http://localhost:8501
streamlit run app.py
```

### Stress Tester

```bash
cd stress_test_project

# Install dependencies (once)
pip install -r stress_requirements.txt --break-system-packages

# Run the menu-driven tool
python3 stress_tester.py
```

**Note:** `--break-system-packages` is required on Pop!_OS, Ubuntu 23+, and Debian 12+ due to PEP 668 (externally-managed-environment restriction).

---

## EMI Nanocomposite Project Architecture

### `config.py` — single source of truth

All material properties (`MATERIALS`), frequency bands (`FREQUENCY_BANDS`), multilayer stack definitions (`STACK_CONFIGS`), and percolation parameters (`PERCOLATION_PARAMS`) live here. Add or change materials only in this file; all modules import from it.

### Module pipeline (executed in order by `main.py`)

| Module | Key detail |
|--------|------------|
| `shielding_theory.py` | Schelkunoff SE model. SE is physically correct (can exceed 300 dB for thick conductive composites) but capped at 100 dB in display and ML dataset for readability. |
| `effective_medium.py` | Maxwell-Garnett (dilute regime) and Bruggeman (near percolation). Complex permittivity: `EPS_0*(eps_r - j*sigma/(omega*EPS_0))`. |
| `percolation.py` | Power law: `sigma = sigma_0*(phi - phi_c)^t`. Always use `np.maximum(phi - phi_c, 0.0)` before exponentiation — non-integer `t` causes RuntimeWarning on negative base. |
| `multilayer_tmm.py` | Builds 2×2 transfer matrices per layer, multiplies them, extracts transmission via `t = 2/(M11 + M12/eta0 + eta0*M21 + M22)`. `resolve_layer()` handles both `material` shorthand (looks up `config.py`) and explicit `sigma/mu_r/eps_r` keys. |
| `ml_predictor.py` | Generates 500-sample physics-based synthetic dataset saved to `data/literature_dataset.csv`. CV-weighted ensemble of RF + GBM + SVR. SVR requires `StandardScaler`. |
| `optimizer.py` | DE minimises areal density subject to SE constraint. Pareto front uses a phi×thickness grid sweep with `_sigma_from_phi()` linking phi→sigma via the percolation model — sigma alone cannot vary areal density, so it must be derived from phi for a meaningful Pareto front. |
| `visualizer.py` | `matplotlib.use("Agg")` at module top (non-interactive, required for both CLI and Streamlit). Every function saves a PNG to `outputs/figures/` at 300 dpi and returns the figure object for `st.pyplot()`. |

### `app.py` (Streamlit UI)

- 7 tabs via `st.tabs()`
- Tabs 5 (ML Predictor) and 6 (Optimizer) use `@st.cache_data` — these are expensive and must not re-run on every widget interaction
- Always call `plt.close("all")` after every `st.pyplot(fig)` to prevent memory accumulation

---

## Stress Tester Architecture

Single file: `stress_test_project/stress_tester.py`

**Hard constraints — do not remove:**

- `if __name__ == '__main__': multiprocessing.freeze_support(); main_menu()` is mandatory. Windows spawns new processes by re-importing the module, so the menu must not run on import.
- CPU workers set `OMP_NUM_THREADS=1`, `OPENBLAS_NUM_THREADS=1`, `MKL_NUM_THREADS=1` in their environment before importing numpy. This prevents BLAS from spawning additional threads inside each worker process (which would cause contention and misleading results).

**Design notes:**

- Disk test pre-generates one 1 MB `os.urandom()` chunk and reuses it for all writes (isolates disk speed from RNG speed); temp file deletion is wrapped in `try/finally` so it is always cleaned up even on Ctrl+C.
- RAM test automatically reduces the allocation target if the request exceeds 80% of available RAM, with a printed warning.

---

## Context

Both projects are sold to university students. Code carries educational inline comments explaining the physics/maths. Each project has two docs: an English `README.md` and an Azerbaijani beginner tutorial `BASLAMA_REHBERI.md`.
