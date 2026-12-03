# MAGma: Masked Autoencoder for Terrain Generation

An academic research prototype exploring terrain-image generation and reconstruction from satellite imagery.

**Authors:** Luca Wheeler and Joshua Martinez · **Course:** Stanford CS 231N, 2024

[Project report](report/project-report.pdf) · [Poster](report/poster.pdf) · [Luca's portfolio](https://lucawheeler.com)

## Approach

The project fine-tunes a self-supervised masked autoencoder on **USGS Landsat 9** imagery, exploring counterfactual reconstructions for game-environment ideation. The report compares reconstruction behavior across masking ratios and discusses MSE, PSNR and SSIM, including an experimental combined ranking metric.

## Scope and limitations

- The prototype works with **224 × 224 terrain images**; it is not a production terrain editor.
- Generated outputs are images, not game-ready 3D terrain or height maps.
- Fine-detail artifacts, data limitations and alternative masking policies are discussed in the report.
- Incorporating topographical data and integrating with game engines are future work.
- Masking ratios are experimental settings, not accuracy scores.

## Repository contents

This is a **report and poster release**. The original training implementation is not included here; the repository does not claim that the experiments can be reproduced from these materials alone.

The report credits the methods and prior work used by the project. Please preserve both authors' attribution when referring to it.
