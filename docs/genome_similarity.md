# Genome Similarity Analyses

This document covers the overall genome relatedness measures: OrthoANI, dDDH, and TETRA. Values are taken from tool exports in the source archive. Where the thesis reports a number, it is compared against its export rather than restated.

Cohort definitions are in [scope_and_cohorts.md](scope_and_cohorts.md).

## Measures

**ANI** (Average Nucleotide Identity) is the mean nucleotide identity across orthologous regions shared by two genomes. **OrthoANI** is a variant that fragments both genomes and compares only reciprocally best-matching fragments, which makes results less dependent on which genome is treated as the query. Both are reported as percentages.

**dDDH** (digital DNA-DNA hybridization) estimates the value that a laboratory DNA-DNA hybridization experiment would produce, using genome sequence alone. It is computed here by GGDC, which derives a distance between genomes and converts it to a DDH-like percentage using a model fitted to real hybridization data. GGDC reports three formulas; formula 2 is the recommended one and is the basis for the values below.

**TETRA** compares the frequencies of all four-nucleotide words between two genomes, producing a correlation-like value close to 1 for similar genomes. It does not depend on alignment.

These measures are commonly used together because they behave differently: ANI saturates among very close genomes, dDDH is more sensitive in that range, and TETRA is alignment-free.

## Tools

| Measure | Tool | Recorded detail |
|---|---|---|
| OrthoANI, original ANI | OAT | version 0.93.1 (not embedded in CSV exports) |
| dDDH | GGDC | program `GBDP2_BLASTPLUS`, submissions dated 24-25 May 2025 |
| TETRA | JSpeciesWS | exports available for both cohorts |

## Two *B. cereus* references

The project measured similarity twice with different *B. cereus* genomes, and the thesis comparison table mixes them.

| Run | *B. cereus* genome | Cohort | Files |
|---|---|---|---|
| OrthoANI, 10 genomes | FORC_047 (CP017060) | `orthoani10` | `orthoani_matrix.csv`, `orthoani_pairs.csv`, `orthoani_10genome_heatmap.png` |
| OrthoANI rerun, 6 genomes | ATCC 14579 (CP138336) | `similarity6` | `orthoani_atcc14579_*.csv`, `orthoani_atcc14579_heatmap.png` |
| GGDC dDDH | ATCC 14579 | `similarity6` | `ggdc_raw/` |

`results/genome_similarity/similarity_comparison.tsv` places these side by side. It is generated from the exports in this directory together with the thesis table, and it holds one row per genome pair with separate columns for each source.

Two checks confirm the reconstruction. All 15 thesis ANI values match the FORC_047 export when rounded to two decimals, and all 15 thesis dDDH values match GGDC formula 2 when rounded to one decimal. The five pairs involving *B. cereus* differ between the two runs; the other ten are identical.

The practical consequence is that the thesis table's ANI column describes FORC_047 while its dDDH column describes ATCC 14579, even though the table names ATCC 14579 for both. The most affected value is *B. cereus* versus *B. thuringiensis*, which is 98.35% with FORC_047 and 96.83% with ATCC 14579.

## Species-threshold assessment

The thesis states the criteria OrthoANI > 95%, dDDH > 70%, and TETRA > 0.99. Applying those to the cohort-correct ATCC 14579 values, and alongside them the stricter TETRA cutoff that JSpeciesWS itself applies, gives:

| Pair | OrthoANI | dDDH | TETRA | Thesis criteria | JSpeciesWS cutoff |
|---|---:|---:|---:|:---:|:---:|
| *B. mycoides* / *B. weihenstephanensis* | 97.76 | 78.9 | 0.99930 | 3 of 3 | **3 of 3** |
| *B. cereus* / *B. thuringiensis* | 96.83 | 71.4 | 0.99880 | 3 of 3 | 2 of 3 |
| *B. pacificus* / *B. paranthracis* | 96.21 | 66.7 | 0.99938 | 2 of 3 | 2 of 3 |

All remaining 12 pairs fail both the OrthoANI and dDDH criteria.

Under the service's own cutoff, only *B. mycoides* and *B. weihenstephanensis* satisfy all three measures. That is also the pair whose union into a single species is already accepted, which gives the criteria a useful reference point: the one pair that passes everything is the one taxonomy has already merged.

