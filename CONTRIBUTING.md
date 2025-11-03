# Contributing to Movie Recommendation System

First off, thank you for considering contributing to the Movie Recommendation System! It's people like you that make this project better for everyone.

## Code of Conduct

By participating in this project, you are expected to uphold our Code of Conduct, which is to maintain a respectful and inclusive environment for everyone.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues list as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

* Use a clear and descriptive title
* Describe the exact steps which reproduce the problem
* Provide specific examples to demonstrate the steps
* Describe the behavior you observed after following the steps
* Explain which behavior you expected to see instead and why
* Include screenshots if possible
* Include your Python version and operating system

### Suggesting Enhancements

If you have a suggestion for new features or improvements, we'd love to hear about it! Please include:

* A clear and detailed explanation of the feature/enhancement
* The motivation behind this suggestion
* Any possible drawbacks
* If possible, a rough implementation approach

### Pull Requests

Here's the process for submitting code changes:

1. Fork the repository
2. Create a new branch from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
   or
   ```bash
   git checkout -b fix/your-fix-name
   ```

3. Make your changes following our coding conventions:
   * Use clear, descriptive variable and function names
   * Follow PEP 8 style guide for Python code
   * Include docstrings for functions and classes
   * Add comments for complex logic
   * Update requirements.txt if you add new dependencies

4. Test your changes:
   * Ensure all existing tests pass
   * Add new tests if you're introducing new functionality
   * Check that the application still runs without errors

5. Commit your changes:
   * Use clear and meaningful commit messages
   * Reference any relevant issues in your commit messages

6. Push to your fork and submit a pull request

## Development Setup

1. Follow the installation steps in the README.md
2. Additional development dependencies:
   ```bash
   pip install pytest
   pip install flake8
   pip install black
   ```

3. Before submitting your code:
   * Run tests: `pytest`
   * Check code style: `flake8`
   * Format code: `black .`

## Project Structure

```
Movie-recommendation/
├── app.py                 # Main Streamlit application
├── Data_clean_preprocessing.ipynb  # Data preprocessing notebook
├── requirements.txt       # Project dependencies
└── data/
    ├── tmdb_5000_credits.csv
    └── tmdb_5000_movies.csv
```

## Questions or Need Help?

Feel free to:
* Open an issue with your question
* Join our discussions
* Contact the maintainer: Devanshi Faldu (devanshif8)

## License

By contributing to this project, you agree that your contributions will be licensed under its MIT License.
