---
layout: post
title: Virtual Measurement, or Seeing What Is Hard to See
date: 2026-11-30 12:10:00-0000
description: Cheap signals, read by AI, are starting to stand in for expensive measurements
tags: investing-thesis
categories: sample-posts
related_posts: false
---

_Context: This is one of three investment theses I prepared for the Bessemer Venture Partners analyst Superday in December 2026. The other two are [the physics middle path](/blog/2026/physics-middle-path/) and [compute follows power](/blog/2026/compute-follows-power/). All three share one thread: the most valuable AI companies in the physical world will combine what we already know, such as physics and cheap existing measurements, with modest amounts of new data, instead of brute-forcing everything from scratch. All three also grow out of the problem I work on most, inverse problems: reconstructing what you can't observe from what you can measure._

**Thesis:** cheap images and sensors, read by AI, are starting to predict measurements that used to be expensive, slow, destructive or impossible. The value shifts from the instrument to the software that does the translation, and to the data that piles up every time it runs.

---

## 1. The Problem: The Important Things Are Hidden

The things that matter most are often the hardest to see: a tumor's immune environment, a defect buried in a 3D chip, a crack inside a battery, corrosion inside a pipe, an ore body underground.

- **Seeing them is expensive or destructive.** In cancer, a multiplex immunofluorescence (mIF) test that maps a couple dozen proteins can cost thousands of dollars per sample, so even advanced labs run it on only a small fraction of patients. A routine H&E slide costs about $5–10 and already exists for nearly every cancer patient [[1]](#references).
- **New hardware breaks old tools.** Chips now put power wiring on the back and stack layers in 3D, which blocks optical fault-finding. One defect hunt took six weeks [[2]](#references).
- **Data exists but goes unused.** Up to 97% of hospital data is never used, and Bessemer calls combining data types (records, imaging, genomics) the "holy grail" of healthcare AI [[3]](#references).

---

## 2. Why Now: Attention Is Trickling In

- **Pathology.** GigaTIME (Microsoft Research, Providence and UW; _Cell_, December 2025) turns ordinary H&E slides into "virtual" mIF maps across 21 protein channels. It was trained on about 40M cells, then applied to 14,256 patients to generate 299,376 virtual slides across 24 cancer types. It found 1,234 significant links to biomarkers, staging and survival, and was checked on 10,200 outside patients. The weights are open [[1]](#references), [[4]](#references). The signal: a $10 image can stand in for a test that costs thousands.
- **Chips.** Diamond-based magnetic sensors map current inside a chip without cutting it open; a six-week fault hunt took under a minute. QuantumDiamonds raised €15M of equity plus a €76M EU Chips Act grant [[5]](#references).
- **Factories.** China now requires non-destructive testing of EV batteries, which is pushing fast X-ray CT onto production lines [[6]](#references). Lumafield raised a $75M Series C [[7]](#references).
- **Infrastructure.** The US faces a $3.7T infrastructure gap [[8]](#references). Mach9 raised a $34M Series A, co-led by Bessemer, to turn laser scans into engineering drawings [[9]](#references).
- **Underground.** The IEA projects a possible 30% copper shortfall by 2035 [[10]](#references). KoBold Metals raised $537M to find deposits by modeling what's underground [[11]](#references).

---

## 3. One Pattern Across Many Markets

| Market            | Cheap signal                 | Expensive or hidden truth it predicts           | Examples                         |
| ----------------- | ---------------------------- | ----------------------------------------------- | -------------------------------- |
| Pathology         | H&E slide (~$5–10)           | Protein-level immune map (thousands of dollars) | GigaTIME, Noetik, Orakl Oncology |
| Chips             | Magnetic field above the chip | Current flowing through buried layers           | QuantumDiamonds, EuQlid          |
| Factories         | A few fast X-ray views       | Full 3D view of every battery or chip           | Lumafield, Glimpse               |
| Infrastructure    | Laser scans, robot sensors   | Engineering drawings, condition of assets       | Mach9, Gecko Robotics, ANYbotics |
| Subsurface        | Geophysical surveys          | Where the ore body actually is                  | KoBold Metals, Terra AI          |
| Clinical imaging  | Low-field, portable MRI      | Diagnostic-quality scans outside big hospitals  | InkSpace Imaging                 |

In [my imaging post](/blog/2025/imaging/) I argued that whoever controls acquisition, annotation and models in imaging will hold a powerful position, and that imaging-native clinical-trial infrastructure is underbuilt. This thesis extends that argument beyond biology.

---

## 4. Where the Value Accrues

- **Not the sensor alone.** Hardware gets copied and carries thinner margins.
- **The translation layer.** Software that reconstructs and interprets, sold per scan or per site.
- **The data flywheel.** Every scan improves the model, and paired data (cheap signal plus ground truth) is hard for competitors to recreate. GigaTIME needed about 40M paired cells from one health system. That pairing is the moat.

---

## 5. My Premises

| # | Premise | My weight |
| - | ------- | --------- |
| 1 | In many industries, the costliest problems are "we can't see inside" problems | 80% |
| 2 | AI can predict the expensive measurement from the cheap one accurately enough to change decisions | 65% |
| 3 | Paired training data (cheap signal plus ground truth) is scarce and compounds into a moat | 70% |
| 4 | The translation software can be sold as a recurring product, not one-off services | 60% |

**Conclusion:** virtual-measurement software companies can become large and defensible.

One more reason I care about this now is Eroom's Law. Drug development keeps getting more expensive mainly because drugs fail in Phase 2, and they fail because we pick the wrong biology or the wrong patients. Cheap, rich measurement attacks exactly that, earlier and at scale.

---

## 6. Risks: What Would Make Me Wrong

- **Accuracy at the edges.** Virtual measurements may fail on rare cases, which is exactly where decisions matter most. Calibrated uncertainty, knowing _when_ the virtual answer is wrong, may be the most valuable piece of all.
- **Regulation.** Clinical uses need FDA clearance and reimbursement codes, which is slow.
- **Incumbents bundle it.** KLA, Siemens, GE and the pathology-scanner makers could add the software to their hardware.
- **Open models compress value.** GigaTIME's weights are open, so the moat has to be proprietary paired data and workflow, not the model.
- **Some markets are small.** Inline industrial CT is well under $1B. The scale has to come from running the same software across markets.

---

## 7. What I'd Look for in a Company

- Exclusive access to paired data, and a plan to keep generating it
- A buyer who already pays for the expensive measurement, so the savings are obvious
- Validation on outside data, not just the training set
- A path from one market to adjacent ones using the same reconstruction engine

---

## Why I Care

Reconstruction from indirect measurements is my core skill: CT deblurring in my NSF REU, Bayesian inverse problems in my thesis, and multimodal MRI subtyping of glioblastoma at Mayo Clinic. Bessemer's Healthcare AI roadmap calling multimodal data the "holy grail" [[3]](#references), and its investments in Mach9 and ANYbotics, suggested this way of thinking fits how the firm already invests.

---

## Conclusion

The instrument used to be the moat. Increasingly, the moat is the model that reads a cheap signal and the paired data that taught it. Across pathology, chips, factories, infrastructure and the subsurface, the same reconstruction pattern repeats, and the companies that own the translation layer and its data will be the ones that see what others can't.

---

## References

1. [GigaTIME: Scaling tumor microenvironment modeling using virtual population generated by multimodal AI - Microsoft Research](https://www.microsoft.com/en-us/research/blog/gigatime-scaling-tumor-microenvironment-modeling-using-virtual-population-generated-by-multimodal-ai/)
2. [A €91M bet on the diamond microscope that could be Europe's next ASML - TNW](https://thenextweb.com/news/quantumdiamonds-91m-eu-chips-act-inspection)
3. [Roadmap: Healthcare AI - Bessemer Venture Partners](https://www.bvp.com/atlas/roadmap-healthcare-ai)
4. [GigaTIME, Cell paper - PubMed](https://pubmed.ncbi.nlm.nih.gov/41371214/)
5. [With EU backing, QuantumDiamonds aims to speed up chip manufacturing - TechCrunch](https://techcrunch.com/2026/07/08/with-eu-backing-quantumdiamonds-aims-to-speed-up-chip-manufacturing/)
6. [Industrial CT market trends 2026 - Microvista](https://www.microvista.de/en/posts/industrial-ct-market-trends-2026/)
7. [Lumafield announces $75 million Series C](https://www.lumafield.com/article/lumafield-announces-75-million-series-c-funding-and-bill-cronin-as-head-of-revenue)
8. [ASCE report card gives US infrastructure highest-ever C grade - ASCE](https://www.asce.org/publications-and-news/civil-engineering-source/society-news/article/2025/03/25/asce-report-card-gives-us-infrastructure-highest-ever-c-grade)
9. [Mach9 raises $34M after pivoting to AI CAD software - TechCrunch](https://techcrunch.com/2026/10/21/mach9-raises-34m-after-pivoting-to-ai-cad-software/)
10. [Global Critical Minerals Outlook 2025 - IEA](https://www.iea.org/reports/global-critical-minerals-outlook-2025/executive-summary)
11. [KoBold used AI to find copper, now investors are piling in to the tune of $537M - TechCrunch](https://techcrunch.com/2025/01/02/kobold-used-ai-to-find-copper-now-investors-are-piling-in-to-the-tune-of-537m)

---

_Last updated: December 2026_
