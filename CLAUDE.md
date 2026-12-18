# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal academic website for Hamidreza Yaghoubi (Ph.D. student, UMD GAMMA Lab), deployed to GitHub Pages at `https://hamidrezayaghoubi.github.io`.

It is a hand-written static site: plain HTML and one stylesheet. There is no JavaScript, no build step, no framework and no Jekyll (`.nojekyll` tells GitHub Pages to serve the files as they are). What you see locally is exactly what deploys.

## Local development

```bash
python3 -m http.server 4173   # then open http://localhost:4173
```

## Layout

- `index.html` — the homepage, in order: hero (photo, profile buttons, name, role, one-line statement, one short paragraph), Research (three one-sentence columns), Publications, Industry (the Tapsi role: one line, then three term-and-paragraph rows), Honors, Service, footer.
- `blog/index.html` — post list. `blog/<slug>.html` — one file per post, written by hand.
- `assets/site.css` — every style for every page (design tokens at the top). There is no script file.
- `images/` — `photo-360.{webp,jpg}` and `photo-720.{webp,jpg}` (head-and-shoulders crop of `Profile.jpg`), `pubs/*.webp` (600x400 publication thumbnails), favicons.
- `404.html`, `sitemap.xml`, `robots.txt` — maintained by hand; add new pages to `sitemap.xml`.
- `about/`, `cv/`, `blog.html` — redirect stubs that keep old URLs working (`/cv/` goes to the CV PDF, which lives in the same folder).
- `papers/` — the PDFs (not committed).

## Editing rules

Design (rebuilt on 1 Dec 2026 after the user said "I don't like the website at all" and an independent design review):

- White background, light only. No dark theme, no theme toggle, no `prefers-color-scheme` styles. The user: "the background should be white, I don't like the dark thing."
- "This is not a paper, this is a website" (the user). So: one sans family (Inter), sentence-case headings above their content, a single centred column. No serif text, no all-caps or letter-spaced labels, no left rail of section labels, no rules between sections (one hairline above the footer only).
- Minimal means fewer elements and less text, not more decoration. No cards, gradients, scroll animations, badges, sticky header, diagrams or interactive widgets. Do not add sections such as a skills list.
- No research visual. Four were tried and rejected (a toy quantization plot, a bar chart labelled "Figure 1", an interactive boundary sketch, a two-lane research map). Research is three one-sentence columns, all at the same weight: Robustness, Efficiency, Multimodal AI (the user disliked a greyed-out "Next" label for the third).
- Content width is 1040px; the user found 888px "super tight". Running paragraphs stay at 640px or less.
- Profile buttons sit under the photo in two rows of three (Email, Google Scholar, CV; then GitHub, LinkedIn, X), as icons. Both the position and the 2×3 arrangement are explicit user requests.
- No Experience, Education, Teaching, News or Writing sections, and no two-column blocks: the user removed them on 1 Dec 2026 (the research-assistant roles too). The hero carries the degree and advisor, the header links to the blog, and Service ends with a link to the CV for the rest. Do not add them back.
- Industry exists because the user felt two years as a Machine Learning Engineer at Tapsi had been shrunk to one line; keep it a full-width section. Facts come from the CV only ("GPS denoising" is not on it and was dropped).
- Honors and Service share one row style (`.ledger`): a date on the left, one line per item. Service is one row per role (venue, then the role in grey), never a sentence; the user asked for a list and for every reviewer role to be shown.
- Keep it skimmable: visitors give the page a few seconds, and the first publication should be visible without much scrolling. Do not add prose above the publications. Publication summaries are one line.
- All text is left-aligned; do not justify. The user asked about justifying on 1 Dec 2026 and the design review advised against it (browsers leave wide word gaps, worst on phones, and it brings back the printed-paper look).
- Colours: text `#1d1d1f`, secondary `#6e6e73`, links `#0066cc`, hairlines `#e8e8ed`, hover fill `#f5f5f7`. No other accent.

Content:

- The research story is one claim: *making AI efficient and robust*. New copy should connect to that claim rather than list topics.
- Future direction, from the user's research statement: models that stay efficient and robust on long inputs of text, audio and video. Do not narrow it back to "video understanding" or "spatiotemporal reasoning" alone.
- Frame the research by the general problem (robustness to distribution shift, efficiency), never by application domain. Do not describe the work as "image classification" or "trajectory forecasting"; the ideas are meant to transfer across domains.
- Claims about papers must match the PDFs, not memory: DaC and LFR avoid group labels *for training* (LFR still tunes on a labeled validation set); Recti-Q "recovers a substantial portion" (nearly half only in the worst case).
- No inline `<style>`, `style` attributes or `onclick`; put styles in `assets/site.css`.
- The CV is hosted in the repo at `cv/Hamidreza_Yaghoubi_CV.pdf` (it used to be a Google Drive link). To update it, replace that file and keep the name; no links change. The user chose (1 Dec 2026) to publish the CV as it is, including the phone number and the two under-review entries with their titles and venues; the rule about keeping those titles off the site applies to the HTML pages, not to this PDF. It is linked from the header of every page, the CV profile button, the last line of Service, and the `/cv/` redirect stub (`cv/index.html`).
- To add a publication: add an `<article class="pub">` in `index.html` and a 600x400 WebP thumbnail in `images/pubs/`.
- To add a blog post: copy an existing post file, then add it to `blog/index.html` and `sitemap.xml`.

