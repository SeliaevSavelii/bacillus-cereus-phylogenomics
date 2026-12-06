# Software Environment, References, and Acknowledgments

This document lists the tools, recorded versions, primary software citations, and acknowledgments for this repository. External publications are cited here rather than redistributed as PDF files.

The full numbered bibliography from the original thesis is preserved separately at [thesis_bibliography.md](thesis_bibliography.md).

## Software and environment

Versions are taken from output logs or notebook metadata where available; for GUI and web tools that do not embed version strings in their exports, versions are noted from project records.

| Tool / Component | Role | Version | Source |
|---|---|---|---|
| UBCG2 | 81-gene phylogenomic alignment and trees | not recorded | run logs in `metadata/logs/` |
| MEGA | Neighbor-joining trees (`16S`, `rho`, `rpoB`, `recA`, 26-type) | 11 | project notes (not embedded in `.mtsx`/`.mas`) |
| OAT (OrthoANI Tool) | OrthoANI and original ANI | 0.93.1 | project notes (not embedded in CSV exports) |
| GGDC | dDDH (`GBDP2_BLASTPLUS`) | 3.0 | service email (May 2025) |
| JSpeciesWS | TETRA correlation | not recorded | web service exports |
| PanACoTA | Genome annotation, pangenome, FastTreeMP | 1.4.0 | `metadata/logs/panacota_fasttree.log` |
| SibeliaZ | Locally collinear block alignment | not recorded | `metadata/commands/rearrangement_workflow.txt` |
| maf2synteny | Synteny block construction (`-b 3000`) | not recorded | `metadata/commands/rearrangement_workflow.txt` |
| BADLON | Synteny preprocessing | not recorded | `metadata/commands/rearrangement_workflow.txt` |
| PaReBrick | Balanced and unbalanced rearrangement analysis | not recorded | `metadata/logs/parebrick.log` |
| PathogenFinder | Sequence-based human pathogenicity prediction | not recorded | web service reports |
| VFDB / VFanalyzer | Virulence factor screening | unconfirmed (`VFDB_Mar_21` token in sheets) | run April–June 2025 |
| Python | k-mer embedding notebook | 3.12.3 | `notebooks/kmer2vec.ipynb` metadata |
| Python packages (`kmer2vec`) | `gensim`, `numpy`, `scipy`, `scikit-learn`, `matplotlib` | not pinned in notebook | imports in `notebooks/kmer2vec.ipynb` |

## Primary tool and method references

### Phylogenetics and phylogenomics

- **UBCG2:** Kim J., Na S.-I., Kim D., Chun J. (2021). UBCG2: Up-to-date bacterial core genes and pipeline for phylogenomic analysis. *Journal of Microbiology*, 59(6), 609–615. https://doi.org/10.1007/s12275-021-1231-4
- **MEGA 11:** Tamura K., Stecher G., Kumar S. (2021). MEGA11: Molecular Evolutionary Genetics Analysis Version 11. *Molecular Biology and Evolution*, 38(7), 3022–3027. https://doi.org/10.1093/molbev/msab120

### Overall genome relatedness (ANI, dDDH, TETRA)

