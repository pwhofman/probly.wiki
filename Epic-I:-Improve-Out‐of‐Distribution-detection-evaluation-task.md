# Epic: Improve Out-of-Distribution Detection Evaluation Task

This epic focuses on enhancing the Out-of-Distribution (OOD) detection evaluation functionality by expanding the set of available metrics.  
Currently, the OOD evaluation only supports AUROC (Area Under the Receiver Operating Characteristic), which provides limited insights.

---

## Motivation and Context

Out-of-Distribution detection plays an important role in assessing a model’s ability to identify inputs that differ from its training distribution, which is a critical requirement for building trustworthy machine learning systems.  

While AUROC is a standard metric, it alone does not capture all aspects of OOD detection quality, for example, it does not reflect performance at specific operating thresholds. Thus, this epic should implement additional metrics such as the AUPR (Area Under the Precision-Recall Curve) and FPR@95% TPR (False Positive Rate at 95% True Positive Rate). 

---

## Goals

- Extend the [OOD evaluation function](https://github.com/pwhofman/probly/blob/main/src/probly/evaluation/tasks.py) to support multiple standard metrics beyond AUROC.  
- At a minimum, implement:  
  - AUPR (Area Under the Precision-Recall Curve)
  - FPR@95% TPR (False Positive Rate at 95% True Positive Rate)
- Optionally, include [(see here for reference)](https://arxiv.org/pdf/2306.14658):
  - FNR@95
  - FPR, FNR at any user-defined rate
- Provide a unified API to use the OOD metrics consistently within the already existing OOD evaluation function.  
- Update documentation, including metric definitions, usage examples, and result interpretation guidance.

---

## Constraints

- Maintain compatibility with existing OOD detection APIs and output structures.  
- Metric implementations must be numerically stable.
- Don't add additional dependencies. The sklearn package should support many of the aforementioned metrics or tools to compute the metrics.
- Follow existing code quality, testing, and documentation standards.  

---