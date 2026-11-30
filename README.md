<div align="center">

# Anisotropic Stochasticity for Inference-Time Scaling of Flow Models

**[Yeonwoo Cha](https://yeonwoo378.github.io/) · [Yunseo Park](https://pys0622.github.io/) · [Seunghoon Hong](https://maga33.github.io/)**

KAIST

</div>

<p align="center">
  <img src="assets/teaser.png" width="85%">
</p>

> **TL;DR.** Instead of isotropic noise, we branch particles in inference-time search with noise shaped by the **posterior covariance**. This puts stochasticity where it actually changes the final sample, while **preserving the flow marginals**.

## Abstract

Inference-time reward alignment explores multiple candidates during generation and favors those with higher intermediate rewards. Since flow models generate samples deterministically, such exploration relies on marginal-preserving stochastic differential equations (SDEs), which let duplicated candidates branch from a shared intermediate state into distinct trajectories. Prior works add Gaussian noise with equal variance across all dimensions, but much of this isotropic noise falls on directions that barely change the final generated sample. We analyze how such perturbations translate into variation among the predicted endpoints, explaining why isotropic noise can lead to inefficient exploration. Building on this analysis, we propose an anisotropic stochastic transition framework formulated as an SDE that preserves the original flow marginals. Our framework shapes the noise with the posterior covariance of the current state, allocating more noise to directions where perturbations change the final generated sample more. We further show that the drift adjustment required to preserve the original marginals reduces to an acceleration of the flow. Experiments on text-to-image reward alignment and offline-RL demonstrate improved reward–compute trade-offs, even after accounting for the additional computational overhead.

---

## Motivation

In SMC-based reward alignment, high-reward particles are duplicated, and the copies must **branch** into different trajectories. Flow models are deterministic, so branching relies on a marginal-preserving SDE. With **isotropic** noise, however, the copies often end up as nearly the same sample, because most of the noise falls on directions that barely affect the output.

<p align="center">
  <img src="assets/branching.png" width="55%">
  <br>
  <em>Candidates branched from the same intermediate state with one stochastic step, using the same noise norm. Prompt: "a photo of a bench."</em>
</p>

## Method

We shape the noise with the **posterior covariance** $\Sigma_{1|t}$ of the current state. It is proportional to the Jacobian of the endpoint prediction, so more noise goes to directions that actually change the final sample. The drift correction needed to preserve the marginals reduces to a simple **flow acceleration** $a_t$:

```math
dx_t = \Big[u_t(x_t) - \tfrac{g_t^2}{2}(1-t)^2\, a_t(x_t)\Big]dt + g_t\, \Sigma_{1|t}(x_t)^{1/2}\, dW_t .
```

- **Cheap to sample.** The noise comes from a 2-iteration Lanczos sampler that uses only VJPs, and the acceleration takes one JVP. A step costs about 4 NFEs.
- **Drop-in.** Our transition replaces the isotropic one only at SMC resampling (branching) steps. This adds about 6% wall-clock time for text-to-image generation.

## Results

We compare against **Best-of-N** and **SMC with isotropic noise** (FK-Steer). All compute budgets (NFEs) include the extra cost of our method.

### Text-to-Image (FLUX.1-dev)

<p align="center">
  <img src="assets/t2i_results.png" width="90%">
  <br>
  <em>Left: Aesthetic reward (held-out: PickScore). Right: ImageReward (held-out: GenEval).</em>
</p>

Our method gives a better reward–compute trade-off. Held-out metrics stay stable or improve, so the gains are not reward hacking.

### Offline RL (OGBench)

<p align="center">
  <img src="assets/offline_rl_results.png" width="90%">
  <br>
  <em>Success rate (solid) and execution steps (dashed).</em>
</p>

Our method reaches higher success rates in fewer steps. On `pointmaze-giant`, the gap widens as compute grows.

### Qualitative Comparison

<p align="center">
  <img src="assets/qualitative.png" width="95%">
</p>

## Contact

For any inquiries, please contact Yeonwoo Cha at [ckdusdn03@kaist.ac.kr](mailto:ckdusdn03@kaist.ac.kr).
