# vwf-assessment

structural assessment of the von willebrand factor c4 rgd loop as an antibody epitope.

**interactive page:** [`docs/`](docs/) — the analysis as a live page, with a 3d viewer that superposes the nmr structure and the alphafold2 model. open `docs/index.html` locally, or browse to https://bhuvaneshkarthiknilavalagan.github.io/vwf-assessment/ once github pages is enabled for the `docs/` folder.

## question

caplacizumab, the only approved anti-vwf antibody, binds the a1 domain — the site that tethers platelets under shear. blocking it works for thrombotic thrombocytopenic purpura but carries bleeding risk, which rules it out for oncology.

tumour cells do not engage vwf through a1. they bind β3 integrin, which recognises the rgd motif in c4. c4 also binds αvβ3 on endothelium, covering two of the three steps in haematogenous metastasis, and its haemostatic contribution through αIIbβ3 is partly redundant with fibrinogen.

this repository asks whether c4 presents a surface an antibody could physically bind.

## structures

no full-length model of vwf exists. the protein is 2,813 residues, past the limit for alphafold prediction, and all 48 pdb entries cover subregions. the analysis therefore works from experimental coordinates, domain by domain.

| pdb | domain | method | residues | role here |
|---|---|---|---|---|
| 6fwn | c4 | nmr, 20 models | 2493–2577 | the candidate epitope |
| 1ijb | a1 | x-ray, 1.80 å | 1263–1464 | reference, unbound |
| 1m10 | a1–gpibα | x-ray, 3.10 å | 1261–1468 | interface residues by contact distance |

a1 is represented by more than twenty structures; c4 by one. the asymmetry reflects where therapeutic and disease interest has concentrated.

## results

solvent-accessible surface area, shrake-rupley, averaged across all twenty nmr models for c4.

| site | residues | mean sasa | total sasa | ratio to domain |
|---|---|---|---|---|
| a1 gpibα interface | 24 | 49.6 å² | 1,191 å² | 1.98× |
| c4 rgd loop (2506–2516) | 11 | 106.8 å² | 1,174 å² | 1.30× |
| c4 rgd motif alone | 3 | 125.6 å² | 377 å² | 1.53× |

the rgd motif alone is below the 600–900 å² a bound antibody occupies. the contiguous exposed loop carrying it, prgdsqsswks, reaches 1,174 å² — comparable to the a1 site caplacizumab binds.

rgd contributes 32% of that surface. the remainder comes from flanking residues, including w2514 at 166 å², a solvent-exposed tryptophan. since rgd occurs in fibrinogen, fibronectin and vitronectin, an antibody raised against the motif alone would cross-react; an antibody engaging the loop draws its specificity from sequence unique to c4.

per-residue accessibility across the loop, mean ± sd over the ensemble:

| residue | sasa | sd |
|---|---|---|
| p2506 | 152.1 | — |
| r2507 | 223.5 | 19.6 |
| g2508 | 69.1 | 9.0 |
| d2509 | 84.3 | 19.1 |
| s2510 | 64.6 | — |
| q2511 | 134.8 | — |
| s2512 | 68.4 | — |
| s2513 | 41.3 | — |
| w2514 | 166.3 | — |
| k2515 | 95.3 | — |
| s2516 | 74.3 | — |

the flanking residues vary across models while the central glycine does not, consistent with a hinged loop that remains exposed throughout.

## methods

- uniprot rest api (p04275) for sequence, domain boundaries and pdb cross-references
- alphafold db api, queried and confirmed to hold no model for the canonical sequence
- biopython `pdbparser`, `shrakerupley`, `neighborsearch` (4.5 å contact cutoff)
- pdb numbering reconciled to uniprot positions by sequence alignment
- numpy, pandas, matplotlib, py3dmol

## limitations

the c4 coordinates describe the isolated domain. whether the loop remains exposed within full-length vwf is untested here, though negative-stain em has shown integrin binding to the fourth vwc module in the assembled stem.

accessibility may also be conformational. the c4 disulfide network is force-bearing, and the stem pairs at acidic ph during storage, so the epitope may be presented differently in circulating versus stretched vwf.

## precedent

the strategy is not new. bartolomé et al. (*clin cancer res*, 2017) raised monoclonal antibodies against the rgd motif of cadherin-17 and reported reduced metastasis in murine models. domain-specific anti-vwf antibodies also exist for d4, developed to partially inhibit adamts13 binding while preserving a therapeutic window. what is untested is the application to c4.

## references

- ras-carmona et al. critical review of conformational b-cell epitope prediction methods. *brief bioinform* 24(1), 2023.
- xu et al. structure and dynamics of the platelet integrin-binding c4 domain of von willebrand factor. *blood* 133(4):366, 2019.
- yang et al. cancer cell-derived von willebrand factor enhanced metastasis of gastric adenocarcinoma. *oncogenesis* 7(1), 2018.
- patmore, dhami & o'sullivan. von willebrand factor and cancer; metastasis and coagulopathies. *j thromb haemost* 18(10):2444, 2020.
- duggan. caplacizumab: first global approval. *drugs* 78(15):1639, 2018.
- bartolomé et al. monoclonal antibodies directed against cadherin rgd exhibit therapeutic activity against melanoma and colorectal cancer metastasis. *clin cancer res* 24(2):433, 2018.
