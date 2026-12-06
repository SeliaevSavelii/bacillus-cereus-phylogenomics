# K-mer Embedding Analysis

This document covers the kmer2vec work: what the pipeline does, which parts can be rerun, and what the resulting figure supports.

## What the method does

The approach borrows a technique from natural language processing. A **word embedding** assigns each word a vector of numbers such that words appearing in similar contexts receive similar vectors. **Word2Vec** is the algorithm that learns those vectors.

Here the "words" are **k-mers**, short DNA substrings of fixed length, and a genome is the "sentence". Each genome is then summarised as a single vector, and genomes with similar k-mer usage end up close together. **t-SNE** projects those high-dimensional vectors into two dimensions for plotting; it preserves local neighbourhoods, so tight clusters are meaningful while absolute positions and distances between distant clusters are not.

## Pipeline as recorded in the notebook

| Stage | Detail |
|---|---|
| Input assembly | genome FASTA files concatenated into `seqdump.txt`, IUPAC ambiguity codes removed |
| Tokenisation | k = 4, every overlapping 4-mer written space-separated |
| Embedding | Word2Vec skip-gram, `vector_size=100`, `window=24`, `epochs=1`, `negative=5`, `sample=0.001`, `min_count=1`, `workers=20`, `seed=0` |
| Genome vector | mean and variance of that genome's k-mer vectors, concatenated to 200 dimensions |
| Distances | pairwise Euclidean distance matrix written to `results.txt` |
| Projection | t-SNE, `n_components=2`, `perplexity=30`, `random_state=42` |

The saved artifacts confirm these settings: `vectors.npy` has shape (299, 200), which is the 100-dimensional mean concatenated with the 100-dimensional variance, and the model file contains a 4-mer vocabulary.

The filenames `5.txt` and `5_txt_word2vec.model` suggest an earlier run with k = 5. The retained model contains 4-mers, so the names are legacy and do not describe the retained artifacts.

## Dataset

299 genomes in three folders: 182 Bacillaceae, 91 *Bacillus*, and 26 *B. cereus* group. `results.txt` confirms the same 299 entries and split.

These labels are **nested**, not mutually exclusive. The *B. cereus* group is part of *Bacillus*, which is part of Bacillaceae. In practice the first two labels mean "other Bacillaceae genera" and "other *Bacillus* species". Separation between those two categories is therefore not expected, and its absence is not a negative result.

## Reproducibility

**The figure can be regenerated.** Rebuilding it from `vectors.npy` and `group_labels.pkl` alone using the notebook's t-SNE settings reproduces the clustering structure of the retained figure.

The rebuild is not pixel-identical. t-SNE is seeded at `random_state=42`, so it is deterministic for a given library version, but scikit-learn's implementation changes between releases and the version used originally is not recorded. Structure is reproducible; exact coordinates are not.

**Retraining is not possible.** Two independent obstacles:

- `seqdump.txt`, the concatenated input, is not in the archive. The k-mer text file and the corpus cannot be rebuilt without it, though it could in principle be regenerated from the public genome collection.
- Even with the input, `workers=20` makes gensim's Word2Vec training non-deterministic regardless of `seed=0`, because parallel workers update the model in a non-fixed order. The saved model could not be reproduced exactly.

The practical consequence is that the retained model and vectors are the authoritative artifacts. Anything derived from them is reproducible; the training step itself is not.

## What the figure shows

The retained figure is a t-SNE scatter of all 299 genomes coloured by folder. It is a projection of the full 200-dimensional space, not a slice of it: t-SNE uses every dimension to place each genome in two dimensions. The notebook's axis limits are commented out, so the plot autoscales to include every point, and an independent rebuild spans a comparable range. No subset of points or dimensions was selected for display.

The *B. cereus* group forms a distinct cluster. The other two categories are thoroughly intermixed.

Measuring this directly in the 200-dimensional space, before any projection:

| Group | Mean within-group distance | Mean distance to others | Ratio |
|---|---:|---:|---:|
| *B. cereus* group | 0.013 | 0.068 | 0.19 |
| *Bacillus* | 0.063 | 0.067 | 0.94 |
| Bacillaceae | 0.065 | 0.066 | 0.98 |

The *B. cereus* group is genuinely compact: its members sit roughly five times closer to each other than to everything else. For the other two categories the within-group and between-group distances are nearly equal, which is expected because the three labels are nested (*B. cereus* group within *Bacillus* within Bacillaceae) rather than disjoint. The embedding therefore isolates the *B. cereus* group from the wider family, while qualitative comparison with the *rho* gene tree provides independent phylogenetic context.

## Limitations

- With k = 4 there are only 256 possible tokens. Word2Vec is designed for large vocabularies where context is informative; a 256-word vocabulary trained for a single epoch is an unusual application, and the resulting vectors may capture little beyond k-mer frequency.
- Summarising a genome by the mean and variance of its k-mer vectors discards sequence order almost entirely. The genome vector is close to a compositional statistic, so results should be interpreted as reflecting k-mer usage rather than genome structure.
- t-SNE distances between separated clusters carry no quantitative meaning. Only the existence and compactness of clusters should be read from the figure, which is why the distance table above is computed in the original space.
- The notebook derives from a published iGEM project and was modified for memory efficiency; the accompanying note records that results differ slightly from the original implementation.
- Software versions for gensim, scikit-learn, and numpy are not recorded, and the notebook installs packages without pinning versions.
- `group_labels.pkl` is a Python pickle. It has been verified to contain only strings without executing it, though pickles should generally be loaded only from trusted sources.

## Repository contents

```
notebooks/kmer2vec.ipynb            the analysis notebook as archived
results/kmer/vectors.npy            299 x 200 genome vectors
results/kmer/group_labels.pkl       299 group labels
results/kmer/word2vec.model         trained 4-mer embedding model
results/kmer/results.txt            genome names and pairwise distance matrix
figures/kmer/kmer2vec_projection.png  the t-SNE figure used in the thesis
docs/kmer_provenance.md             the original upstream note
```

`kmer_provenance.md` is preserved exactly as archived, so its embedded image link still points at the original file layout rather than at `figures/kmer/`.

The 299 input genome files are recorded in the artifact manifest as external archive material and are not committed here.
