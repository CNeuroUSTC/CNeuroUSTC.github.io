---
author: Ruihong Shen
title: "Contextual Learning: Memory Mixing and Context-Specific Updating"
---

When context is uncertain, how can an animal combine memories to make a decision and still update each memory selectively? The discussion considers memory mixing during decision-making and de-mixing during updating, drawing on a Bayesian framework for contextual inference. [Heald, Lengyel, and Wolpert (2023)][context]

1. **Bayesian inference in a single neuron.** Under what assumptions can somatic membrane potential encode a Bayesian posterior? In the conductance-based model, the soma's leak conductance and reversal potential set the prior, and basal dendritic inputs contribute likelihoods weighted by their reliability. [Jordan et al. (2024)][dendrites]
2. **Context-specific memory updating.** Inhibitory interneurons could gate dendritic plasticity so that new evidence selectively updates memories associated with the inferred context. The discussion also considers how these computations might extend to neuronal assemblies and interactions across brain areas. [Jordan et al. (2024)][dendrites] · [Onasch et al. (2026)][gating]
3. **Learning rates under noise and context shifts.** The proposed strategy distinguishes sensory noise within a context from shifts in the environmental mean. Within a context, it assigns a lower learning rate to noisier observations. Across contexts, inhibitory gating could select a memory to update or allow a new memory to form while preserving existing memories. [Wilmes et al. (2025)][uncertainty] · [Jordan et al. (2024)][dendrites] · [Onasch et al. (2026)][gating]

### Readings

- Heald, Lengyel, and Wolpert (2023). [Contextual inference in learning and memory][context]. *Trends in Cognitive Sciences*.
- Jordan et al. (2024). [Conductance-based dendrites perform Bayes-optimal cue integration][dendrites]. *PLOS Computational Biology*.
- Onasch et al. (2026). [Assembly-based computations through contextual dendritic gating of plasticity][gating]. *Neuron*.
- Wilmes et al. (2025). [Uncertainty-modulated prediction errors in cortical microcircuits][uncertainty]. *eLife*.

[context]: https://doi.org/10.1016/j.tics.2022.10.004
[dendrites]: https://doi.org/10.1371/journal.pcbi.1012047
[gating]: https://doi.org/10.1016/j.neuron.2026.07.028
[uncertainty]: https://doi.org/10.7554/eLife.95127
