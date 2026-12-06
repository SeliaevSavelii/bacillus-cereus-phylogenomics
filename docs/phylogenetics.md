# Phylogenetic and Phylogenomic Analyses

This document describes the trees retained in this repository, the parameters recorded for them, and the limits of what they support. Parameters are taken from run logs and analysis project files in the source archive, not from the thesis narrative.

Cohort definitions are in [scope_and_cohorts.md](scope_and_cohorts.md).

## Analyses

| Analysis | Cohort | Tool | Thesis figure |
|---|---:|---|---|
| Whole-genome, 26 taxa | `types26` | UBCG alignment, MEGA tree | figure 4 |
| Whole-genome, 18 taxa | `wgs18` | UBCG | none |
| 16S rRNA | `marker16S` | MEGA | figure 1 |
| rho | `rho39` | MEGA | figure 2 |
| rpoB | `types26` | MEGA | figure 3 |
| recA | `recA26` | MEGA | none |

## UBCG runs

Two UBCG runs are retained. Both used codon alignment mode, a 50% filter, and retained 81 gene alignments, producing a concatenated alignment of 69,003 nucleotide positions.

| Run | Genomes | Log | Alignment | Trees |
|---|---:|---|---|---|
| 26-genome | 26 | `metadata/logs/ubcg_26_genomes.log` | `results/phylogenomics/ubcg_26_genomes_concatenated.fasta` | `ubcg_26_genomes_tree.nwk`, `ubcg_26_genomes_gsi81_tree.nwk` |
| 18-genome | 18 | `metadata/logs/ubcg_18_genomes.log` | `results/phylogenomics/ubcg_18_genomes_concatenated.fasta` | `ubcg_18_genomes_tree.nwk`, `ubcg_18_genomes_gsi81_tree.nwk` |

Each run produces two topologies. `concatenated` is the tree inferred from the concatenated alignment. `gsi81` carries gene support index values, where the number in the original filename records how many marker genes were retained.

The 81 value describes markers retained in these runs after filtering. The thesis separately describes the pipeline's 92-gene reference set. The two numbers are not interchangeable.

The 18-genome run does not correspond to any thesis figure. It covers the same cohort used for rearrangement and functional annotation work, so it is retained as supporting context.

## Thesis figure 4

The thesis attributes figure 4 to UBCG2 with Neighbor-joining. The archived evidence supports this, in two stages:

1. The 26-genome UBCG run produced `aligned_concatenated.fasta`.
2. That file was imported into MEGA. The MEGA alignment records its origin as `aligned_concatenated.fasta`, and the accompanying project file contains the tree parameters below.

Figure 4 therefore shows the MEGA Neighbor-joining tree, not the `ubcg_26_genomes_tree.nwk` topology that UBCG produced itself. Both are retained. They are built from the same alignment but by different methods and may differ.

## MEGA parameters

All four MEGA analyses record identical settings:

| Setting | Value |
|---|---|
| Statistical method | Neighbor-joining |
| Test of phylogeny | Bootstrap, 500 replicates |
| Model/method | Maximum Composite Likelihood |
| Substitutions type | Nucleotide |
| Rates among sites | Uniform |
| Gaps and missing data | Pairwise deletion |

Neighbor-joining is a distance method. It produces a single tree quickly but does not evaluate alternative topologies the way maximum likelihood or Bayesian methods do. Bootstrap percentages measure how consistently a grouping recurs under resampling; they do not measure whether the tree is correct, and low values indicate that a grouping is not resolved by the data.

## Marker-gene analyses

Marker genes were used because 16S rRNA alone does not separate several species in this group.

The 16S analysis covers 24 type strains. No MEGA project or exported tree file for it was found in the archive, so only the alignment, the input sequences, and the rendered figure are retained. Its parameters cannot be recovered.

The rho analysis is the broadest, covering 39 sequences including *Geobacillus*, *Paenibacillus*, and *Pseudomonas* outgroups. A second version of this alignment additionally contains *Enterococcus faecium*; the thesis figure corresponds to the version without it.

The rpoB analysis covers the same 26 named types as figure 4. The recA analysis also covers 26 taxa but does not appear in the thesis, so it is presented as supporting material.

## Repository contents

```
results/phylogenomics/     UBCG alignments and trees; MEGA 26-type alignment and project
results/marker_phylogeny/  16S, rho, rpoB, recA alignments and MEGA projects; 16S input sequences
figures/marker_phylogeny/  rendered rho, rpoB, and recA trees
figures/thesis/            figures 1 to 4 as they appear in the thesis
metadata/logs/             UBCG run logs
```

## Limitations

- The 16S analysis has no recorded parameters, and its archived input for *B. thuringiensis* is IAM 12077 (D16281) while figure 1 shows ATCC 10792 (NR 114581). The other 23 accessions match, so the figure may come from a slightly later run than the archived alignment.
- UBCG software versions are not recorded in the retained files. MEGA 11 was used for the MEGA trees, though no version string is embedded in the `.mtsx` or `.mas` files.
- MEGA `.mas` and `.mtsx` files are proprietary binary formats. They are retained because they are the original artifacts, but they require MEGA to open. The alignments are not additionally provided in an open format.
- Neighbor-joining trees from single marker genes describe the history of that gene. Treating any one of them as the history of the organisms requires additional argument, particularly in a group where horizontal transfer and recombination are documented.
- Bootstrap support values are visible in the rendered figures but are not extracted into any machine-readable file in this repository.
- Both UBCG runs report a concatenated length of 69,003 positions despite differing in taxon count. This is consistent with the same 81 marker genes being retained in both runs, but no independent confirmation of that is recorded in the logs.
