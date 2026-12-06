---
layout: post
title: The Physics Middle Path Between Next-Token Models and World Models
date: 2026-11-30 12:05:00-0000
description: Simulators that build in known physics and learn only what's missing
tags: investing-thesis
categories: sample-posts
related_posts: false
---

_Context: This is one of three investment theses I prepared for the Bessemer Venture Partners analyst Superday in December 2026. The other two are [virtual measurement](/blog/2026/virtual-measurement/) and [compute follows power](/blog/2026/compute-follows-power/). This one is the most personal: it is roughly the commercial version of the research I do on reduced-order physical models and inverse problems._

**Thesis:** today's AI sits at two data-hungry extremes. At one end, language models learn by predicting the next token from trillions of words. At the other, world models try to learn how the physical world behaves from endless video, including video games. In between is a faster, cheaper path: simulators that build in the physics we already know and learn only what's missing. They need far less data, are useful today, and can be trusted where mistakes are expensive.

---

## 1. The Problem

- **Language models know a lot but don't simulate the physical world.** They learn patterns in text, not how a wing bends or a robot arm slips.
- **World models are promising but enormously data-hungry.** General Intuition trains action models on gameplay clips and raised a $320M Series A at a $2.3B valuation, led by Khosla Ventures [[1]](#references). World Labs, Decart and the big labs are chasing the same goal. Physical-AI funding reached $47.4B in the first half of 2026 [[2]](#references).
- **Exact physics simulators are accurate but slow.** A single engineering simulation can take hours or days, which limits how many designs get tested.
- **Robots lack practice data.** Collecting real-world experience is slow, expensive and sometimes dangerous.

---

## 2. Why Now: Attention Is Trickling In

- **Engineering simulation is consolidating, and AI-native challengers are scaling.** Synopsys bought Ansys for $35B [[3]](#references). PhysicsX raised $300M at a $2.4B valuation [[4]](#references).
- **Simulation for robots is getting funded.** Antioch raised a $32M Series A from Greylock to test robots in simulation calibrated to each customer's hardware [[5]](#references).
- **Investors are naming this frontier.** Bessemer's AI infrastructure roadmap lists world models and reinforcement-learning environments among its five frontiers for 2026 [[6]](#references).
- **Models seem to learn shared structure of reality, and we can read it.**
  - Goodfire, an interpretability company that raised a $150M Series B [[7]](#references), found that Arc Institute's DNA model Evo 2 arranges bacterial species on a curved geometric surface whose distances roughly follow the tree of life [[8]](#references). Reading a model's internal geometry recovered real biology.
  - "Plato's Key" (Stanford Hazy Research blog, November 2026) showed that a single rotation, solved in closed form with no gradient training, let 12 independently trained language models from 8 families use each other's internal representations of facts. Transfer reached a median 41% accuracy against a 55% ceiling, keeping about three-quarters of what is possible [[9]](#references). It supports the "Platonic Representation Hypothesis" that different models converge on a shared picture of the world [[10]](#references).

**Why this matters:** if separately trained models converge on the same underlying structure, and that structure is geometric and readable, then we can build known structure (physics) in from the start, instead of making every model rediscover it from scratch.

---

## 3. The Solution: The Middle Path

1. **Build in what we know.** Conservation laws, material properties and equations of motion go into the simulator directly.
2. **Learn only what's missing.** AI fills the gap between the clean equations and the messy real system: friction, wear, manufacturing variation.
3. **Calibrate to reality.** Tune the simulator to each real machine from a modest amount of measured data. This is the hard part and the moat, and mathematically it's an inverse problem.
4. **Use it two ways.** As fast surrogates that give engineers near-instant answers, and as calibrated practice worlds where robots learn and get tested before touching hardware.

| | Next-token models | **Physics middle path** | World models |
| - | - | - | - |
| Learns from | Trillions of tokens | Known equations + modest measured data | Endless video and gameplay |
| Strength | Breadth of knowledge | Trusted answers soon, with error bars | General physical intuition, long term |
| Weakness | Doesn't simulate physics | Needs the physics to be known | Data-hungry, hard to trust today |

A sharp example is crystallization. Whether a drug or protein forms a crystal, and which crystal form it takes, depends on tiny energy differences that pattern-matching alone can't see. In 1998 a more stable, less soluble form of the HIV drug ritonavir appeared and forced Abbott to reformulate. Physics-based crystal structure prediction with learned shortcuts beats either approach on its own.

---

## 4. The Long-Term Loop

As AI gets better at mathematics and physics, the loop closes. Models help discover the equations that govern a system; those equations go back into simulators; and simulators generate the data that trains better models. Interpretability work like Goodfire's suggests we can also pull scientific structure out of trained models directly. The companies that sit at that loop, combining physics, measurement and learning, have an advantage that pure data scale can't easily copy.

---

## 5. My Premises

| # | Premise | My weight |
| - | ------- | --------- |
| 1 | For most engineering and robotics problems, the governing physics is known well enough to build in | 75% |
| 2 | Building physics in cuts the data needed enough to matter commercially | 70% |
| 3 | Calibration to real systems, not the simulator itself, becomes the moat | 60% |
| 4 | Customers will pay for trusted answers with uncertainty estimates before world models mature | 65% |

**Conclusion:** physics-first simulation companies win real revenue in the next five years, while world models are still maturing.

---

## 6. Risks: What Would Make Me Wrong

- **The "bitter lesson."** With enough data and compute, general models have historically beaten hand-built knowledge, so world models could leapfrog. My answer: possibly in the long run, but engineers need trusted answers now, and the two approaches will likely merge, with physics as the starting point for learned models.
- **Free tools.** NVIDIA offers strong simulators (Isaac, Omniverse) for free.
- **Incumbents add AI.** Synopsys-Ansys and Siemens can bundle AI into tools engineers already use.
- **Early evidence.** Plato's Key is a blog post, not peer-reviewed, and tests only simple factual recall in language models. Goodfire's scientific results are promising but small-sample. I treat both as signals, not proof.

---

## 7. What I'd Look for in a Company

- A proprietary calibration loop with real customer systems, and data that improves with each deployment
- Uncertainty estimates customers can defend to their own engineers and regulators
- A first market where mistakes are costly and the physics is well understood (aerospace, energy equipment, industrial robots)
- A clear answer to "how does the model know when it's outside its training data, and what does it do then?"

---

## Why I Care

I build reduced-order physical models (my Penn pump model matched 89% of measured resonance frequencies), I solve inverse problems for calibration in my thesis, and I work with fast numerical solvers. Bessemer's own thinking, from its robotics predictions that world models "may be the shortcut" around expensive robot data to portfolio companies like Bedrock Robotics and ANYbotics that depend on simulation, made this the thesis I most wanted to debate.

---

## Conclusion

Both extremes need enormous amounts of data. The middle path builds in known physics and learns only the gap, so it delivers trusted results sooner. Over time it feeds a loop where AI helps discover the equations that improve the simulators. I'd bet on the companies that own the calibration between equations and reality.

---

## References

1. [General Intuition raises $320M Series A at $2.3B valuation - Dealroom](https://dealroom.co/news/136129-general-intuition-raises-320m-series-a-at-2-3b-valuation/)
2. [Physical AI funding, H1 2026 - Crunchbase News](https://news.crunchbase.com/venture/physical-ai-funding-startups-robotics-aerospace-h1-2026/)
3. [Synopsys completes $35 billion acquisition of Ansys - evertiq](https://evertiq.com/news/2025-07-18-synopsys-completes-35-billion-acquisition-of-ansys)
4. [PhysicsX raises $300M at $2.4bn valuation - tech.eu](https://tech.eu/2026/06/08/physicsx-raises-300m-at-24bn-valuation/)
5. [Antioch raises $32M to move robot testing into simulation - SiliconANGLE](https://siliconangle.com/2026/09/08/antioch-raises-32m-to-move-robot-testing-into-simulation/)
6. [AI infrastructure roadmap: five frontiers for 2026 - Bessemer Venture Partners](https://www.bvp.com/atlas/ai-infrastructure-roadmap-five-frontiers-for-2026)
7. [Our Series B - Goodfire](https://www.goodfire.com/blog/our-series-b)
8. [Finding the tree of life in Evo 2 - Goodfire Research](https://www.goodfire.com/research/phylogeny-manifold)
9. [Plato's Key - Stanford Hazy Research](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)
10. [The Platonic Representation Hypothesis - arXiv](https://arxiv.org/abs/2405.07987)

---

_Last updated: December 2026_
