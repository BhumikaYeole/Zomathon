# Improving Kitchen Prep Time (KPT) Prediction  
## Signal Intelligence + Hybrid IoT Augmentation

---

## Problem Statement

Zomato operates a large-scale food delivery ecosystem where delivery time accuracy directly impacts:

- Customer experience  
- Rider efficiency  
- Operational costs  

A key component of ETA prediction is **Kitchen Prep Time (KPT)** — the time taken by a restaurant to prepare an order after confirmation.

Current KPT models rely heavily on merchant-marked **Food Order Ready (FOR)** signals, which suffer from:

- Rider-triggered marking  
- Early marking bias  
- No visibility into dine-in or competitor load  
- Merchant behavioral inconsistencies  

This introduces label noise, causing:

- Early rider arrival and idle waiting  
- ETA fluctuations  
- Increased cancellations  
- Higher operational costs  

---

## Objective

Improve KPT prediction accuracy **by enhancing input signal quality**, not by modifying the core prediction model.

The solution must:

- Reduce bias in FOR signals  
- Capture live kitchen rush  
- Scale across 300K+ merchants  
- Improve official success metrics  

---

## Solution Overview

We introduce a **Signal Intelligence Layer** that strengthens input signals before they reach the existing KPT model.

### Core Components

1. **True KPT Reconstruction**
   - Merchant-level bias correction
   - Trust-based correction weighting

2. **Restaurant Live Rush Index (RLRI)**
   - Detects external kitchen load
   - Adds rush-aware buffering

3. **Merchant Signal Trust Scoring**
   - High Trust
   - Medium Trust
   - Low Trust

4. **Hybrid IoT Augmentation (Selective)**
   - 15% high-volume merchants
   - AI vision / smart shelf sensors
   - Near-ground-truth completion timestamps

---

## Dataset Construction

Since proprietary data was not provided, we curated a structured production-style dataset.

### Merchant Dataset (300 merchants)

Each merchant includes:
- Merchant ID
- Trust category
- Average KPT
- Rush sensitivity

### Order Dataset (10,000 orders)

Each order includes:
- Order ID
- Merchant ID
- Order timestamp
- Travel time
- External rush flag
- True KPT (ground truth)
- Corrupted FOR signal
- Enhanced prediction
- Hybrid IoT prediction

This dataset simulates realistic operational logs with behavioral bias and rush dynamics.

---

## Evaluation Metrics (Aligned with Problem Statement)

We evaluate:

- **P50 ETA Error**
- **P90 ETA Error**
- **Average Rider Wait Time**
- **Rider Idle Time**
- **Order Delay Rate**

---

##  Results Summary

| Metric | Baseline | Enhanced | Hybrid IoT |
|--------|----------|----------|------------|
| P50 Error | Reduced | ↓ | Further ↓ |
| P90 Error | High | Significant ↓ | Further ↓ |
| Avg Rider Wait | High | Reduced | Lowest |
| Rider Idle | Moderate | Controlled | Balanced |
| Order Delay Rate | High | Reduced | Lowest |

The Signal Intelligence Layer significantly improves reliability while maintaining realistic operational trade-offs.

---

## Business Impact Projection

Assumptions:

- 1,000,000 daily orders  
- ₹3 per rider-minute  

Even a small reduction in rider wait time per order scales to:

> Multi-crore annual operational savings.

---

##  Why This Approach Works

Instead of retraining the model, we:

- Fix label corruption upstream  
- Add rush-awareness  
- Introduce trust-weighted correction  
- Use selective IoT for tail-risk control  

This makes the solution:

- Scalable  
- Production-feasible  
- Hardware-optional  
- Cost-efficient  

---

## Key Insight

Improving signal truth improves delivery truth.

Small per-order accuracy improvements create massive system-level efficiency gains at scale.
