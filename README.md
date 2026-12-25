# Signal Processing Labs

This repository contains the weekly assignments and lab material for the Signal Processing course at TU Delft.

## Lab contents

The labs are Python Jupyter notebooks (`.ipynb`) that combine explanations, programming exercises and written questions.

| Week | Topics | Assignments |
| --- | --- | --- |
| II | Superposition and convolution | Finding an unknown impulse response, speech enhancement with FIR filters, differential audio compression |
| III | Filters and sampling | Aliasing, speed estimation from GPS data |
| IV | Complex exponentials and Fourier series | Signal harmonics and phase shifts, and a step counter |
| VI | DTFT and DFT | Magnitude and phase spectra, whistle tone estimation |
| VII | Frequency response and Fourier-domain convolution | FIR filter design, step counter revisited |
| VIII | Signal processing in action (Option A) | MP3-style music compression, Shazam-style music identification |

## Folder structure

```text
Signal-Processing-Labs/
├── .venv/
├── Week <n>/
│   ├── ...
│   └── lab documents / notebooks / data
├── Week <n>/
│   └── ...
├── .gitignore
└── README.md
```

Each `Week <n>` folder contains that week's lab files directly. There is **no additional `lab/` subfolder** inside a week folder.

A single `.venv` is kept at the root of `Signal-Processing-Labs` and is shared by all weekly assignments.

## Setting up the virtual environment

From the root of the repository:

```bash
python -m venv .venv
```

### Activate it

Git Bash on Windows:

```bash
source .venv/Scripts/activate
```

PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

## Install dependencies

With the virtual environment activated:

```bash
python -m pip install --upgrade pip
python -m pip install numpy matplotlib scipy ipython ipykernel
```

The labs use:

```python
import matplotlib.pyplot as plt
import numpy as np
import pickle as pkl
from scipy.io import wavfile as wv
from IPython.display import Audio, display
```

`pickle` is part of Python's standard library, so it does not need to be installed separately.

## Using the environment in VS Code / Jupyter

Open the **`Signal-Processing-Labs` root folder** in VS Code rather than an individual week folder.

For a notebook, choose:

```text
Select Kernel
→ Python Environments
→ .venv
```

The interpreter is located at:

```text
.venv/Scripts/python.exe
```

Because the `.venv` is shared at the repository root, notebooks in any `Week <n>` folder can use the same environment.

## Contributors

- Oleh Dzoba
- Thanos Oikonomou