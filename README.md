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

## a second structure

one measurement on one nmr ensemble is thin ground, so i wanted a second opinion.

alphafold db has no model for vwf — the canonical sequence returns a 404, and the only
entry hosted is a 351-residue isoform. so i generated one. colabfold v1.6.3, alphafold2
with ptm heads, c4 sequence 2497–2577, five models, three recycles, mmseqs2 msa, no
templates, no relaxation. the whole run is in `alphafold/`, and everything below is
recomputed from those files in the notebook rather than read off the colab output.

the point is that alphafold never saw the 6fwn coordinates. if it agrees, the argument
stands on two methods that share no information.

it agrees on all three checks:

| check | result |
|---|---|
| disulfides | all five reproduced exactly — 2499–2533, 2528–2570, 2549–2571, 2557–2576, 2565–2574 |
| backbone | cα rmsd 3.3–5.7 å to the 20 nmr models; the nmr models differ from *each other* by 0.6–7.7 å across all 190 pairs |
| exposure | loop 1,148 å², rgd 370 å² — about 2% off the nmr numbers |

the prediction sits inside the spread the experimental ensemble shows among itself. it
is about as far from any one nmr model as those models are from each other.

plddt dips over the rgd hairpin, the deviation from 6fwn peaks in the same place, and
the pae says the model is unsure how the hairpin sits relative to the rest of the
domain. all three line up with where the nmr ensemble is most variable. both methods
are describing a mobile loop, and mobility is normal for an antibody epitope.

## testing the method where the answer is known

everything to this point rests on one assumption: that a large exposed surface is a
candidate epitope. nobody had checked that, including me. so before trusting it on an
untested domain i ran it on a1, where the answer already exists.

7eow has caplacizumab bound to a1. contacts within 4.5 å — the same cutoff used for
gpibα above — give 16 residues: r27 k28 i29 d30 v31 l32 f33 l34 l35 d36 g37 s38, plus
e72 e77 r222 e223. twelve sit in one stretch and four come from elsewhere in the chain,
which makes this a discontinuous epitope.

two things came out of that, and the second one mattered more.

**a measured benchmark.** sasa of the a1 chain alone minus sasa in the complex, halved:
caplacizumab buries **514 å²**, and its epitope presents 657 å² before binding. that
replaced the 600–900 å² literature range i had been using as a threshold.

it also corrected something. the 1,191 å² a1 figure in the results table is the *gpibα*
interface, not the site caplacizumab binds. measured against the drug's actual
footprint, the c4 loop at 1,174 å² is more than twice what an approved antibody needs
on this protein. caplacizumab is a nanobody, with a smaller flatter binding face than a
normal igg, so 514 å² is a floor rather than a typical value.

**a blind test that failed.** running the same rule on a1 — every residue as a seed,
extending while exposure stays above threshold, patches ranked by total surface, no
knowledge of where the drug binds — none of the top five patches overlaps the real
epitope at all. switching to 3d spatial patches within 12 å, which is the standard fix
for discontinuous epitopes, doesn't rescue it: the best-overlapping patch ranks **37th
of 54**.

the reason is in the numbers. the real epitope presents 657 å² while the most exposed
patches on a1 reach around 849 å². antibodies select on shape and chemistry, not on
solvent accessibility. two different patch definitions give the same answer, so this is
a property of the criterion, not of how i built the patches.

that narrows the claim, and it's better said plainly: **this is a size filter, not an
epitope finder.** it cannot say where an antibody would bind. it can say whether a
surface nominated on biological grounds is big enough to be bound — which is exactly
what it's used for on c4.

one thing did survive the blind treatment. the same unseeded scan run on c4 puts the
rgd loop **second of all patches in the domain**, behind 2558–2570 at 1,198 å² and
ahead of 2548–2556 at 944 å². the original analysis seeded at g2508 because i already
knew rgd was the feature of interest, so this shows the result wasn't an artefact of
that choice. the patch that beats it has no known binding function — size narrows the
candidates, biology picks among them.

## then the other half of the question

all of the above is about one molecule. it says nothing about whether the interaction
happens in a tumour, or whether it matters to a patient. so i went at it from the
expression side, with three analyses. all three came back negative.

**spatial.** a human breast cancer visium section, 3,798 spots, scored for vwf and for
αvβ3 (itgav + itgb3 — i dropped itga2b, which is platelet and megakaryocyte restricted
and near zero in solid tissue; including it changes nothing). top 20% of each called
high, spots high for both given their own class.

vwf-high spots cluster hard with themselves — neighbourhood enrichment z = 11.4, and
14.5 against co-high spots. integrin-high spots are close to randomly spread, z = 2.4.
**between the two classes, z = 1.2. no association.** 237 spots are high for both
against roughly 152 expected by chance, but they sit inside the vwf compartment rather
than at a boundary with integrin-high regions.

