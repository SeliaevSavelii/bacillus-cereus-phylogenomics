# Genome Rearrangement Analysis

This document covers the synteny block and rearrangement work: how the blocks were built, what PaReBrick reported, and what the three thesis figures do and do not show.

Cohort definitions are in [scope_and_cohorts.md](scope_and_cohorts.md).

## What the analysis does

A **synteny block** is a genome segment recognised as the same conserved region across genomes. Representing each genome as an ordered, oriented list of block identifiers turns chromosome comparison into a comparison of sequences of blocks, which makes inversions, insertions, deletions, and duplications visible.

**PaReBrick** takes two inputs: genomes represented as block permutations, and a phylogenetic tree. For each block adjacency it assigns every strain a character state, then tests whether that pattern can be explained by a single change on one branch of the tree. A pattern that cannot is reported as potentially parallel, meaning the same change appears to have arisen independently in separate lineages, and is scored accordingly.

PaReBrick distinguishes **balanced** rearrangements, which change block order or orientation without changing copy number, from **unbalanced** ones, which change block presence or copy number.

The tool does not reconstruct ancestral genomes or evolutionary scenarios. Its own publication states this explicitly, and it matters for interpreting the figures below.

## Workflow

The recorded commands are in `metadata/commands/rearrangement_workflow.txt`.

| Stage | Tool | Recorded parameters |
|---|---|---|
| Annotation and pangenome | PanACoTA | `--threads 8`, cluster prefix `BACE` |
| Tree | PanACoTA with FastTreeMP | version 1.4.0, on `BACE.nucl.grp.aln` |
| Whole-genome alignment | SibeliaZ | `-k 15 -a 500 -n -t 32` |
| Block construction | maf2synteny | `-b 3000`, fine levels `30 150`, `100 500`, `500 1500` |
| Rearrangement analysis | PaReBrick | invocation not recorded |

The tree supplied to PaReBrick came from PanACoTA with FastTree, not from UBCG. This is a separate tree from the ones in [phylogenetics.md](phylogenetics.md), and rearrangement results are conditional on it.

## What a character is

Each of the 39 balanced characters corresponds to one junction between two synteny blocks that most genomes share. For every genome the junction is assigned a state: the adjacency is intact, it is broken by an inversion, one of its blocks is absent, or it is broken in a way that no single inversion explains.

A character is **tree-consistent** when its pattern across the 18 genomes can be produced by a single change on one branch of the supplied tree. It is **parallel** when the same state appears in lineages that do not share a recent common ancestor, which implies the change arose more than once independently. Parallel events are the tool's main target because independent recurrence suggests a repeatable cause rather than chance.

In this dataset no balanced character is parallel. Deviations are concentrated in four genomes and are almost entirely private to a single genome, so no state recurs in separated parts of the tree.

## Run summary

| Quantity | Value |
|---|---|
| Strains | 18 |
| Synteny blocks | 188 |
| Unique one-copy blocks | 27 |
| Mean block coverage of genomes | 8.38% |
| Mean coverage by common one-copy blocks | 2.96% |
| Balanced characters | 39, of which 33 tree-consistent (84.6%) |
| Unbalanced characters | 188 in 121 clusters |
| Total runtime | 98 seconds |

Two features of this run deserve emphasis.

**Coverage is low.** Blocks common to all genomes and present in one copy cover about 3% of each genome on average, and the full block set covers only 8.4%. The balanced analysis therefore compares roughly 160 kilobases of a genome of about 5.4 megabases. Conclusions drawn from these blocks describe a small, conserved skeleton, not overall genome architecture. Whether coverage this low is expected for this block-construction setting is not documented in the retained files.

**No parallel inversions were detected.** Every one of the 39 balanced characters has a parallel rearrangement score of zero. Six have a nonzero parallel break score. PaReBrick's central purpose is identifying parallel rearrangements, and in this dataset it found none among balanced events.

**Two genomes are draft assemblies.** Sixteen of the eighteen genomes are closed complete chromosomes. *B. pseudomycoides* (CM000745) and *B. thuringiensis* (CM000753) are whole genome shotgun assemblies. In a draft assembly the relative order and orientation of contigs is often undetermined, so apparent inversions and adjacency breaks may reflect assembly limitations rather than biology. The PaReBrick publication raises the same caution about gap closure and assembly inaccuracy.

These two genomes are also structural outliers. Counting how many of the 39 balanced characters each genome deviates at, *B. pseudomycoides* deviates at 37 and *B. thuringiensis* at 19, while twelve of the eighteen genomes deviate at none. Assembly quality is not the only factor, since *B. cytotoxicus* at 29 and *B. manliponensis* at 28 are complete genomes and are independently understood to be divergent members of the group.

