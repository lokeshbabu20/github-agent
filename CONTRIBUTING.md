# Contributing to This Project

Thank you for considering contributing to this repository! We welcome contributions of all kinds, including bug reports, feature requests, documentation improvements, and code contributions. Please follow these guidelines to make the process smooth for everyone.

## Getting Started

1. **Fork the repository**
   Click the "Fork" button at the top right of the repository page to create your own copy.

2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/repo-name.git
   cd repo-name
   ```

3. **Create a new branch**
   Use a descriptive name for your branch, e.g.:
   ```bash
   git checkout -b fix/issue-123
   ```

4. **Install dependencies**
   This project uses Poetry for dependency management. Install the required packages with:
   ```bash
   poetry install
   ```

5. **Make your changes**
   - Follow the existing code style (PEP 8, type hints, and docstrings).
   - Run the test suite to ensure nothing breaks:
     ```bash
     poetry run pytest
     ```

## Submitting a Pull Request

1. **Push your branch** to your fork:
   ```bash
   git push origin fix/issue-123
   ```

2. **Open a Pull Request**
   - Navigate to the original repository and click "New Pull Request".
   - Select your branch as the source and the `main` branch of the upstream repository as the target.
   - Provide a clear title and description. Mention any related issues (e.g., `closes #42`).

3. **Review Process**
   - The maintainers will review your PR and may request changes.
   - Respond to feedback promptly and push any additional commits to the same branch.

## Code Style & Guidelines

- **Formatting**: Use `black` for code formatting and `isort` for import ordering.
- **Linting**: Run `ruff` to catch style issues.
- **Type Checking**: Ensure type hints are correct and run `mypy`.
- **Documentation**: Update docstrings and, if applicable, the README.

## Reporting Issues

If you encounter a bug or have a feature idea, please open an issue with:
- A clear title.
- A description of the problem or feature.
- Steps to reproduce (for bugs).
- Any relevant logs or screenshots.

## Community

We value a welcoming and inclusive environment. Please be respectful and constructive in all communications.

---

Thank you for your contributions!
