# Python Environment

Python is a high-level, general-purpose programming language widely used in web development, automation, data science, artificial intelligence, machine learning, scripting, and system administration.

A Python development environment includes the Python interpreter, package management tools, virtual environments, environment variables, project configuration, and third-party libraries.

Understanding these components helps developers build isolated, reproducible, and maintainable Python projects.

# 🗁 Python Environment Overview

A typical Python development environment consists of:

| Component | Description |
|---|---|
| Python Interpreter | Executes Python code |
| CPython | Reference implementation of Python |
| pip | Python package installer |
| venv | Built-in virtual environment module |
| virtualenv | Third-party virtual environment tool |
| pyenv | Python version management tool |
| uv | Fast Python package and project manager |
| Poetry | Python dependency and project management tool |
| Conda | Package and environment management system |
| `site-packages` | Directory containing installed Python packages |
| `requirements.txt` | Common dependency list |
| `pyproject.toml` | Modern Python project configuration |
| `.python-version` | Python version declaration used by supported tools |
| `.venv` | Common project virtual environment directory |
| `__pycache__` | Compiled Python bytecode cache directory |

# 🗁 Checking Python Installation

Check whether Python is installed:

```bash
python --version
```

On systems where Python 3 is available through `python3`:

```bash
python3 --version
```

Check the pip version:

```bash
python -m pip --version
```

Or:

```bash
python3 -m pip --version
```

Display the Python executable location:

Linux and macOS:

```bash
which python3
```

Windows:

```powershell
where.exe python
```

A cross-platform alternative:

```bash
python -c "import sys; print(sys.executable)"
```

Display detailed Python version information:

```bash
python -c "import sys; print(sys.version)"
```

Display the Python implementation:

```bash
python -c "import platform; print(platform.python_implementation())"
```

Display the operating system and architecture:

```bash
python -c "import platform; print(platform.system(), platform.machine())"
```

# 🗁 Installing Python

Python can be installed using official installers, operating-system package managers, or version managers.

### 🖆 Official Python Installer

Download Python from:

<https://www.python.org/downloads/>

The official website provides installers for supported operating systems.

After installation, verify:

```bash
python --version
python -m pip --version
```

### 🖆 Linux Installation

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

Verify the installation:

```bash
python3 --version
python3 -m pip --version
```

Install additional development tools if required:

```bash
sudo apt install python3-dev build-essential
```

Avoid replacing the system-managed Python interpreter or changing its installation files unnecessarily. Operating-system tools may depend on the distribution's Python packages.

### 🖆 macOS Installation

Using Homebrew:

```bash
brew install python
```

Verify:

```bash
python3 --version
python3 -m pip --version
```

Homebrew-managed Python is separate from Apple's system components and may have a different installation path.

### 🖆 Windows Installation

Using Windows Package Manager:

```powershell
winget install Python.Python.3.13
```

Alternatively, download the official installer from:

<https://www.python.org/downloads/windows/>

Verify:

```powershell
python --version
python -m pip --version
```

Windows also provides the Python launcher:

```powershell
py --version
```

List installed Python versions:

```powershell
py --list
```

Run a particular version:

```powershell
py -3.13 --version
```

# 🗁 Python Version Management

Different projects may require different Python versions. A version manager makes it easier to install and switch between versions.

Common tools include:

| Tool | Platform | Description |
|---|---|---|
| pyenv | Linux and macOS | Python version management |
| pyenv-win | Windows | Windows implementation of pyenv |
| uv | Cross-platform | Python versions, projects, and packages |
| Conda | Cross-platform | Python and non-Python environment management |
| asdf | Cross-platform | Multi-language version management |

### 🖆 Using pyenv

Official documentation:

<https://github.com/pyenv/pyenv>

List available Python versions:

```bash
pyenv install --list
```

Install a specific version:

```bash
pyenv install 3.13.1
```

Display installed versions:

```bash
pyenv versions
```

Set the global Python version:

