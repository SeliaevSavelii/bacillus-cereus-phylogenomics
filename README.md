# Genomics and Phylogenomics of the *Bacillus cereus* Group

A curated repository of a completed Master's thesis in computational genomics. It contains the analysis outputs, their provenance, and documentation of what each result does and does not support.

The *Bacillus cereus* group contains species that are difficult to tell apart. Some cause food poisoning or anthrax, others are used as agricultural insecticides or livestock probiotics, and several cannot be separated by the 16S rRNA gene that normally identifies bacteria. This project asked how well genome-scale methods separate them.

## What was done

Eighteen complete chromosomes and up to 26 named species were analysed with five independent approaches: marker-gene and whole-genome phylogenetics, overall genome similarity, chromosome rearrangement analysis, virulence factor screening, and a k-mer embedding.

```mermaid
flowchart TD
    G[Public genome assemblies<br/>NCBI accessions] --> P[Phylogenetics<br/>UBCG, MEGA]
    G --> S[Genome similarity<br/>OAT, GGDC, JSpeciesWS]
    G --> R[Chromosome structure<br/>PanACoTA, SibeliaZ, PaReBrick]
    G --> F[Functional annotation<br/>PathogenFinder, VFDB]
    G --> K[K-mer embedding<br/>Word2Vec, t-SNE]

    P --> P1[trees for 16S, rho, rpoB,<br/>and whole genomes]
    S --> S1[OrthoANI, dDDH, TETRA<br/>per genome pair]
    R --> R1[synteny blocks and<br/>rearrangement characters]
    F --> F1[pathogenicity prediction and<br/>virulence gene presence]
    K --> K1[genome vectors and<br/>2-D projection]
```

## Main results

**No single measure resolves the group.** Applying the species criteria used in this project (OrthoANI > 95%, dDDH > 70%, TETRA above the JSpeciesWS cutoff of 0.999), only one pair of the fifteen tested satisfies all three: *B. mycoides* and *B. weihenstephanensis*. That pair is already accepted as a single species, which makes it a useful check that the criteria behave as expected.

Two further pairs are close but each fails a different criterion. *B. cereus* and *B. thuringiensis* clear OrthoANI and dDDH but fall below the TETRA cutoff. *B. pacificus* and *B. paranthracis* clear OrthoANI and TETRA but fall below dDDH at 66.7%. Reporting that disagreement is more accurate than declaring either pair conspecific.

**16S is insufficient, and marker genes help.** Trees were built from 16S rRNA, *rho*, and *rpoB*, and from concatenated whole genomes. The whole-genome trees rest on 81 marker genes and a 69,003-position alignment.

**Chromosome organisation is broadly conserved.** Of 39 balanced rearrangement characters, 33 are consistent with the phylogeny. No parallel inversions were detected. Deviations concentrate in four genomes, two of which are draft assemblies where apparent rearrangements may be artifacts.

**Pathogenicity prediction does not discriminate here.** PathogenFinder calls 17 of 18 genomes human pathogens, including a strain sold as a livestock feed additive. Virulence screening shows *B. cereus* and *B. thuringiensis* share an identical detected repertoire of enterotoxin, haemolysin, and iron-acquisition genes.

**The k-mer embedding isolates the group.** In the 200-dimensional embedding, *B. cereus* group genomes sit about five times closer to each other than to other Bacillaceae.

## Skills demonstrated

| Area | Evidence in this repository |
|---|---|
| Comparative genomics | OrthoANI, dDDH, and TETRA across two cohorts, reconciled value by value in `results/genome_similarity/similarity_comparison.tsv` |
| Phylogenetics | marker-gene and 81-gene whole-genome trees, with parameters recovered from the analysis files |
| Bioinformatics pipelines | UBCG2, PanACoTA, SibeliaZ, maf2synteny, and PaReBrick, with recorded commands in `metadata/commands/` |
| Python and machine learning | Word2Vec embeddings and t-SNE in `notebooks/kmer2vec.ipynb`, adapted to reduce memory use |
| Data provenance | a checksummed manifest of 72 artifacts, verified copies, and documented cohort definitions |
| Methodological rigor | cross-checking outputs across complementary methods and documenting cohort, assembly, and tool limitations |

The last two rows are directly transferable to clinical and research data work: defining exact cohorts, tracing every reported number to its source file, and evaluating where a method is or is not informative.

## Repository layout

| Path | Contents |
|---|---|
| `docs/` | methods and interpretation, one document per analysis |
| `results/` | machine-readable outputs, raw and summarised |
| `figures/` | thesis figures and rendered trees |
| `metadata/` | cohorts, accessions, run logs, commands |
| `notebooks/` | the k-mer analysis notebook |
| `ARTIFACT_MANIFEST.tsv` | provenance for all 72 artifacts |

Start with [docs/scope_and_cohorts.md](docs/scope_and_cohorts.md), which defines which organisms each analysis used. Then read the analysis document for the area of interest:

- [Phylogenetics](docs/phylogenetics.md)
- [Genome similarity](docs/genome_similarity.md)
- [Rearrangements](docs/rearrangements.md)
- [Functional annotation](docs/functional_annotation.md)
- [K-mer analysis](docs/kmer_analysis.md)
- [Figure captions](docs/figure_captions.md)
- [Software, references, and acknowledgments](docs/references.md)

## Provenance

Every artifact is recorded in [ARTIFACT_MANIFEST.tsv](ARTIFACT_MANIFEST.tsv) with its original path, byte size, SHA-256 checksum, analysis cohort, and destination. Files were copied from the original analysis archive without modification and verified against their recorded checksums; directory-level entries use a SHA-256 digest of the sorted per-file checksums.

## Reproducibility

Reproducibility varies by analysis and is stated honestly in each document rather than claimed in general.

| Analysis | Status |
|---|---|
| Genome similarity | Values reproduce from the retained exports |
| Phylogenetics | Trees and alignments retained; MEGA parameters recorded |
| Rearrangements | Outputs retained with the input tree and label map; tool versions not recorded |
| Functional annotation | Outputs retained; database release not recorded |
| K-mer | Figure regenerates from saved vectors and labels; retraining is not possible |

Two limits are worth stating plainly. The k-mer model cannot be retrained, because the concatenated input is missing and training used 20 parallel workers, which makes results non-deterministic regardless of the random seed. Software versions are largely unrecorded in the output files, which limits exact reproduction.

## Data, citation, and licensing

All genome sequences are public NCBI assemblies, listed with accessions in `metadata/cohort_membership.tsv`. Raw sequence downloads are not committed; they can be retrieved from the accessions.

Original documentation, notebooks, tables, and metadata in this repository are licensed under the **MIT License** (see [LICENSE](LICENSE)). **Third-party exclusion:** VFDB-derived outputs in `results/functional_annotation/vfdb_raw/` and `results/functional_annotation/vfdb_presence.tsv` are excluded from the MIT grant and remain under **CC BY-NC 4.0** (non-commercial research/academic use with attribution to VFDB; see [ATTRIBUTION.txt](results/functional_annotation/vfdb_raw/ATTRIBUTION.txt)).

Citation metadata is provided in [CITATION.cff](CITATION.cff). Primary citations for all bioinformatics tools, databases, and methods used are listed in [docs/references.md](docs/references.md).

## Original thesis

The full thesis text, in Russian, is preserved at [docs/thesis_original_ru.md](docs/thesis_original_ru.md). It is the source for all reported conclusions and is retained unmodified. Its numbered citations resolve to [docs/thesis_bibliography.md](docs/thesis_bibliography.md).
