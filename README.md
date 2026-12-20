# Computational Theory

Computational Theory — Year 4, BSc (Hons) Computing in Software Development, Atlantic Technological University (ATU), 2026/2027.

**Author:** Craig Roche

## Overview

This assessment investigates and implements SHA-256, a cryptographic hash function that converts an input message into a 256-bit digest. The implementation uses Python and NumPy and follows the [NIST Secure Hash Standard (FIPS 180-4)](https://doi.org/10.6028/NIST.FIPS.180-4).

The [assessment notebook](problems.ipynb) develops the algorithm incrementally, from data representation and bitwise operations to constant generation, message padding, compression and the complete hash function. Python's `hashlib` is used for independent validation, not to implement the algorithm.

## Repository Contents

| File | Purpose |
|---|---|
| [problems.ipynb](problems.ipynb) | Problems 1–6, with explanations, implementations, tests and references. |
| [requirements.txt](requirements.txt) | Python package dependencies. |
| [AGENTS.md](AGENTS.md) | Assessment guidance for AI coding agents. |
| [.gitignore](.gitignore) | Exclusions for local and generated files. |

Problem 0 concerns project management through [GitHub Issues](https://github.com/CraigRocheATU/computational_theory/issues).

## Getting Started

Install [Python](https://www.python.org/downloads/) and [Git](https://git-scm.com/downloads) before following these steps.

The notebook's recorded Python version is 3.12.2. The required Python packages are NumPy, Jupyter Notebook and ipykernel. No external datasets, API keys or services are required.

### 1. Clone the Repository

```bash
git clone https://github.com/CraigRocheATU/computational_theory.git
cd computational_theory
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment using the command appropriate to your operating system and terminal:

| Environment | Command |
|---|---|
| Windows (Git Bash) | `source .venv/Scripts/activate` |
| Windows (PowerShell) | `.\.venv\Scripts\Activate.ps1` |
| Linux/macOS | `source .venv/bin/activate` |

On systems where Python 3 is invoked as `python3`, use that command when creating the virtual environment.

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the Notebook

```bash
python -m notebook problems.ipynb
```

In Jupyter, select the Python kernel associated with the virtual environment if prompted. Restart the kernel and run all cells from top to bottom.

The tests execute as part of the notebook. A successful run should complete without errors or failed assertions.

## Validation

The notebook validates the individual components and compares the completed `sha256(msg)` function against Python's [hashlib](https://docs.python.org/3/library/hashlib.html) implementation.

Test cases include:

- Empty messages.
- ASCII and UTF-8 encoded messages.
- Message padding boundary cases.
- Messages spanning multiple 512-bit blocks.

For example, after running the notebook, evaluating:

```python
sha256(b"abc")
```

Returns the expected 64-character hexadecimal digest:

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

This implementation is intended for educational purposes rather than production cryptographic applications.

## Generative AI Usage

[OpenAI ChatGPT](https://chatgpt.com/) was used to assist with understanding the SHA-256 algorithm, generating and refining code, debugging, testing and preparing documentation, including this README.

The notebook includes validation against the NIST standard and Python's `hashlib` implementation.