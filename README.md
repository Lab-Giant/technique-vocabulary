# LabGiant Technique Vocabulary

A bilingual (English and French) controlled vocabulary of the laboratory techniques that research labs and core facilities offer.

Version 1.0.0, December 2026. Archived on Zenodo: https://doi.org/10.5281/zenodo.25427548

## What this is

Research facilities describe the same technique in many ways. One facility writes "confocal", another "CLSM", a third "microscopie confocale". This vocabulary gives each technique one identifier, one English label, one French label, and the synonyms and abbreviations people use for it. It groups the techniques into 16 families, such as Microscopy, Genomics, and Mass Spectrometry.

LabGiant built the vocabulary to tag the instruments and services that research facilities list, so a researcher who searches for a technique finds every facility that offers it, in either language. You can see it in use at https://labgiant.com/techniques. We publish it so that others can use it for the same kind of work: tagging, search, and matching across facility catalogs.

## What is in it

- 457 techniques in 16 families
- An English and a French label for every technique
- 3,565 synonyms and abbreviations, in both languages
- For 288 techniques, a link to the matching term in MeSH (195) or CHMO (93)
- 169 techniques that LabGiant added where neither source had a suitable term

It covers techniques that a lab or facility offers with an instrument or as a service. It leaves out general lab work such as weighing, cold storage, and glassware washing.

| slug | family | label_en | label_fr | some synonyms |
| --- | --- | --- | --- | --- |
| `confocal-microscopy` | Microscopy | Confocal microscopy | Microscopie confocale | CLSM, confocal, LSCM |
| `flow-cytometry-cell-sorting` | Flow Cytometry | Flow cytometry cell sorting | Tri cellulaire par cytométrie en flux | FACS, cell sorting, tri cellulaire |
| `x-ray-diffraction` | Materials Characterization | X-ray diffraction | Diffraction des rayons X | XRD, DRX, PXRD |

## Files

| File | Contents |
| --- | --- |
| `technique-vocabulary.csv` | One row per technique. UTF-8 with a byte order mark, so spreadsheet programs read the accents correctly. |
| `technique-vocabulary.json` | The same data as a JSON array. Lists stay as arrays. |
| `CITATION.cff` | Citation details. GitHub shows them under "Cite this repository". |
| `LICENSE` | The full text of CC BY 4.0. |

## Columns

| Column | Meaning |
| --- | --- |
| `slug` | The identifier of the technique. Lowercase words joined by hyphens. Stable across versions. |
| `family` | The family the technique belongs to. |
| `secondary_families` | Other families the technique also fits. Often empty. In the CSV, values are separated by "; ". |
| `label_en` | The English label. |
| `label_fr` | The French label. |
| `synonyms` | Other names and abbreviations, in English and French. In the CSV, values are separated by "; ". |
| `source` | Where the term comes from: `MeSH`, `CHMO`, or `LabGiant`. |
| `source_id` | The identifier of the term in MeSH or CHMO. Empty for LabGiant terms. |
| `source_url` | A link to the term in MeSH or CHMO. Empty for LabGiant terms. |

## Example: find the technique behind a name

```python
import json

with open("technique-vocabulary.json", encoding="utf-8") as file:
    terms = json.load(file)

slug_by_name = {}
for term in terms:
    for name in [term["label_en"], term["label_fr"], *term["synonyms"]]:
        slug_by_name.setdefault(name.casefold(), term["slug"])

print(slug_by_name["clsm"])                    # confocal-microscopy
print(slug_by_name["microscopie confocale"])   # confocal-microscopy
```

To read the CSV in Python, open it with `encoding="utf-8-sig"`. Otherwise the byte order mark ends up in the name of the first column.

## How it was built

1. We collected candidate terms from two public sources in October 2026: the Investigative Techniques branches of MeSH, and the Chemical Methods Ontology (CHMO), which covers materials, fabrication, and chemistry methods.
2. We kept the terms that name a technique a facility can offer, and filed each one under a family.
3. We rewrote many English labels in natural word order. For example, the MeSH heading "Spectrometry, Mass, Electrospray Ionization" has the label "Electrospray ionization mass spectrometry" here. Where we changed a heading, the original is usually kept as a synonym.
4. We wrote the French labels ourselves, with an AI assistant. They do not come from a published French translation of MeSH.
5. We added terms and synonyms that came up when we tagged real facility listings.

## Use of AI tools

We used an AI assistant (Claude, by Anthropic) for the editorial work in steps 2 to 5: choosing which terms to keep, filing them under families, rewriting English labels, drafting the French labels and the synonyms, and drafting the terms we added. The source identifiers come from MeSH and CHMO. The authors directed the work and are responsible for the content. If you find a wrong label or synonym, please tell us.

## Sources and credit

- **MeSH.** 195 terms come from the Medical Subject Headings (MeSH) of the U.S. National Library of Medicine (NLM), retrieved in October 2026. This vocabulary is a selected and modified subset. It does not reflect the complete or the most current MeSH data. NLM has not endorsed this vocabulary. See https://www.nlm.nih.gov/mesh/.
- **CHMO.** 93 terms come from the Chemical Methods Ontology, created by the Royal Society of Chemistry and published under CC BY 4.0. Labels and synonyms may differ from the original. See https://github.com/rsc-ontologies/rsc-cmo.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). You may use, share, and adapt the vocabulary if you give credit. The credit requirements of MeSH and CHMO above also apply to the terms that come from them.

## How to cite

Li, C., Wu, A., & Gu, D. (2026). LabGiant Technique Vocabulary (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25427548

## Versions

We publish a new version when terms are added or changed, as a release here and a new version on Zenodo. A slug is never reused for a different technique.

## Corrections and new terms

Open an issue in this repository, or write to team@labgiant.com.
