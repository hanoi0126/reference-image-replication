<div align="center">

# Improving Reference Image Replication<br>for Tuning-free Personalized Image Generation

**IPSJ Journal 2026**

Hiroto Osaka · Masahiro Suzuki · Yutaka Matsuo

[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/license/mit)

</div>

## Overview

**Can a model preserve a person's identity without copying their face from the reference image?**

We use a vision-language model to measure how often a generated face looks copied from the reference.
We compare two ways to reduce this effect in [FastComposer](https://github.com/mit-han-lab/fastcomposer).
**Face Separation Loss** penalizes near-identical face pixels, while **Essential Loss** compares
identity features averaged across rotations.

<p align="center">
  <img src="assets/generated-results.png" width="100%" alt="Figure 4. Compare each reference portrait and prompt with the outputs from FastComposer, Face Separation Loss, and Essential Loss.">
</p>

Across 15 subjects and 30 prompts, the **Replication Rate** fell from **85.15%** to
**77.35%** with Face Separation Loss and **79.65%** with Essential Loss.
Both methods slightly reduced prompt consistency.

## Quick Start

We use Python 3.10 and [Poetry](https://python-poetry.org/) for dependency management.

```bash
git clone https://github.com/hanoi0126/reference-image-replication.git
cd reference-image-replication
poetry env use 3.10
poetry install --no-root
```

To generate images with the FastComposer baseline, use a CUDA GPU compatible with
PyTorch 1.13.0. Request access to [Stable Diffusion v1.5](https://huggingface.co/benjamin-paine/stable-diffusion-v1-5)
and set `HUGGINGFACE_TOKEN` before downloading the weights.

```bash
bash scripts/download_model.sh
poetry run python -m fastcomposer.batch_infer
```

The [batch configuration](configs/batch_infer_config.yaml) pairs 15 reference portraits
with 30 prompts and saves the generated images under `outputs/`.

## Experiments

| Experiment | Paper | Code |
| :--- | :---: | :---: |
| Replication Rate | Sec. 4.2 | [link](fastcomposer/evaluate_replication.py) |
| Face Separation Loss | Sec. 5.2 | [link](fastcomposer/model.py#L595-L660) |
| Essential Loss | Sec. 5.3 | [link](fastcomposer/model.py#L665-L685) |
| Image Generation | Fig. 4 | [link](fastcomposer/batch_infer.py) |
| Identity Preservation and Prompt Consistency | Table 1 | [link](fastcomposer/evaluate_similarity.py) |

For [training](fastcomposer/train.py), we use [FFHQ-FastComposer](https://huggingface.co/datasets/mit-han-lab/ffhq-fastcomposer),
released by the FastComposer team at MIT HAN Lab.
The [training configuration](configs/train_config.yaml) selects the loss and its weight.

<details>
<summary>Evaluation settings</summary>

Table 1 reports the average Replication Rate from Gemini 1.5 Pro 002 and Gemini 2.0 Flash 001.
The [evaluation configuration](configs/eval_config.yaml) selects one judge per run and defaults
to Gemini 2.0 Flash Lite. The judge script sends the reference, generated image, and few-shot
example to the Gemini API. The similarity script uses OpenAI CLIP ViT-L/14 for prompt
consistency, whereas the paper reports OpenCLIP ViT-H/14.

</details>

## Citation

If you find our work useful, please consider citing our paper.

```bibtex
@article{osaka2026improving,
  title   = {Improving Reference Image Replication for Tuning-free Personalized Image Generation},
  author  = {Hiroto Osaka and Masahiro Suzuki and Yutaka Matsuo},
  journal = {IPSJ Journal},
  volume  = {67},
  number  = {1},
  pages   = {126--139},
  year    = {2026},
  doi     = {10.20729/0002006761}
}
```
