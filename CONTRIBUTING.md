# Contributing to the GitHub Multi-Agent System

Thank you for considering contributing to this project! We welcome contributions of all kinds — from bug reports and documentation improvements to new features and enhancements.

## How to Contribute

1. **Fork the repository**
   - Click the *Fork* button at the top right of the repository page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/github-multi-agent-system.git
   cd github-multi-agent-system
   ```
3. **Create a new branch**
   ```bash
   git checkout -b <your-branch-name>
   ```
   Use a descriptive branch name, e.g., `fix/readme-typo` or `feature/add-logging`.
4. **Make your changes**
   - Follow the existing code style (PEP 8, type hints, and docstrings).
   - Run the test suite (if any) to ensure nothing is broken.
5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
   Keep commits focused and atomic.
6. **Push to your fork**
   ```bash
   git push origin <your-branch-name>
   ```
7. **Open a Pull Request**
   - Navigate to the original repository and click *New pull request*.
   - Select your branch as the source and the `main` branch of this repository as the target.
   - Fill out the PR template (or include a clear description of what changed and why).
   - Reference any related issues using `closes #<issue-number>`.

## Code Style & Quality

- **Formatting**: Use `ruff` (or `black`/`flake8` if you prefer) to format code. The project already includes a `pyproject.toml` with configuration.
- **Type hints**: Add type hints for public functions and classes.
- **Docstrings**: Follow the Google style docstring format for modules, classes, and functions.
- **Testing**: If you add new functionality, include unit tests in a `tests/` directory.

## Reporting Issues

If you encounter a bug or have a feature request, please open an issue with:
- A clear title.
- A description of the problem or desired feature.
- Steps to reproduce (for bugs).
- Any relevant logs or screenshots.

## License

By contributing, you agree that your contributions will be licensed under the same MIT License as the project.

---

Happy hacking! 🎉