# Contributing Guidelines

Thank you for considering contributing to this project! We welcome contributions of all kinds, including bug reports, feature requests, documentation improvements, and code contributions.

## How to Contribute

1. **Fork the repository**
   - Click the "Fork" button at the top right of the repository page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
3. **Create a new branch**
   ```bash
   git checkout -b <descriptive-branch-name>
   ```
4. **Make your changes**
   - Follow the existing code style and conventions.
   - Add or update tests as appropriate.
5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
6. **Push to your fork**
   ```bash
   git push origin <descriptive-branch-name>
   ```
7. **Open a Pull Request**
   - Navigate to the original repository and click "New Pull Request".
   - Provide a clear title and description of your changes.
   - Reference any related issues using `closes #<issue-number>`.

## Code Style

- Use **PEP 8** style guidelines for Python code.
- Keep line length to a maximum of **88 characters**.
- Follow existing naming conventions (snake_case for functions/variables, PascalCase for classes).
- Include docstrings for all public functions, classes, and modules.

## Testing

- Write unit tests for new functionality or bug fixes.
- Run the test suite before submitting a PR:
  ```bash
  pytest
  ```
- Ensure that the test coverage does not decrease.

## Documentation

- Update the `README.md` if your changes affect usage or installation.
- Add or modify documentation in the `docs/` directory if present.

## Issue Reporting

- Search existing issues before creating a new one.
- Provide a clear description, steps to reproduce, expected behavior, and actual behavior.
- Include relevant logs or screenshots when applicable.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

We appreciate your help in making this project better!