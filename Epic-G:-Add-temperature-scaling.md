This epic introduces [**temperature scaling**](https://arxiv.org/abs/1706.04599) as a post-processing calibration technique to improve the reliability of model confidences. It will provide users with a consistent and efficient way to apply calibration in a post-hoc manner.

---

## Motivation and Context

Many of neural networks tend to output **overconfident predictions**, which can mislead downstream users of model confidence scores. Proper calibration ensures that a model’s predicted probabilities better align with the true probability of correctness.  

Temperature scaling is a lightweight and well-established method for addressing this, requiring no retraining and minimal computational cost.  
Integrating it into our package will enhance model evaluation tools and improve user trust in model outputs, especially in domains where decision confidence matters. For an example implementation, you can have a look [here](https://github.com/pwhofman/probly/blob/f48db44d59a283eb6e66371aefdec9e5d52e0b9d/src/probly/calibration/temperature.py).

---

## Goals

- Develop a temperature function, similar to the functions in transformation, that can that can be easily applied to any trained model within the package. Start with a common and torch implementation.   
- Expose a simple API to fit the temperature parameter using a validation set and apply scaling during inference. It is up to you how you want to design this. One idea would be to have a function which takes in a model and a calibration dataset (along with possible hyper-parameters) and returns the model with it's logits scaled by the optimal value $T$.
- Provide **unit tests and example notebooks** demonstrating usage and calibration improvements.  

---

## Constraints

- The implementation must, at minimum, work with PyTorch, but should be easily extensible to other packages.  
- It should not alter model weights or require retraining — scaling occurs only at the output level.  
- Follow existing coding standards, test coverage, and documentation conventions for new components.  

---