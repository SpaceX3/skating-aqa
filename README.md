<div align="center">

# Comparative Evidence from Retrieved References for Figure-Skating Action Quality Assessment

Score full skating routines with long-range audiovisual context and retrieved examples of the same action.

**Yuqi Zhong · Quan Yuan · Kangning Zhang · Rui Yang · Ruijun Liu**

[Results](#results) · [Experiment branches](#experiment-branches) · [Data and setup](#data-and-setup)

<img src="assets/architecture.png" width="960" alt="Figure 1. An action selector routes a VideoMAE query to an action-specific reference bank. Cross-attention fuses the retrieved references with the query, then the model combines this representation with audiovisual context to predict the routine score.">

</div>

The Action Relevance Selector (ARS) chooses a local window and identifies its action family. The local branch retrieves visually similar executions from a bank built from FineFS training clips. Query-preserving cross-attention combines these references with the current query. The scoring model then combines the enhanced query with audiovisual context from a bidirectional MRU.

## Results

Selected results from Table 1 of the manuscript. Both benchmarks predict the routine-level Technical Element Score (TES). Lower MSE and higher Spearman correlation are better.

| Method | FineFS MSE ↓ | FineFS Spearman ↑ | FS1000 MSE ↓ | FS1000 Spearman ↑ |
| --- | ---: | ---: | ---: | ---: |
| Skating-Mixer | 167.07 | 0.762 | 81.24 | 0.861 |
| BEATS | **97.95** | 0.760 | 78.42 | **0.901** |
| **Ours** | 145.71 | **0.815** | **58.61** | 0.882 |

<details>
<summary><strong>FineFS ablation results</strong></summary>

All variants in Table 3 use the audiovisual context branch.

| Local features | ARS | Reference retrieval | Query-preserving fusion | MSE ↓ | Spearman ↑ |
| --- | --- | --- | --- | ---: | ---: |
| — | — | — | — | 167.07 | 0.762 |
| VideoMAE | — | — | — | 160.89 | 0.763 |
| VideoMAE | ✓ | Global random | — | 159.94 | 0.781 |
| VideoMAE | ✓ | Same-family random | — | 152.38 | 0.795 |
| VideoMAE | ✓ | Same-family similarity | — | 150.42 | 0.802 |
| VideoMAE | ✓ | Same-family similarity | ✓ | **145.71** | **0.815** |

</details>

## Experiment branches

| Dataset | Branch | Run guide |
| --- | --- | --- |
| FineFS | [`experiment/finefs-top4-cross-attention`](https://github.com/SpaceX3/skating-aqa/tree/experiment/finefs-top4-cross-attention) | [FineFS training and evaluation](https://github.com/SpaceX3/skating-aqa/blob/experiment/finefs-top4-cross-attention/FINEFS_TOP4_CROSS_ATTENTION.md) |
| FS1000 | [`experiment/fs1000-top4-cross-attention`](https://github.com/SpaceX3/skating-aqa/tree/experiment/fs1000-top4-cross-attention) | [FS1000 training and evaluation](docs/FS1000_TOP4_CROSS_ATTENTION.md) |

> **Reproduction scope.** These code snapshots use Top-2 action-family routing, with four references per family. The manuscript describes Top-1 routing, with four references from the selected family. The tables above report manuscript results. Exact reproduction from the published snapshots has not been verified.

## Data and setup

Clone the branch for the benchmark you want to run.

```bash
# FineFS
git clone --single-branch --branch experiment/finefs-top4-cross-attention \
  https://github.com/SpaceX3/skating-aqa.git skating-aqa-finefs

# FS1000
git clone --single-branch --branch experiment/fs1000-top4-cross-attention \
  https://github.com/SpaceX3/skating-aqa.git skating-aqa-fs1000
```

Use a Python environment with PyTorch, NumPy and SciPy. The run guides specify the dataset splits, precomputed AST, TimeSformer and VideoMAE features, ARS checkpoints, and paths for building the reference cache. Replace the example paths with your own dataset and feature paths. The repository provides training and evaluation scripts. Data, extracted features, and checkpoints are distributed separately from these code snapshots.

## Acknowledgments

The long-range audiovisual branch builds on [Skating-Mixer](https://arxiv.org/abs/2203.03990) by Jingfei Xia and colleagues. See the [FineFS dataset repository](https://github.com/yanliji/FineFS-dataset) for dataset access and citation information.
