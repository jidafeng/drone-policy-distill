# drone-policy-distill

Distilling an active-perception RL drone navigation policy (`Active+Grid+n_t`, arXiv 2602.01266) into compact students, with zero-shot Microsoft AirSim evaluation and Differentiable Physics fine-tuning.

Reports: [AIRSIM_REPORT.md](AIRSIM_REPORT.md) (AirSim evaluation, limit analysis & DiffPhys extension), [RESULTS.md](RESULTS.md) (Stage 0 write-up), [MORNING_REPORT.md](MORNING_REPORT.md) (Stage 0 status), [EXPERIMENTS.md](EXPERIMENTS.md) (run log).

| path | what |
|---|---|
| `teacher/` | NTNU active-perception teacher re-implemented in plain PyTorch (`ntnu_teacher.py`), checked against sample-factory (`check_against_sf.py`) |
| `students/` | student model zoo (teacher-arch, grid MLP, no-grid DCE, DiffPhys-style CNN+GRU) |
| `distill/` | sim-agnostic DAgger (shadow-mode teacher), env interface, mock env, Aerial Gym adapter (untested) |
| `eval/` | episode-exact evaluation harness with Wilson CIs |
| `diffphys_finetune/` | differentiable-physics surrogate environment, FiLM camera-angle conditioning, and student fine-tuning (`train_diffphys.py`) |
| `airsim_ntnu/` | zero-shot AirSim (UE4) evaluation suite comparing NTNU teacher vs. distilled/fine-tuned students (see [airsim_ntnu/README.md](airsim_ntnu/README.md)) |
| `demo/` | AirSim demo of the trained DiffPhysDrone policies (see [demo/README.md](demo/README.md)) |
| `tests/` | `python -m pytest -q tests` (CPU, mock env) |
| `scripts/` | overnight launcher/queue/watchdog for DiffPhysDrone, plotting, cost table |
| `third_party/diffphysdrone_patches/` | patches on top of DiffPhysDrone `master@2719361` (`git am` them) |
| `third_party/eduardo_distill/` | distilled student model & observation helpers |
| `results/` | Stage 0 runs (`runs/`), AirSim metrics (`airsim/`, `airsim_ntnu/`), and diffphys eval summaries |
| `checkpoints/` | trained DiffPhysDrone, Eduardo distilled, and fine-tuned student weights + training histories |
| `figs/` | generated report and evaluation figures |

*Note: Large binary artifacts (`checkpoints/ntnu/ICRA_vae.pth`, `results/airsim_ntnu/clips/`, `demo/out/`, `airsim_ntnu/out/`, and rendered PDFs) are gitignored and kept archived in Google Drive.*
