# Eastern Slavic Protests on YouTube (2020–2024)

*Project code — metadata stage, semantic network analysis*

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/notebook-jupyter-orange.svg)](https://jupyter.org/)
[![Funding: go!digital 3.0](https://img.shields.io/badge/funding-OeAW%20go!digital%203.0-green.svg)](#funding)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey.svg)](#license)

This repository holds the analytical notebook for the metadata stage of an
ongoing project on the visual dissemination of Eastern Slavic
anti-government protests on *YouTube*. The project is conducted at the
Department of Slavonic Studies, University of Innsbruck, with support from
the Austrian Academy of Sciences (*go!digital 3.0* programme). The project
article describes the broader analytical concept; this repository contains
the corresponding code.

---

## Authors

- **Ilya Sulzhytski** — PhD Researcher, Department of Slavonic Studies,
  University of Innsbruck (author of this notebook).
- **Gernot Howanitz** — University of Innsbruck (co-investigator).
- **Magdalena Kaltseis** — University of Innsbruck (co-investigator).

---

## Overview

| Question | Approach |
|---|---|
| What contextual and semantic differences distinguish protest-related YouTube tags across Belarus, Ukraine, and Russia? | Bipartite (video × tag) graph; community detection in Gephi |
| How does the polysemy of protest-related terms (e.g. *protest*, *protests*, *митинг*, *пратэст*) vary between political and cultural contexts? | Concept-centred subnetworks |
| What does tag co-occurrence reveal about *YouTube*'s search algorithm and its representation of past versus current events? | Temporal profile of the filtered subset; cross-community tag distributions |

The corpus comprises 401,105 video metadata records collected via the
*YouTube* data API v3 between September 2020 and May 2024. The notebook
operates on the filtered subset of 22,265 videos whose tag list contains
at least one protest-relevant token across the five corpus languages
(English, German, Russian, Ukrainian, Belarusian).

---

## Pipeline context

| Stage | Operation | Tool |
|-------|-----------|------|
| 0 | Metadata collection | *YouTube* data API v3 |
| 1 | Storage and indexing | MariaDB |
| **2** | **Tag normalisation, bipartite graph, concept discovery** ← *this notebook* | `pandas`, `networkx`, regex |
| 3 | Visualisation and community inspection | Gephi |
| 4 | Selection of videos for visual analysis | based on Stage 2 outputs |
| 5 | Visual-content analysis (planned) | large language models |

The output of the notebook is a categorised protest-concept subnetwork in
GEXF, which is opened in Gephi for community inspection and feeds Stage 4.

---

## Methodological revision after peer review

The pipeline implemented here is a deliberate revision of an earlier SemNA
design used in the project. Reviewer feedback on the project article
identified the following issues, each addressed in the corresponding
section of the notebook:

| Reviewer concern | Response |
|---|---|
| Pre-thresholding the co-occurrence network discards information | Bipartite graph retained; weights kept; thresholds introduced only at later, motivated stages (§8) |
| Jumping to one-mode projection loses higher-order structure | Co-occurrence computed *via* the bipartite graph (§8) |
| Boilerplate global statistics lack semantic meaning | Statistics reported with explicit interpretation (§12) |
| Modularity is randomness-sensitive | Categorisation reported as one plausible partition; consensus clustering flagged as future work (§13) |
| Sampling imbalance from staggered keyword addition | Made visible in the temporal profile (§6); treated as a finding (recency bias) |
| Visualisation as "ridiculogram" | Heavy plotting delegated to Gephi; notebook outputs GEXF and tabular summaries |
| Reproducibility | Code shared in this notebook; filtered subset shipped under `data/` |

---

## Key findings (preliminary)

- Three thematic communities dominate the network: two centred on the 2022
  Russian invasion of Ukraine (one Russian-language, one English/German) and
  one on Belarusian domestic politics. This pattern emerges consistently
  despite the deliberately broad search-term design.
- Protest-related tags are unevenly distributed across the three communities:
  the Belarusian community shows the most diverse inventory of protest
  action forms (general, non-violent, economic, violent), while the
  Russia-Ukraine communities are dominated by tags referring to the 2022 war.
- The contrast suggests a recency bias in *YouTube*'s search algorithm,
  prioritising current events at the expense of earlier ones (e.g. the
  Euromaidan protests of 2013/14). This reading must be qualified by the
  staggered keyword-addition schedule documented in the temporal profile.

---

## Quick start

```bash
git clone <this-repo>
cd protest_tags
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab YouTube_protest_tags_Portfolio.ipynb
```

The notebook loads the filtered subset (`data/all_protest_tags_121_25_09_2024.pkl`)
by default. To run on the full corpus, set `USE_FULL_CORPUS = True` in
the data-loading cell after placing `complete_video_info_202404251556.csv`
under `data/` (full corpus is ~174 MB and not shipped with the repository).

---

## Repository structure

| Path | Contents |
|---|---|
| `YouTube_protest_tags_Portfolio.ipynb` | Project notebook (62 cells) |
| `data/all_protest_tags_121_25_09_2024.pkl` | Filtered subset, pickle, ~30 MB |
| `data/all_protest_tags_121_25_09_2024.xlsx` | Filtered subset, spreadsheet, ~5 MB |
| `gephi_workflow.md` | Manual round-trip between §11 (GEXF out) and §12 (categorised GraphML in) |
| `requirements.txt` | Python dependencies |
| `README.md` | This file |
| `LICENSE` | MIT |

---

## Methods (notebook sections)

1. Setup and imports
2. Data loading
3. Tag normalisation
4. Methodological pipeline (with reviewer response)
5. Filtering: protest-related tag subset
6. Temporal profile of the filtered subset
7. Corpus profile: tag frequency
8. Bipartite graph of videos and tags
9. Seed-tag concept discovery (PMI / Jaccard / co-occurrence)
10. Regex-based discovery of protest tags
11. Protest concept subnetwork construction
12. Community categorisation and statistical profile
13. Discussion, limitations and future work

---

## References

A full bibliography appears in the notebook (Section 14). Core references:

- Drieger, P. (2013). Semantic network analysis as a method for visual
  text analytics. *Procedia – Social and Behavioral Sciences*, 79, 4–17.
- Blondel, V. D., Guillaume, J. L., Lambiotte, R., & Lefebvre, E. (2008).
  Fast unfolding of communities in large networks. *Journal of Statistical
  Mechanics*, 2008(10), P10008.
- Lorenzini, J., Kriesi, H., Makarov, P., & Wüest, B. (2022). Protest
  event analysis: Developing a semiautomated NLP approach. *American
  Behavioral Scientist*, 66(5), 555–577.
- Fortunato, S., & Barthélemy, M. (2007). Resolution limit in community
  detection. *PNAS*, 104(1), 36–41.

---

## Funding

Austrian Academy of Sciences, *go!digital 3.0* programme.

---

## License

Code: MIT (see `LICENSE`). Text and figures: CC BY 4.0. *YouTube* metadata
is redistributed under the *YouTube* API Services Terms of Service.
