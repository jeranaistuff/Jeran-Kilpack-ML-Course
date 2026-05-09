# Assignment A03 — Bridging Neuroscience and Artificial Intelligence

**Course:** ITAI 4374 — Neuroscience as a Model for AI  
**Student:** Jeran Kilpack  
**Tool Used:** Wolfram Alpha

---

## What I Did

This assignment is a comprehensive three-part analysis mapping the architecture of the human brain to equivalent structures in artificial intelligence. Using Wolfram Alpha as a research and visualization tool, I built detailed comparison tables, brain diagrams with AI counterparts, and an integration essay examining where neuroscience can guide the future of AI design.

## Structure

### Part 1 — Neural Network Comparison Analysis
- Mapped the four components of a biological neuron (dendrites, soma, axon, synapses) to their artificial equivalents (inputs, summation node, output, weights).
- Wrote a 150-word comparison essay contrasting all-or-nothing action potentials with continuous ReLU/sigmoid activations.
- Built a comprehensive table comparing biological and artificial networks across 9 dimensions including parallelism, learning rules, memory, and attention.

### Part 2 — Brain Architecture and AI Design
- Diagrammed the brain's four-tier hierarchy (brainstem → cerebellum → diencephalon → cerebral cortex) and mapped each region to an AI architecture.
- Key mappings: visual cortex → CNNs, hippocampus → LSTMs, parietal cortex → Transformers, prefrontal cortex → RL agents, amygdala → reward/penalty functions.
- Analyzed the amygdala's dual-pathway (fast thalamic / slow cortical) architecture and its implications for fast-risk detection modules in AI.
- Examined the hypothalamus as a model for adaptive learning rate schedulers, and the cerebellum as the biological analog of residual connections (ResNet).

### Part 3 — Integration Analysis and Future Implications
- Wrote an integration essay arguing that neuroscience provides a roadmap for overcoming AI's three biggest limitations: energy inefficiency, poor generalization, and catastrophic forgetting.
- Produced a radar chart comparing biological and artificial networks across five dimensions (processing efficiency, learning capability, adaptability, energy consumption, generalization).
- Identified four future research directions: neuromorphic computing, continual learning, capsule networks, and brain-computer interfaces.

## What I Learned

The cerebellum-as-ResNet analogy was particularly clarifying: both systems add a corrective signal on top of existing output rather than replacing it. Similarly, understanding the amygdala's dual-pathway architecture helped me see why modern RL agents separate fast policy networks from slower value networks — it's not just an engineering choice, it mirrors millions of years of evolutionary optimization for survival under uncertainty.

## Challenges

The biggest challenge was distinguishing between analogies that are structurally meaningful versus ones that are superficially convenient. Not every brain region maps cleanly onto an AI architecture — the goal was to identify relationships where the *functional principle* (not just the outcome) is shared, such as the hypothalamus's closed-loop setpoint control matching adaptive learning rate schedulers.
