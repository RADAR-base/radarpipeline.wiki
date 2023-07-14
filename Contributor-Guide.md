First of all, thank you for taking the time out to contribute to this project. We use the following to track the progress of the project:

-   [Issues](https://github.com/RADAR-base/radar-pipeline/issues)
-   [Pull Requests](https://github.com/RADAR-base/radar-pipeline/pulls)
-   [Discussions](https://github.com/RADAR-base/radar-pipeline/discussions)
-   [Project Board](https://github.com/orgs/RADAR-base/projects/8)

Please feel free to have a look at the above and ask any questions you have about the project.

## Local Development Setup

This project uses [_pre-commit_](https://pre-commit.com/) to run some scripts before each commit.

To initialize the pre-commit hooks, run the following command in the project root directory after installing the project:

```bash
$ pre-commit install
```

The pre-commit runs the following before each commit:

-   [_isort_](https://pycqa.github.io/isort/) to keep all the imports sorted alphabetically
-   [_flake8_](https://flake8.pycqa.org/en/latest/) to check for PEP8 compliance
-   [_black_](https://black.readthedocs.io/en/stable/) to format the code

This ensures that the code is always in a consistent state before each commit and we are following proper code styles and conventions.

## Code Style Guide

We follow the [PEP8](https://peps.python.org/pep-0008/) style guide for Python and use flake8 to check for PEP8 compliance before committing the code.

For formatting, we use [black](https://black.readthedocs.io/en/stable/) formatter, which is also compliant with PEP8.

## Testing

We use pytest for testing the module. GitHub Action has been installed to run tests on every PR. You must pass all the test for the PR to be merged. 
