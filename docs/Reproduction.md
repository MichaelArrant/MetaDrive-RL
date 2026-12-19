# MetaDrive — Setup and reproduction

[Project overview](../README.md) · [Technical report](reports/Final%20Project%20Arrant%20and%20Jones.pdf) · [Source guide](Source_Code.md)

## Environment and installation

Recommended Python version: 3.11

From the repository root, on Windows PowerShell:

    py -3.11 -m venv .venv
    .\.venv\Scripts\Activate.ps1
    python -m pip install -r requirements.txt

The original development environment used PyTorch 2.5.1+cu121.
GPU users may need the corresponding CUDA-enabled PyTorch installation.

Clone the repository and execute the installation commands from its root. Installing requirements does not guarantee identical platform, CUDA or package behavior; environment metadata and frozen source snapshots take priority over current development defaults.

## Training entry points

The following commands demonstrate the principal training entry points.
Training from scratch is computationally expensive.

### Agent A

    python .\agent_a\train_agent_a.py --run example_a_s0 --seed 0 --steps 2007040

### Agent B

    python .\agent_b\train_agent_b_lane_state.py --run example_b_s0 --seed 0 --steps 2007040 --lane-dropout-fraction 0.30 --lane-dropout-burst 3 --lane-mask-value 0.5

### Agent C

    python .\agent_c\train_agent_c.py --run example_c_s0 --seed 0 --steps 2007040

Agent C's recurrent training settings and dropout configuration
are defined in its associated source and configuration files.

Use each script's --help option to inspect supported arguments.
The exact experimental configurations should be checked against
the saved run metadata when reproducing the reported results.

These are historical examples, not an assertion that default settings reproduce every experiment. Training a single model for about two million steps can take substantially longer than a quick demo. Runtime varies with hardware, simulator throughput, policy architecture and settings. Use the saved run metadata to configure a controlled reproduction.

## Evaluation entry points

Evaluation requires an existing trained model checkpoint.

Example Agent A baseline evaluation:

    python .\agent_a\evaluate_agent.py --run example_a_s0 --checkpoint final --episodes 50

Example Agent B evaluation at 30% lane-state dropout:

    python .\agent_b\evaluate_agent_b_lane_state.py --run example_b_s0 --checkpoint final --episodes 50 --dropout-fraction 0.30

Example Agent C evaluation at 30% lane-state dropout:

    python .\agent_c\evaluate_agent_c.py --run example_c_s0 --checkpoint final --episodes 50 --dropout-fraction 0.30

Run names above are examples, not the original experimental run IDs.

These commands expect the run directory and checkpoint layout used by the scripts. An arbitrary ZIP copied from a frozen directory will not necessarily be discovered automatically. Check the script and archived run metadata before attempting an evaluation.

## Frozen model availability

The repository contains actual model ZIP checkpoints for selected completed experiments, rather than source code alone:

| Cohort | Archived models |
|---|---|
| Agent A clean baseline | Five final models plus a representative seed-4 copy in [frozen/agent_a_v1](../frozen/agent_a_v1/) |
| Agent B historical LiDAR pilot | Ten final models (five at each training-dropout condition) in [frozen/agent_b_lidar_pilot](../frozen/agent_b_lidar_pilot/) |
| Agent B refined lane-state experiment | Five final models in [frozen/agent_b_lane12_v1](../frozen/agent_b_lane12_v1/) |

The full expanded B/C 20-seed trained-model set is not present in these frozen folders. Separate access to the original research workstation model files, or new training, is needed for model-level reproduction of all expanded results. Numerical summaries are accessible via the [data guide](data/README.md).

The frozen directories preserve run metadata and source snapshots. Do not overwrite these when developing a new experiment.

## Numerical verification

The published [final-model seed CSV](data/bc20-final-model-seeds.csv) has 20 independent trained seeds for each agent and 50 validation scenarios per model. Averaging success by agent gives B = 50.9% and C = 19.0%; this is arithmetic verification, not a new simulator evaluation. The [result guide](Experimental_Results.md) distinguishes this from periodic checkpoint results.

## Software acknowledgments

This project uses MetaDrive, Stable-Baselines3, sb3-contrib,
Gymnasium, and PyTorch. Their respective authors retain
credit for the underlying libraries.

This repository contains student project implementations,
configuration, experiments, and evaluation utilities.