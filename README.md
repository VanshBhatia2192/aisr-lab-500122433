# AISR Laboratory — CSAI4014 Algorithms for Intelligent Systems and Robotics

| | |
|---|---|
| Name | Vansh Bhatia |
| SAP ID | 500122433 |
| Roll No. | R2142230235 |
| Batch | A (B.Tech CSE AI & ML B1) |
| Course teacher | Dr. Resham Raj Shivwanshi |
| Semester | VII, Autumn 2026–27 |

## Layout

| Folder | Experiment | Contents |
|---|---|---|
| `exp01-signals/` | 1. Time and frequency domain, pendulum | `exp01.ipynb`, `figs/` |
| `exp02-queens/` | 2. Eight queens | `exp02.ipynb`, `figs/` |
| `exp03-search/` | 3. BFS and DFS | `exp03.ipynb`, `figs/` |
| `exp04-hillclimb/` | 4. Hill climbing | `exp04.ipynb`, `figs/` |
| `exp05-rl/` | 5. Q-learning | `exp05.ipynb`, `figs/` |
| `exp06-neural/` | 6. Neural network (XOR) | `exp06.ipynb`, `figs/` |
| `exp07-webots/` | 7. Webots swarm and lidar navigation | changed/added scripts, `runs/*.csv`, `sweep/`, `figs/`, `NOTES.md` |
| `exp08-xembody/` | 8. Cross-embodiment transfer (PyBullet) | `results/*.csv`, `exercises/`, `figs/`, `NOTES.md` |

Every notebook runs top to bottom on a fresh kernel (Python 3.10+, NumPy, SciPy, Matplotlib; also runs on Google Colab):

```bash
pip install numpy scipy matplotlib jupyterlab
jupyter lab
```

## Sources

- CSAI4014 Laboratory Manual, Experiments 1–6 (Dr. R. R. Shivwanshi)
- webots-robotics-sim — https://github.com/reshamrajs/webots-robotics-sim (Experiment 7)
- AISR-Cross-Embodiment-PyBullet (Experiment 8)
- A. V. Oppenheim, R. W. Schafer, *Discrete-Time Signal Processing*; S. Russell, P. Norvig, *Artificial Intelligence: A Modern Approach*; R. S. Sutton, A. G. Barto, *Reinforcement Learning: An Introduction*; I. Goodfellow et al., *Deep Learning*
- Webots, PyBullet, NumPy, SciPy, Matplotlib documentation

## AI tools

- Claude (Anthropic), via Claude Code: helped with report formatting, Webots installation, PyBullet setup and Experiment 8.