- **OrthoANI / OAT:** Lee I., Ouk Kim Y., Park S.-C., Chun J. (2016). OrthoANI: An improved algorithm and software for calculating average nucleotide identity. *International Journal of Systematic and Evolutionary Microbiology*, 66(2), 1100–1103. https://doi.org/10.1099/ijsem.0.000760
- **GGDC:** Meier-Kolthoff J. P., Auch A. F., Klenk H.-P., Göker M. (2013). Genome sequence-based species delimitation with confidence intervals and improved distance functions. *BMC Bioinformatics*, 14, 60. https://doi.org/10.1186/1471-2105-14-60
- **GGDC 3.0 / TYGS:** Meier-Kolthoff J. P., Carbasse J. S., Peinado-Olarte R. L., Göker M. (2022). TYGS and LPSN: a database tandem for fast and reliable genome-based classification and nomenclature of prokaryotes. *Nucleic Acids Research*, 50(D1), D801–D807. https://doi.org/10.1093/nar/gkab902
- **JSpeciesWS:** Richter M., Rosselló-Móra R., Oliver Glöckner F., Peplies J. (2016). JSpeciesWS: a web server for prokaryotic species circumscription based on pairwise genome comparison. *Bioinformatics*, 32(6), 929–931. https://doi.org/10.1093/bioinformatics/btv681
- **ANI species boundary:** Richter M., Rosselló-Móra R. (2009). Shifting the genomic gold standard for the prokaryotic species definition. *Proceedings of the National Academy of Sciences*, 106(45), 19126–19131. https://doi.org/10.1073/pnas.0906412106
- **TETRA:** Teeling H., Meyerdierks A., Bauer M., Amann R., Glöckner F. O. (2004). Application of tetranucleotide frequencies for the assignment of genomic fragments. *Environmental Microbiology*, 6(9), 938–947. https://doi.org/10.1111/j.1462-2920.2004.00624.x

### Synteny and genome rearrangements

- **PanACoTA:** Perrin A., Rocha E. P. C. (2021). PanACoTA: a modular tool for massive microbial comparative genomics. *NAR Genomics and Bioinformatics*, 3(1), lqaa106. https://doi.org/10.1093/nargab/lqaa106
- **SibeliaZ:** Minkin I., Medvedev P. (2020). Scalable multiple whole-genome alignment and locally collinear block construction with SibeliaZ. *Nature Communications*, 11, 6327. https://doi.org/10.1038/s41467-020-19777-8
- **maf2synteny (Ragout):** Kolmogorov M., Raney B., Paten B., Pham S. (2014). Ragout—a reference-assisted assembly tool for bacterial genomes. *Bioinformatics*, 30(12), i302–i309. https://doi.org/10.1093/bioinformatics/btu280
- **PaReBrick:** Zabelkin A., Yakovleva Y., Bochkareva O., Alexeev N. (2022). PaReBrick: PArallel REarrangements and BReaks identification toolkit. *Bioinformatics*, 38(2), 357–363. https://doi.org/10.1093/bioinformatics/btab691

### Functional annotation

- **PathogenFinder:** Cosentino S., Voldby Larsen M., Møller Aarestrup F., Lund O. (2013). PathogenFinder — Distinguishing friend from foe using bacterial whole genome sequence data. *PLoS ONE*, 8(10), e77302. https://doi.org/10.1371/journal.pone.0077302
- **VFDB / VFanalyzer:** Liu B., Zheng D., Jin Q., Chen L., Yang J. (2019). VFDB 2019: a comparative pathogenomic platform with an interactive web interface. *Nucleic Acids Research*, 47(D1), D687–D692. https://doi.org/10.1093/nar/gky1080
- **VFDB 2022:** Liu B., Zheng D., Zhou S., Chen L., Yang J. (2022). VFDB 2022: a general classification scheme for bacterial virulence factors. *Nucleic Acids Research*, 50(D1), D912–D917. https://doi.org/10.1093/nar/gkab1107

### K-mer embedding and visualization

- **Word2Vec:** Mikolov T., Chen K., Corrado G., Dean J. (2013). Efficient estimation of word representations in vector space. *arXiv:1301.3781*. https://arxiv.org/abs/1301.3781
- **t-SNE:** van der Maaten L., Hinton G. (2008). Visualizing data using t-SNE. *Journal of Machine Learning Research*, 9, 2579–2605.
- **Upstream kmer2vec implementation:** Tsinghua iGEM 2022 Software Tools, https://gitlab.igem.org/2022/software-tools/tsinghua/

## Acknowledgments

- Public genome assemblies were obtained from NCBI GenBank / RefSeq (accessions listed in `metadata/cohort_membership.tsv`).
- Virulence factor screening used the Virulence Factors Database (VFDB, http://www.mgc.ac.cn/VFs/), whose data are made available under CC BY-NC 4.0 for non-commercial academic use.
- `notebooks/kmer2vec.ipynb` adapts the 2022 Tsinghua iGEM kmer2vec implementation for lower memory usage.
