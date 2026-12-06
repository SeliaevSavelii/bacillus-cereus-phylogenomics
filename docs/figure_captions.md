# Figure Captions

Captions for every figure retained in this repository. Thesis figure numbers follow the original document. Each entry states what the figure shows and, where relevant, what it does not establish.

## Thesis figures

### Figure 1 — 16S rRNA gene tree

`figures/thesis/fig01_16S_tree.png`

Phylogenetic tree of group type strains based on the 16S rRNA gene. 24 type strains, each labelled with its accession.

Uses *B. cereus* ATCC 14579. The alignment and input sequences are retained as `results/marker_phylogeny/16S_alignment.mas` and `16S_sequences/`, but no MEGA project was found, so the tree-building parameters for this figure are unknown. The archived input for *B. thuringiensis* is IAM 12077 (D16281) while the figure shows ATCC 10792 (NR 114581); the other 23 accessions match.

### Figure 2 — *rho* gene tree, group level

`figures/thesis/fig02_rho_tree.png`

Phylogenetic tree of the 26 named types based on the *rho* transcription termination factor gene, labelled with NZ accessions.

The alignment and MEGA project behind this figure are **not present in the archive**. It is retained as a rendered image only. It is a different analysis from the wider *rho* tree in `figures/marker_phylogeny/rho_tree.pdf`, which covers 39 sequences including outgroups.

### Figure 3 — *rpoB* gene tree

`figures/thesis/fig03_rpoB_tree.png`

Phylogenetic tree of the 26 named types based on *rpoB*, encoding the beta subunit of DNA-dependent RNA polymerase. Uses *B. cereus* FORC_047.

Built in MEGA by neighbour-joining with 500 bootstrap replicates and Maximum Composite Likelihood distances. Alignment and project retained.

### Figure 4 — whole-genome tree

`figures/thesis/fig04_whole_genome_tree.png`

Phylogenetic tree of the 26 named types based on complete genomes.

Produced in two stages: UBCG generated a concatenated alignment of 81 marker genes across 26 genomes (69,003 positions), which was then imported into MEGA and used to build a neighbour-joining tree with 500 bootstrap replicates. Both the UBCG run and the MEGA project are retained. UBCG also produced its own tree from the same alignment, kept separately as `results/phylogenomics/ubcg_26_genomes_tree.nwk`; the two are built from identical data by different methods and may differ.

### Figure 5 — OrthoANI heatmap

`figures/genome_similarity/orthoani_10genome_heatmap.png`

Heatmap of OrthoANI values across the 10-genome cohort. Uses *B. cereus* FORC_047.

Displays OrthoANI only. The corresponding numeric matrix is `results/genome_similarity/orthoani_matrix.csv`.

### Figure 6 — block 25 neighbourhood

`figures/thesis/fig06_block25_neighbourhood.pdf`

Genomic context of synteny block 25 in each of the 18 genomes, showing the blocks immediately upstream and downstream.

Block 25 is single-copy in all 18 genomes. Seventeen place it between blocks 24 and 26; *B. thuringiensis* differs at this locus. The figure shows one junction and does not measure overall similarity between any pair of genomes.

### Figure 7 — adjacency 80h-81t

`figures/thesis/fig07_event04_inversion.pdf`

Phylogenetic tree coloured by character state for the junction between block ends 80h and 81t.

Sixteen genomes retain the adjacency. *B. pseudomycoides* shows an inversion-associated state and *B. thuringiensis* a complex break. Both are draft shotgun assemblies, so an assembly explanation cannot be excluded. A single rearrangement does not establish a phylogenetic position.

### Figure 8 — adjacency 52h-53t

`figures/thesis/fig08_event20_missing_block.pdf`

Phylogenetic tree coloured by character state for the junction between block ends 52h and 53t.

Thirteen genomes retain the adjacency. Five do not, because a constituent block is absent: *B. cereus*, *B. cytotoxicus*, *B. manliponensis*, *B. pacificus*, and *B. pseudomycoides*. The pattern is consistent with the tree. It does not identify which state is ancestral, and PaReBrick does not reconstruct ancestral states.

### Figure 9 — k-mer projection

`figures/kmer/kmer2vec_projection.png`

t-SNE projection of 299 genomes represented as 200-dimensional k-mer vectors, coloured by dataset folder. All points and all dimensions contribute; the figure is not a cropped or selected view.

The *B. cereus* group forms a distinct cluster. The Bacillaceae and *Bacillus* categories are intermixed, which is expected because the three labels are nested rather than disjoint. t-SNE preserves local neighbourhoods only; distances between separated clusters carry no quantitative meaning.

### Figure 10 — *rho* gene tree, family level

Not retained as a separate thesis image. The closest retained artifact is `figures/marker_phylogeny/rho_tree.pdf`, described below.

## Additional retained figures

### OrthoANI heatmap, ATCC 14579 cohort

`figures/genome_similarity/orthoani_atcc14579_heatmap.png`

Heatmap of OrthoANI values across the 6-genome cohort using *B. cereus* ATCC 14579. Produced after the original thesis to resolve which *B. cereus* strain underlies the comparison table. Values match `orthoani_atcc14579_pairs.csv`.

### *rho* tree, 39 sequences

`figures/marker_phylogeny/rho_tree.pdf`

Neighbour-joining tree of 39 *rho* sequences: 15 *B. cereus* group members, 21 other *Bacillus* species, and *Geobacillus*, *Paenibacillus*, and *Pseudomonas* outgroups. 500 bootstrap replicates.

Because *Pseudomonas* is not a member of Bacillaceae, this is best described as a *Bacillus* tree with outgroups rather than a family tree.

### *recA* tree

`figures/marker_phylogeny/recA_tree.pdf`

Neighbour-joining tree of the 26 named types based on *recA*, with 500 bootstrap replicates. This analysis does not appear in the thesis and is retained as supporting material.

## Reading bootstrap values

Bootstrap percentages on these trees indicate how often a grouping recurs when the alignment is resampled. High values mean the data consistently support that grouping; low values mean it is not resolved. They do not measure whether the tree is correct, and a well-supported gene tree still describes the history of that gene rather than of the organisms.
