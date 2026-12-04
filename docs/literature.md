# Spark: research and citation context

Miller, Hilton, Sullivan and Prakash (2015) describe the original framework. Distinguish that publication from later operational products and the exact equations configured in any tournament run.

## Reviewed starting points

- [CSIRO Spark overview](https://www.csiro.au/en/research/technology-space/ai/spark)
- [Spark Research access](https://sparkresearch.sparkweb.io/)
- [2015 author manuscript](https://inria.hal.science/hal-01328559)

## Seed publications

These are the explicit starting works for the network below. They include model
descriptions and selected later applications or evaluations, where listed.

- [SPARK – A Bushfire Spread Prediction Tool](https://doi.org/10.1007/978-3-319-15994-2_26) — Claire Miller; James E. Hilton; Andrew L. Sullivan; Mahesh Prakash (2015).

## Search scope and coverage

Source review: **2026-12-04**. Metadata retrieved: **2026-12-04T18:24:07.840514+00:00**.

Discovery used model names, developer documentation and primary publication titles.
The reproducible citation search resolves the listed seeds in OpenAlex, retrieves
their indexed references, and pages through every result of `filter=cites:SEED_ID`.
Crossref DOI lookups additionally preserve deposited reference lists in the JSON.

| Seed | OpenAlex references | Crossref deposited references | Citing records captured / query total |
| --- | ---: | ---: | ---: |
| [2015 · W262221058](https://openalex.org/W262221058) | 8 | 12 | 109 / 109 |

Across these seeds: **8 distinct indexed references**,
**109 distinct indexed citing works**, and **117 directed citation edges**.

This is a **one-hop citation neighborhood**, not an exhaustive bibliography of the
model or a recursive expansion of every cited paper. Zero references means no
references were supplied by that index, not that the source has no bibliography.
OpenAlex headline citation counts may differ from its retrievable query results;
both values are retained in the snapshot. Non-DOI reports, manuals, unresolved
references and recently published works may be missing. Crossref references are
deposits and are not all resolved to OpenAlex graph nodes.

Citation links are index assertions. They do not establish that a paper used the
simulator, independently validated it, or endorsed its performance. Check the
original source and tested configuration before using a work as scientific evidence.

## Download the complete captured records

- [Indexed references (CSV)](research/references.csv)
- [Indexed citing works (CSV)](research/citing-works.csv)
- [Seeds, works, directed edges, counts and Crossref reference deposits (JSON)](research/citation-network.json)

The CSVs contain all unique OpenAlex works captured in each direction; the JSON
preserves which seed cites, or is cited by, each work. Crossref-only reference
strings appear in the JSON rather than being silently omitted or guessed.

## A sample of recent citing literature

The following is an automatically selected discovery sample of up to eight records,
ordered by publication year and title. It is not a quality ranking or a manually
verified list of model applications. The downloads retain the complete captured set.

- [iFire AI: AI-powered Wildfire Simulation and 3D Immersive Visualisation](https://doi.org/10.24963/ijcai.2026/804) — Renhao Huang; Lara Clemente; Mario Flores Gonzalez; Yang Song; Greg Drummond; Gonzalo Herrera; Jason John Sharples; Michael J. Ostwald; Maurice Pagnucco; Ali Asadipour; Dennis Del Favero (2026).
- [Wildfire-power grid interactions: Feedback, impacts, monitoring, modeling, and mitigation strategies](https://doi.org/10.1016/j.rser.2026.116817) — Jiafu Mao; Yuefeng Hao; Grant Buster; Xiaojun Shi; Mingzhou Jin; Fangxing Fran Li; Peter E. Thornton (2026).
- [Towards fully automated city operations: Integrating agentic AI with urban digital twins](https://doi.org/10.1016/j.compenvurbsys.2026.102449) — Haowen Xu; Sisi Zlatanova; Xueping Li; Mónica Wachowicz; Michael Batty (2026).
- [Towards a fit-for-purpose fire simulator ecosystem](https://doi.org/10.1186/s42408-026-00566-5) — Hamish G. Clarke; Kate A. Parkins; Erica Marshall; Alexander I. Filkov; Timothy Neale; Gabrielle Miller; Thomas Duff; C. Symon; Trent D. Penman (2026).
- [Simulating wildfire propagation in Central Europe - Evaluation of input data variation and parameter adjustment for the PhyFire model](https://doi.org/10.1016/j.ecolmodel.2026.111615) — Katrin Kuhnen; M.I. Asensio; José Manuel Iglesias; José Manuel Cascón; Mariana Silva Andrade; Mortimer M. Müller; Herbert Formayer; Harald Vacik (2026).
- [Physics-Based Modelling of Pine Needle Surface Fires and a Single Douglas Fir Tree: Comparison with Experiments](https://doi.org/10.3390/fire9030112) — Mohamed Sharaf; Duncan Sutherland; Rahul Wadhwani; Khalid Moinuddin (2026).
- [Models of Wildland Fire and Ember Spread](https://doi.org/10.48550/arxiv.2608.07761) — Kevin G. Speer; Bryan Quaife; Jie Sun (2026).
- [GPU-Accelerated Elliptical Wave Propagation for High-Resolution Wildfire Simulation in IoT-Enabled Decision-Support Systems](https://doi.org/10.2139/ssrn.7593159) — Carlos Carrillo; Antonio Espinosa; Tomàs Margalef; Ana Cortés; Verònica Vidal; Javier Panadero (2026).

## Reuse and refresh

OpenAlex supplies its metadata under [CC0](https://docs.openalex.org/additional-help/faq).
Crossref bibliographic metadata is generally reusable; deposited reference strings
may have third-party terms. Article full text, figures, simulator code and model
datasets retain their own rights. No article full text or model data is included.

The reviewed seed catalog and explicit refresh script live in the
[administration repository](https://github.com/Burnament/administration-).
See its `docs/model-catalog.md` for the command, coverage gaps and review procedure.
Refresh does not run during site builds. [Model assumptions and integration status](model.md)
remain separate from bibliographic discovery.
