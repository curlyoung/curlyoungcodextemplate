Modifying rules in AGENTS.md is not allowed.

# uv

* Run all project commands from the repository root.
* Never rely on manual virtual environment activation.
* Use `uv run` for Python interpreters and Python-installed CLI tools. Do not invoke them directly.
* Use `uv add` and `uv remove` for runtime dependencies.
* Use `uv add --dev` and `uv remove --dev` for development dependencies.
* Record all required dependencies in `pyproject.toml`.
* Keep `uv.lock` synchronized with `pyproject.toml`. Never edit the lockfile manually.
* Use `uv sync` to create or synchronize the project environment. Use `uv sync --locked` to reproduce a committed environment without changing the lockfile.
* Commit `pyproject.toml`, `uv.lock`, and `.python-version`.

# Repository Structure Specification

All paths are relative to the repository root. Replace `<id>` with the task identifier and `<entry_name>` with a descriptive name. Use the same task name for the script, configuration, document, and result directory.

```
<repository root>/
├── .venv/
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
├── uv.lock
├── LICENSE
├── AGENTS.md
├── src/
│   ├── task<id>_<entry_name>.py
│   ├── task<id>_<entry_name>.yaml
│   ├── <entry_name>.py
│   ├── <entry_name>/
│   │   ├── __init__.py
│   │   └── <entry_name>.py
│   └── config/
│       └── <entry_name>.yaml
├── tests/
│   └── test_<entry_name>.py
├── data/
│   ├── external/
│   ├── experiment/
│   ├── simulation/
│   └── processed/
├── docs/
│   ├── <entry_name>.md
│   ├── task/
│   │   └── task<id>_<entry_name>.md
│   └── reference/
└── result/
    └── task<id>_<entry_name>/
        ├── logs/
        ├── metadata.yaml
        ├── resolvedconfig.yaml
        ├── metrics/
        │   ├── <entry_name>.csv
        │   └── <entry_name>.yaml
        └── figures/
            └── <entry_name>.png
```

* `.venv/` contains the local Python virtual environment.
* `.gitignore` specifies which untracked files and directories Git should ignore.
* `.python-version` specifies the Python interpreter version.
* `pyproject.toml` defines project metadata, Python version requirements, dependencies, and tool settings.
* `README.md` records the project overview, references, reproduction steps, and relevant context from discussions with the user.
* `uv.lock` records the dependency versions resolved by uv.
* `LICENSE` specifies the project license.
* `AGENTS.md` guides agents on repository structure, development workflows, and verification.

## `src/`

* Use `src/task<id>_<entry_name>.py` as the task entry point. Declare task parameters in `src/task<id>_<entry_name>.yaml`.
* Organize reusable models, algorithms, and application logic into modules (`src/<entry_name>.py`) or packages (`src/<entry_name>/`).
* Define defaults in source code and store frequently reused YAML configurations in `src/config/`.

## `tests/`

* Place each module's tests in `tests/test_<entry_name>.py`. Use pytest's `tmp_path` fixture when a test needs temporary files.
* Prefer the project's existing test framework and development tools. Choose unit, smoke, or regression tests appropriate to the change. For complex modules, consider static analysis, code coverage, or performance checks.

## `data/`

* Keep data separate from source code.
* Store external source data in `data/external/`, experimental measurements in `data/experiment/`, and simulation outputs used as source data in `data/simulation/`.
* Store derived datasets ready for project use in `data/processed/`.

## `docs/`

* Keep project documentation in Markdown under `docs/`.
* Describe the design of each task in `docs/task/task<id>_<entry_name>.md`. After running the task, append results, conclusions, and relevant execution notes to that document.
* Store original reference materials for project planning and task documentation in `docs/reference/`.

## `result/`

Store execution artifacts in `result/task<id>_<entry_name>/`.

* Write execution logs to `logs/` and runtime environment information to `metadata.yaml`.
* Merge module defaults, task parameters, and runtime overrides. Save the complete effective configuration in `resolvedconfig.yaml`.
* Store structured metrics as YAML and tabular metrics as CSV in `metrics/`. Save figures as PNG files in `figures/`.