```bash
pyenv global 3.13.1
```

Set the local project version:

```bash
pyenv local 3.13.1
```

Display the active version:

```bash
pyenv version
```

Remove an installed version:

```bash
pyenv uninstall 3.13.1
```

### 🖆 Using uv

Official documentation:

<https://docs.astral.sh/uv/>

Install uv by following its official installation instructions.

Display the uv version:

```bash
uv --version
```

Install a Python version:

```bash
uv python install 3.13
```

List installed Python versions:

```bash
uv python list --only-installed
```

Find an available Python installation:

```bash
uv python find 3.13
```

Run a command with a specific Python version:

```bash
uv run --python 3.13 python --version
```

uv can manage Python installations, virtual environments, project dependencies, and command execution.

# 🗁 Python Executable and PATH

The `PATH` environment variable determines where the operating system searches for executable commands.

Display PATH:

Linux and macOS:

```bash
echo "$PATH"
```

Windows PowerShell:

```powershell
$env:Path
```

Check the Python executable:

Linux and macOS:

```bash
command -v python3
```

Windows:

```powershell
Get-Command python
```

Display Python's executable path:

```bash
python -c "import sys; print(sys.executable)"
```

Display Python's installation prefix:

```bash
python -c "import sys; print(sys.prefix)"
```

Display the base Python installation prefix:

```bash
python -c "import sys; print(sys.base_prefix)"
```

A Python installation may provide multiple executable names, such as `python`, `python3`, or version-specific commands.

On Windows, the Python launcher `py` can select an installed version independently of the `python` command.

# 🗁 Python Environment Variables

Python uses environment variables to control interpreter behavior, module discovery, encoding, runtime configuration, and package installation.

Display environment variables:

Linux and macOS:

```bash
env
```

Windows PowerShell:

```powershell
Get-ChildItem Env:
```

Read an environment variable from Python:

```python
import os

print(os.environ.get("HOME"))
```

Read a variable with a default value:

```python
import os

environment = os.getenv("APP_ENV", "development")

print(environment)
```

Set an environment variable in Python:

```python
import os

os.environ["APP_ENV"] = "development"
```

Remove a variable from the current process environment:

```python
import os

os.environ.pop("APP_ENV", None)
```

### 🖆 Common Python Environment Variables

| Variable | Description |
|---|---|
| `PATH` | Executable search directories |
| `PYTHONPATH` | Additional module search locations |
| `PYTHONHOME` | Python installation prefix configuration |
| `PYTHONUSERBASE` | User-specific package installation base |
| `PYTHONNOUSERSITE` | Disables user site-packages loading when enabled |
| `PYTHONUNBUFFERED` | Disables standard stream buffering |
| `PYTHONDONTWRITEBYTECODE` | Prevents writing `.pyc` files when enabled |
| `PYTHONUTF8` | Enables Python UTF-8 mode when enabled |
| `PYTHONWARNINGS` | Configures warning filters |
| `PYTHONFAULTHANDLER` | Enables fault handler at startup when enabled |
| `VIRTUAL_ENV` | Commonly set by activated virtual environments |
| `CONDA_PREFIX` | Active Conda environment prefix |

Some variables are interpreted during interpreter startup. Setting them after Python has started may not change the already-initialized runtime behavior.

# 🗁 PYTHONPATH Configuration

`PYTHONPATH` adds directories to Python's module search path.

Display the current value:

Linux and macOS:

```bash
echo "$PYTHONPATH"
```

Windows PowerShell:

```powershell
$env:PYTHONPATH
```

Set it temporarily on Linux and macOS:

```bash
export PYTHONPATH="$HOME/python-libs"
```

Set it temporarily on Windows PowerShell:

```powershell
$env:PYTHONPATH = "$HOME\python-libs"
```

Inspect Python's module search paths:

```bash
python -c "import sys; print('\n'.join(sys.path))"
```

Inspect the complete path list:

```python
import sys

for path in sys.path:
    print(path)
```