## Research papers (ground truth for website copy)

Papers are in `papers/` (not committed to git). Do not claim things about these papers that are not stated here. For everything else (degrees, dates, titles, service, teaching), the CV is the source of truth: as of the 24 Nov 2026 CV the degrees are Ph.D. and M.S. in Electrical and Computer Engineering, the employer is spelled "Tapsi" (Machine Learning Engineer), and ICRA reviewing was 2025 only.

**Recti-Q** (IROS 2026) — `Recti-Q.pdf`
- Full title: "Feature-Space Rectification for Out-of-Distribution-Robust Quantized Perception in Edge Robotics"
- Identifies the "Quantization-Induced Robustness Gap": PTQ models preserve clean-input accuracy but degrade significantly under distribution shift (sensor noise, weather, novel environments)
- Solution: freeze the quantized backbone, train a small LoRA adapter on the classifier head using source data only. Less than 1% parameter overhead (as small as 6 KB)
- Architecture-agnostic (CNNs and Transformers); evaluated on ImageNet-C and PACS
- Authors: Hamidreza Yaghoubi*, Parastoo Pilevar*, Ming C. Lin

**PolySona** (IROS 2026) — `PolySona.pdf` (the PDF is the earlier ICLR 2026 submission, with a different title)
- Title on the CV and the site: "PolySona: Modular Driving Styles in Trajectory Prediction"
- Mixture-of-Experts (LoRA) framework to extract latent driving styles in trajectory prediction models
- Addresses rare/safety-critical scenarios where driving style diversity produces multi-modal trajectory outcomes
- Enables counterfactual simulation and style-consistent predictions
- NOT about temporal understanding in the VLM/video sense; NOT about real-time on-vehicle inference specifically
- Authors: Laura Zheng, Hamidreza Yaghoubi, Tony Wu, Tianyi Zhou, Ming C. Lin

**IROS 2025** — `2503.04994.pdf`
- Full title: "Quantifying and Modeling Driving Styles in Trajectory Forecasting"
- Analyzes how driving styles are distributed in real-world trajectory datasets (TDBM, MDSI); integrates style into forecasting as a conditioning variable to address style imbalance and improve performance on rarer styles. The paper does NOT propose resampling
- NOT about temporal understanding or on-vehicle real-time operation
- Authors: Laura Zheng*, Hamidreza Yaghoubi Araghi*, Tony Wu, Sandeep Thalapanane, Tianyi Zhou, Ming C. Lin

**Decompose-and-Compose** (CVPR 2024) — `Decompose and Compose CVPR 2024 Paper.pdf`
- Addresses spurious correlation via compositional image manipulation
- Uses class activation maps to separate causal from spurious components; creates counterfactual training data by combining image elements
- Achieves better worst-group accuracy without group labels
- Authors: Fahimeh Hosseini Noohdani, Parsa Hosseini*, Aryan Yazdan Parast*, Hamidreza Yaghoubi Araghi, Mahdieh Soleymani Baghshah

**Annotation-Free Group Robustness** (OOD-CV @ ICCV 2023) — `2312.04893.pdf`
- Proposes LFR (Loss-Based Feature Re-Weighting): infers data groupings from ERM model losses, resamples to create a balanced set, retrains only the last layer
- No group annotations required; outperforms prior annotation-free methods, especially under high spuriosity
- Authors: Mahdi Ghaznavi, Hesam Asadollahzadeh, Hamidreza Yaghoubi Araghi, Fahimeh Hosseini Noohdani, Mohammad Hossein Rohban, Mahdieh Soleymani Baghshah

**ACTIV** (ICLR 2027, accepted; the user said so on 17 Dec 2026) — `ICLR_2027-Spatio-Temporal_Hallucination_Revision.pdf` (the revised submission)
- Full title: "ACTIV: Reducing Spatiotemporal Hallucinations in Video Language Models through Token Interventions"
- Training-free contrastive decoding: builds spatial and temporal negatives by averaging the already-computed visual tokens across locations or time, so it needs only one video encoding pass; weights the two contrasts by Jensen–Shannon divergence of the predictions
- Also introduces the Video Evidence Margin (VEM), which checks whether the real visual features make an answer more probable than random replacements
- Evaluated on VidHalluc, VideoHallucer and EventHallusion with Qwen2.5-VL-7B, LLaVA-OneVision-7B and LLaVA-Video-7B; best training-free average on each model. On LLaVA-Video-7B: +3.87 VidHalluc and +5.38 EventHallusion over the unmodified model, and about 22–26% lower estimated latency than the authors' implementation of SEASON
- Authors (from the CV): H. Yaghoubi, P. Pilevar, R. Gupta, M. C. Lin. No paper or code link yet; the site says "Paper and code coming soon". When links exist, link the title and replace that line with Paper and Code links.

**Under review** (no PDF here; facts from the CV only, so keep the site copy to what the title says)
- "ShareSpan: Data-Driven Level Allocation for Low-Bit Post-GELU Quantization in Transformers": post-training quantization for vision transformers. Authors: H. Yaghoubi, P. Pilevar, Y. Chen, A. Bali, A. Bawa, M. C. Lin
- The venue is double-blind, and the user asked (25 Nov 2026) to keep under-review titles off the site: the "Under review" list shows one untitled description line per paper, with no title, acronym, author list or venue. Do not add those, or a News item, until the paper is accepted.
