# IBM Z Datathon 2026 — Federated Learning prep

Goal: build a privacy-preserving federated learning demo (Flower + PyTorch, later Opacus DP and SecAgg+) for the "AI Secured: Innovation Without Exposure" track.

## Use the knowledge graph first
`graphify-out/` holds a knowledge graph of this folder. Before grepping or reading files, consult
`graphify-out/GRAPH_REPORT.md`, then use `graphify explain "<node>"` / `graphify path "A" "B"`.
After changing code run `graphify update .`; after changing docs/notes run `/graphify --update`.

## Layout
- `IBM HACKATHON LEARNING.txt` — learning progress summary (theory done; next is implementation).
- `step1_flower_fedavg.py` — Step 1: FedAvg, 3 non-IID simulated hospitals. Run with `.venv\Scripts\python.exe`.
- `docs/BUILDATHON_PLAYBOOK.md` — event playbook for 17-18 Oct: solo 24-hour plan, results to quote (with sources), gotchas by area, LinuxONE day-0 summary, pitch/judging, working with Claude. Update it when a new lesson lands.
- `artifacts/` — local copies of the three claude.ai artifacts (each `index.html`): Z Datathon Playbook, Corporate AI Circuit, Federated Learning Toolkit.
- `.venv/` — Python 3.14 venv (torch, flwr, ray, scikit-learn, pandas). Ignored by graphify via `.graphifyignore`.

## Teaching preference
Teach like a mentor: intuition -> simple example -> technical detail -> quiz -> implementation. Explain code in small pieces; don't dump big codebases. Don't re-teach completed theory (FedAvg, non-IID, FedProx, DP, SecAgg).

## Steps (event finished, 17-18 Oct 2026)
Before you change or run a step, read its entry in `docs/STEP_NOTES.md`: env variables, hooks, findings and limits.
- Step 2 `step2_heart_fedavg_fedprox.py`, step 3 `step3_heart_dp.py` (DP), step 4 `step4_heart_secagg.py` (SecAgg+), step 7 `step7_heart_attacks.py` (attacks). Each `run_step*_sweep.sh` writes to `results/`.
- Step 5 `dashboard/`: `.venv\Scripts\python.exe -m dashboard.server`, then open http://127.0.0.1:8000.
- Step 6 `step6_heart_deploy.py` and step 8 `step8_heart_deploy_attacks.py`: Flower deployment. Native: `.venv\Scripts\python.exe run_step6_local.py rounds=3 secagg=1 noise=1.0`. Docker: `docker compose -f deploy/docker-compose.yml up --build`.
- `data/heart_disease/` is not in git; the download link is in the step notes.
- Tests: `test_step*.py`, `test_dashboard.py`, `dashboard/test_sweeps.py`. The step 6, 7 and 8 tests take about 12-15 minutes each.
