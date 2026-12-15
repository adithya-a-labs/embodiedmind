# EmbodiedMind research proposal

## Abstract

EmbodiedMind studies how autonomous agents maintain a usable representation of a changing environment from incomplete observations. The completed work compares bounded text history, passive structured memory and explicit belief revision in seeded MiniGrid and BabyAI missions. Across an original 510-episode held-out study and a 3,090-episode fresh-seed follow-up, the clearest revision effect appeared when a hidden target moved and the executor kept returning to its former location. Text history nevertheless solved every mission in that relocation roster. A model-backed policy and its controller-only counterpart executed the same action sequences in all 150 matched comparisons. These findings motivate stronger tests of when prediction, active observation and model proposals contribute to decisions under partial observability.

## Background and problem formulation

A local observation can tell an agent that a key is visible now. Remembering that key after it leaves view supports planning, but storing an outdated location can also cause repeated detours. An unseen or masked cell gives the agent no evidence about its current contents. A later observation of the cell without the key can contradict the stored claim. The decision problem is to retain usable evidence, revise it when warranted and allocate an action budget to acting or gathering more information.

At each decision, the policy receives a mission, a local symbolic view, carrying information and observable action feedback. It selects a primitive action under a fixed budget. Some variants accumulate episode-local spatial evidence using inferred odometry. The simulator can mask observations or relocate a target without revealing the intervention to the policy. Full simulator state is available to the evaluator for scoring and replay. This setting is partially observable in the sense of a POMDP. The implemented policies use heuristic, symbolic memory and control.

## Research questions and original hypotheses

The original proposal asked whether structured memory improves held-out performance relative to equal-budget text history, whether contradiction handling reduces stale actions, whether uncertainty changes information-seeking behavior, and when memory adds inference cost or brittleness. It proposed four hypotheses before outcome inspection.

| Hypothesis | Original expectation |
| --- | --- |
| H1 | Hybrid memory would improve held-out multi-room completion over bounded text history. |
| H2 | Revision would reduce actions aimed at stale object positions after hidden relocation or contradictory observations, relative to passive structured memory. |
| H3 | Memory benefits would increase with observation delay or controlled missing information. |
| H4 | Structured memory could increase processing cost and degrade when odometry, entity association or update rules fail. |

