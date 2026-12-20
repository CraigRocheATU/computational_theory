# Computational Theory

BSc (Hons) in Computing in Software Development – Year 4 – Computational Theory Module

## Overview

This repository contains my assessment for the Computational
Theory module as part of the BSc (Hons) in Computing in
Software Development at Atlantic Technological University.

The assessment investigates and implements the SHA-256
cryptographic hashing algorithm using Python and NumPy,
based on the NIST Secure Hash Standard (FIPS 180-4).

The purpose of this assessment is to develop an understanding
of the mathematical and computational operations underlying
SHA-256 rather than relying solely on an existing
cryptographic library.

## Assessment Problems

The assessment is divided into the following problems:

| Problem | Description |
|---------|-------------|
| 0 | Tracking development progress using GitHub Issues. |
| 1 | Representing SHA-256 data in Python and NumPy. |
| 2 | Implementing Boolean and bitwise operations. |
| 3 | Generating SHA-256 round constants and initial hash values. |
| 4 | Implementing message padding and block parsing. |
| 5 | Implementing the SHA-256 compression function. |
| 6 | Combining and testing the complete SHA-256 algorithm. |

Each problem is documented within `problems.ipynb` using
Markdown explanations, mathematical definitions, Python
implementations and tests.

## Repository Structure

```text
computational_theory/
├── problems.ipynb
├── requirements.txt
├── README.md
├── AGENTS.md
└── .gitignore
```

- `problems.ipynb` – Contains the assessment implementation,
  explanations and tests.
- `requirements.txt` – Lists the required Python packages.
- `README.md` – Provides an overview and setup instructions.
- `AGENTS.md` – Contains guidelines for AI-assisted development.
- `.gitignore` – Excludes unnecessary local files from version control.

## Requirements

- Python 3.10 or later
- Git
- NumPy
- Jupyter Notebook
- IPython Kernel

Python's standard library is also used, including `hashlib`
for validating the SHA-256 implementation.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/CraigRocheATU/computational_theory.git
cd computational_theory
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment.

Windows (Git Bash):

```bash
source .venv/Scripts/activate
```

Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook problems.ipynb
```

Once the notebook has opened, restart the kernel and run
all cells sequentially to execute the complete assessment.

## Testing and Validation

The individual components of SHA-256 are tested independently
before being combined into a complete implementation.

The completed implementation is compared against Python's
`hashlib.sha256()` function using a range of inputs, including:

- Empty messages.
- Short ASCII messages.
- Non-ASCII messages encoded using UTF-8.
- Messages close to padding boundaries.
- Longer messages requiring multiple compression operations.

Assertions are used throughout the notebook to verify the
correctness of the implementation.

## Example Usage

After executing the notebook, the SHA-256 function can be
called using a bytes object.

```python
sha256(b"abc")
```

Expected output:

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

## Implementation Limitations

This implementation was developed for educational purposes
to demonstrate the computational processes underlying SHA-256.

While the implementation follows the NIST Secure Hash
Standard, established cryptographic libraries such as
`hashlib` are more appropriate for production applications
due to their optimised performance and extensive testing.

## References

- [NIST FIPS 180-4 – Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4)
- [NumPy Documentation](https://numpy.org/doc/stable/)
- [Python hashlib Documentation](https://docs.python.org/3/library/hashlib.html)
- [Python Documentation](https://docs.python.org/3/)
- [Jupyter Notebook Documentation](https://jupyter-notebook.readthedocs.io/)

## Author

Craig Roche

BSc (Hons) in Computing in Software Development – Year 4

Atlantic Technological University, Galway

Academic Year 2026/2027