**Important:** Avoid using `PYTHONPATH` as a substitute for proper package installation or project organization. Unnecessary path modifications can cause module-name conflicts and unpredictable imports.

# 🗁 Python Virtual Environments

A virtual environment provides an isolated Python installation context for a project.

It allows different projects to use different dependency versions without interfering with one another.

Create a virtual environment:

```bash
python -m venv .venv
```

On systems using `python3`:

```bash
python3 -m venv .venv
```

### 🖆 Activate on Linux and macOS

```bash
source .venv/bin/activate
```

### 🖆 Activate on Windows PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

### 🖆 Activate on Windows Command Prompt

```cmd
.venv\Scripts\activate.bat
```

After activation, the terminal usually displays the environment name.

Verify the active Python interpreter:

```bash
python --version
python -c "import sys; print(sys.executable)"
```

Deactivate the environment:

```bash
deactivate
```

Remove a virtual environment:

Linux and macOS:

```bash
rm -rf .venv
```

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .venv
```

A virtual environment is normally recreated from project configuration and dependency files rather than committed to Git.

Add it to `.gitignore`:

```gitignore
.venv/
venv/
__pycache__/
*.py[cod]
```

# 🗁 Installing Python Packages with pip

`pip` is the standard package installer for Python.

Check pip:

```bash
python -m pip --version
```

Upgrade pip within the active environment:

```bash
python -m pip install --upgrade pip
```

Install a package:

```bash
python -m pip install requests
```

Install multiple packages:

```bash
python -m pip install requests flask django
```

Install a specific version:

```bash
python -m pip install requests==2.32.3
```

Install a compatible version range:

```bash
python -m pip install "requests>=2.31,<3"
```

Install packages from a requirements file:

```bash
python -m pip install -r requirements.txt
```

Uninstall a package:

```bash
python -m pip uninstall requests
```

Display installed packages:

```bash
python -m pip list
```

Display information about a package:

```bash
python -m pip show requests
```

Check installed package dependencies:

```bash
python -m pip check
```

Display outdated packages:

```bash
python -m pip list --outdated
```

Use `python -m pip` instead of relying on a standalone `pip` command when multiple Python installations exist. This ensures pip is associated with the selected interpreter.

# 🗁 requirements.txt

`requirements.txt` is a commonly used file for declaring project dependencies.

Example:

```text
requests==2.32.3
flask>=3.0,<4
python-dotenv>=1.0
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Generate a list of installed packages:

```bash
python -m pip freeze > requirements.txt
```

Install the recorded dependencies:

```bash
python -m pip install -r requirements.txt
```

`pip freeze` records installed distributions and versions. It does not necessarily distinguish direct dependencies from transitive dependencies.

For larger projects, dependency management tools such as uv, Poetry, or PDM provide more structured dependency declarations and lockfiles.

# 🗁 pyproject.toml

`pyproject.toml` is the modern standard configuration file used by Python packaging and development tools.

It can define:

* Project metadata.
* Runtime dependencies.
* Build-system requirements.
* Development tools.
* Formatting configuration.
* Linting configuration.
* Type-checking configuration.
* Test configuration.

Example:

