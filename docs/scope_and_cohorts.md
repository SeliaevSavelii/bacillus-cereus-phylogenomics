# Project Scope and Cohorts

This document defines what the project analysed and which set of organisms each analysis used. Every statement here is derived from files in the read-only source archive, not from the thesis narrative. Where the archived evidence and the thesis text disagree, both are recorded.

## Subject

The project studies the *Bacillus cereus* group, a set of closely related species that are difficult to separate by phenotype or by the 16S rRNA gene alone. The work combines phylogenetics, genome-similarity measurement, chromosome-structure comparison, functional annotation, and a k-mer embedding.

## Cohorts

The project does not use a single organism set. Different methods require different inputs, so seven analysis cohorts and three k-mer datasets are defined in `metadata/cohorts.tsv`, with per-organism membership in `metadata/cohort_membership.tsv`.

| Cohort | Members | Used for |
|---|---:|---|
| `wgs18` | 18 | UBCG phylogenomics, PaReBrick, PathogenFinder, VFDB |
| `types26` | 26 | whole-genome tree (figure 4), rpoB tree (figure 3) |
| `orthoani10` | 10 | OrthoANI heatmap and matrix |
| `similarity6` | 6 | dDDH, TETRA, ANI rerun |
| `marker16S` | 24 | 16S tree (figure 1) |
| `rho39` | 39 | rho tree (figure 2) |
| `recA26` | 26 | supporting recA tree |
| `kmer_bacillaceae` | 182 | kmer2vec embedding |
| `kmer_bacillus` | 91 | kmer2vec embedding |
| `kmer_cereus26` | 26 | kmer2vec embedding |

### Complete genomes (`wgs18`)

Eighteen complete chromosomes form the core genome-based cohort. All eighteen carry NCBI accessions and internal PaReBrick identifiers of the form `BACE.1224.000NN.1`, so rearrangement outputs can be traced back to named organisms.

### Named types (`types26`)

Twenty-six species define the taxonomic scope. At species level this cohort is a superset of `wgs18`: it contains all 18 species plus *B. clarus*, *B. dicomae*, *B. gaemokensis*, *B. hominis*, *B. mobilis*, *B. proteolyticus*, *B. sanguinis*, and *B. shihchuchen*.

At strain level it is not a superset. Of the 18 shared species, five use a different strain in each cohort.

| Species | `wgs18` | `types26` |
|---|---|---|
| *B. bombysepticus* | F12 | USHLN022 |
| *B. manliponensis* | jeju3-1 | JCM 15802 |
| *B. nitratireducens* | BM02 | 4049 |
| *B. paramobilis* | N24509 | ILBB166 |
| *B. paramycoides* | JYZ-SD5 | NH24A2 |

Two further entries differ only in how the strain is written, not in identity: *B. anthracis* `'Ames Ancestor'` versus `Ames Ancestor`, and *B. mycoides* `BPN36-3` versus `BPN36/3`. The membership table preserves each label exactly as it appears in its source file rather than normalising it.

Species-level statements therefore transfer between these cohorts, but strain-level statements do not.

### Similarity cohorts (`orthoani10`, `similarity6`)

These two cohorts are distinct and only partly overlap. `orthoani10` includes *B. anthracis*, *B. bombysepticus*, *B. cytotoxicus*, and *B. pseudomycoides*, which are absent from `similarity6`. *B. weihenstephanensis* WSBC 10204 appears in both similarity cohorts but is absent from `wgs18`.

### Marker cohorts (`marker16S`, `rho39`, `recA26`)

The 16S cohort holds 24 type-strain sequences, two fewer than `types26`: *B. bombysepticus* and *B. shihchuchen* have no 16S entry in the archive.

The rho cohort is the broadest and is not restricted to the *B. cereus* group. Its 39 sequences are organised in the source alignment as 15 "our" *Bacillus*, 21 "other" *Bacillus*, and 3 outgroups (*Geobacillus*, *Paenibacillus*, *Pseudomonas*). A second alignment additionally contains *Enterococcus faecium* SRR24; the thesis figure corresponds to the version without it. Because *Pseudomonas* is not a member of Bacillaceae, this cohort should be described as *Bacillus* plus outgroups rather than as a Bacillaceae subset.

The recA cohort mirrors `types26` but does not correspond to any thesis figure, so it is retained as supporting analysis.

### K-mer datasets

The k-mer work uses three nested public collections: 182 Bacillaceae genomes, 91 *Bacillus* genomes, and 26 *B. cereus* group genomes. These counts match the thesis text exactly.

## Two *B. cereus* reference strains

The most consequential scope fact is that the project uses two different *B. cereus* genomes, and which one applies depends on the analysis.

| Reference | Accession | Analyses |
|---|---|---|
| FORC_047 | CP017060 | `wgs18`, `types26`, `orthoani10`, rpoB, rho, recA |
| ATCC 14579 | CP138336 | `similarity6`, `marker16S`, `kmer_cereus26` |

This explains the strain difference in the thesis comparison table: the ANI column was taken from the OrthoANI run, which used FORC_047, while the dDDH column came from the six-genome cohort, which used ATCC 14579. Both values are correct with respect to their own source, even though the table lists ATCC 14579 for both.

A rerun of the six-genome cohort with ATCC 14579 is available. Its values differ for every pair involving *B. cereus* and are identical for every pair that does not, which confirms the explanation above.

Any statement combining ANI with dDDH or TETRA must therefore name the strain used for each measurement.

## Known discrepancies

- The Bacillaceae k-mer set contains 182 files spanning 56 distinct genus names, excluding *Bacillus*, which is stored separately. The thesis text states 55 genera (a counting discrepancy); the verified value of 56 is used here.
- Thesis figure 1 labels *B. thuringiensis* as ATCC 10792 (NR 114581), while the archived 16S input for that species is IAM 12077 (D16281). The other 23 accessions match. The figure may derive from a slightly later run than the archived alignment.
- Thesis figure 4 is captioned as a whole-genome tree and attributed to UBCG2 with Neighbor-joining. It shows 26 taxa, so it does not come from the 18-genome UBCG run. It comes from a separate 26-genome UBCG run whose concatenated alignment was imported into MEGA and used to build a Neighbor-joining tree. Both UBCG runs are retained and documented separately.
