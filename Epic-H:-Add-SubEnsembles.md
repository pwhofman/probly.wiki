# Epic: Add SubEnsemble Support

This epic introduces **SubEnsembles** as a model architecture extension to the package.  

---

## Motivation and Context

Full ensembles can significantly improve model accuracy and are an important tool for uncertainty quantification, but they are often computationally expensive — requiring multiple copies of the entire model to be trained and stored.  

SubEnsembles are a lightweight alternative to traditional ensembles, where all ensemble members share the same frozen backbone but have independent trainable heads (a smaller set of layers on top). This enables the benefits of ensembling for large-scale models that may otherwise not be feasible. You can have a look [here](https://github.com/pwhofman/probly/blob/f48db44d59a283eb6e66371aefdec9e5d52e0b9d/src/probly/representation/subensemble.py) for an example.

---

## Goals

- Implement a SubEnsemble module that supports shared backbones with multiple independent heads.
- Provide an API similar to the existing ensemble transformation. Since a subensemble is a generalization of a regular ensemble, you could implement the subensemble and then adapt the ensemble transformation to make use of the subensemble transformations.
- Start with a common and torch implementation, but make it so that it is easily extensible to other frameworks such as Flax or TensorFlow.  
- Add examples demonstrating the SubEnsemble functionality, training workflow, and performance comparison to standard ensembles.
- Add tests for all of the functionality you implement.

---

## Constraints

- The **backbone must remain fixed** and identical across all ensemble members.  
- Each ensemble head should be **independently parameterized and trainable**, but share the same input features.  
- Implementation must remain **computationally efficient**, avoiding unnecessary duplication of backbone parameters.  
- Maintain compatibility with existing **model, training, and checkpoint interfaces**.  
- Follow project standards for **testing, code style, and reproducibility**.  
- Ensure that SubEnsemble outputs integrate smoothly with any **ensemble evaluation metrics** already available.

---