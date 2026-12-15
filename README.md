# EmbodiedMind

[![EmbodiedMind banner showing the B11P and B11R routes on a matched GoToShift relocation episode](docs/assets/readme-banner.png)](docs/visualizations.md#relocation-trajectory)

**Memory, World Representations and Adaptive Intelligence**

EmbodiedMind is an independent research project on how autonomous agents maintain and revise internal representations when they can observe only part of an environment. An agent may remember where it saw a key. If the key moves out of sight, the agent must decide when to trust that memory, when to check it and how to respond when new evidence contradicts it.

[Results](#results) · [Method](#architecture) · [Visualizations](docs/visualizations.md) · [Experiment viewer](#experiment-viewer) · [Reproducibility](#reproducibility) · [Research proposal](RESEARCH_PROPOSAL.md)

## Research questions

- When does structured memory improve success or action efficiency over a bounded observation history?
- When a target moves, does explicit belief revision prevent the controller from following a route based on outdated observations?
- Does adaptive verification change what the agent observes and how it acts?
- When does a frozen language model improve decisions beyond those of a shared deterministic executor?

## Results

The completed studies comprise **3,600 valid episodes**. The original frozen B0–B3 study contributed **240 static** and **270 dynamic** held-out episodes. The fresh-seed B11 follow-up contributed **3,090** episodes, with 10 matched seeds per broad benchmark case and 30 per mechanism case. Development and pilot episodes informed the design and are outside this total.

### B11 follow-up

| Comparison | Result |
| --- | --- |
| **Revision under hidden relocation** | With fixed verification, B11R solved **23/30** GoToShift missions and passive B11P solved **8/30**. The paired difference was **+50 percentage points** (95% bootstrap interval [33.3, 66.7]). Logged stale route commitments after the agent re-observed the old location without the target fell from **543 to 0**. |
| **Text-history baseline** | B11T solved **30/30** of those same relocation missions. On the stock GoToObj Maze roster, B11T, B11P and B11R each solved **13/30**. |
| **Observation dropout** | B11P and B11R each solved **30/30**, and B11T solved **24/30**. The B11P–B11T difference was **+20 points** (95% interval [6.7, 36.7]). This compares the full memory interface, including how the executor receives target facts. |
| **Adaptive vs. fixed verification** | Changing the verification rule left the executed actions identical in **150/150 revising pairs** and **90/90 passive GoToShift pairs**. In dropout, the adaptive rule increased logged verification actions. |
| **Model-backed vs. controller-only** | B11 and B11C executed identical action sequences in **150/150 matched pairs** and each solved **125/150** missions. B11C used the same executor with a fixed explore proposal and made zero model calls. |
| **Broad benchmark** | B11 and B10 each solved **115/140** missions at the 48-action cap. B11 used **2.4% fewer total tokens**. In the separate MultiRoom comparison, both went from **6/10** at 48 actions to **10/10** at 80 on the same layouts. |

The relocation contrast compares revising and passive memory through the same structured interface and executor. The text arm's performance shows how much that conclusion depends on the comparator. The controller-only result limits what can be attributed to model reasoning in these five mechanism cases.

[B11 protocol](experiments/manifests/b11-protocol.md) · [Combined report](outputs/b11-combined-20261116-181345/report/report.md) · [Paired estimates](outputs/b11-combined-20261116-181345/report/comparisons.csv)

### Original B0–B3 study

| Registered comparison | Result |
| --- | --- |
| DoorKey success, B3 vs. B1 | **8/30 vs. 4/30**, paired +13.3 points (95% bootstrap interval [0, 30.0]). The reactive B0 solved **17/30**. |
| GoToObj Maze success, B3 vs. B1 | **5/30 each**, with identical paired outcomes (95% bootstrap interval [0, 0] points). |
| Hidden relocation, cited stale actions, B3 vs. B2 | **3 vs. 0** citations over 720 executed steps per arm, +0.42 points (95% bootstrap interval [0, 1.0]). B3 combined contradiction revision, aging and working memory. |

All 90 assigned relocations occurred. The original metric covers actions whose model output explicitly cited contradicted facts. The B11 metric measures logged controller commitments after re-observation. Each measures a different aspect of behavior.

[Original held-out report](reports/technical_report.md) · [Frozen protocol](experiments/manifests/frozen-protocol.md)

## Architecture

The policy receives a mission and a local symbolic observation. Memory variants retain bounded text or maintain structured facts using observable action outcomes and odometry. A frozen Qwen 2.5 3B Instruct model can propose a primitive action or, in later variants, a goal. The executor can route, verify and interact using the observed map. B11C bypasses model inference and supplies a fixed explore proposal. A separate evaluator records the full board and intervention events for scoring and replay.

```mermaid
flowchart TB
    E["Seeded environment"] --> O["Partial symbolic observation"]
    O --> M["Memory"]
    O --> P["Proposal step"]
    M --> P
    P --> R["Proposal resolution"]
    M -->|"Grounded variants"| R
    R --> A["Primitive action"]
    A --> E
    E -.-> V["Evaluator-only state"]
    V -.-> T["Episode archive"]
    A -.-> T
```

| Study stage | Variants |
| --- | --- |
| Original memory comparison | B0 reactive, B1 bounded text history, B2 passive structured evidence, B3 structured memory with belief revision, aging and working memory. |
| Development | B4–B10 add subgoal retrieval, observed-map planning, task routines, cue recall and interaction preconditions. |
| B11 mechanism tests | Text, passive and revising memory arms, fixed and adaptive verification, and a controller-only ablation. |

[Architecture and ablations](docs/architecture.md) · [Agent implementation](src/embodiedmind/agents)

## Visualizations

[![B11 benchmark heatmap with success counts by policy and case](docs/figures/b11-benchmark.png)](docs/visualizations.md#b11-broad-benchmark)

*Each cell reports successful missions across ten matched seeds for one policy and case.*

[Mechanism heatmap](docs/visualizations.md#b11-mechanism-rosters) · [Paired effects and intervals](docs/visualizations.md#paired-success-differences) · [Inference cost](docs/visualizations.md#controller-only-inference-cost) · [Relocation trajectories and replays](docs/visualizations.md#relocation-trajectory) · [Full gallery](docs/visualizations.md)

## Experimental environments

The 11 stock tasks cover object search, mazes, doors and keys, hallway cue recall, object placement, room navigation, and moving obstacles. The custom **GoToShift** task isolates information loss and hidden target relocation by pairing layouts across no-change, dropout and relocation conditions.

The stock examples use B11 on seed 11001. GoToShift shows B11R under hidden relocation on seed 11101. Each final evaluator frame links to the archived replay.

<details>
<summary>Example trajectories across the 12 environments</summary>


| GoToObjS6 | GoToObj Maze | GoToShift |
| --- | --- | --- |
| [![Final evaluator frame for BabyAI-GoToObjS6-v1](outputs/b11-stock-20261116-181345/episodes/e00-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e00-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for BabyAI-GoToObjMazeS7-v0](outputs/b11-stock-20261116-181345/episodes/e02-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e02-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for EmbodiedMind-GoToShift-v0](outputs/b11-rq-shift-20261116-181345/episodes/e00-s11101-relocation-B11R-r0/finish.png)](outputs/b11-rq-shift-20261116-181345/episodes/e00-s11101-relocation-B11R-r0/replay.gif) |
| Approach the named object in one room. Tests grounding a language instruction in the local view. | Find and approach the named object in connected rooms. Tests exploration and route finding with partial visibility. | Reach the named object when observations can be masked or the target can move out of sight. Tests memory and belief revision. |
| Success · 6 actions | Budget reached · 48 actions | Success · 13 actions |

| DoorKey | KeyCorridor | BlockedUnlockPickup |
| --- | --- | --- |
| [![Final evaluator frame for MiniGrid-DoorKey-8x8-v0](outputs/b11-stock-20261116-181345/episodes/e01-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e01-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for BabyAI-KeyCorridorS3R3-v0](outputs/b11-stock-20261116-181345/episodes/e06-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e06-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for BabyAI-BlockedUnlockPickup-v0](outputs/b11-stock-20261116-181345/episodes/e07-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e07-s11001-none-B11-r0/replay.gif) |
| Collect the key, unlock the door, and reach the goal. Tests sequencing actions with prerequisites. | Unlock a door to pick up the target object. Tests searching for a key and navigating between rooms. | Clear the blocked doorway, unlock it, and pick up the box. Tests sequencing obstacle removal, key use, and pickup. |
| Success · 15 actions | Success · 24 actions | Success · 24 actions |

| MemoryS13 | MemoryS17 Random | MultiRoom N6 |
| --- | --- | --- |
| [![Final evaluator frame for MiniGrid-MemoryS13-v0](outputs/b11-stock-20261116-181345/episodes/e03-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e03-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for MiniGrid-MemoryS17Random-v0](outputs/b11-stock-20261116-181345/episodes/e04-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e04-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for MiniGrid-MultiRoom-N6-v0](outputs/b11-stock-20261116-181345/episodes/e05-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e05-s11001-none-B11-r0/replay.gif) |
| Choose the object that matches the starting cue at the end of a fixed-length hallway. Tests recall after the cue leaves view. | Use the starting cue to choose the matching object after a hallway of random length. Tests recall across varying delays. | Open doors and cross six connected rooms to reach the goal. Tests route finding over multiple rooms. |
| Success · 11 actions | Success · 11 actions | Success · 44 actions |

| PutNext | Synth | Dynamic Obstacles |
| --- | --- | --- |
| [![Final evaluator frame for BabyAI-PutNextS5N2-v0](outputs/b11-stock-20261116-181345/episodes/e08-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e08-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for BabyAI-SynthS5R2-v0](outputs/b11-stock-20261116-181345/episodes/e10-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e10-s11001-none-B11-r0/replay.gif) | [![Final evaluator frame for MiniGrid-Dynamic-Obstacles-8x8-v0](outputs/b11-stock-20261116-181345/episodes/e09-s11001-none-B11-r0/finish.png)](outputs/b11-stock-20261116-181345/episodes/e09-s11001-none-B11-r0/replay.gif) |
| Place the named object next to the specified reference object. Tests object identification, pickup, and spatial placement. | Follow a sampled navigation, door-opening, pickup, or placement instruction. Tests grounding varied instructions in a shared world. | Reach the green goal while avoiding moving obstacles. Tests collision avoidance as the scene changes. |
| Success · 21 actions | Budget reached · 48 actions | Success · 14 actions |

[GoToShift B11P replay](outputs/b11-rq-shift-20261116-181345/episodes/e00-s11101-relocation-B11P-r0/replay.gif) · [Paired relocation trajectories](docs/visualizations.md#relocation-trajectory)

</details>

## Experiment viewer

[![EmbodiedMind Replay comparing B11P and B11R on GoToShift seed 11101 with evaluator and agent views](docs/assets/viewer-replay.png)](docs/viewer.md)

- **Replay** reconstructs saved episodes and compares policies side by side. The evaluator board and the agent’s partial view are shown separately. Inspect the observation, model input, retrieved facts, proposed action and executed action at each step.
- **Live monitor** follows archived snapshots from runs started with `--monitor`.
- **Sandbox** starts a seeded environment or branches before a saved action. Manual controls work offline. Agent moves and auto-play use local Ollama when the selected policy is model-backed.

[Viewer walkthrough](docs/viewer.md)

## Limitations

The environments provide clean symbolic observations, discrete actions and task-specific controllers. The results therefore apply to the adopted sensor, executor, model, task distributions and action budgets. Physical sensing, continuous dynamics and robot deployment remain open. Ten broad seeds per case give limited precision, and the mechanism intervals describe individual paired contrasts. The headline stale-commitment count covers controller routes with documented evidence and excludes verification actions. Uncited motives of free-form model actions are unobserved.

## Future research

The first extension is to compare explicit revision, a simple probabilistic tracker and an action-conditioned predictive representation on the same controlled tasks. This would test whether prediction improves change detection or planning when evidence is missing and whether any gain survives a strong executor and matched compute budget. A richer simulation can then test transfer under continuous dynamics and noisy observations. Neural operators would enter only if a task requires prediction over spatial fields or parameterized physical dynamics.

[Proposed research roadmap](docs/research-directions.md)

## Reproducibility

**Inspect saved evidence.** The five B11 archives include matched rosters, per-attempt data, agent-visible observations, evaluator records and SHA-256 indexes. The local viewer can replay them offline. The original study's public summary and success figure are available here. Its full raw bundle resides in a local study directory and is required to regenerate the original report.

**Repeat execution.** Use the locked Python environment and recorded model digest, settings, seeds, action budgets and intervention schedules. B11 manifests record source commits and dirty working trees. The archived evidence is available for independent analysis, while exact reconstruction of the original working trees from the commit IDs alone remains unverified.

[Archive layout and reproduction commands](docs/reproducibility.md) · [Study status and evidence](STATUS.md)

## Quick start

### Model-backed execution

The development system uses a **GeForce RTX 5070 Ti Laptop GPU with 12 GB VRAM**, Windows 11 and Ubuntu 22.04.5 LTS under WSL2. CUDA-backed inference runs in Ollama. Python handles environment simulation, policy orchestration and analysis.

On native Linux, install a CUDA-capable NVIDIA driver compatible with your GPU and Ollama. On WSL2, install the NVIDIA driver on Windows and run Ollama inside Ubuntu with the host-provided CUDA interface. Run `nvidia-smi` in the Linux shell that will host Ollama. See the [Ollama hardware guide](https://docs.ollama.com/gpu), [NVIDIA WSL guide](https://docs.nvidia.com/cuda/wsl-user-guide/) and [GPU troubleshooting](docs/reproducibility.md#gpu-troubleshooting).

**1. Install the locked Python environment** from the repository root in Linux or Ubuntu under WSL2.

```sh
uv sync --locked --inexact
```

**2. Start Ollama and verify GPU placement.** Use the existing local Ollama service if it is serving on port 11434 with one inference slot. To start Ollama in a shell, run:

```sh
OLLAMA_HOST=127.0.0.1:11434 OLLAMA_NUM_PARALLEL=1 OLLAMA_MAX_LOADED_MODELS=1 ollama serve
```

In another shell, pull the tag if needed, warm the configured model at the experiment context size and check residency.

```sh
export OLLAMA_HOST=http://127.0.0.1:11434
ollama list
ollama show qwen2.5:3b-instruct >/dev/null 2>&1 || ollama pull qwen2.5:3b-instruct
curl --fail --silent --show-error http://127.0.0.1:11434/api/generate \
  --header 'Content-Type: application/json' --data '{"model":"qwen2.5:3b-instruct","prompt":"Reply READY","stream":false,"options":{"num_ctx":4096,"num_predict":8}}'
ollama ps
```

Expect `100% GPU` in the processor column. The runner checks the full digest and `Q4_K_M` quantization in [models.yaml](configs/models.yaml). Heavier models or larger contexts can exceed 12 GB VRAM.

**3. Run one GPU-backed smoke episode.** The smoke config uses B0 on BabyAI GoToObj at seed 42, with at most 24 actions and 24 model calls.

```sh
unset BABYAI_DONE_ACTIONS
run="outputs/gpu-smoke-$(date +%Y%m%d-%H%M%S)"
.venv/bin/embodiedmind run --config configs/smoke.yaml --output "$run" --monitor --parallel 1
.venv/bin/embodiedmind status "$run"
```

### Offline analysis and replay

With the locked Python environment installed, the following commands use the saved archive without Ollama or a GPU. The report writes to a new temporary directory.

```sh
report_dir=$(mktemp -d)
.venv/bin/embodiedmind report outputs/b11-rq-shift-20261116-181345 \
  --output "$report_dir"
```

Launch the viewer and open [localhost:8765](http://127.0.0.1:8765).

```sh
.venv/bin/embodiedmind viewer
```

## Related literature and citation

BabyAI and MiniGrid provide the grounded mission setting. Work on partially observable decision processes motivates the distinction between missing and contradictory evidence. ReAct and SayCan provide precedents for coupling model proposals to action. JEPA-style prediction and neural operators inform the proposed extensions. [Annotated references](RESEARCH_PROPOSAL.md#related-literature)

Cite [EmbodiedMind](https://github.com/adithya-a-labs/embodiedmind) at the Git commit you used. When citing a result, include its run ID and registered protocol.
