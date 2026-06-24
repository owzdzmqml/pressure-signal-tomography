# Intelligent Pressure-Signal-Based Tomography for Spatially Resolved Solids Concentration and Velocity in Fluidized Beds

## Overview
This project proposes a **dual-step data-driven neural framework** for flow field reconstruction from sparse pressure measurements in a single bubble gas-solid system.

The task is a highly **ill-posed inverse problem**: mapping 32 pressure sensors → 2D flow field (VOF + velocity magnitude).

---
## 1. Problem

We address a nonlinear and severely ill-posed inverse problem in multiphase flow reconstruction:


### Key challenges:
- Sparse sensor measurements
- Strongly nonlinear pressure–flow relationship
- Highly imbalanced data (bubble events are rare)
- Dominant background (steady phases)

---

## 2. Method Overview

We propose a **dual-step reconstruction framework**:

### Stage I: Flow Regime Classification
A temporal classification model identifies the flow regime:

- All-solid (quasi-steady bed)
- All-gas (void state)
- Bubble-included (dynamic transient state)

Only bubble-included samples are passed to Stage II.

---

### Stage II: Focused Flow Reconstruction
A deep neural network reconstructs high-resolution flow fields only for bubble events.

This significantly reduces background bias and improves reconstruction accuracy.

---

## 3. Model Architecture

## 3.1 Module I: Spatiotemporal Classification Network

### Input:
- 400-frame pressure sequence
- 32 sensors × engineered features

### Feature set per sensor:
- Raw pressure signal
- Pressure gradient
- Inter-sensor differences
- Sliding-window statistics (window=10)
- Height encoding
- Time encoding

### Architecture:
- 1D Convolution (spatial correlation across sensors)
- Bidirectional LSTM (temporal modeling)
- Fully connected classification head (Softmax)

### Output:
- Flow regime class:
  - All-solid
  - All-gas
  - Bubble-included

---

## 3.2 Module II: Focused Reconstruction Network

### Input:
- 30-frame bubble-centered pressure window
- Structured mapping of 32 sensors → 8×8 grid

### Architecture:
- 3D CNN Encoder (spatiotemporal feature extraction)
- Latent bottleneck representation
- 3D CNN Decoder (transposed convolution upsampling)

### Enhancements:
- Residual connections
- SE attention module
- Spatiotemporal feature fusion

### Output:
- 64×64 solids volume fraction (VOF)
- Particle velocity magnitude

---

## 4. Data

### Input:
- 32 circumferential pressure sensors
- 400 time steps (≈2 seconds)

### Output (CFD simulation):
- 2D flow field on 64×64 grid:
  - Solids volume fraction (VOF)
  - Velocity magnitude

---

### Preprocessing:

#### Spatial mapping:
- Unstructured CFD mesh → 64×64 Cartesian grid
- Linear interpolation

#### Physical masking:
- Circular reactor domain
- Radius = 0.08 m
- Non-physical regions removed during training and evaluation

---

## 5. Training Pipeline
## Stage I: Classification

```bash
python set6feature_c032.py      # feature engineering
python sort_6d_c032.py          # train classification model
```
## Stage II: Classification
```bash
python huigui_datachuli.py      # bubble sample extraction & preprocessing
python huigui_resnet.py         # VOF reconstruction
python huigui_resnet_velo.py    # velocity reconstruction
```
## 6. How to Run
### Step 1: Install dependencies
```bash
pip install -r requirements.txt
```
### Step 2: Train classification model
```bash
python sort_6d_c032.py
```
### Step 3: Train reconstruction model
```bash
python huigui_resnet.py
python huigui_resnet_velo.py
```

