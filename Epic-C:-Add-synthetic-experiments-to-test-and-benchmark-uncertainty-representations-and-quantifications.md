Currently, `probly` does not include any standardized way to **test**, **compare**, or **benchmark** the different uncertainty representations and quantification methods it provides. This epic proposes the development of simple, well-controlled **synthetic experiments** to better understand the behavior, strengths, and limitations of each approach.

### Goals

- Develop a collection of **simple synthetic tasks** that serve as benchmarks for uncertainty modeling.
- Use these experiments to **highlight the behavior** of different uncertainty representations and quantification methods.
- Design experiments that vary along meaningful axes:
  - **Amount of uncertainty** (high vs. low)
  - **Number of classes** (binary vs. multiclass)
  - **Input feature complexity** (few vs. many features)
  - **Task type** (classification, regression, etc.)
  - ...
- Provide examples for **different types of tasks**:
  - **Classification**
  - **Regression**
  - ...
- Use the synthetic tasks to **benchmark and compare** different methods in a controlled and reproducible way.
- Integrate with the visualization tools (see Epic B) to allow **interpretation and comparison** of results.

### Constraints

- Keep datasets **simple and interpretable**, e.g., low-dimensional data for easy visualization and debugging.
- Ensure experiments are **reproducible** and **lightweight** so they can be used in CI or as sanity checks.
- Avoid introducing heavy dependencies; rely on core libraries (e.g., NumPy, scikit-learn, matplotlib).
- Make it easy to extend the set of tasks with new examples in the future.