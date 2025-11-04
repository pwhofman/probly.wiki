This epic introduces evidential training functionality to the package, enabling evidential models to be easily trained. 
Evidential Deep Learning predicts the $\boldsymbol{\alpha}$ parameters of a Dirichlet distribution (in the case of classification) offering direct uncertainty representation and quantification without requiring multiple models or sampling.

---

## Motivation and Context
Evidential Deep Learning (EDL), as introduced in [(Sensoy et al., NeurIPS 2018)](https://arxiv.org/abs/1806.01768), provides a framework where networks output evidence parameters of a Dirichlet distribution, capturing both the prediction and its uncertainty.  

Integrating evidential training into our framework will allow users to easily train their models without having to think about the details of the training procedure.

---

## Goals

- Implement a  unified evidential training function with, at minimum, a common and torch implementation.
- Optionally, include flax.
- Allow users to choose their loss functions from the ones introduced in (Sensoy et al., NeurIPS 2018)
- Allow users to specify common hyper-parameters (number of epochs, learning rate, etc.)
- Provide sensible defaults aligned with the Evidential Deep Classification paper.  
- Provide example notebooks and documentation illustrating usage, loss configuration, and performance interpretation.

---

## Constraints

- Implementation must use lazy dispatching. Have a look at the transformations module for an example.
- Use the existing losses for the evidential train module. 
- Default hyper-parameters and loss weights should match recommendations from the Evidential Deep Learning paper. 
- Follow project standards for documentation, testing, and reproducibility.  

---

## References

[Sensoy, M., Kaplan, L., & Kandemir, M. (2018). Evidential Deep Learning to Quantify Classification Uncertainty. NeurIPS 2018.](https://arxiv.org/abs/1806.01768)  

---