```toml
[project]
name = "my-python-project"
version = "1.0.0"
description = "A Python application"
requires-python = ">=3.12"
dependencies = [
    "requests>=2.31",
    "python-dotenv>=1.0"
]

[project.optional-dependencies]
dev = [
    "pytest",
    "ruff",
    "mypy"
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

Install a project and its dependencies:

```bash
python -m pip install .
```

Install development dependencies using the optional dependency group:

```bash
python -m pip install ".[dev]"
```

The actual build backend and package layout must be configured appropriately for the project.

# 🗁 Using uv for Python Projects

uv is a fast Python package and project manager.

Official documentation:

<https://docs.astral.sh/uv/>

Initialize a project:

```bash
uv init my-python-project
```

Move into the project:

```bash
cd my-python-project
```

Create a virtual environment and synchronize dependencies:

```bash
uv sync
```

Add a dependency:

```bash
uv add requests
```

Add a development dependency:

```bash
uv add --dev pytest
```

Remove a dependency:

```bash
uv remove requests
```

Run a Python script:

```bash
uv run main.py
```

Run a command inside the project environment:

```bash
uv run pytest
```

Display project dependencies:

```bash
uv tree
```

Upgrade dependencies within declared constraints:

```bash
uv lock --upgrade
```

Synchronize the environment with the lockfile:

```bash
uv sync
```

uv commonly uses:

| File | Purpose |
|---|---|
| `pyproject.toml` | Project metadata and dependency declarations |
| `uv.lock` | Resolved dependency versions |
| `.venv/` | Project virtual environment |

# 🗁 Using Poetry

Poetry manages Python project dependencies, packaging, and virtual environments.

Official documentation:

<https://python-poetry.org/docs/>

Create a new project:

```bash
poetry new my-project
```

Initialize Poetry in an existing project:

```bash
poetry init
```

Install dependencies:

```bash
poetry install
```

Add a package:

```bash
poetry add requests
```

Add a development dependency:

```bash
poetry add --group dev pytest
```

Remove a package:

```bash
poetry remove requests
```

Display the environment information:

```bash
poetry env info
```

Open a shell in the project environment where supported:

```bash
poetry shell
```

Run a command inside the environment:

```bash
poetry run python main.py
```

Display dependencies:

```bash
poetry show
```

Poetry uses `pyproject.toml` for project configuration and `poetry.lock` for resolved dependencies.

# 🗁 Using Conda

Conda manages packages and isolated environments, including dependencies that are not written in Python.

Official documentation:

<https://docs.conda.io/>

Check Conda:

```bash
conda --version
```

Create an environment:

```bash
conda create --name myenv python=3.12
```

Activate it:

```bash
conda activate myenv
```

Deactivate it:

```bash
conda deactivate
```

List environments:

```bash
conda env list
```

Install a package:

```bash
conda install numpy
```

Install packages using Conda channels:

```bash
conda install -c conda-forge pandas
```

Display installed packages:

```bash
conda list
```

Export an environment:

```bash
conda env export > environment.yml
```

Create an environment from a YAML file:

```bash
conda env create -f environment.yml
```

Remove an environment:

```bash
conda env remove --name myenv
```

Conda environments and standard Python virtual environments are different management mechanisms. Choose the approach that best matches the project's dependency requirements.

# 🗁 Python Module and Package Discovery

Python searches configured locations when importing modules.

Display the module search path:

```bash
python -c "import sys; print(sys.path)"
```

Display the installation location of a package:

```bash
python -c "import requests; print(requests.__file__)"
```

Display the site-packages directories:

```bash
python -c "import site; print(site.getsitepackages())"
```

Display the user site-packages directory:

```bash
python -c "import site; print(site.getusersitepackages())"
```

Check whether user site-packages are enabled:

```bash
python -c "import site; print(site.ENABLE_USER_SITE)"
```

Display the Python module specification:

```bash
python -c "import importlib.util; print(importlib.util.find_spec('requests'))"
```

# 🗁 Python Bytecode and Cache

Python can compile source code into bytecode for execution.

Compiled bytecode is commonly stored in `__pycache__` directories.

Example:

```text
my-project/
├── main.py
└── __pycache__/
    └── main.cpython-313.pyc
```

Prevent bytecode cache generation for a process:

Linux and macOS:

```bash
PYTHONDONTWRITEBYTECODE=1 python main.py
```

Windows PowerShell:

```powershell
$env:PYTHONDONTWRITEBYTECODE = "1"
python main.py
```

Use the command-line option:

```bash
python -B main.py
```

Remove generated cache directories:

Linux and macOS:

```bash
find . -type d -name "__pycache__" -prune -exec rm -rf {} +
```

Windows PowerShell:

```powershell
Get-ChildItem -Path . -Directory -Filter "__pycache__" -Recurse |
    Remove-Item -Recurse -Force
