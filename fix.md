Here’s a clean, reproducible fork-and-pin bump plan.

### 1) Fork and branch
- Fork `googleapis/python-documentai-toolbox` to your GitHub account. [Repo link](https://github.com/googleapis/python-documentai-toolbox)
- Create a branch, e.g. `numpy-2`.

### 2) Relax NumPy in setup.py
- In your fork, open `setup.py`.
- Find the NumPy requirement (it’s currently capped below 2).
- Change it to the minimum you need (to satisfy memgraph): for example:
  - From: `numpy>=1.23.5,<2.0.0`
  - To: `numpy>=2.2.6`
- Optional (helps traceability): bump the package version suffix (e.g., `0.14.2a0+rewayatai1`) in `setup.py`.

Why safe: Toolbox is a thin wrapper around Document AI JSON outputs. It shouldn’t rely on NumPy internals; the cap exists mainly for dependency stability. The project itself is marked “experimental,” so a forked relaxation is reasonable until upstream catches up. See the project readme for scope and experimental status. [Project page](https://github.com/googleapis/python-documentai-toolbox)

### 3) Build and test locally
- In a virtual env:
  - `pip install -e .`
  - Import smoke test:
    ```python
    from google.cloud import documentai_toolbox
    ```
  - (Optional) Run its samples/tests if you want extra confidence.

### 4) Push branch and pin by commit
- Push `numpy-2` to your fork.
- Grab the commit SHA you want to pin.

### 5) Point your project’s Poetry to the fork
- Edit `datamagix/pyproject.toml` dependencies to use your fork with a pinned commit:
  - TOML style:
    ```
    google-cloud-documentai-toolbox = { git = "https://github.com/<your-org-or-user>/python-documentai-toolbox.git", rev = "<commit-sha>" }
    ```
  - Or CLI:
    ```
    cd datamagix
    poetry remove google-cloud-documentai-toolbox
    poetry add 'google-cloud-documentai-toolbox@{git+https://github.com/<you>/python-documentai-toolbox.git@<commit-sha>}'
    ```
- Then:
  - `poetry update google-cloud-documentai-toolbox`

### 6) Reinstall the conflicting dependency
- Now you can add Memgraph (needs NumPy ≥2.2.6):
  ```
  poetry add langchain-memgraph
  ```
  If anything else still conflicts, Poetry will show the next package to nudge.

### 7) Keep it maintainable
- Open a PR upstream with your NumPy relaxation so you can eventually go back to the official release. [Repo link](https://github.com/googleapis/python-documentai-toolbox)
- Until merged, keep your fork pinned by commit (`rev`) for reproducible installs.

Notes
- If you prefer zero-drift locking, pin to a specific commit SHA (recommended) rather than a branch.
- If you later need to patch other light constraints, do them in the same fork/branch and bump your local version suffix.

Want me to make the exact `pyproject.toml` change (git dep with rev) and try installing `langchain-memgraph` right after?