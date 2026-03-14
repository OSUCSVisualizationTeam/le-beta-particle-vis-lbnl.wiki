_Owner: OSU Visualization Team | Last updated: 2026-03-10 | Status: Active_

# Coding Style Guide

Welcome to the team! This guide defines our coding standards and architectural principles. It is designed to be approachable for students while maintaining the rigor required for a scientific project.

---

## 🟢 1. Quick Glossary (The "Big Words")

*   **MVVM (Model-View-ViewModel):** Think of this like a restaurant. The **Model** is the kitchen (data), the **View** is the dining room (the UI), and the **ViewModel** is the waiter (the logic that brings data to the UI).
*   **DRY (Don't Repeat Yourself):** A rule that says "never write the same logic twice."
*   **Vectorization (NumPy):** Using math on a whole group of numbers at once instead of using a `for` loop. It's much faster!
*   **Headless Environment:** Running code on a computer that has no monitor (like a server). We write logic so it can be tested without needing a UI.
*   **Magic Number / String:** A value (like `0.0123` or `"log_mode"`) typed directly into code. TYPOS here break the program silently!
*   **Namespace:** A way to group settings so they don't get mixed up (e.g., `gui:window:width`).

---

## 🏗️ 2. Core Philosophy: The "Waiter" Rule (MVVM)

We strictly follow the **MVVM** pattern to separate data management from user interface representation.
*   **ViewModel Isolation:** ViewModels must remain **Pure Python** (no PySide6 imports). This allows us to run unit tests on logic in "headless" environments.
*   **Interface Delegation:** Views only handle UI events. ViewModels should never know about the existence of a Widget.

| Aspect | ✅ Correct | ❌ Incorrect |
| :--- | :--- | :--- |
| **Imports** | `import numpy as np` | `from PySide6.QtGui import QPixmap` |
| **Data Types** | Passes `np.ndarray` to View | Passes `QImage` to ViewModel |
| **Logic** | Calculates keV in ViewModel | Calculates keV in `MainWindow.py` |

---

## 🐍 3. Python Naming Conventions (PEP 8)

Consistency helps developers navigate the codebase intuitively.

| Entity | ✅ Example | ❌ Avoid |
| :--- | :--- | :--- |
| **Variables/Functions** | `calculate_particle_energy()` | `CalculateParticleEnergy()` |
| **Classes** | `class CCDCaptureModel:` | `class ccd_capture_model:` |
| **Constants** | `KEV_CONVERSION_FACTOR` | `KevConversionFactor` |
| **Private Members** | `self._internal_buffer` | `self.internalBuffer` |

---

## ♻️ 4. DRY Principle & Shared Logic (`common/`)

If you see the same logic being used in two different places, move it to `src/le_beta_vis/common`.
*   **Why?** If we find a bug, we only fix it in **one** place. Copy-pasting creates "ghost bugs" where one version is fixed but the other isn't.
*   **The "Gatekeeper" Rule:** If you add a new file to `common/`, you **must** update the `__init__.py` file in that folder so others can import it cleanly: `from le_beta_vis.common import MyNewClass`.

---

## 🔢 5. NumPy Efficiency: Vectorization

We process large images (3200x550 pixels). Python `for` loops are too slow and will freeze the UI.

| ✅ Good (Vectorized) | ❌ Bad (Looping) |
| :--- | :--- |
| ```python # Fast: Math on whole array data = data * 2.0 ``` | ```python # Slow: Math pixel by pixel for row in range(550):     for col in range(3200):         data[row][col] *= 2.0 ``` |

---

## 🛠️ 6. Type Hints (Helping your IDE)

Always tell Python what kind of data a function expects. This prevents "Invisible Errors" (passing a String where a Float belongs) and enables Autocomplete.

| ✅ Good (Typed) | ❌ Bad (Untyped) |
| :--- | :--- |
| ```python def round_energy(val: float) -> int:     return int(val + 0.5) ``` | ```python def round_energy(val):     return int(val + 0.5) ``` |

---

## 🔠 7. Enums vs. "Magic Strings"

"Magic Strings" are plain text used to control logic. **Use Enums instead.**

| ✅ Good (Enum) | ❌ Bad (Magic String) |
| :--- | :--- |
| ```python from enum import Enum class Mode(str, Enum):     HIST = "historical" def set_mode(m: Mode):     if m == Mode.HIST:         pass ``` | ```python def set_mode(m: str):     # Typo "historigal" won't be caught!     if m == "historigal":          pass ``` |

---

## 🧹 8. Function Design: Keep it Simple

*   **Refactoring:** If a method exceeds **50 lines**, break it into smaller sub-functions.
*   **Guard Clauses:** Use early returns to keep the "happy path" at the lowest indentation level.

| ✅ Good (Guard Clause) | ❌ Bad (Deep Nesting) |
| :--- | :--- |
| ```python def save(data):   if not data: return   if not path: return   # Do the work here ``` | ```python def save(data):   if data:     if path:       # Do work here...     else: print("err")   else: print("err") ``` |

---

## ⚠️ 9. Error Handling & Logging

Never let a program fail silently. Use the `logging` module instead of `print()`.

| ✅ Good (Log the error) | ❌ Bad (Silent Failure) |
| :--- | :--- |
| ```python try:     load_file(path) except FileNotFoundError as e:     logger.error(f"Failed: {e}") ``` | ```python try:     load_file(path) except:     pass # Why did it fail? No one knows. ``` |

---

## ⚙️ 10. Configuration & Key Naming

**Never hardcode values.** Use the `ConfigurationService` and follow the `scope:functional_area:parameter` pattern.
*   **Example:** `gui:raw_analysis:default_colormap`
*   **New Keys:** Must be added to `src/le_beta_vis/config/defaults.yaml` (with `type`, `default`, `description`) and synced to `wiki/Configuration-Keys.md`. See [Configuration Manager](<Configuration-Manager>).

---

## 🧪 11. Testing Naming Patterns

Name tests so the reason for failure is obvious in the CI logs.
*   **Pattern:** `test_<method>_<condition>_<result>`
*   **Example:** `test_calculate_energy_negative_input_returns_zero`

---

## 📝 12. Google Style Docstrings

Every function needs a description. Focus on **intent** (Why) rather than just implementation (What).

*   **Official Link:** [Google Style Guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings)
*   **Enforcement:** `docformatter` runs automatically as a pre-commit hook and reformats docstrings to Google style on every commit (see [§16](#16-pre-commit-hooks-auto-formatting)).

```python
def calculate_keV(adu_value: float) -> float:
    """Converts raw sensor charge (ADU) to energy (keV).

    Args:
        adu_value: The raw numerical value from the CCD sensor.

    Returns:
        The energy value converted to kilo-electron-volts.
    """
    return adu_value * 0.000123
```

---

## 🚀 13. Launch and Infrastructure Scripts

As we introduce Docker (Redis) and MySQL, setup must be automated.
*   **Orchestration:** Scripts (in `/scripts` or root) should validate prerequisites (e.g., Is Docker running?) and handle service initialization automatically.

| Aspect | ✅ Correct | ❌ Incorrect |
| :--- | :--- | :--- |
| **Execution** | `./scripts/launch_stack.sh` | Manual `docker run ...` commands |
| **Automation** | Script checks if MySQL is ready | Frontend fails because DB is booting |

---

## 📚 14. Wiki Stewardship

Documentation is a primary deliverable. A feature is not "Done" until its configuration and usage are reflected in the Wiki.
*   **Tribal Knowledge:** Prevent system knowledge from being locked in one person's head.
*   **Reproducibility:** Ensure scientific results can be reproduced by documenting the exact configuration used.

---

## 📦 15. Dependencies (Conda)

Our environment is defined in `environment.yml`.
*   **Rule:** If you need a new library, you **must** add it to `environment.yml`. Otherwise, the automated CI tests will fail.

---

## 🔧 16. Pre-commit Hooks (Auto-formatting)

The project enforces code style automatically at commit time via [pre-commit](https://pre-commit.com/). Three hooks run in order on every `git commit`:

| Order | Tool | What it does |
| :--- | :--- | :--- |
| 1 | `autopep8` | Auto-formats code to PEP 8 (line length 127, fixes `== None` → `is None`) |
| 2 | `docformatter` | Reformats docstrings to Google style |
| 3 | `flake8` | Lints `src/` — commit is blocked if errors remain |

**If a formatter modifies a file, the commit is aborted.** Review the diff with `git diff`, then re-stage and commit again. This keeps formatting changes visible and intentional.

All settings (line length 127, complexity 10, Google style) are defined in a single source of truth: `pyproject.toml`. Do not add `--max-line-length` or similar flags to ad-hoc flake8/autopep8 invocations — let the config file drive them.

After cloning or updating the environment, register the hooks once:

```bash
conda activate mlccd_viz
pre-commit install
```

See the [README](../README.md#pre-commit-hooks) for platform-specific instructions (Linux, macOS, Windows).

---

## ✅ 17. PR Checklist (Do this before submitting!)

1.  [ ] **Formatting & Linting:** Pre-commit hooks handle this automatically on `git commit`. To run manually across all files:
    *   `pre-commit run --all-files`
    *   Or run the CI-identical flake8 commands directly:
        *   `flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics` (syntax/logic errors)
        *   `flake8 src/ --count --exit-zero --statistics` (style/complexity — reads limits from `pyproject.toml`)
2.  [ ] **Type Hints:** Every function has `: type` and `-> type`.
3.  [ ] **No Loops:** Did you use NumPy vectorization for image math?
4.  [ ] **Logging:** No empty `except:` blocks or `print()` statements.
5.  [ ] **Publishing:** Did you update `__init__.py` for new common/VM code?
6.  [ ] **Config Naming:** Did you use the `scope:area:key` format?
7.  [ ] **Test Naming:** Do your tests follow the `test_method_condition_result` pattern?
8.  [ ] **Wiki:** Did you update the relevant Wiki page?
