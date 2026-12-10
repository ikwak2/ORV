# ORV: An Operational Readiness Validation Framework for CCTV Traffic Accident Surveillance

## Overview
This repository implements a real-time CCTV-based accident detection system using parameter-efficient video transformers (Binary ViViT + LoRA).

--------------------------------------------

## Dataset

CADP data: https://ankitshah009.github.io/accident_forecasting_traffic_camera

UCF Crime 101 https://www.crcv.ucf.edu/research/real-world-anomaly-detection-in-surveillance-videos/
 
UTIC: https://www.utic.go.kr/guide/utisRefCctv.do

![UTIC](https://github.com/ikwak2/ORV/blob/a93ca4b50bcb6fc17d07fb53bcf44e133191ca9f/main/assets/UTIC.gif)

--------------------------------------------

## Repository Structure

```text
CCTV_accident_detection/
│
├── assets/        # visualization results
├── cam/           # Grad-CAM++, LayerCAM and Attention-Rollout + YOLO
├── models/        # video transformer models (ViViT, TimeSformer, VideoMAE)
│
├── LICENSE
└── README.md
```

--------------------------------------------

## Installation

```text
pip install -r requirements.txt
```

--------------------------------------------

## Training

```text
python train.py
```

--------------------------------------------

## Visualization
We provide attention rollout visualization results.
![Attention_rollout](https://github.com/ikwak2/ORV/blob/a93ca4b50bcb6fc17d07fb53bcf44e133191ca9f/main/assets/Attention_rollout.png)
