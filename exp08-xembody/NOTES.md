# Experiment 8 — notes

Base project: AISR-Cross-Embodiment-PyBullet (not copied here).

## Main run (Parts 0–5) — Google Colab
```
!pip install pybullet scikit-learn pillow
!python experiments/00_check_setup.py      # SETUP OK
!python run_all.py --quick
```
Outputs: `results/*.csv` and `figs/` (workspace, joint/task-space paths, learn-once, multi-embodiment, side-by-side GIF).

## Exercises — local (macOS 27.3, Apple M1, Python 3.11, PyBullet built with `CFLAGS="-Dfdopen=fdopen"`)
```bash
python experiments/04_learn_once_deploy_many.py --source xarm6 --demos 60 --episodes 20   # E1
python experiments/04_learn_once_deploy_many.py --demos 10 --episodes 20                  # E2 (also 20, 40)
```
Outputs in `exercises/` (CSV, plot and console log of each run).