```

Bytecode files are implementation artifacts and should generally not be committed to Git.

# 🗁 Python Development Tools

Python developers commonly use additional tools for formatting, linting, testing, type checking, and debugging.

| Tool | Purpose |
|---|---|
| Ruff | Linting and code formatting |
| Black | Code formatting |
| isort | Import sorting |
| Flake8 | Code linting |
| Pylint | Static code analysis |
| mypy | Static type checking |
| Pyright | Static type checking |
| pytest | Testing framework |
| unittest | Built-in testing framework |
| coverage.py | Test coverage measurement |
| IPython | Enhanced interactive shell |
| Jupyter | Interactive notebooks |
| debugpy | Debugging support |

Install common development tools:

```bash
python -m pip install ruff pytest mypy
```

Run Ruff linting:

```bash
ruff check .
```

Format code:

```bash
ruff format .
```

Run tests:

```bash
pytest
```

Run static type checking:

```bash
mypy .
```

# 🗁 Python Testing Environment

Python includes the built-in `unittest` framework and supports external testing frameworks such as pytest.

Create a test file:

```python
def add(a: int, b: int) -> int:
    return a + b
```

Create `test_math.py`:

```python
from main import add


def test_add():
    assert add(2, 3) == 5
```

Install pytest:

```bash
python -m pip install pytest
```

Run tests:

```bash
pytest
```

Run tests with detailed output:

```bash
pytest -v
```

Run a specific test file:

```bash
pytest tests/test_math.py
```

Run tests with the built-in unittest framework:

```bash
python -m unittest
```

# 🗁 Python Configuration for VS Code

Visual Studio Code supports Python development through its Python extensions.

Install:

* Python extension by Microsoft.
* Pylance for language intelligence.
* Python Debugger for debugging support.

Official extension documentation:

<https://marketplace.visualstudio.com/items?itemName=ms-python.python>

Select the Python interpreter:

* Open the Command Palette.
* Search for `Python: Select Interpreter`.
* Choose the project's virtual environment.
* Verify that the selected interpreter matches the project.

A typical workspace structure:

```text
my-project/
├── .venv/
├── src/
│   └── main.py
├── tests/
├── .vscode/
│   └── settings.json
├── pyproject.toml
└── README.md
```

Example `.vscode/settings.json`:

```json
{
  "python.analysis.typeCheckingMode": "basic",
  "python.testing.pytestEnabled": true,
  "python.testing.unittestEnabled": false,
  "editor.formatOnSave": true
}
```

The Python extension generally detects project virtual environments automatically, but the interpreter can also be selected manually.

# 🗁 Python Security and Dependency Management

Dependency management is an important part of Python application security.

Inspect installed packages:

```bash
python -m pip list
```

Check dependency compatibility:

```bash
python -m pip check
```

Inspect a package:

```bash
python -m pip show requests
```

Use a vulnerability scanner such as pip-audit:

```bash
python -m pip install pip-audit
```

Audit installed dependencies:

```bash
pip-audit
```

Audit a requirements file:

```bash
pip-audit -r requirements.txt
```

Recommended security practices:

* Install packages from trusted package indexes.
* Keep dependencies updated.
* Review package maintainers and release history.
* Avoid installing unnecessary dependencies.
* Use lockfiles or pinned dependency versions where appropriate.
* Scan dependencies for known vulnerabilities.
* Avoid running Python applications with unnecessary administrator privileges.
* Store credentials outside source code.
* Validate external input.
* Avoid executing untrusted pickle files or serialized objects.
* Use trusted package sources and verify package names before installation.

# 🗁 Python Troubleshooting

### 🖆 Python Command Not Found

**Problem:** The terminal cannot find the Python executable.

Check available commands:

Linux and macOS:

```bash
command -v python
command -v python3
```

Windows:

```powershell
Get-Command python
Get-Command py
```

Verify installation and PATH configuration.

On Windows, the Python launcher may still be available even when `python` is not:

```powershell
py --version
```

### 🖆 pip Command Not Found

**Problem:** The `pip` command is unavailable.

Check pip through the active interpreter:

```bash
python -m pip --version
```

If pip is missing and the Python distribution supports `ensurepip`:

```bash
python -m ensurepip --upgrade
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

