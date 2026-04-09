# legged-gym-exp

Reward function ablation experiments for A1 quadruped locomotion.

## Framework
- Isaac Gym + legged_gym + RSL_RL
- Platform: AutoDL (RTX 4090), Ubuntu 20.04, CUDA 11.3, Python 3.8

## Experiments
| Group | Description |
|-------|-------------|
| Baseline | Original reward config |
| feet_slip | Added foot contact slip penalty (-0.04) |
| positive_power | Added physical power consumption penalty (-0.0001) |
| Combined | Both modifications applied |

## Key Results
Combined reward achieves **17.3% higher total reward** than baseline at iter 500,
with stronger terrain adaptation during curriculum learning plateau (iter 400-500).
