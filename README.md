# Supply Chain Disruption Management — OpenEnv v2.0

> **Trained policy files for the Supply Chain Disruption Management multi-agent RL environment.**

[![OpenEnv Compliant](https://img.shields.io/badge/OpenEnv-v2.0-green)](https://huggingface.co/openenv)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository contains pre-trained REINFORCE policy checkpoints (`.npz` + `.json`) for the **Supply Chain Disruption Management** OpenEnv v2.0 environment.

---

## 📦 Contents

| File | Description |
|------|-------------|
| `policy_task_medium.json` | Trained policy weights (JSON export) for medium-difficulty task |
| `policy_task_medium_best.npz` | Best-performing checkpoint (NumPy compressed) for medium-difficulty task |
| `LICENSE` | MIT license |

> **Note:** the repository previously carried two orphaned git submodule references — `Supply-Chain-Disruption-Management_OpenEnv` and `openenv-upgraded` — recorded in the initial commit but never backed by a `.gitmodules` file. Neither target is resolvable today (the former points to a commit not present on GitHub; the latter to `openenv-project`'s initial commit). Both were removed as stray artifacts; this repo is a self-contained policy-file release.

## 🚀 Related Repo

The **full environment**, multi-agent system, training code, and evaluation dashboard live in the main repository:

👉 **[openenv-project](https://github.com/Santhosh595/openenv-project)**

That repo includes:
- Multi-agent system (ProducerAgent, WarehouseAgent, LogisticsAgent)
- 8-action decision space with cost/delay trade-offs
- 6-type disruption engine
- REINFORCE training with reward decomposition
- FastAPI server + HF Spaces deployment

## 🧠 Model Specs

- **Algorithm:** REINFORCE (vanilla policy gradient)
- **Policy:** Linear softmax, 10 features × 8 actions
- **Training Runtime:** < 5 minutes on Colab free tier
- **Reward:** +5.1 ± 0.7 (vs +3.8 heuristic, −4.2 random)
- **On-time Rate:** ~82%

## 📄 License

MIT
