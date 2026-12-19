# MetaDrive — Experimental results

[Project overview](../README.md) · [Technical report (PDF)](reports/Final%20Project%20Arrant%20and%20Jones.pdf) · [Visual gallery](Visuals.md) · [Numerical data](data/README.md)

## Research design

The agents used MetaDrive 0.4.3, continuous steering and throttle/braking, and a 275-dimensional observation (19 ego/navigation features, 16 nearby-vehicle features and 240 LiDAR measurements). Training used 500 scenarios, validation used 50 different scenarios, and 100 final-test scenarios were reserved. Scenario seed ranges were separated; the results below are validation results, not a claimed final-test result.

The final observation-dropout protocol masks indices 1 and 2 (right road-boundary distance and road-relative heading) with 0.5 for three consecutive policy decisions per burst. Agents B and C target 30% masked decisions during training. All remaining features are preserved.

## Agent A versus Agent B

Five trained seeds per agent, each evaluated on the same 50 validation scenarios at each dropout level. A was trained clean; B was trained with 30% paired lane-state dropout.

| Evaluation dropout | A success | B success | Interpretation |
|---:|---:|---:|---|
| 0% | 59.2% | 55.6% | Modest clean-performance tradeoff |
| 30% | 44.8% | 53.6% | B improves destination success by 8.8 percentage points |
| 100% | 8.8% | 35.6% | Exploratory evaluation-only extreme stress test |

![A versus B destination success over dropout severity](assets/a-vs-b-dropout.png)

At 30%, mean route completion increased from 73.66% (A) to 79.42% (B); off-road termination decreased from 29.6% to 16.0%. This does not mean dropout training made the policy better at every condition. The 100% condition masks only the two named features.

[Five-seed sweep plot inputs](data/ab-five-seed-dropout-sweep.csv) · [Agent B historical project log](../agent_b/AgentB_ProjectLog.md)

## Agent B versus Agent C

Twenty independently trained seeds per agent, 50 validation scenarios per trained model, evaluated under the 30% paired lane-state dropout protocol. B was feed-forward PPO and C was Recurrent PPO with LSTM.

| Final-model metric | Agent B | Agent C |
|---|---:|---:|
| Destination success | 50.9% | 19.0% |
| Mean route completion | 77.73% | 55.18% |
| Off-road rate | 20.0% | 55.6% |
| Vehicle-collision rate | 29.5% | 25.5% |
| 95% t interval of seed-level mean success | 45.2–56.6% | 14.9–23.1% |

B outperformed C in destination success at every corresponding seed index. Seed numbers do not make stochastic histories identical; the training seed is the independent replication unit, not each evaluation episode. B had more vehicle collisions, so the study does not demonstrate superiority on every safety-related metric. Failure flags can overlap.

![B versus C periodic checkpoint validation success](assets/b-vs-c-learning.png)

The graph uses periodic checkpoints across training; the final table uses the separately saved final model after the last optimizer update. The periodic 2,007,040-step checkpoints reached 50.0% (B) and 18.1% (C); the final models reached 50.9% and 19.0%. These are distinct snapshots, not inconsistent measurements.

[Final-model seed results](data/bc20-final-model-seeds.csv) · [Learning-curve plot inputs](data/bc20-mean-learning-curve.csv) · [Agent C historical project log](../agent_c/Agent_C_Project_Log.md)

## Interpretation and limitations

The measured results support dropout-aware training in the tested simulator and corruption protocol. They do not establish that recurrence in general is detrimental, nor identify a single causal mechanism for Agent C's performance. This is a controlled simulator study, not a complete perception stack, real-world safety assessment or evidence of robustness to arbitrary sensor failure.

More detailed diagnostics, historical alternative experiments and configurations are preserved in the project logs and the [source-code guide](Source_Code.md).
