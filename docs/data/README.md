# MetaDrive — Raw data (numerical data, plot inputs and results)

[Project overview](../../README.md) · [Experimental results](../Experimental_Results.md)

| File | Contents |
|---|---|
| [ab-five-seed-dropout-sweep.csv](ab-five-seed-dropout-sweep.csv) | A/B mean destination success across 0–100% dropout; values transcribed from the Agent B project log |
| [bc20-final-model-seeds.csv](bc20-final-model-seeds.csv) | Forty final-model seed summaries (20 B and 20 C), 50 validation scenarios per model |
| [bc20-mean-learning-curve.csv](bc20-mean-learning-curve.csv) | Archived mean success and seed SD at each numbered training checkpoint, for both B and C |
| [bc20-individual-checkpoint-success.csv](bc20-individual-checkpoint-success.csv) | 220 rows of per-seed B/C destination success at eleven periodic checkpoints |

The three B/C files come from the archived Paper_Graph_Data_COMPLETE_20261120T205529Z.zip; the seed-summary copy omits the original local workstation path column. The numerical measurements were not altered. The A/B values come from the original [Agent B log](../../agent_b/AgentB_ProjectLog.md). These are plot inputs and summaries, not the complete raw episode archive.

## Existing research archive

- [Frozen experiments and model metadata](../../frozen/)
- [Original evidence pack ZIP](../evidence/MetaDriveRL_Evidence_Pack.zip)
- [Historical data inventory CSV](../evidence/MetaDriveRL_Data_Inventory.csv)
- [Original training/evaluation logs](../../archive/parallel_logs/)

The full workstation dataset and all expanded B/C checkpoints were not synchronized by this README refresh. The historical inventory is retained as-is and is not a guarantee that every listed file is tracked on GitHub.
