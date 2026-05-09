# Lab 05 — Sensory Processing & AI Perception

**Course:** ITAI 4374 — Neuroscience as a Model for AI  
**Student:** Jeran Kilpack  
**Platform:** Python (Google Colab, CPU track)

---

## What I Did

This lab explores how the brain transforms raw physical signals into perception, and compares those biological mechanisms to what artificial neural networks learn independently. Working through four parts — retinal filtering, CNN feature comparison, auditory processing, and experiments — I implemented the computational principles the brain uses and tested them directly against AI equivalents.

## Structure

### Part A — "Be the Retina"
Implemented two biologically-inspired image filters from scratch: a center-surround (difference-of-Gaussians) filter mimicking retinal ganglion cells, and an oriented Gabor filter mimicking V1 simple cells. Applied both to grayscale images and compared their edge detection responses.

### Part B — "Inside a CNN"
Compared the hand-engineered biological filters to features learned automatically by a pretrained VGG16 CNN. The CNN's first-layer filters visually resemble Gabor-like edge detectors — an independent convergence on the same solution that the brain evolved. Later layers showed progressively more abstract, global features, mirroring the V1 → V4 → IT cortex hierarchy.

### Part C — "Hearing in Pictures"
Explored how AI treats audio classification as a vision problem by converting audio to spectrograms and feeding them to CNNs. The brain does not do this — it processes temporal patterns directly — and the lab examined when each approach is better.

### Part D — Experiments
Three parameter-sweep experiments tested filter behavior:
- **Experiment 1 (Scale):** Larger Gaussian sigma produced smoother, broader edge responses — trading detail for noise tolerance.
- **Experiment 2 (Orientation):** Gabor filters are strongly orientation-selective; rotating the kernel from 0° to 135° preferentially detected edges at different angles, matching V1 orientation columns.
- **Experiment 3 (Noise Robustness):** Both filters remained functional up to ~50% noise. The Gabor filter outperformed center-surround at high noise levels due to its oscillating structure providing some built-in selectivity against random noise.

## What I Learned

The most important insight from this lab is that local filtering is a universal first stage — both evolution and gradient descent independently discovered it because natural images are locally correlated. However, low-level filtering alone cannot explain the brain's robustness to noise and occlusion. That robustness comes from top-down feedback: higher visual areas use prior knowledge to actively guide what early areas look for, something feedforward CNNs fundamentally cannot replicate.

The audio-as-vision approach used by AI is also revealing: it works well for stable frequency content but cannot match the brain's millisecond-level temporal precision. The binding problem — combining signals from different senses into a unified percept — remains one of the deepest unsolved challenges in both neuroscience and AI.

## Challenges

Running on CPU only (no GPU available) meant skipping the GPU-track training cells in Parts B and C. Pre-computed results were used for those sections. The core 🟢 exercises — filter implementation, visualization, and experiments — were all completed in full.
