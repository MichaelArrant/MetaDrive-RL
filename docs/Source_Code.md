# MetaDrive — Source code and configurations

[Project overview](../README.md) · [Reproduction guide](Reproduction.md)

Start with the three main agent implementations. The repository also retains many historical experiments and frozen source snapshots. Those folders are deliberately left in place for provenance, not presented as additional main-study agents.

| Research component | Source location and purpose |
|---|---|
| Agent A | [agent_a](../agent_a/) — clean-trained feed-forward PPO; training, environment, evaluation and debugging |
| Agent B | [agent_b](../agent_b/) — dropout-aware PPO, observation masking and evaluation |
| Agent C | [agent_c](../agent_c/) — recurrent PPO/LSTM training and runtime diagnostics |
| Learning curves | [Agent B](../agent_b_learning_curve/) · [Agent C](../agent_c_learning_curve/) — checkpoint-evaluation utilities |
| Expanded seed study | [exp20](../exp20/) · [exp20v2](../exp20v2/) · [exp20v3](../exp20v3/) — successive experiment queue versions, extensions and integrity checks |
| Frozen evidence | [frozen](../frozen/) — selected model checkpoints, metadata, and run-specific source snapshots |
| Historical utilities | [archive](../archive/) — retained pilot and diagnostic code |
| Interactive tools | [tools](../tools/) — demo, observation inspection and seed replay scripts |

For an in-depth file-by-file explanation, see the [historical codebase map (Rosetta)](reference/MetaDriveRL_Codebase_Rosetta.md). This map describes an earlier snapshot and should not be treated as authoritative for later experiments. Use immutable frozen metadata and the latest original project log for the corresponding experiment.

## Historical project logs

- [Agent A — clean baseline](../agent_a/AgentA_ProjectLog.md)
- [Agent B — observation dropout](../agent_b/AgentB_ProjectLog.md)
- [Agent C — full recurrent-study log](../agent_c/Agent_C_Project_Log.md)
- [Agent C — shorter pointer/legacy log](../agent_c/AgentC_ProjectLog.md)
- [Training and evaluation console logs](../archive/parallel_logs/)
