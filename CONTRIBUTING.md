# Contributing to Airplane Detection Agent

Thank you for your interest in contributing! This guide will help you get started.

## How to Contribute

### Reporting Issues
- Use the GitHub Issues page to report bugs
- Include steps to reproduce, expected behavior, and actual behavior
- Attach screenshots or logs if applicable

### Submitting Changes
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Run tests and ensure code quality
5. Commit with clear messages: `git commit -m "feat: add new detection model"`
6. Push to your fork: `git push origin feature/your-feature-name`
7. Open a Pull Request

### Commit Message Convention
We follow [Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation changes
- `refactor:` code refactoring
- `test:` adding tests
- `chore:` maintenance tasks

### Code Style
- Follow PEP 8 for Python code
- Add docstrings for new functions and classes
- Keep functions focused and small

## Development Setup

```bash
# Clone the repo
git clone https://github.com/Wangbuxie1/airplane.git
cd airplane

# Create virtual environment
python -m venv .venv
.\.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Questions?

Feel free to open an issue for any questions about contributing.
