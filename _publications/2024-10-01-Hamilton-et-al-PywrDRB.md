---
title: "Pywr-DRB: An open-source Python model for water availability and drought risk assessment in the Delaware River Basin"
collection: publications
permalink: /publication/2024-Hamilton-et-al-PywrDRB
excerpt: "Pywr-DRB is an open-source water management simulation model of the Delaware River Basin, used here to evaluate water availability and drought risk under multiple streamflow datasets."
date: 2024-10-01
year: 2024
authors: "Hamilton, A. L., <b>Amestoy, T. J.</b>, &amp; Reed, P. M."
venue: "Environmental Modelling &amp; Software"
details: "181, 106185"
paperurl: "https://doi.org/10.1016/j.envsoft.2024.106185"
links:
  - label: "DOI"
    url: "https://doi.org/10.1016/j.envsoft.2024.106185"
  - label: "Code"
    url: "https://github.com/Pywr-DRB/Pywr-DRB"
  - label: "Documentation"
    url: "https://pywr-drb.github.io/Pywr-DRB/"
---

Pywr-DRB is an open-source, Python-based water management model of the Delaware River Basin (DRB) built on the [pywr](https://github.com/pywr/pywr) simulation framework. The model represents the basin's major reservoirs, New York City's out-of-basin diversions, and the operating rules of the Flexible Flow Management Program (FFMP). It can be driven by alternative streamflow datasets: observed, USGS National Hydrologic Model, NOAA National Water Model, and reconstructed flows.

My contributions included developing the streamflow reconstruction inputs (prediction in ungauged basins), the regression-based inflow scaling methodology, and model diagnostics.
