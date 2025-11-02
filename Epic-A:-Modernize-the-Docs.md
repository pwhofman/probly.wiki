## Improve and Expand `probly` Documentation

Currently, `probly`'s documentation is minimal and lacks depth. New users do not get a clear understanding of what `probly` offers or how it can make machine learning models uncertainty-aware. Strengthening the documentation will make the library easier to learn, use, and contribute to.

### Motivation and Context
High-quality documentation is essential for helping users understand and adopt `probly`. Clear, consistent, and well-structured docs make it easier for newcomers to see how `probly` enhances machine learning models with uncertainty awareness, and for contributors to maintain and extend the library.  
Comprehensive documentation builds trust, reduces support overhead, and ensures that both conceptual explanations and practical examples are easy to follow.  
Finally, establishing a robust, warning-free documentation workflow improves long-term maintainability and ensures that new features are always properly documented.

### Goals
- **Clean build:** Fix all issues and warnings in the current documentation build to create a clean, stable baseline.  
- **Versioning:** By default the docs should follow the latest release of `probly`. There should be a toggle that allows for switching between different versions, including the current (unreleased) version of the repo.
- **Linking to code:** The docs have an API reference, which should link to the correct version (and respective line) of the code on GitHub. 
- **Automated checks:** Add a GitHub Action that **fails** on any documentation warning (unless explicitly ignored). This ensures the docs remain consistent and error-free.  
- **User Guide:** Write a well-structured User Guide that can be read like a book, introducing key concepts, components, and workflows in `probly` (similar in style to the [`scikit-learn` User Guide](https://scikit-learn.org/stable/user_guide.html)).  
- **Examples section:** Create an examples section with simple, self-contained tutorials that demonstrate different features of `probly` in practice. Again, 
- **Docstring tests:** Add doctests to verify that code examples in function and class docstrings run correctly during the docs build.

### Constraints
- The documentation test workflow should be lightweight and efficient.  
- Example code should execute during the documentation build and generate artifacts (plots, tables, etc.) that are automatically included in the final documentation.

---