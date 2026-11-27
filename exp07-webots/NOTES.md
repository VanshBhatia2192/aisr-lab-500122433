# Experiment 7 — notes

Base project: https://github.com/reshamrajs/webots-robotics-sim (not copied here). Simulator: Webots R2025b nightly (26 Nov 2026) on macOS 27.3, Apple M1 — R2025a fails to start on macOS 27 ("failed to open TCP server", cyberbotics/webots #6976). Webots → Preferences → Python command set to `/opt/homebrew/bin/python3.14`.

## Files here (copy into the base project to rerun)
- `tools/sweep.py` — added: runs each setting N times via `tools/run_experiment.py` and writes `analysis/sweep/*.csv`
- `analysis/plot_sweep.py` — added: bar charts of the sweep
- `analysis/plot_trajectories.py` — changed: axis labels `x (m)`, `y (m)`
- `runs/` — trajectory CSV of every run; `sweep/` — summaries and logs; `figs/` — plots and screenshot

## Commands run (from the base project folder)
```bash
python3 tools/run_experiment.py swarm --seconds 120
python3 tools/run_experiment.py pioneer --seconds 180
python3 tools/sweep.py --reps 3                      # 16 settings x 3 runs -> sweep/summary.csv
python3 tools/sweep.py --world swarm --settings cruise=0.2 cruise=0.4 cruise=0.6 cruise=0.8 cruise=1.0 --out ex1_cruise.csv   # Exercise 1
python3 analysis/plot_sweep.py
python3 analysis/plot_trajectories.py analysis/runs/sweep_swarm_default_r1.csv
python3 analysis/plot_trajectories.py analysis/runs/sweep_pioneer_default_r1.csv
```
Exercises done: 1 (speed vs safety) and 8 (sim-to-real parameter mapping, written in the report).
