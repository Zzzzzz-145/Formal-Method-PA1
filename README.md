(This repository is based on the project "SV Notebooks" developed at SoSy-Lab, LMU Munich.)

# SV Notebooks

Jupyter Notebooks for software verification.

## Setup

The notebooks require:

- graphviz (on Ubuntu/Debian, run `sudo apt install graphviz`)
- Python 3.12 (any other recent Python version should be fine as well)

Please install these packages according to your OS.

On Linux, it may be useful to use a _virtual environment_
in order to be able to install Python packages as user
without affecting other Python software:

```bash
# One-time setup:
python3 -m venv venv-sv  # or any other directory
# Before each use:
source venv-sv/bin/activate
```

Then install requirements with (one-time setup):

```bash
pip install -r requirements.txt
```

Install an SMT solver Z3 for PySMT with (one-time setup):

```bash
pysmt-install --z3
```

To leave the virtual environment:

```bash
deactivate
```

### Troubleshooting

If the above installation steps do not work for you,
it is likely that your computer uses a different architecture (e.g., an ARM architecture on recent MacBooks).
In this case, instead of running `pip install -r requirements.txt`,
please manually install the following packages via `pip install`:

- `jupyter`
- `numpy`
- `matplotlib`
- `pysmt`

After the installation, try to launch the Jupyter Notebook.
If it complains any missing package, manually install it via `pip install`.

## Start

Start a Jupyter notebook server in the virtual environment with:

```bash
jupyter notebook
```
