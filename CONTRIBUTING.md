# Contributing Guidelines

Thank you for considering contributing to this project! We welcome contributions of all kinds, including bug reports, feature enhancements, documentation improvements, and code changes.

## Getting Started

1. **Fork the repository**
   - Click the "Fork" button at the top right of the repo page to create your own copy.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/repo-name.git
   cd repo-name
   ```
3. **Create a new branch**
   ```bash
   git checkout -b <branch-name>
   ```
   Use a descriptive name, e.g., `fix/issue-42` or `feature/add-contributing-md`.
4. **Install dependencies**
   ```bash
   uv sync   # or pip install -r requirements.txt if you use pip
   ```
5. **Make your changes**
   - Follow the existing code style (PEP 8) and keep changes focused.
   - Run the test suite (if any) to ensure nothing is broken.
6. **Commit your work**
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
7. **Push to your fork**
   ```bash
   git push origin <branch-name>
   ```
8. **Open a Pull Request**
   - Go to the original repository and click "New Pull Request".
   - Provide a clear title and description, referencing any related issues (e.g., `closes #12`).

## Code Style & Quality

- Follow **PEP 8** guidelines. Use `ruff` or `flake8` to lint your code.
- Keep functions small and well‑documented.
- Add or update unit tests for new functionality.
- Ensure the project passes all existing tests before submitting.

## Documentation

- Update the `README.md` or any relevant docs when adding new features.
- Use clear headings, code blocks, and examples where appropriate.

## Issue Reporting

- Search existing issues before creating a new one.
- Provide a clear title, description, and steps to reproduce.
- Include any relevant logs or screenshots.

## Pull Request Checklist

- [ ] My code follows the project's style guidelines.
- [ ] I have performed a self‑review of my changes.
- [ ] All new and existing tests pass.
- [ ] I have added documentation for any new functionality.
- [ ] I have referenced any related issues.

## Questions?

If you have any questions, feel free to open an issue or ask in the discussions tab. Happy coding!
