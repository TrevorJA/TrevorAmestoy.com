---
title: "Pywr-DRB: An open-source Python model for water availability and drought risk assessment in the Delaware River Basin"
collection: publications
permalink: /publication/2024-Hamilton-et-al-PywrDRB
excerpt: 'We introduce Pywr-DRB, an open-source water management simulation model of the Delaware River Basin that represents reservoir operations, New York City diversions, and the Flexible Flow Management Program, and use it to evaluate water availability and drought risk under multiple streamflow datasets.'
date: 2024-10-01
venue: 'Environmental Modelling &amp; Software'
paperurl: 'https://doi.org/10.1016/j.envsoft.2024.106185'
citation: 'Hamilton, A. L., <b>Amestoy, T. J.</b>, &amp; Reed, P. M. (2024). &quot;Pywr-DRB: An open-source Python model for water availability and drought risk assessment in the Delaware River Basin.&quot; <i>Environmental Modelling &amp; Software</i>, 181, 106185.'
---

Pywr-DRB is an open-source, Python-based water management model of the Delaware River Basin (DRB) built on the [pywr](https://github.com/pywr/pywr) simulation framework. The model represents the basin's major reservoirs, New York City's out-of-basin diversions, and the operating rules of the Flexible Flow Management Program (FFMP), and it can be driven by a range of alternative streamflow datasets (observed, USGS National Hydrologic Model, NOAA National Water Model, and reconstructed flows).

My contributions to this work included developing the streamflow reconstruction inputs (prediction in ungauged basins), the regression-based inflow scaling methodology, and model diagnostics.

- Paper: [https://doi.org/10.1016/j.envsoft.2024.106185](https://doi.org/10.1016/j.envsoft.2024.106185)
- Code: [github.com/Pywr-DRB/Pywr-DRB](https://github.com/Pywr-DRB/Pywr-DRB)
- Documentation: [pywr-drb.github.io/Pywr-DRB](https://pywr-drb.github.io/Pywr-DRB/)

Recommended citation: Hamilton, A. L., Amestoy, T. J., & Reed, P. M. (2024). Pywr-DRB: An open-source Python model for water availability and drought risk assessment in the Delaware River Basin. *Environmental Modelling & Software*, 181, 106185. https://doi.org/10.1016/j.envsoft.2024.106185
