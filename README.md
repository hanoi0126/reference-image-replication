# Replication-Effect-Mitigation

Official implementation of "Improving Reference Image Replication for Tuning-Free Personalized Image Generation"

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📖 Overview

This repository contains the implementation of our paper accepted at IPSJ Journal (情報処理学会論文誌 Vol.67 No.1, Jan. 2026).

We address the **copy-paste effect** in Tuning-Free personalized image generation, where reference image details are excessively replicated. Our method introduces two novel loss functions:

- **Face Separation Loss**: Penalizes excessively small pixel differences in facial regions
- **Essential Loss**: Extracts robust identity features through multi-angle rotation and feature aggregation

### Key Features
- ✅ Reduces replication effect while preserving subject identity
- ✅ Tuning-free approach - no per-subject fine-tuning required
- ✅ Novel evaluation metric: **Replication Rate (RR)** using VLM
- ✅ Built on FastComposer architecture

## 🎯 Results

| Model | Replication Rate (↓) | Identity Preservation (↑) | Prompt Consistency (↑) |
|-------|---------------------|--------------------------|----------------------|
| Base Model | 85.15% | 0.577 | 0.161 |
| + Face Sep Loss | 77.35% | 0.566 | 0.152 |
| + Essential Loss | 79.65% | 0.578 | 0.154 |

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/hanoi0126/Replication-Effect-Mitigation.git
cd Replication-Effect-Mitigation

# Install dependencies
pip install -r requirements.txt
```

## 💻 Usage

### Training

```bash
# Train with Face Separation Loss
python train.py \
  --model_path "mit-han-lab/fastcomposer" \
  --dataset_path "path/to/ffhq-fastcomposer" \
  --loss_type "face_separation" \
  --lambda_face 1.0 \
  --delta 0.01 \
  --output_dir "./outputs/face_sep"

# Train with Essential Loss
python train.py \
  --model_path "mit-han-lab/fastcomposer" \
  --dataset_path "path/to/ffhq-fastcomposer" \
  --loss_type "essential" \
  --lambda_et 1.0 \
  --output_dir "./outputs/essential"
```

### Inference

```bash
python generate.py \
  --model_path "./outputs/face_sep" \
  --reference_image "path/to/reference.jpg" \
  --prompt "a man <|image|> wearing a santa hat" \
  --output_path "./outputs/generated.png"
```

### Evaluation

```bash
# Evaluate Replication Rate using VLM
python evaluate.py \
  --reference_dir "path/to/references" \
  --generated_dir "path/to/generated" \
  --vlm_model "gemini-1.5-pro-002" \
  --output_file "results.json"
```

## 📊 Evaluation Metrics

We propose **Replication Rate (RR)** - a novel metric using Vision-Language Models (VLM) to quantify the copy-paste effect:

```python
RR(%) = (Number of Replicated Images / Total Images) × 100
```

The VLM judges whether each generated image is a "natural variation" or "replication" of the reference image.

## 🗂️ Dataset

We use the [ffhq-fastcomposer](https://github.com/mit-han-lab/fastcomposer) dataset:
- 70,000 image-text pairs from FFHQ
- Training split used for additional learning
- Custom evaluation set with 15 subjects × 30 prompts


## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
