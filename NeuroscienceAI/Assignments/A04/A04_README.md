# Assignment A04 — LIF Neuron Simulation (Wolfram Language)

**Course:** ITAI 4374 — Neuroscience as a Model for AI  
**Student:** Jeran Kilpack  
**Platform:** Wolfram Language (Mathematica)

---

## What I Did

This assignment implements and explores the Leaky Integrate-and-Fire (LIF) neuron model — one of the most widely used mathematical models of biological neural firing — using Wolfram Language's NDSolve. The work moves from a basic single-neuron simulation through an interactive dashboard, frequency-current (f-I) curves, rate coding with sinusoidal input, and three parameter-sweep experiments.

## The LIF Model

The LIF differential equation models the membrane voltage of a neuron as:

```
tau * V'[t] = -(V[t] - Vrest) + R * I[t]
```

When V[t] reaches the threshold, the neuron fires a spike and the voltage resets. This captures the core integrate-and-fire dynamic while remaining computationally tractable.

## Key Experiments

**Baseline simulation:** Firing 11 spikes under constant 3.5 nA input over 200ms, with voltage traces showing the characteristic sawtooth pattern of repeated charging and reset.

**Interactive Dashboard (Manipulate):** Built a real-time slider interface for threshold, time constant (tau), and input current. Key finding: the rheobase (minimum current to produce a spike) was approximately 16 nA under default parameters.

**f-I Curve:** Plotted firing rate against input current from 0 to 35 nA. The neuron starts firing at 15 nA and the curve is roughly linear with mild saturation — unlike real neurons, because the LIF model lacks a true refractory period.

**Rate Coding with Sine Wave Input:** Demonstrated that a 5 Hz sinusoidal input current (ranging 3–27 nA) is encoded in the density of spike bursts. The frequency and rough shape of the wave are preserved, but fine amplitude detail is lost — illustrating the core tradeoff of rate coding.

**Experiment 1 — Threshold Sweep:** Swept threshold from -65 to -45 mV. Spike count dropped from 31 to 0 — at -45 mV, the equilibrium voltage exactly equals the threshold so the neuron never crosses it.

**Experiment 2 — Time Constant Comparison:** tau = 0.010 s produced 17 spikes (fast, steep rises); tau = 0.050 s produced 3 spikes (smooth, gradual curves). This mirrors how fast-spiking interneurons versus slow pyramidal neurons differ in biological circuits.

**Experiment 3 — Noisy Input:** Replaced constant current with 18 ± 8 nA random noise. Each of three runs produced a different spike count and timing pattern — demonstrating how real neural variability emerges from stochastic synaptic input.

## What I Learned

The most surprising result was how abruptly the neuron transitions from silence to rapid firing at the rheobase — the threshold effect is far more dramatic in simulation than reading about it suggests. The f-I curve also revealed an important limitation of the LIF model: real neurons saturate much more strongly at high currents due to ion channel dynamics and refractory periods that the model abstracts away entirely.

## Challenges

The interactive Manipulate widget does not export to PDF correctly (the live output is replaced by a blank frame). This is a known limitation of exporting interactive Wolfram notebooks — the widget works perfectly in the live environment but cannot be captured as a static image.