The *B. thuringiensis* case is the least easily explained by biology. It carries 19 deviations while being among the most sequence-similar genomes in the set, at 98.35% OrthoANI to *B. cereus*, whereas *B. pacificus* and *B. paranthracis* at 96.21% deviate at 2 each. Sequence identity and block arrangement are independent measurements, so a mismatch of this size is possible in principle. It is also the signature expected from contig ordering and orientation ambiguity in a draft assembly, which alters arrangement while leaving nucleotide identity untouched. The two draft assemblies additionally share four derived states with each other. None of this is proof of artifact, but rearrangement calls involving these two genomes should not be treated as established biology without assembly-level checking.

## The three thesis figures

The figures are retained as `figures/thesis/fig06`, `fig07`, and `fig08`. The evidence below is derived from the character tables and statistics in `results/rearrangements/`, with strain names resolved through `metadata/parebrick_strain_labels.csv`.

### Figure 6, block 25 neighbourhood

Block 25 is present exactly once in all 18 genomes. Seventeen genomes place it between blocks 24 and 26, while *B. thuringiensis* differs in its immediate downstream neighbour at this locus.

Across all 39 balanced characters, deviations from the common arrangement are concentrated in four genomes: *B. pseudomycoides* deviates at 37 characters, *B. cytotoxicus* at 29, *B. manliponensis* at 28, and *B. thuringiensis* at 19, while *B. cereus* and *B. pacificus* deviate at 2 each and the remaining twelve genomes at none. *B. cereus* and *B. thuringiensis* share no derived rearrangement state in this set, so these characters do not by themselves link the two species; evidence for their close relationship comes from genome-similarity metrics and phylogenetic trees rather than from synteny block order.

### Figure 7, adjacency 80h-81t

Sixteen genomes retain this adjacency. *B. pseudomycoides* carries an inversion-associated state involving adjacency 79h-80t, and *B. thuringiensis* carries a complex break at the same adjacency. The character is not consistent with the tree, its parallel rearrangement score is zero, and it has two parallel breaks.

Because both deviating genomes are draft shotgun assemblies, an assembly-order explanation cannot be excluded from these files alone, and a single locus does not by itself establish phylogenetic position.

### Figure 8, adjacency 52h-53t

Thirteen genomes retain this adjacency. Five do not, because a constituent block is absent: *B. cereus*, *B. cytotoxicus*, *B. manliponensis*, *B. pacificus*, and *B. pseudomycoides*. The pattern is consistent with the supplied tree.

Because PaReBrick does not reconstruct ancestral states, block absence here is equally consistent with loss in these lineages or gain elsewhere and cannot identify an ancestral taxon.

## Repository contents

```
results/rearrangements/balanced_stats.csv        39 balanced characters with scores
results/rearrangements/balanced_characters/      per-event character state tables
results/rearrangements/unbalanced_stats.csv      188 blocks in 121 clusters
results/rearrangements/parebrick_input_tree.nwk  the tree PaReBrick was given
results/rearrangements/preprocessed_data/        block coordinates and permutations
metadata/parebrick_strain_labels.csv             BACE identifiers to strain names
metadata/logs/parebrick.log                      run log
metadata/logs/panacota_fasttree.log              tree construction log
metadata/commands/rearrangement_workflow.txt     recorded workflow commands
figures/thesis/fig06, fig07, fig08               the three figures used in the thesis
```

The 154 per-block neighbourhood figures and the full 243-file unbalanced output are recorded in the artifact manifest as external archive material and are not committed here.

## Limitations

- Blocks common to all genomes cover roughly 3% of each genome, so results describe a small conserved fraction rather than whole-genome architecture.
- Every result is conditional on the supplied PanACoTA/FastTree tree. A different tree could change which characters count as consistent.
- Block identity depends on SibeliaZ and maf2synteny parameters, in particular the 3000 base minimum block size. Different settings would produce a different block set and different adjacencies.
- The PaReBrick invocation itself is not recorded, and no tool version is captured for SibeliaZ, maf2synteny, badlon, or PaReBrick.
- The run log reports 43.7% consistency for unbalanced rearrangements. That figure could not be reproduced from the retained statistics table, which gives 103 of 188 blocks consistent (54.8%) or 41 of 121 clusters fully consistent (33.9%). The balanced figure of 84.6% does reproduce exactly as 33 of 39. The definition behind the unbalanced percentage is not documented, so the log value is reported here but not treated as verified.
- Rearrangement calls can be produced by assembly artifacts as well as by biology. *B. pseudomycoides* and *B. thuringiensis* are draft shotgun assemblies, and none of the events here have been checked against read-level evidence.
- The unbalanced characters are dominated by block presence and copy number, which in bacteria largely reflects accessory content such as prophages and mobile elements. Such content is frequently transferred horizontally, which is the expected reason for its low agreement with the tree, and it is a poor basis for inferring relationships.