**bulk.** across 515 primary tcga lung adenocarcinoma tumours, vwf doesn't travel with
its receptors: 0.01 with itgav, 0.16 with itgb3. the control behaves — itgav and itgb3
are two subunits of the same receptor and correlate at 0.56, so the method detects
co-expression when there is any, and the vwf result is a real absence rather than a
broken pipeline.

**survival.** splitting the 506 tumours with survival data at median vwf: 79 deaths of
253 in the high group (31%), 104 of 253 in the low group (41%), log-rank **p = 0.021**.
vwf-high patients live *longer*. no relationship with stage at all, kruskal–wallis
p = 0.50.

the confound has to be said before anyone else says it: vwf is an endothelial marker, so
a tumour with high vwf may just contain more blood vessels and less tumour. that weakens
the survival and co-expression results both. it's an argument for a better measurement,
not for ignoring the one i got.

## why the two halves don't meet

the structural work says the loop is bindable. the expression work says the interaction
isn't where it would need to be. the useful part is why.

the structural side measures a protein's surface. the expression side measures a
transcript's abundance. for most targets that's a fair swap, because a membrane protein
is made and used by the same cell. vwf isn't that kind of protein — it's secreted, it
circulates, and it ends up on vessel walls and in the matrix, far from the cells that
transcribed it. the spatial result shows this directly: the tight vwf cluster at z = 11.4
is the endothelium making it, not the places it ends up.

so a structural yes can't be turned into a tissue-level yes by transcriptomics, because
the molecule travels and the transcript doesn't. part of the disagreement is real —
the survival result is well-powered and inverted — and part of it is the two methods
being unable to reach each other. telling those apart needs a protein-level measurement,
not a better rna analysis.

## where this went off the plan

- **started at the motif, ended at the loop.** rgd was the whole point. rgd turned out
  to be 377 å², too small for an antibody to hold. the target moved outward.
- **had to build a structure i assumed would exist.** alphafold db doesn't have vwf.
- **added the a1 validation after the fact.** it wasn't in the original scope. i added
  it because the whole analysis rested on an unchecked assumption, and the check failed.
- **the question itself changed.** it began as "can we target c4" and ended as "do the
  structure and the biology agree about c4" — because they don't, and that turned out to
  be the more honest thing to ask.

## what i ran into

- **pdb numbering doesn't match uniprot.** reconciled by sequence alignment; the
  alphafold model needed a +2496 offset to line up with 6fwn.
- **i was benchmarking against the wrong number.** 1,191 å² is gpibα, not caplacizumab.
  caught it only when i measured 7eow directly. the real figure, 514 å², makes the c4
  case stronger rather than weaker.
- **`tarfile.data_filter` attributeerror** loading the visium dataset on python 3.9.
  patched it with a shim in the notebook instead of rebuilding the environment — left
  visible with a comment.
- **the first xena url 403'd.** the host that works is `https://tcga.xenahubs.net/download/`.
- **the biology came back against me.** three analyses, one of them inverted. i kept all
  three in rather than quietly dropping them.

## running it

```
jupyter notebook vwfanalysis.ipynb
```

needs biopython, numpy, pandas, matplotlib, py3dmol, scanpy, squidpy, lifelines and
scipy. tested on python 3.11 — the visium cell needs the tarfile shim on 3.9. structures
download from rcsb on first run, tcga data pulls from ucsc xena, and `data/` is
gitignored so nothing large is committed.

```
vwfanalysis.ipynb    everything, in order
alphafold/           colabfold run for c4 2497–2577
structures/          6fwn, 1ijb, 1m10, 7eow
images/              figures
docs/                the interactive page
```

## references

- ras-carmona et al. critical review of conformational b-cell epitope prediction methods. *brief bioinform* 24(1), 2023.
- xu et al. structure and dynamics of the platelet integrin-binding c4 domain of von willebrand factor. *blood* 133(4):366, 2019.
- yang et al. cancer cell-derived von willebrand factor enhanced metastasis of gastric adenocarcinoma. *oncogenesis* 7(1), 2018.
- patmore, dhami & o'sullivan. von willebrand factor and cancer; metastasis and coagulopathies. *j thromb haemost* 18(10):2444, 2020.
- duggan. caplacizumab: first global approval. *drugs* 78(15):1639, 2018.
- bartolomé et al. monoclonal antibodies directed against cadherin rgd exhibit therapeutic activity against melanoma and colorectal cancer metastasis. *clin cancer res* 24(2):433, 2018.

