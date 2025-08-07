Currently, `probly` does not provide any native visualization utilities. Users must rely on external packages or custom code to inspect uncertainty representations or analyze uncertainty measures. This epic aims to introduce flexible and informative visualization tools directly into `probly`.

### Goals

- Implement visualization support for existing uncertainty representations in `probly.representation` and uncertainty quantifications in `probly.quantification`.
- Enable visualizing for:
  - **Specific input instances**
  - **Summary statistics** or **distribution plots** across the dataset
- Include **standard visualizations** for common representation types:
  - **Set-based representations**: e.g., simplex plots for 3-class outputs
  - **Second-order uncertainty**: e.g., upper/lower probability envelopes for each instance
- Develop visualizations for **uncertainty measures**, such as:
  - **Total Uncertainty (TU)**
  - **Aleatoric Uncertainty (AU)**
  - **Epistemic Uncertainty (EU)**
  - Plots should support both **per-instance** visualization and **aggregated dataset-level** views
- Investigate and propose **creative visualization strategies** for:
  - Outputs with **more than 3 classes**, where standard simplex plots are not applicable
  - **High-dimensional** uncertainty structures or large datasets
- Enable **comparison between different uncertainty representations and measures**, with meaningful and interpretable visualizations to highlight differences, strengths, and weaknesses.


### Constraints

- Visualizations should be **optional** and introduce **no hard dependencies** on specific plotting libraries.
  - Prefer optional or lightweight libraries (e.g., `matplotlib`, `plotly`)
- Visualization modules should be designed to be **extensible** for future representations or visual styles.
- Where possible, visualizations should **reuse existing computation logic** to avoid duplication.