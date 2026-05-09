# Lab 04 — LIF Neuron Simulation (Python)

**Course:** ITAI 4374 — Neuroscience as a Model for AI  
**Student:** Jeran Kilpack  
**Platform:** Python (Google Colab)

---

## What I Did

This lab implements the Leaky Integrate-and-Fire (LIF) neuron model from scratch in Python using a discrete-time simulation loop, then extends it to explore rate coding vs. temporal coding, multi-layer network propagation, and the effect of noisy input on spike timing variability.

## The LIF Model

The discrete-time LIF equation updates membrane voltage at each time step:

```
dV = dt * (-(V[t] - V_rest) / tau + I[t] / C)
V[t+1] = V[t] + dV
```

When V crosses the threshold, a spike is recorded and V resets. This approach (unlike the Wolfram NDSolve version) makes the integration explicit and step-by-step, which builds intuition for how numerical ODE solvers work.

## Key Sections

**Part 2 — Basic LIF:** Implemented the core simulation with constant current injection from t=20ms to t=180ms. Produced a membrane potential trace with a clear sawtooth spike pattern.

**Rate vs. Temporal Coding:** Compared two encoding strategies. Rate coding counts spikes per window; temporal coding uses precise spike timing. Temporal coding preserved more information per spike but was more vulnerable to noise-induced timing errors.

**Multi-layer Network Propagation:** Built a small feedforward network (input → hidden → output neurons) where each layer's spikes served as current pulses to the next. The output neuron fired only when sufficient convergent input arrived from both hidden neurons — an early demonstration of integration and selection, which is the foundation of deep network computation.

**Experiment 4 — Noisy Input:** Replaced constant current with current plus Gaussian noise, producing irregular spike timing that more closely resembles real biological neurons.

## What I Learned

What surprised me most was how much computational power emerges from such simple rules. Even a five-neuron network already shows layer-wise filtering, propagation delays, and information compression. This reframes how I think about deep learning — modern networks are actually far simpler in many ways than biological circuits, using continuous activations and clean matrix math rather than the noisy, sparse, timing-dependent spike trains that real neurons rely on. The brain's use of spikes is not a limitation: it is an energy-efficient code that AI is only beginning to imitate through spiking neural networks.

## Challenges

The discrete-time simulation required careful choice of the time step (dt = 0.1ms) to avoid numerical instability. A time step that is too large causes the voltage to overshoot the threshold and produce artifacts; too small and the simulation becomes unnecessarily slow. This tradeoff between accuracy and computational cost is itself a reflection of the challenges in biological neural modeling.
