---
title: "Integrated river basin assessment framework combining probabilistic streamflow reconstruction, Bayesian bias correction, and drought storyline analysis"
collection: publications
permalink: /publication/2026-Amestoy-et-al-IntegratedFramework
excerpt: "A framework for stress-testing modern water management policies against historical droughts, built on a 1,000-member probabilistic reconstruction of daily Delaware River Basin streamflows for 1945&ndash;2023."
date: 2026-01-01
year: 2026
authors: "<b>Amestoy, T. J.</b>, Hamilton, A. L., &amp; Reed, P. M."
venue: "Environmental Modelling &amp; Software"
details: "195, 106756"
paperurl: "https://doi.org/10.1016/j.envsoft.2025.106756"
links:
  - label: "DOI"
    url: "https://doi.org/10.1016/j.envsoft.2025.106756"
  - label: "Data"
    url: "https://doi.org/10.5281/zenodo.15101164"
  - label: "Tutorial code"
    url: "https://github.com/TrevorJA/Pywr-DRB-Reconstruction-Ensemble-Tutorial"
  - label: "Tutorial post"
    url: "/posts/2025/07/PywrDRBEnsembles/"
---

Assessing drought risk in an institutionally complex river basin requires a realistic representation of water management operations and streamflow records that capture the most severe historical droughts. In many basins, the drought of record pre-dates the hydrologic model datasets and much of the gauge network, and headwater catchments are ungauged.

This paper presents an assessment framework that addresses these gaps by combining:

1. **Probabilistic streamflow reconstruction.** A flow-duration-curve based prediction in ungauged basins (PUB) method uses the USGS National Hydrologic Model and the available gauge record to produce 1,000 daily streamflow realizations at all model nodes for 1945&ndash;2023.
2. **Bayesian bias correction** of the reconstructed flows.
3. **Drought storyline analysis.** The [Pywr-DRB](https://github.com/Pywr-DRB/Pywr-DRB) water management model is used to stress-test the modern Delaware River Basin's operating policies against a reconstruction of the 1960s drought of record.

The results show significant vulnerabilities in New York City's drinking water supply under 1960s-like conditions, and tensions between supporting downstream flow targets and controlling saltwater intrusion risks to Philadelphia's water supply.

The paper was published online in October 2025. The reconstruction ensemble and simulation outputs are archived on Zenodo, and the tutorial linked above walks through running the ensemble with Pywr-DRB.
