# Lab 02 — Cortical Column Voting Simulation

**Course:** ITAI 4374 — Neuroscience as a Model for AI  
**Student:** Jeran Kilpack  
**Platform:** Python (Google Colab)

---

## What I Did

This lab simulates a simplified cortical column voting mechanism inspired by Jeff Hawkins' Thousand Brains Theory. Multiple independent cortical columns each receive noisy, partial sensory input, form individual beliefs about object identity, and vote to reach a collective consensus. The goal was to test how noise level, column count, and vote weighting affect the accuracy and stability of the consensus.

## How It Works

Each `CorticalColumn` object maintains a belief distribution over three possible objects (Cube, Sphere, Pyramid). On each time step it receives a noisy perception signal favoring the true object, slowly updates its beliefs using a weighted running average (0.95 old + 0.05 new), and casts a vote. The `consensus_vote` function aggregates all column beliefs and computes a confidence score.

## Experiments

**Baseline (6 columns, 20% noise):** Confidence locked at 1.0 immediately — the signal was so dominant over noise that all columns agreed from the first time step.

**High Noise (80% noise):** Confidence fluctuated around 0.5 with visible instability. Columns disagreed, beliefs oscillated, and the consensus changed over time. This confirmed the model was responding meaningfully to noise rather than trivially saturating.

**More Columns (20 columns, 20% noise):** Confidence saturated at 1.0 again even faster — more columns averaged out random errors, matching the Thousand Brains Theory prediction that more cortical columns produce more reliable perception.

**Vote Weighting (weights 0.1–0.9):** Once consensus was established under low noise, vote weight had no effect on the final confidence value. This suggests weighting matters most during early uncertainty or high-noise conditions, not after consensus has formed.

## What I Learned

The most interesting result was how cleanly the model demonstrated the noise-averaging property of ensemble systems. Adding more cortical columns didn't just improve confidence — it essentially eliminated uncertainty entirely, mirroring how the brain uses massive redundancy across millions of neurons to produce stable, robust perception from individually noisy signals. The high-noise experiment was critical for validating the model: a system that always returns 1.0 confidence regardless of noise would be trivially useless. Seeing the fluctuating confidence under 80% noise confirmed the voting mechanism was genuinely meaningful.

## Challenges

The main challenge was tuning the belief update rate (0.95/0.05 split) to produce realistic behavior — too fast and the system snapped to certainty immediately even under noise; too slow and it never converged. The slow update rate (essentially a low-pass filter on incoming signals) is itself a biologically inspired design choice, mirroring how cortical columns integrate evidence over time rather than reacting instantly to each input.
