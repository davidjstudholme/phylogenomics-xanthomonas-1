# Ten *Xanthomonas* draft genomes in phylogenetic context

Figure 1 places ten newly sequenced strains among representatives of the genus. Black stars mark the new genomes in the published figure.

Harrison J, Hussain RMF, Greer SF, Ntoukakis V, Aspin A, Vicente JG, Grant M & Studholme DJ (2023). [Draft genome sequences for ten strains of *Xanthomonas* species that have phylogenomic importance](https://doi.org/10.1099/acmi.0.000532.v3). *Access Microbiology* **5**, 000532.v3.

## Figure 1 and tree downloads

[Figure 1 in iTOL](https://itol.embl.de/tree/14417314677481871680274619) · [PDF](iTOL_output/Harrison_et_al_2023.pdf) · [SVG](iTOL_output/Harrison_et_al_2023.svg) · [PNG](iTOL_output/Harrison_et_al_2023.png)

| Tree file | Tips | Use |
| --- | ---: | --- |
| [Harrison et al. 2023 Newick](iTOL_output/Harrison_et_al_2023-newick.txt) | 67 | Start here for the article-era export. Also available as [NEXUS](iTOL_output/Harrison_et_al_2023-nexus.txt) and [phyloXML](iTOL_output/Harrison_et_al_2023-phyloXML.txt). |
| [Preprint Newick](iTOL_output/version-1_preprint_newick.txt) | 47 | Earlier comparison, with its own [iTOL view](https://itol.embl.de/tree/14417323151194831652118997). |
| [PhaME FastTree output](phaME_output/test_all.fasttree) | 54 | Archived analysis output. Its tip count differs from both iTOL exports. |

The archive does not establish the exact processing history connecting these three trees. Use the published figure for its annotations and cite the specific file when reusing a tree.

## Methods and supporting data

[Historical study instructions](HISTORICAL_METHODS.md) · [Assembly accessions](xanthomonas_assm_accs.txt) · [Genome labels](genomes.txt) · [Naming script](rename_files.pl) · [CheckM records](checkm/)

The [PhaME configuration](phame.ctl) selects FastTree. The download list contains 74 rows and 68 distinct versioned accessions. The naming table has 71 uncommented accession rows covering 68 distinct identifiers. Repeated rows help explain why counting lines gives a different answer from counting distinct accessions.

The [FastANI queries](ANI/query_list.txt) and [references](ANI/ref_list.txt) are identical lists of 53 paths. The [matrix](ANI/all-versus-all.fastANI.out.matrix) header also reports 53. See the [pairwise output](ANI/all-versus-all.fastANI.out) and the archived summaries below.

| Scope | Matrix | PDF |
| --- | --- | --- |
| Full ANI panel | [CSV](ANI/all.matrix.csv) | [PDF](ANI/all.pdf) |
| *X. citri* | [CSV](ANI/citri.matrix.csv) | [PDF](ANI/citri.pdf) |
| *X. euvesicatoria* | [CSV](ANI/euvesicatoria.matrix.csv) | [PDF](ANI/euvesicatoria.pdf) |
| *X. phaseoli* | [CSV](ANI/phaseoli.matrix.csv) | [PDF](ANI/phaseoli.pdf) |

## Archive notes

The [original instructions](HISTORICAL_METHODS.md) preserve the previous README verbatim, including its historical software options and working paths. The ANI lists contain paths relative to the original analysis environment. The archive documents a completed study. The analyses have not been rerun for this guide.

[File counts](archive_counts.tsv) describe individual files. Accession rows, tree tips and ANI paths measure different things. To verify the counts offline from the repository root, use Python 3 and diff. No output indicates agreement.

```bash
python3 archive_counts.py | diff -u archive_counts.tsv -
```

## Related publications and repositories

- [Phylogenomics of Xanthomonas: pathovar transfers](https://github.com/davidjstudholme/phylogenomics-xanthomonas-2): companion published study of transfers into *X. euvesicatoria*.
- [NCPPB Xanthomonas genome reassessment](https://github.com/davidjstudholme/ncppb-xanthomonas): separate ongoing taxonomic study.
- [Bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes): assembly provenance and accession reconciliation.

These projects use different analysis sets. Check exact assembly versions before comparing results.
