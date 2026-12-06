---
layout: post
title: Compute Follows Power
date: 2026-12-06 12:10:00-0000
description: AI is moving to wherever electricity and cooling arrive fastest
tags: investing-thesis
categories: sample-posts
related_posts: false
---

_Context: this is the third, backup thesis I prepared for the Bessemer Venture Partners analyst Superday in December 2026, alongside [virtual measurement](/blog/2026/virtual-measurement/) and [the physics middle path](/blog/2026/physics-middle-path/). It picks up where [my space post](/blog/2026/space/) left off: if orbit is a serious place for compute, it's because power and cooling, not chips, have become the binding constraint._

**Thesis:** AI is limited less by chips than by how fast it can get electricity and cooling. So compute is moving to wherever power arrives fastest: smarter use of today's grid, power generated on site, the open ocean, and eventually orbit. The near-term venture opportunity is the software and hardware that shorten time-to-power. The ocean and orbit are long-dated options.

---

## 1. The Problem

- **Building is fast; connecting is slow.** A data center takes 12–18 months to build, but a grid connection can take 5–7 years. Of 190 GW of announced hyperscale capacity, only about 12 GW is operating [[1]](#references).
- **The queue is huge.** About 2,061 GW of projects were waiting in US connection queues at the end of 2025. The median wait is more than 5 years, and only about 13% of past requests were ever built [[2]](#references).
- **Equipment is scarce.** The US faced roughly a 30% shortfall of power transformers in 2025, with lead times of up to five years [[3]](#references).
- **Equipment is going obsolete.** Rack power has risen from 20–40 kW in the cloud era to 500–600 kW in some AI clusters, with NVIDIA targeting 1 MW, so legacy power gear doesn't fit [[1]](#references).

---

## 2. Why Now: Attention Is Trickling In

- **On-site power is mainstream.** Bloom Energy's fuel cells sit at the data center and bypass the grid. Oracle expanded its deal with Bloom to up to 2.8 GW, and Bloom became the largest holding of Leopold Aschenbrenner's Situational Awareness fund [[4]](#references).
- **The ocean.** Panthalassa builds floating nodes that turn wave motion into electricity and run AI chips on board, cooled by seawater and linked to shore by satellite. It raised a $140M Series B led by Peter Thiel, with pilot nodes planned in the North Pacific [[5]](#references).
- **Orbit.** In space, sunlight is nearly constant and heat can be radiated away.
  - Starcloud launched an NVIDIA H100 to orbit in November 2025 and trained a small model there. It has since raised at a $2.3B valuation [[6]](#references).
  - Google's Project Suncatcher studies clusters of solar-powered satellites carrying its TPU chips; the chips survived roughly 3x the expected five-year radiation dose [[7]](#references).

---

## 3. The Solution: Four Layers, From Near-Term to Long-Dated

| Layer | What it fixes | Examples | Timing |
| ----- | ------------- | -------- | ------ |
| Grid software | Simulates grid connections in minutes instead of years of study backlog | ThinkLabs AI, Piq Energy | Now |
| More from existing lines | Sensors and weather models let lines carry 10–40% more. One utility cut congestion costs by about $60M a year with a system costing under $1M [[8]](#references) | LineVision, Heimdall Power | Now |
| New power hardware and supply | Solid-state transformers replace scarce iron-core units; geothermal and fuel cells add firm power on site | Heron Power, DG Matrix, Fervo, Bloom Energy | Now to 3 years |
| New locations | Wave power and seawater cooling at sea; solar power and radiative cooling in orbit | Panthalassa, Starcloud, Google Suncatcher, Aetherflux | 2027 onward |

The near-term winners shorten _time-to-power_ at specific sites. That's also why software that finds hidden grid capacity, or lets a data center flex its load in exchange for a faster connection, is so interesting right now.

---

## 4. My Premises

| # | Premise | My weight |
| - | ------- | --------- |
| 1 | AI compute demand keeps compounding for 5+ years | 80% |
| 2 | Grid connections and transformer supply can't catch up within 5 years | 75% |
| 3 | Power arriving on site, or compute moving to the power, becomes standard for new AI sites | 60% |
| 4 | Orbit and ocean become cost-competitive only after launch and marine costs fall sharply | 70% |

**Conclusion:** startups that shorten time-to-power capture outsized value now. The ocean and orbit are long-dated options.

---

## 5. Risks: What Would Make Me Wrong

- **Overbuild.** Some analysts argue utilities are planning about twice the capacity needed by 2030. My response: even if total supply is overbuilt, time-to-power at specific sites is still the bottleneck.
- **Faster grids.** Permitting reform and interconnection fixes could arrive sooner than expected.
- **Efficiency.** Chips could become efficient enough to slow power-demand growth.
- **Orbit economics.** Starcloud's CEO says cost parity needs launches around $500/kg. Heat rejection at megawatt scale has never been done in orbit, radiation wears chips, and broken hardware can't be repaired.
- **Ocean risk.** Corrosion, storms and marine growth, and no commercial fleet is proven yet.

---

## 6. A Lesson From the Cost Curve

When I think about power hardware, I keep coming back to Tesla in 2006. Snapshot metrics (negative gross margin, capital intensity, unproven demand) would have made it an easy pass. What those metrics missed was the cost curve: lithium-ion battery pack prices fell from over $1,000/kWh around 2010 to about $108/kWh in 2025. For hardware riding a cost curve, the right question isn't where the margin is today, but where it's heading.

---

## Why I Care

Grid power-flow is solved with the same large sparse solvers I used in my NSF REU, and grid state estimation is an inverse problem like the one in my thesis. AI for science, my own field, is limited by this same compute and power.

---

## Conclusion

Chips get the headlines, but electrons and heat decide where AI actually runs. The next few years belong to whoever shortens the path from "data center built" to "data center powered": grid software, power electronics, and on-site generation. The ocean and orbit are where that same logic leads once the cost curves cooperate.

---

## References

1. [Roadmap: The AI data center stack - Bessemer Venture Partners](https://www.bvp.com/atlas/roadmap-the-ai-data-center-stack)
2. [Backlog of power plants seeking transmission grid connection - Berkeley Lab](https://emp.lbl.gov/news/backlog-power-plants-seeking-transmission-grid-connection-eased-somewhat-2025-amidst)
3. [Power transformers will face supply deficits of 30% in 2025 - Wood Mackenzie](https://www.woodmac.com/press-releases/power-transformers-and-distribution-transformers-will-face-supply-deficits-of-30-and-10-in-2025)
4. [Leopold Aschenbrenner's AI hedge fund and power companies - Fortune](https://fortune.com/2026/03/05/leopold-aschenbrenner-ai-hedge-fund-superintelligence-agi-power-companies-crypto-miners/)
5. [Panthalassa secures $140M for wave-powered AI systems - Water Power Magazine](https://www.waterpowermagazine.com/news/panthalassa-secures-140m-for-wave-powered-ai-systems/)
6. [Starcloud raises funding for orbital data centers - TechCrunch](https://techcrunch.com/2026/08/21/starcloud-raises-200-million-for-orbital-data-centers-as-launch-options-dry-up/)
7. [Exploring a space-based, scalable AI infrastructure system design - Google Research](https://research.google/blog/exploring-a-space-based-scalable-ai-infrastructure-system-design/)
8. [Advanced transmission technologies and dynamic line ratings report - ACORE](https://acore.org/wp-content/uploads/2026/07/AAR-and-DLR-Report.pdf)

---

_Last updated: December 2026_
