# Functional Annotation

This document covers the pathogenicity prediction and virulence factor screening. Everything here is a **computational prediction from genome sequence**. No isolate was tested in a laboratory as part of this project, and nothing below demonstrates that any strain causes disease.

Cohort definitions are in [scope_and_cohorts.md](scope_and_cohorts.md).

## Tools

**PathogenFinder** predicts whether an organism is a human pathogen by comparing its predicted proteins against protein families whose association with pathogenic or non-pathogenic organisms has been recorded. It returns a probability and a yes/no call.

**VFDB** is a curated database of virulence factors. Its **VFanalyzer** tool builds orthologous groups between a query genome and pre-analysed reference genomes, then reports which known virulence factors it can identify in the query.

Both answer a narrow question: does this genome contain sequences resembling known factors? Neither measures whether those sequences are expressed, functional, or sufficient to cause disease.

## PathogenFinder results

`results/functional_annotation/pathogenfinder_summary.tsv` holds one row per genome, extracted from the 18 raw reports.

Seventeen of the eighteen genomes are predicted to be human pathogens. The exception is *B. manliponensis*, at probability 0.452. Probabilities across the set range from 0.452 to 0.877.

This result should be treated cautiously, for three reasons.

The predictions barely discriminate. Nearly every genome in the group receives a positive call, including *B. toyonensis*, which is used commercially as a livestock feed additive. A test that returns the same answer for a licensed probiotic strain and for *B. anthracis* is not separating pathogens from non-pathogens in this group.

The probabilities are moderate. Most fall between 0.6 and 0.9, and the highest value in the set, 0.877 for *B. cytotoxicus*, is not a confident call.

The evidence base is thin. Genome coverage, the proportion of each genome matching the reference families, ranges from 0.37% to 11.88%. Apart from *B. anthracis* at 11.88%, every genome is below 4%.

The defensible reading is that these genomes contain protein families also found in recognised pathogens, which is unsurprising for this group, and that PathogenFinder does not resolve pathogenic potential at species level here.

## VFDB results

`results/functional_annotation/vfdb_presence.tsv` is a presence and absence matrix: 107 virulence factor entries by 18 genomes, with a count of how many genomes each entry was detected in.

Of the 107 entries, 68 were detected in at least one genome, 39 in none, and 1 in all 18. Entries detected in no genome are largely factors specific to other organisms or carried on the *B. anthracis* virulence plasmids, which were not part of the chromosomal input.

Detected entries per genome range from 17 in *B. paranthracis* and *B. cytotoxicus* to 36 in *B. thuringiensis*.

### The *B. cereus* and *B. thuringiensis* comparison

In the VFanalyzer output, *B. cereus* FORC_047 and *B. thuringiensis* ATCC 10792 show identical detection status across the main detected toxin and iron-acquisition factors:

| Factor group | Detected genes in both strains |
|---|---|
| Enterotoxins and cytotoxins | `nheC`, `hblA`, `hblC`, `hblD`, `cytK` |
| Haemolysins | `hlyII` |
| Bacillibactin cluster | `dhbA`, `dhbB`, `dhbC`, `dhbE`, `dhbF` (5/5) |
| Petrobactin cluster | `asbA`, `asbB`, `asbC`, `asbD`, `asbE`, `asbF` (6/6) |

Other canonical *B. cereus* group factors (`nheA`, `nheB`, `alo`, `plcA`, `piplc`) were not reported by VFanalyzer in either genome, and `hblB` has no entry in the output table. VFanalyzer reports presence and locus identifiers rather than sequence-identity percentages.

Across the full 107-entry profile, the two strains agree at 95 entries and differ at 12. No two genomes in the 18-strain cohort have identical profiles; the closest pairs differ at 3 entries (*B. luti* / *B. nitratireducens* and *B. paramobilis* / *B. paramycoides*) or 4 entries (*B. cereus* / *B. tropicus*).

## Not detected does not mean absent

Throughout this section, "not detected" means VFanalyzer did not report the factor under its own orthology and threshold criteria. It does not establish that the gene is missing from the genome.

This distinction matters for the specific genes above. Non-haemolytic enterotoxin and phospholipase genes are well documented in *B. cereus* group biology, so their absence from this output is more likely to reflect the reference set, the orthology grouping, or thresholds than true absence from these chromosomes. Confirming absence would require a direct search of the genome sequences, which was not performed.

## Repository contents

```
results/functional_annotation/pathogenfinder_summary.tsv   one row per genome
results/functional_annotation/pathogenfinder_raw/          18 original reports
results/functional_annotation/vfdb_presence.tsv            107 entries x 18 genomes
results/functional_annotation/vfdb_raw/                    19 original workbooks
results/functional_annotation/vfdb_raw/ATTRIBUTION.txt     VFDB licence notice
```

## Licensing

VFDB data are released under CC BY-NC 4.0, which permits redistribution with attribution for non-commercial use. The VFanalyzer outputs in `vfdb_raw/` and the presence matrix derived from them therefore carry a non-commercial restriction that does not apply to the rest of this repository. The attribution notice sits alongside the files, and the repository licence chosen in a later step must exclude this content from any broader grant.

PathogenFinder outputs were produced by submitting public genome sequences to a public service and do not carry an equivalent restriction, but the tool should be cited if the results are reused.

## Limitations

- Every result is a sequence-based prediction. None has laboratory support in this project.
- PathogenFinder returns a positive call for 17 of 18 genomes, including a commercial probiotic strain, so it does not discriminate within this group.
- Genome coverage underlying the PathogenFinder calls is below 4% for all but one genome.
- The VFDB database release and the VFanalyzer parameter settings are not recorded. The sheet names contain the token `VFDB_Mar_21`, which may identify the dataset version but has not been confirmed.
- The analysis covers chromosomes only. Plasmid-borne virulence factors, including the *B. anthracis* toxin and capsule genes, are outside the input and their absence carries no meaning here.
- Detection reflects sequence similarity to known factors. It does not indicate expression, regulation, or function.
