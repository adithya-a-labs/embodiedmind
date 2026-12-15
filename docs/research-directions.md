# Research directions

EmbodiedMind has evaluated symbolic memory, belief revision and deterministic control in MiniGrid and BabyAI. The work below is proposed. Its starting point is the observed contrast between stale commitments in the passive GoToShift arm and the strong performance of bounded text history and the controller-only baseline. [Completed studies](../RESEARCH_PROPOSAL.md#completed-studies-and-findings)

## 1. Test prediction and revision in the existing environments

Compare bounded text history, explicit revision, a probabilistic tracker and a small action-conditioned predictive representation. A JEPA-style objective, drawing on work co-authored by Yann LeCun, could predict a future observation embedding from the visible history and action sequence. The immediate comparison is whether that prediction helps the agent detect changes or choose useful observations under the same executor and action budget.

Use disjoint development and test layouts, with independent assignments for no change, masking and relocation. Include an event model for target motion and score uncertainty where the event is hidden. In particular, an independently sampled relocation may be unpredictable before new evidence arrives. Evaluate calibration for explicit probabilities and the frequency of false contradiction alarms under masking. Pair mission success, stale commitments, reacquisition latency, verification yield and compute by seed. Require an improvement over simple calibrated tracking or explicit revision on a declared decision metric before adding more model capacity.

## 2. Establish when learned representations change decisions

Vary the strength of the executor while keeping observations, primitive actions and budgets fixed within each comparison. Include cases with multiple feasible routes or materially different information-gathering opportunities. Compare a deterministic proposal, a frozen model proposal and planning over a learned latent representation. Record proposal-to-action differences and the observations the chosen actions actually reveal. This can distinguish a better prediction score from a better decision.

Test generalization on held-out layouts and change processes before studying continual adaptation. For an agent that updates online, measure performance before and after a distribution change, recovery time and retention on earlier conditions. Use controlled interventions to test whether action-conditioned predictions track the consequences of actions across changes in the observation process.

## 3. Extend to continuous dynamics where the task requires it

Move to a small physics-based simulation when a controlled comparison benefits from continuous state, noisy sensing or uncertain dynamics. Begin with a task where the agent must identify a change in motion or physical parameters and replan. Compare a classical estimator, a compact learned dynamics model and any proposed physics-informed model at the same observation and planning budgets.

Scientific machine learning work co-authored by Anima Anandkumar suggests neural operators for later problems that require predictions over continuous fields or families of physical systems. Use a conventional simulator or analytical baseline to measure error across physical parameters and spatial resolutions. Track whether improved predictions produce better decisions under domain shift. A later sim-to-real study would require its own sensor, calibration and transfer protocol.

[Annotated literature on predictive representations and physical dynamics](../RESEARCH_PROPOSAL.md#predictive-representations-and-physical-dynamics)
