# CSE475: Machine Learning & Deep Learning Assignments

This repository contains the code and analysis for my coursework in CSE475. The projects focus on advanced Object Detection architectures, Semi-Supervised Learning, and Self-Supervised Learning  strategies.

##  Project Structure

### Assignment 1: YOLO Object Detection Evolution
In this assignment, I explored the evolution of the YOLO (You Only Look Once) architecture. I implemented three recent versions to analyze their performance improvements and architectural changes.

* **Models Implemented:** YOLOv10, YOLOv11, and YOLOv12.
* **Key Task:** Trained each model on custom datasets and evaluated metrics like mAP (Mean Average Precision) and inference speed.
* **Comparative Analysis:** Conducted a side-by-side comparison to determine the most efficient model for real-time detection tasks.

**Notebooks:**
* [YOLOv10 Implementation](https://www.kaggle.com/code/najmulhaque430/yolo-v10-165b2e)
* [YOLOv11 Implementation](https://www.kaggle.com/code/iftekharuddin27/yolo-v11)
* [YOLOv12 Implementation](https://www.kaggle.com/code/iftekharuddin27/yolo-v12)
* [Model Performance Comparison](https://www.kaggle.com/code/iftekharuddin27/yolo-comparision)

---

### Assignment 2: Semi-Supervised & Self-Supervised Learning
This assignment focuses on training deep learning models with limited labeled data using advanced learning paradigms.

#### 1. Semi-Supervised Learning
* **Method:** Implemented **Pseudo-Labeling** to generate artificial labels for unlabeled data, allowing the model to iteratively learn from a larger dataset.

#### 2. Self-Supervised Learning  Pre-training
I explored two distinct Self-Supervised Learning architectures to learn feature representations without manual labels:
* **SimCLR:** A contrastive learning approach using a ResNet backbone.
* **MAE (Masked Autoencoder):** A reconstruction-based approach using a Vision Transformer (ViT) backbone.

#### 3. Fine-Tuning (Downstream Task)
* **Workflow:** Transferred the pre-trained weights from SimCLR and MAE to a downstream classification/detection task.
* **Comparison:** Evaluated how these specific pre-training weights perform compared to standard initialization.

**Notebooks:**
* [SSL Pre-training & Pseudo-Labeling](https://www.kaggle.com/code/najmulhaque430/cse475-sec03-groupa-assignment2)
* [Self-SL Fine-Tuning](https://www.kaggle.com/code/iftekharuddin27/self-sl-fine-tunnig)

##  Tools & Technologies
* **Frameworks:** PyTorch, Ultralytics YOLO, timm
* **Architectures:** ResNet, Vision Transformer (ViT)
* **Techniques:** Contrastive Learning, Masked Image Modeling, Pseudo-Labeling
* **Environment:** Kaggle Kernels


### Project Structure

```bash
CSE475-Machine-Learning
│
├── README.md
│
├── assignment_1             
│   ├── yolo_v10.ipynb
│   ├── yolo_v11.ipynb
│   ├── yolo_v12.ipynb
│   └── yolo_comparison_xai.ipynb    
│
└── assignment_2            
    ├── ssl_pretraining.ipynb
    └── ssl_finetuning.ipynb

```
