---
layout: portfolio
title: "Reasoning through Measurement"
portfolio_slug: masters-thesis
description: "Master’s thesis: an agentic, training-free approach to 4D spatial understanding."
portfolio: true
---

**Reasoning through Measurement: An Agentic, Training-Free Approach to 4D Spatial Understanding** — Master’s thesis, Photogrammetry and Remote Sensing (ETH Zürich) and Robotics and Perception Group (University of Zurich), October 2026.

Supervised by Dr. Christos Sakaridis, Vukasin Bozic, Danilo Dordevic, Dr. Nikola Popovic (INSAIT), Prof. Dr. Konrad Schindler and Prof. Dr. Davide Scaramuzza.

<a href="{{ '/assets/portfolio/masters-thesis/thesis.pdf' | relative_url }}"><i class="fa-regular fa-file-pdf" aria-hidden="true"></i> Read the full thesis (PDF)</a> · <a href="{{ '/assets/portfolio/masters-thesis/explainer.mp4' | relative_url }}"><i class="fa-solid fa-film" aria-hidden="true"></i> Watch the 3-minute explainer</a>

## The question

Vision-language models often struggle to say how something moved in 3D: whether a subject walked forward then turned left, or whether the camera moved closer to it. This thesis asks whether these questions get easier if the model doesn’t have to estimate the geometry itself.

## The approach

The method separates physical measurement from spatial reasoning. A frozen vision-language model (Qwen3-VL-8B-Instruct) reads the question, picks the measurement it needs and names the subject. Frozen perception models then compute the measurement: SAM 3 for subject masks, Open-D4RT for 4D point tracks and camera poses, Orient Anything V2 for facing direction, plus numerical geometry for alignment and robust aggregation. Four high-level tools cover subject motion, camera motion, subject–camera distance change and relative viewpoint change. Each tool returns a report, and the model reasons over that report to choose its answer. No training is involved at any stage.

<img src="{{ '/assets/portfolio/masters-thesis/architecture-diagram.png' | relative_url }}" alt="Architecture diagram: Qwen3-VL-8B selects a measurement tool, and SAM 3, Open-D4RT, Orient Anything V2 and numerical geometry return a measurement report" loading="lazy" data-zoomable style="width: 100%; height: auto;">
<p><em>The reasoning model selects a measurement tool; the host runs its perception and geometry stages and returns a report (Fig. 3.1 of the thesis).</em></p>

## Results

On the complete DSI-Bench evaluation (7,076 question–video instances), the method reaches **63.76%** sample-wise and **52.46%** group-wise accuracy, the best among the compared methods with 8B reasoning backbones. On 800 matched instances with the same 8B backbone, it reaches 59.63%: **18.38 points** above a local reproduction of SpatialClaw and 18.13 points above the tool-free baseline.

The thesis also explores how to extend the agent to a broader range of spatial questions, and reports which failure modes still need work.
