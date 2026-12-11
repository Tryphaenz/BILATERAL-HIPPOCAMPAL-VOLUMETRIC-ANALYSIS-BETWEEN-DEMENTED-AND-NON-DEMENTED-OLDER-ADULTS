# GC-MS Compound Screening for Neurotoxicity Relevance

A small, reproducible workflow that takes compounds identified by GC-MS (NIST library matches), calculates basic physicochemical descriptors with RDKit, applies a rule-of-thumb screen for passive blood-brain barrier (BBB) entry, and organises a literature check for neurotoxicity evidence.

**Author:** Tryphaena Kuhuodu Ojei
**Status:** Work in progress (literature columns partly completed)

> **This is a screening and literature-organisation exercise, not a toxicity prediction.** Nothing here shows that any compound is, or is not, neurotoxic.

---

## What this project does

1. Takes a list of compound names and SMILES strings.
2. Computes, for each compound, with RDKit:
   - Molecular weight (`MW`, g/mol)
   - Crippen logP (`logP`)
   - Topological polar surface area (`TPSA`, Å²)
3. Flags each compound as having a *potentially favourable* or *potentially unfavourable* physicochemical profile for passive brain entry, using this rule of thumb:

   | Descriptor | Favourable if |
   |---|---|
   | MW | < 450 |
   | TPSA | < 90 Å² |
   | logP | 1 to 5 |

4. Generates a PubMed search link per compound (compound name AND neurotoxicity / brain / neuron / cerebellum).
5. Records, by hand, the evidence found: neurotoxicity evidence, neurobehavioural evidence, direction of effect, model/species, and reference.

## Repository contents

| Path | Description |
|---|---|
| `gcms_neurotoxicity.ipynb` | Notebook showing the **initial** calculation from the raw input (descriptors, BBB screen, PubMed links) |
| `build_results_table.py` | Script that regenerates the **final** results table (all 13 columns) |
| `data/compounds.csv` | Raw input exactly as used in the notebook: `NAME`, `SMILES` |
| `results/results.xlsx` | Final annotated table (sheet `RESULTS_CORRECTED`) plus a `dictionary` sheet defining every column |
| `results/results.csv` | Same table as CSV, so GitHub can display it in the browser |

## Results columns

| Column | Meaning |
|---|---|
| `NAME` | Compound name from the NIST library |
| `identification_confidence` | How far the identification can be trusted |
| `SMILES` | Structure written as text (corrected where needed, see below) |
| `MW`, `logP`, `TPSA` | RDKit-calculated descriptors |
| `BBB_permeability_screening` | Rule-of-thumb passive brain-entry flag |
| `pubmed_search` | PubMed search link used |
| `neurotoxicity_evidence` | Evidence of harmful nervous system effects |
| `neurobehavioural_evidence` | Effects on learning, behaviour and memory |
| `effect_direction` | Direction of the reported effect |
| `model_or_species` | Study model |
| `reference` | Citation(s) |

The `dictionary` sheet in `results/results.xlsx` gives full definitions.

## How to run

Requires Python 3.9+ (developed on Python 3.14).

```bash
pip install rdkit pandas openpyxl jupyter
```

**Regenerate the final table** (no input file needed):

```bash
python build_results_table.py
```

This writes `results/results.xlsx` and `results/results.csv`. The curated SMILES and literature fields are stored in the `COMPOUNDS` list at the top of the script. Edit that list to update the review, then rerun.

**View the initial calculation:**

```bash
jupyter notebook gcms_neurotoxicity.ipynb
```

The notebook expects `data/compounds.csv` relative to the repository root.

## Manual corrections (please read)

The notebook performs the initial calculation from the raw `data/compounds.csv`. The final table was then corrected and annotated, and `build_results_table.py` produces that final version. **The notebook's own output therefore differs from the final table.** The differences are:

1. **Pyridine, 3-(1-methyl-2-piperidinyl)-, (S)-:** the SMILES in the input CSV was the structure of nicotine (pyrrolidine ring), not a piperidine, so the notebook's main table shows MW 162.2 for this compound. It was replaced with `CN1CCCCC1c1cccnc1`, giving MW 176.3, logP 2.24, TPSA 16.1. The name was annotated "(N-methylanabasine)". Stereochemistry was not encoded in the corrected SMILES.
2. **17-Pentatriacontene:** the double bond in the input SMILES was at C18=C19. It was moved to C17=C18 to match the name.
3. **Blank row** in the input CSV was removed.
4. **`BBB_permeability_screening`** uses the wording "Potentially favourable / unfavourable physicochemical profile" (the notebook uses "possible / less likely"). The thresholds are identical. The arsenic compound is marked "not assessed".
5. **`identification_confidence` and the literature columns** (`neurotoxicity_evidence`, `neurobehavioural_evidence`, `effect_direction`, `model_or_species`, `reference`) were filled in manually from the literature.

## Important limitations

- **Tentative identifications.** Compounds are NIST library matches only. They were not confirmed with authentic standards or retention indices. One entry is flagged `doubtful` in `identification_confidence`.
- **Possible analytical artefacts.** Several silicon-containing compounds (trimethylsilyl derivatives, silicic acid esters) may come from the column, septum, or sample preparation rather than the sample. Their origin needs verification before any biological interpretation.
- **Crude BBB rule.** The MW/TPSA/logP rule ignores active transport, efflux (e.g. P-gp), metabolism and protein binding. Calculated descriptors are unreliable for metalloid compounds, so the arsenic compound is marked "not assessed".
- **Indirect evidence.** Where no study on the exact compound was found, the table cites a *related* compound (for example nicotine or anabasine) and says so. Treat those rows as context, not evidence for the compound itself.
- **Literature search is not systematic.** PubMed links are starting points. "No relevant evidence found" means nothing was found in a limited search, not that the compound is safe.

## Citation and licence

If you use this work, please cite this repository and the underlying GC-MS study:

> O. K. T. I. O. J. C. O. (2026). GC-MS Phytochemical Analysis of Smokeless Tobacco (SNUFF) Used in Port Harcourt. *Chemical Science International Journal*, 35(5), 85–93. https://doi.org/10.9734/CSJI/2026/v35i51061

Code licence: MIT (see the `LICENSE` file).

## Contact

Tryphaena Kuhuodu Ojei
Email: tkuhuodu194@uniport.edu.ng
ORCID: [0009-0002-3716-9398](https://orcid.org/0009-0002-3716-9398)
