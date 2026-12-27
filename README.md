# QML Practice 1: Ising chain, DMRG, and observable kernels

This directory contains Miguel Mendi Murillo's solution to the [course assignment](https://github.com/jbermejovega/Quantum-AI-for-Queens/blob/main/tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb#homework). The experiment compares three fields on an open 12-spin Ising chain, checks the DMRG results against a sparse numerical reference, and compares an observable-based kernel with a Gaussian kernel on the input fields.

- [Executable notebook](transverse_field_ising_dmrg_and_kernels.ipynb) and [scientific report in English](transverse_field_ising_report.pdf)

## Reproduce the experiment

Use Python 3.12 and run the following commands **from this directory**. The experiment is CPU-only. [requirements.txt](requirements.txt) pins the main Python dependencies. The notebook records the software versions, fixes the random seed and regenerates the data and plots. The commands below replace the notebook's saved outputs.

### Windows (PowerShell)

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PATH = "$PWD\.venv\Scripts;$env:PATH"
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 transverse_field_ising_dmrg_and_kernels.ipynb
~~~

If your installation does not include the Python launcher, run the Python 3.12 executable directly with **-m venv .venv** instead of the first command. Alternatively, [uv](https://docs.astral.sh/uv/getting-started/installation/) can create and populate the environment:

~~~powershell
uv venv --python 3.12 .venv
uv pip install --python .\.venv\Scripts\python.exe -r requirements.txt
~~~

With uv, continue from the PATH and notebook execution commands above.

### Linux, macOS, or WSL

~~~sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 transverse_field_ising_dmrg_and_kernels.ipynb
~~~

In VS Code or JupyterLab, select the interpreter from this environment as the notebook kernel, restart it, and run all cells in order. The full run was verified on Windows with Python 3.12.16; timings and last-digit rounding may differ across machines.

### Check the outputs

- [simulations.csv](data/simulations.csv) contains four converged runs: A (8), B (4), B (8), and C (8), where parentheses give the bond cap.
- [features.csv](data/features.csv) is the A/B/C feature table. [kernel_eigenvalues.csv](data/kernel_eigenvalues.csv) records the spectrum; the raw kernel has numerical rank 2.
- [pair_comparison.csv](data/pair_comparison.csv) shows BC as the largest off-diagonal cosine similarity (about 0.99971). The Gaussian similarities for AB and BC both round to 0.60653.
- [exact_comparison.csv](data/exact_comparison.csv), [a_dmrg_controls.csv](data/a_dmrg_controls.csv), and [kernel_sensitivity.csv](data/kernel_sensitivity.csv) contain the validation and sensitivity checks.
- [figures/](figures/) contains the three regenerated plots.

See the [course submission instructions](https://github.com/jbermejovega/Quantum-AI-for-Queens#submission) for delivery requirements.
