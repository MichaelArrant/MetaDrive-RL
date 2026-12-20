# MetaDrive — Deep Reinforcement Learning - 2026

![Deep reinforcement learning for autonomous driving in simulation: observation, policy, action and reward](docs/assets/banner.jpg)

Research by **Michael Arrant and Sophie Jones** — Texas A&M University, CSCE 642: Deep Reinforcement Learning, Fall 2026.

Can a simulated autonomous vehicle still reach its destination when information about the road temporarily disappears? We trained and evaluated three reinforcement-learning agents to test whether training with missing observations and adding recurrent memory improve driving robustness. This is a simulation research project, **not a road-ready driving or safety system**.

[**Technical report (PDF)**](docs/reports/Final%20Project%20Arrant%20and%20Jones.pdf) · [**Project documentary**](https://www.youtube.com/watch?v=Cj8V-b_x1pM) · [**Visual gallery**](docs/Visuals.md)

[AI handoff — catch up a new AI on this project](AI_HANDOFF.md)

## Project overview

### Autonomous driving in simulation

MetaDrive creates a simulated road, traffic and vehicle. A neural-network policy observes the environment, chooses steering and acceleration or braking, receives a reward, and learns from repeated interactions.

![Archived screenshot of the MetaDrive simulator with a red ego vehicle and surrounding traffic](docs/assets/metadrive-simulator.jpg)

*Actual archived simulator footage. The model identity for this particular screenshot was not independently verified.*

### Observation dropout

For the main experiment, two of the 275 input features — road-boundary distance and road-relative heading — are replaced with a fixed value during short bursts. All other features, including LiDAR, remain available. This tests a specific missing-information problem, not complete sensor failure.

### Three learning agents

| Agent | Learning method | Research question |
|---|---|---|
| A | Feed-forward PPO; clean observations | How well does standard reinforcement learning handle observations it was not trained to lose? |
| B | Feed-forward PPO; lane-state dropout | Does training with intermittent missing information make the policy more robust? |
| C | Recurrent PPO with LSTM; same dropout | Can memory of previous observations improve robustness beyond Agent B? |

PPO (Proximal Policy Optimization) trains a policy to choose actions that improve expected cumulative reward. An LSTM (Long Short-Term Memory) gives Agent C a learned hidden state that can carry information between decisions.

## Reinforcement-learning architecture

![MetaDrive simulator feeds clean observations to Agent A and masked observations to Agents B and C; each agent independently chooses controls and receives reward and next state](docs/assets/rl-architecture.png)

## Selected experimental results

| Comparison | Evaluation condition | Destination success |
|---|---|---|
| A vs. B | Clean observations (5 seeds each) | A: 59.2% · B: 55.6% |
| A vs. B | 30% lane-state dropout (5 seeds each) | A: 44.8% · B: 53.6% |
| B vs. C | 30% lane-state dropout (20 seeds each) | B: 50.9% · C: 19.0% |

**What we found:** Dropout-aware training improved robustness under the targeted missing-observation condition, with a modest clean-performance tradeoff. Recurrent PPO did not improve performance under the tested architecture and training protocol. The 20-seed B/C comparison does not establish that LSTMs or recurrent reinforcement learning are inherently worse.

![Archived plot: Agent A and Agent B destination success as lane-state dropout increases](docs/assets/a-vs-b-dropout.png)

The dashed line marks the 30% training-dropout target. Evaluation above 30% is an exploratory stress test; even 100% masks only the two selected features.

[Detailed experimental results](docs/Experimental_Results.md) · [Learning curves and visual explanations](docs/Visuals.md)

## Documentation

[Browse the documentation index](docs/README.md).

| Research material | Where to find it |
|---|---|
| Technical report | [Final paper (PDF)](docs/reports/Final%20Project%20Arrant%20and%20Jones.pdf) |
| Visual demonstrations | [Gallery](docs/Visuals.md) · [Documentary](https://www.youtube.com/watch?v=Cj8V-b_x1pM) |
| Historical project logs | [Agent A](agent_a/AgentA_ProjectLog.md) · [Agent B](agent_b/AgentB_ProjectLog.md) · [Agent C](agent_c/Agent_C_Project_Log.md) |
| Experimental results and plots | [Results guide](docs/Experimental_Results.md) |
| Source code and configurations | [Code guide](docs/Source_Code.md) |
| Raw data (numerical data, plot inputs and results) | [Plot data and evidence guide](docs/data/README.md) |
| Reproducing the experiments | [Setup, training, evaluation and frozen checkpoints](docs/Reproduction.md) |

## Getting started

Clone the repository and create a Python 3.11 environment (Windows PowerShell):

```powershell
git clone https://github.com/MichaelArrant/MetaDrive-RL.git
cd MetaDrive-RL
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

See the [reproduction guide](docs/Reproduction.md) for training/evaluation commands, archived model availability and environment notes. Installing dependencies alone does not reproduce a historical experiment.