### 🖆 Externally Managed Environment Error

**Problem:** pip refuses to install packages into a system-managed Python environment.

Some Linux distributions mark their system Python installation as externally managed.

**Solution:** Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install packages inside the environment:

```bash
python -m pip install requests
```

Avoid bypassing operating-system package management protections for routine project dependencies.

### 🖆 Virtual Environment Activation Fails

**Problem:** The environment cannot be activated.

Verify that the environment exists:

```bash
python -m venv .venv
```

On Linux and macOS:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks the activation script, use an appropriate execution policy for the current user or invoke the environment's Python executable directly:

```powershell
.\.venv\Scripts\python.exe --version
```

### 🖆 Module Not Found

**Problem:** Python reports `ModuleNotFoundError`.

Check the active interpreter:

```bash
python -c "import sys; print(sys.executable)"
```

Check the package:

```bash
python -m pip show requests
```

Install it into the active environment:

```bash
python -m pip install requests
```

Verify that the imported module name matches the installed package's import name. Package names and Python import names are not always identical.

### 🖆 Multiple Python Versions Conflict

**Problem:** The terminal executes an unexpected Python version.

Check all available executables:

Linux and macOS:

```bash
which -a python python3
```

Windows:

```powershell
where.exe python
py --list
```

Inspect the selected interpreter:

```bash
python -c "import sys; print(sys.executable); print(sys.version)"
```

Use the intended version manager or absolute interpreter path.

### 🖆 Dependency Conflicts

**Problem:** Package installation reports incompatible dependencies.

Inspect installed packages:

```bash
python -m pip list
```

Check dependency compatibility:

```bash
python -m pip check
```

For a clean environment, recreate the virtual environment and install the project's declared dependencies.

# 🗁 Best Practices

* Use a supported Python version for new projects.
* Use virtual environments to isolate project dependencies.
* Prefer `python -m pip` over an ambiguous standalone `pip` command.
* Declare project metadata and dependencies in `pyproject.toml` where appropriate.
* Use a lockfile when reproducible dependency resolution is required.
* Keep system-managed Python installations separate from project environments.
* Avoid unnecessary `PYTHONPATH` modifications.
* Store secrets outside source code.
* Use `.env.example` to document required configuration.
* Exclude `.venv`, `__pycache__`, and generated files from Git.
* Use Ruff or equivalent tools for linting and formatting.
* Use pytest or unittest for automated testing.
* Apply static type checking to projects where it provides value.
* Audit dependencies regularly.
* Document the required Python version and installation steps.
* Recreate environments from project configuration rather than sharing virtual environment directories.

# 🗁 References

* Python Official Website: <https://www.python.org/>
* Python Documentation: <https://docs.python.org/3/>
* Python Installation Guide: <https://docs.python.org/3/using/index.html>
* Python `venv` Documentation: <https://docs.python.org/3/library/venv.html>
* Python `pip` Documentation: <https://pip.pypa.io/>
* Python Packaging User Guide: <https://packaging.python.org/>
* Python `pyproject.toml` Specification: <https://packaging.python.org/en/latest/specifications/pyproject-toml/>
* pyenv Documentation: <https://github.com/pyenv/pyenv>
* uv Documentation: <https://docs.astral.sh/uv/>
* Poetry Documentation: <https://python-poetry.org/docs/>
* Conda Documentation: <https://docs.conda.io/>
* pytest Documentation: <https://docs.pytest.org/>
* Ruff Documentation: <https://docs.astral.sh/ruff/>
* pip-audit Documentation: <https://github.com/pypa/pip-audit>
