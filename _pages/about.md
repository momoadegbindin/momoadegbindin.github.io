---
layout: about
title: about
permalink: /
subtitle:

profile:
  align: right
  image: prof_pic.png
  image_circular: true # crops the image to make it circular
  more_info: >
    

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am an Operations Research scientist and technical leader with over 15 years of combined industrial and research experience in mathematical optimization, software engineering, and large-scale decision systems. My work focuses on scarce resource allocation under uncertainty, from enterprise optimization and supply chain systems to AI infrastructure and public transportation.

## Background

My interest in allocation problems started during my master’s thesis at [École Polytechnique de Montréal](https://www.polymtl.ca/), where I worked on the classic vertex coloring problem under the guidance of [Alain Hertz](https://www.gerad.ca/~alainh/) and [Martine Bellaïche](https://www.polymtl.ca/expertises/en/bellaiche-martine). 

I subsequently spent several years in the workforce management industry. At Workbrain/Infor, I architected the core autoscheduling engine deployed across 40+ enterprise networks and served as technical authority across engineering, science, product, and customer-facing teams. More recently, at Amazon, I worked on reinforcement learning for inventory replenishment policy optimization.

I hold a Ph.D. in Operations Research at [Cornell University](https://www.duffield.cornell.edu/orie/), where I was advised by [Brenda Dietrich](https://www.duffield.cornell.edu/people/brenda-lynn-dietrich/) and [Jamol Pender](https://www.duffield.cornell.edu/people/jamol-j-pender/). 

My doctoral research originated from solver reliability challenges I encountered in industry. This led to a three-paper research program on performance variability in Mixed-Integer Programming (MIP) solvers, supported by more than $50K in computational resources. Along the way, I modified SCIP solver internals in C++ and independently proved global optimality for a previously open MIPLIB 2017 benchmark instance.


## Research & Technical Interests

- Mathematical optimization and solver reliability
- Resource allocation and capacity planning
- AI infrastructure and GPU workload scheduling
- Supply chain and inventory optimization
- Robust and stochastic optimization
- Forecasting and simulation-based policy evaluation
- Transportation networks and urban mobility
- Production decision systems and architecture


---

## Featured Projects & Research

### Compute Capacity Orchestrator  
**[Simulation-optimization for GPU workload scheduling and AI infrastructure performance modeling](/projects/)**  

Compute Capacity Orchestrator is a public research-engineering project for studying how scarce GPU capacity should be allocated when jobs arrive over time, wait in queues, compete for limited accelerator resources, and require scheduling decisions within practical latency budgets.

The current release includes greedy and exact snapshot schedulers, closed-loop simulation, decision validation, operational metrics, regression tests, and a Streamlit dashboard.

The roadmap extends the system toward topology-aware GPU orchestration, including solver latency budgets, capacity fragmentation, GPU locality, NVLink and InfiniBand/Ethernet fabric effects, rolling-horizon scheduling, stochastic demand scenarios, and scale-up versus scale-out placement tradeoffs.

The project combines ideas from mathematical programming, discrete-event simulation, and production systems design.


### Robust Transit Line Planning - Nairobi Matatu Network

A robust optimization framework for reliable transit planning in data-constrained cities, developed using publicly available transportation, geographic, and demographic data. Nairobi is a starting point, with potential applicability across Africa and the broader Global South.

[Read the paper](https://arxiv.org/abs/2611.37662)


