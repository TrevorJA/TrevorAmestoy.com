---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
*******
* Ph.D. Candidate, Civil and Environmental Engineering (Environmental Water Resource Systems), Cornell University (2021 – present; expected 2027)
  * Advisor: Prof. Patrick M. Reed, [Reed Research Group](https://reed.cee.cornell.edu/)
  * Dissertation focus: understanding and managing risks to water resource systems in the Delaware River Basin under deeply uncertain future hydroclimatic and socioeconomic conditions
* B.S. in Civil Engineering (water resources concentration), University of New Mexico, 2021
  * Minor in Interdisciplinary Liberal Arts
* Study Abroad, University of Leeds, UK, 2017 – 2018


Research experience
************
* Graduate Research Assistant & NSF Graduate Research Fellow, *Cornell University* (2021 – present)
  * Water resource systems risk assessment in the Delaware River Basin (DRB), a heavily managed basin supplying more than 13 million people across four states
  * Developed a probabilistic streamflow reconstruction framework (prediction in ungauged basins + Bayesian bias correction) producing a 1,000-member ensemble of daily DRB streamflows for 1945–2023, extending the record to include the 1960s drought of record
  * Co-developer of [Pywr-DRB](https://github.com/Pywr-DRB/Pywr-DRB), an open-source water management simulation model of the DRB
  * Lead developer of [SynHydro](https://trevorja.github.io/SynHydro/), a Python library for stochastic streamflow generation
  * Exploratory modeling and scenario discovery to characterize water supply vulnerabilities under changing drought extremes
  * Contributor to the interagency Integrated Hydro-Terrestrial Modeling (IHTM) effort
  * Regular contributor to the [WaterProgramming blog](https://waterprogramming.wordpress.com/)

* Research Associate, *U.S. Bureau of Reclamation, Brackish Groundwater National Desalination Research Facility* (2020)
  * Studied the feasibility of sustainable desalination waste (concentrate) disposal in southern New Mexico

* Undergraduate Research Assistant, *UNM Center for Water & Environment* (2019 – 2020)
  * Studied nutrient dynamics in headwater streams of the Rio Grande
  * Supervisor: Prof. Ricardo González-Pinzón

* Undergraduate Researcher, *Virginia Tech Institute for Critical Technology & Applied Science* (Summer 2019)
  * NSF-funded Research Experience for Undergraduates
  * Studied peatland soil and hydrology in the Great Dismal Swamp
  * Contributed to [Word et al. (2022), *Hydrological Processes*](https://doi.org/10.1002/hyp.14533)

* Transportation Planning Intern, *Albuquerque Mid-Region Council of Governments* (2018)
  * Identified trends in pedestrian and cycling traffic and proposed improvements to cycling infrastructure in Albuquerque, NM


Skills
*************
* Water resource systems analysis:
  * Water management simulation modeling (pywr / Pywr-DRB)
  * Stochastic and synthetic streamflow generation
  * Streamflow prediction in ungauged basins; bias correction
  * Multi-objective optimization (MOEAs) and direct policy search
  * Exploratory modeling, scenario discovery, robustness and sensitivity analysis
* Statistics & machine learning:
  * Bayesian inference (PyMC), hierarchical and regression models, copulas
  * Tree-based ensemble methods (gradient boosted trees, BART)
* Computing:
  * Python (NumPy, pandas, xarray, scikit-learn, PyMC, Pyomo, matplotlib), R, MATLAB
  * High-performance computing with MPI/SLURM; reproducible, packaged scientific software; Git/GitHub; documentation with Sphinx and Jupyter Book
  * Hydrologic data services (USGS NWIS, HyRiver, National Hydrologic Model, National Water Model, Daymet, Microsoft Planetary Computer)


Software & Data
*************
* [SynHydro](https://trevorja.github.io/SynHydro/) — Python library for stochastic streamflow generation (lead developer)
* [Pywr-DRB](https://github.com/Pywr-DRB/Pywr-DRB) — Open-source water management model of the Delaware River Basin (co-developer)
* [Delaware River Basin Probabilistic Daily Streamflow Reconstruction Ensemble, 1945–2023](https://doi.org/10.5281/zenodo.15101164) — Zenodo data release
* See the [Projects page](/projects/) for a complete list


Publications
***********
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
****************
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>

Teaching
****************
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Awards
***************
* Best Oral Presentation, Cornell Civil & Environmental Engineering Graduate Research Symposium (2024)
* National Science Foundation (NSF) Graduate Research Fellowship (2021)
* UNM Dept. of Civil & Environmental Engineering Outstanding Student of the Year (2018 & 2020)
* 1st Place, Bureau of Reclamation Intern Webinar Symposium (2020)
* 1st Place, Engineering Ethics Debate, New Mexico Tech (2019)