The [original registered protocol](experiments/manifests/frozen-protocol.md) defines how these questions were operationalized, including the descriptive treatment of H3. The original proposal and early design context are preserved as `RESEARCH_PROPOSAL.md` at [base revision `010db95a`](https://github.com/adithya-a-labs/embodiedmind/commit/010db95a07a27fba8530d62d94544425a0dd1258).

## Agent architecture and baselines

In the original comparison, all four variants received the same symbolic sensor, visible-only route hint, action interface and frozen Qwen 2.5 3B Instruct model via local Ollama. The memory payload had a shared 768-byte ASCII ceiling. B0 used current observations, B1 used bounded text history, B2 retrieved passive structured evidence, and B3 added a belief ledger, contradiction handling, age warnings and working memory. B3 versus B2 therefore tests a bundle of changes.

Development runs explored retrieving by subgoal, observed-map routing, task routines, cue recall and precondition checks. B11 then compared memory and verification under a shared executor with observed route geometry, odometry and current interaction preconditions. The executor can route to a target or select an interaction even when the model's proposal differs from the executed action.

| B11 arm | Semantic memory | Verification | Proposal source |
| --- | --- | --- | --- |
| B11T | Bounded text history in the model prompt, currently visible semantic facts for the executor | Fixed | Model |
| B11P | Passive structured evidence | Fixed | Model |
| B11R | Revising structured evidence, with aging disabled | Fixed | Model |
| B11PA | Passive structured evidence | Adaptive | Model |
| B11 | Revising structured evidence, with aging disabled | Adaptive | Model |
| B11C | Same memory as B11 | Adaptive | Fixed explore proposal |

In the B11 revision arms, observing that a remembered target is absent can retract its location claim. Fixed verification checks a hidden claim when a facing pose is within one planned action. Adaptive verification can check claims at least two decisions old using a local turn or a route of up to four actions. Both rules have a four-action explicit verification allowance. A step marked as verification can consume budget without making the checked cell visible. [Architecture and ablations](docs/architecture.md) · [B11 protocol](experiments/manifests/b11-protocol.md)

## Experimental design and evaluation

### Original frozen study

- **Static held-out.** DoorKey and GoToObj Maze, 30 seeds per environment across B0–B3, for 240 episodes and a 36-step cap.
- **Dynamic held-out.** GoToShift, 30 seeds per assignment across B1–B3 and no change, observation dropout and hidden relocation, for 270 episodes and a 24-step cap. Two scripted left turns precede model decisions across all assignments. Relocation eligibility includes both endpoints being hidden, a free destination and a reachable target. The primary analysis follows assigned interventions and retains any missed exposures.
- **Primary outcomes.** Static mission success compares B3 with B1 by environment. The dynamic endpoint compares B3 with B2 on actions with explicit citations of contradicted evidence per executed step, by assignment. This citation measure misses uncited intent.

### B11 follow-up

The broad benchmark used 10 fresh seeds per case and 15 configured policies. It contains 1,650 stock episodes over 11 environments, 450 GoToShift episodes and a separate 150-episode MultiRoom roster with an 80-action cap. The main broad roster cap was 48 actions. The mechanism rosters use 30 fresh seeds per case at 48 actions and contain 300 stock and 540 GoToShift episodes. Broad results compare whole policies. Mechanism arms target specific contrasts.

Mission success follows the environment's task criterion within the action cap. A **stale route commitment** is a logged controller route to the old target location after the agent has re-observed its absence. Verification actions are excluded from that measure. Explicit checks, checks that expose their target, reacquisition, action count, calls, tokens, inference time and wall time are recorded separately. Cost summaries include valid task failures. Available 95% intervals are seed-paired bootstrap estimates for individual contrasts. [Original protocol](experiments/manifests/frozen-protocol.md) · [B11 protocol](experiments/manifests/b11-protocol.md)

## Completed studies and findings

The 240 static, 270 dynamic and 3,090 B11 valid episodes sum to **3,600**. The original main report also contains 40 stock pilot episodes. The 18 custom development episodes have their own pilot record. Both development sets are outside the 3,600. The B11 coverage report records 3,091 attempts and 3,090 valid episodes, with one infrastructure retry and zero excluded episodes.

### Original held-out evidence

| Comparison | Observed result |
| --- | --- |
| DoorKey success, B3 vs. B1 | 8/30 vs. 4/30, paired difference +13.3 percentage points (95% interval [0, 30.0]). B0 solved 17/30. |
| GoToObj Maze success, B3 vs. B1 | 5/30 each with matching paired outcomes (95% interval [0, 0] points). |
| Hidden relocation, cited stale actions, B3 vs. B2 | 3 vs. 0 citations across 720 executed steps per arm, +0.42 points (95% interval [0, 1.0]). All 90 assigned relocations occurred. |

The original evidence for H1 varied by task, and the observed relocation result did not support H2 on the registered citation endpoint. Sparse explicit citations limit what that endpoint establishes about behavior. H3 remained descriptive. [Held-out report](reports/technical_report.md) · [Study status](STATUS.md)

### B11 mechanism evidence

- **Revision under relocation.** B11R solved 23/30 episodes and B11P solved 8/30 under fixed verification, a paired difference of +50 points (95% interval [33.3, 66.7]). B11R logged zero stale commitments and B11P logged 543. The paired mean difference was −18.1 commitments per episode (95% interval [−21.5, −14.0]). The text arm solved 30/30 and logged zero stale commitments. The B11R–B11T success difference was −23.3 points (95% interval [−40.0, −10.0]).
- **Representation and missing information.** On dropout, B11P and B11R each solved 30/30 and B11T solved 24/30 (each structured arm vs. B11T, +20 points, 95% interval [6.7, 36.7]). B11T, B11P and B11R each solved 13/30 on GoToObj Maze. On DoorKey, they solved 27/30, 0/30 and 29/30 respectively. The text contrast changes the memory supplied to the model and the target facts available to the executor.
- **Verification.** Adaptive and fixed verification produced identical executed action sequences in all 150 revising pairs and 90 passive GoToShift pairs. In the dropout condition, the adaptive revising arm averaged 0.43 logged verification actions per episode and its fixed counterpart averaged 0.13, a paired increase of 0.30 (95% interval [0.10, 0.53]). An increase in logged checks can reflect how identical actions are classified.
- **Contribution of model proposals.** Across the two stock and three GoToShift mechanism cases, B11 and B11C each solved 125/150 and executed identical action sequences in 150/150 pairs. B11C issued zero model calls. This estimates the contribution of model proposals over a fixed explore proposal with the task-aware executor used here.
- **Budget and cost.** B11 and B10 each solved 115/140 at 48 actions in the broad benchmark. B11 used 2.4% fewer total tokens. In the separate MultiRoom roster, both policies solved 6/10 at 48 actions and 10/10 at 80 on the same layouts.

[B11 report and archive](outputs/b11-combined-20261116-181345/report/report.md) · [Paired estimates](outputs/b11-combined-20261116-181345/report/comparisons.csv) · [Trajectory evidence](docs/visualizations.md#relocation-trajectory) · [Controller cost](docs/visualizations.md#controller-only-inference-cost)

## Limitations and open questions

- **Domain and inference.** Clean symbolic sensing, discrete actions and hand-designed task logic make interventions easy to audit. Performance with noisy perception, uncertain localization, continuous dynamics and physical robots remains untested. Entity association can fail when objects look alike.
- **Measurement.** Action labels and evidence citations provide partial views of agent reasoning. The original citation endpoint and the later route-commitment endpoint are distinct. Equal observed outcomes on these rosters leave open how an effect might emerge under different conditions.
- **Controls.** A strong executor can make model proposals redundant. Tests of model reasoning need cases in which different proposals can lead to different valid plans and a deterministic control receives the same information and action budget.
- **Sampling and cost.** The broad benchmark uses ten layouts per case. Thirty matched mechanism seeds still provide limited resolution for rare events. Timing is specific to the recorded runtime. Token differences can reflect shorter episodes, shorter prompts or both.
- **Reproduction.** The original full raw archive is local. The B11 manifests preserve dirty working tree flags across all five rosters. Public B11 traces support analysis of the recorded outcomes. Exact re-execution from the recorded commits alone remains unverified.

## Future research

A first study could compare a probabilistic state tracker and an action-conditioned predictive representation with bounded text and explicit revision on the same intervention rosters. It would measure calibration, plan changes after contradictions, mission completion and compute together. A subsequent study could vary the executor and test transfer to continuous simulation, with separate checks for perceptual error and unmodeled dynamics. Physics-informed learning and neural operators become relevant when the environment requires predicting continuous fields or dynamics across physical parameters. These are proposed studies. [Research roadmap](docs/research-directions.md)

## Related literature

### Grounded learning and partial observability

- Chevalier-Boisvert et al. (ICLR 2019), [BabyAI: A Platform to Study the Sample Efficiency of Grounded Language Learning](https://arxiv.org/abs/1810.08272). Introduces the grounded-language missions that motivate the stock task selection.
- Chevalier-Boisvert et al. (NeurIPS 2023, Datasets and Benchmarks), [MiniGrid & MiniWorld: Modular & Customizable Reinforcement Learning Environments for Goal-Oriented Tasks](https://proceedings.neurips.cc/paper_files/paper/2023/hash/e8916198466e8ef218a2185a491b49fa-Abstract.html). MiniGrid supplies the controllable symbolic simulator used in the experiments.
- Kaelbling, Littman and Cassandra (Artificial Intelligence, 1998), [Planning and Acting in Partially Observable Stochastic Domains](https://www.sciencedirect.com/science/article/pii/S000437029800023X). Provides the formal belief-state and information-acquisition framework for interpreting partial observations.
- Wang, Kaufmann and Dayan (PLOS Computational Biology, 2026), [Decomposing Response Inhibition: A POMDP Model](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1014068). Uses belief-state inference to study a cognitive task and gives a separate example of relating uncertainty to decision cost.

### Foundation models and grounded control

- Yao et al. (ICLR 2023), [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629). Interleaves model reasoning with actions and feedback, motivating inspection of proposals alongside executed actions.
- Ichter et al. (CoRL, proceedings published 2023), [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://proceedings.mlr.press/v205/ichter23a.html). Grounds language-model proposals in executable skills. EmbodiedMind examines contribution under a deterministic executor.
- Wang et al. (2023 preprint), [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291). Uses a skill library and environmental feedback in Minecraft. Its persistent skills address a different memory problem from episode-local target revision.
- Geiping et al. (NeurIPS 2025), [Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3b01972cf31e6fa0fe29e4b8b5c2a0a1-Abstract-Conference.html). Varies inference-time computation within a language model and gives a point of reference for experiments that control inference cost and decision quality separately.

### Predictive representations and physical dynamics

- Assran et al. (CVPR 2023), [Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture](https://arxiv.org/abs/2301.08243). Predicts embeddings of hidden image regions and supplies the representation-learning idea behind the proposed JEPA comparison.
- Sancaktar et al. (ICML 2025), [SENSEI: Semantic Exploration Guided by Foundation Models to Learn Versatile World Models](https://proceedings.mlr.press/v267/sancaktar25a.html). Uses vision-language feedback to guide world-model exploration and motivates testing whether semantic guidance improves the observations an agent gathers.
- Assran et al. (2025 preprint), [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985). Studies latent video prediction and action-conditioned planning, an example of extending predictive representations to control.
- Kovachki et al. (Journal of Machine Learning Research, 2023), [Neural Operator: Learning Maps Between Function Spaces With Applications to PDEs](https://www.jmlr.org/papers/v24/21-1524.html). Provides a continuous-field modeling approach for later tasks whose physics justifies that representation.

## Reproducibility

Start from the [evidence and reproduction guide](docs/reproducibility.md) and the [viewer walkthrough](docs/viewer.md). For the B11 mechanism results, inspect the paired estimates alongside the per-episode steps and evaluator events. Archived analysis can run offline with the locked Python environment. Model-backed re-execution requires the pinned Qwen model, the original runtime controls and a fresh output directory or an intact archived roster for a deliberate resume.