The other two pairs each fail a different measure. *B. cereus* and *B. thuringiensis* clear OrthoANI and dDDH but sit below the TETRA cutoff at 0.9988. *B. pacificus* and *B. paranthracis* clear OrthoANI and TETRA but fall below the dDDH threshold at 66.7%.

The first two pairs meet all three criteria. The third does not: its dDDH of 66.7% falls below the 70% threshold the thesis itself cites.

### Which TETRA threshold applies

TETRA has two thresholds in play, and they give different answers.

The thesis uses TETRA > 0.99. JSpeciesWS, the service that produced the values, labels its own output as above cutoff at > 0.999, in range at > 0.989, and below cutoff at < 0.989.

| Criterion | Pairs passing (6-genome cohort) | Observed range |
|---|:---:|---|
| TETRA > 0.99, thesis threshold | 15 of 15 | 0.99724 to 0.99938 |
| TETRA > 0.999, JSpeciesWS cutoff | 2 of 15 | as above |
| OrthoANI > 95% | 3 of 15 | 89.52 to 97.76 |
| dDDH > 70% | 2 of 15 | 37.9 to 78.9 |

At the thesis threshold every pair passes, so TETRA adds nothing within this cohort. At the service's own cutoff only two pairs pass, and TETRA becomes the most restrictive of the three measures.

The wider cohort confirms that TETRA does discriminate when the comparison is not restricted to close relatives. Across the ten genomes in `tetra_forc047_matrix.csv`, values range from 0.978 to 0.99967, with *B. cytotoxicus* and *B. pseudomycoides* falling well below the rest.

The apparent flatness of TETRA in the six-genome cohort is therefore a consequence of that cohort containing only close relatives, combined with a threshold looser than the one the service applies. It is not a property of the measure.

### The *B. pacificus* and *B. paranthracis* result

For this pair the measures disagree: OrthoANI (96.21%) and TETRA (0.99938) sit above species thresholds under either convention, while dDDH (66.7%) falls below the 70% cutoff.

The 95 to 96% ANI band is described in the literature that established the threshold as a fuzzy zone rather than a sharp boundary, and 96.21% sits just inside it. Because the alignment-based and hybridization-based estimates point in different directions, this pair is best described as unresolved by these measures alone—raising questions about their taxonomic separation without settling it.

## Repository contents

```
results/genome_similarity/similarity_comparison.tsv   thesis values beside every export
results/genome_similarity/orthoani_*.csv              OAT exports, both cereus strains
results/genome_similarity/ggdc_raw/                   six original GGDC exports
figures/genome_similarity/                            both OrthoANI heatmaps
metadata/commands/oat_input_staging.txt               how OAT inputs were staged
```

## Limitations

- All 15 TETRA values in the thesis table match the JSpeciesWS export for the six-genome cohort exactly. The basis for the service's own cutoffs of 0.999 and 0.989 is not stated in the export, so the two thresholds are reported side by side rather than one being preferred.
- The TETRA exports contain empty ANIb and ANIm sections. Only the tetranucleotide analysis was run.
- The OAT rerun includes a GGDC distance column. Its *B. cereus* / *B. thuringiensis* cell contains `-9999.0`, which is a failure sentinel rather than a measurement. The real formula 2 distance for that pair, 0.0342, is present in `ggdc_raw/`.
- That column holds GBDP distances, not dDDH percentages. The two are different quantities and should not be compared directly.
- OAT was run twice on different cohorts, so the 10-genome and 6-genome results are not interchangeable. Only the six-genome rerun uses the strain named in the thesis table.
- The full OAT invocation, its runtime environment, and the GGDC database release are not recorded.
- Threshold criteria are conventions, not decisive tests. Exceeding them is evidence about relatedness, not a taxonomic ruling, and formal reclassification requires more than the measures used here.
- The 95 to 96% ANI threshold was proposed as a replacement for laboratory DNA-DNA hybridization, which is a different method from the digital dDDH used here. The two should not be treated as interchangeable, and the argument for replacing laboratory hybridization is not an argument for omitting dDDH.
