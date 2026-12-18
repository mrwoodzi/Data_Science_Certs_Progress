## Data_Science_Certs_Progress:

# Overview:
This repository represents the majority of my notes, labs, finals, capstone proects and certifications over nearly 2 years of studying Data Science and Data Analytics.

## Running the Python labs on Windows

Use Python 3.12 (64-bit) and a fresh virtual environment. From the repository root in PowerShell, run

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m jupyter lab
```

The shared environment covers the common data science, dashboard and notebook tools.
Some course labs require external datasets, credentials, browser runtimes or additional packages.
Review old installation cells before running them. They may downgrade packages in the environment.

To refresh the Windows pins with [uv](https://docs.astral.sh/uv/), edit `requirements.in` and run
`uv pip compile requirements.in --python 3.12 --upgrade --no-strip-extras --no-annotate -o requirements.txt`.
Test in a fresh environment and run `uvx pip-audit --disable-pip --no-deps -r requirements.txt` before committing.
