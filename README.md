<div align="center">

<a href="https://openfly.art/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/openfly-b1-logo-tagline-cobalt.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/openfly-b1-logo-tagline-cobalt-light.svg">
    <img alt="OpenFly — Aerial Embodied Intelligence" src=".github/assets/openfly-b1-logo-tagline-cobalt-light.svg" height="80">
  </picture>
</a>

# EZCAM: Data, Benchmark, and Policy for Embodied Photography

**Guanzhou Lan**<sup>1,2,\*</sup>, **Xukun Qin**<sup>1,3,\*</sup>, **Pingrui Zhang**<sup>1,4</sup>, **Yuqi Yang**<sup>5</sup>, **Zhigang Wang**<sup>1</sup>, **Bin Zhao**<sup>1,2</sup>

<sup>1</sup>Shanghai Artificial Intelligence Laboratory · <sup>2</sup>Northwest Polytechnical University · <sup>3</sup>Ocean University of China · <sup>4</sup>Fudan University · <sup>5</sup>China Unidata Logistics Information Co., Ltd. · <sup>\*</sup>Equal contribution.

[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b?style=for-the-badge)](paper/EZCAM_arxiv.pdf)
[![Project Page](https://img.shields.io/badge/Project_Page-openfly.art-0a66d6?style=for-the-badge)](https://openfly.art/)
[![Hugging Face](https://img.shields.io/badge/Dataset-Hugging_Face-ff9d00?style=for-the-badge)](https://huggingface.co/datasets/IPEC-COMMUNITY/EZCAM)
[![Leaderboard](https://img.shields.io/badge/Leaderboard-EZCAM--Bench-8e44ad?style=for-the-badge)](https://openfly.art/leaderboard/)

<a href="https://openfly.art/">
  <img src=".github/assets/teaser.jpg" alt="EZCAM: The Autonomous Eye" width="90%">
</a>

<sub>▶ Click the image to watch the project film <i>The Autonomous Eye</i> (5:35) on <a href="https://openfly.art/">openfly.art</a>.</sub>

</div>

## Overview

Composition is born in 3D space, not in post-processing. **EZCAM** unites data, benchmark worlds, and policy for embodied photography:

- **EZCAM-Data** — 443,811 score-ascending records (347,111 Internet clips, 61,000 game trajectories, and 35,700 3DGS trajectories).
- **EZCAM-Bench** — 49 interactive 3D Gaussian Splatting (3DGS) scenes under one unified camera contract, with an online [leaderboard](https://openfly.art/leaderboard/).
- **EZCAM-Policy** — a camera policy that moves, looks again, and finds a better photograph across reconstructed 3DGS scenes, live commercial games, and a real drone.

## Release Status

- **2026-11** — The [preprint PDF](paper/EZCAM_arxiv.pdf), [project page](https://openfly.art/), [EZCAM-Bench leaderboard](https://openfly.art/leaderboard/), and [Hugging Face dataset](https://huggingface.co/datasets/IPEC-COMMUNITY/EZCAM) are online.
- **Coming soon** — Training & evaluation code (`code/`) and EZCAM-Policy checkpoints (`checkpoints/`).

## Repository Layout

- `paper/` — Preprint PDF ([`EZCAM_arxiv.pdf`](paper/EZCAM_arxiv.pdf)).
- `code/` — Training, inference, and EZCAM-Bench evaluation code (coming soon).
- `checkpoints/` — Pretrained EZCAM-Policy weights and configuration notes (coming soon).

## Architecture & Visual Highlights

<p align="center">
  <img src=".github/assets/policy.webp" alt="EZCAM-Policy Architecture" width="90%">
</p>

<p align="center">
  <img src=".github/assets/bestframes.webp" alt="EZCAM Best Frames" width="90%">
</p>

## Leaderboard

The [EZCAM-Bench leaderboard](https://openfly.art/leaderboard/) evaluates embodied camera policies on seen and unseen 3DGS environments. See the [leaderboard page](https://openfly.art/leaderboard/) for the evaluation protocol and submission form.

## Citation

The preprint is available at [`paper/EZCAM_arxiv.pdf`](paper/EZCAM_arxiv.pdf) (arXiv ID and BibTeX coming soon). Until then, please link to the project page: <https://openfly.art/>.
