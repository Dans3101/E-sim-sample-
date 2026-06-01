# Contributing to eSim

Thank you for your interest in contributing to **eSim**! 🎉
Every contribution — whether it's a bug fix, new feature, documentation improvement, or example circuit — helps make eSim better for everyone.

<p align="center">
  <a href="https://github.com/fossee/esim/issues"><img src="https://img.shields.io/github/issues/fossee/esim?style=flat-square&label=open%20issues" alt="Open Issues"/></a>
  <a href="https://github.com/fossee/esim/pulls"><img src="https://img.shields.io/github/issues-pr/fossee/esim?style=flat-square&label=open%20PRs" alt="Open PRs"/></a>
  <a href="https://github.com/fossee/esim/graphs/contributors"><img src="https://img.shields.io/github/contributors/fossee/esim?style=flat-square&color=orange" alt="Contributors"/></a>
</p>

---

## 📋 Table of Contents

- [Getting Started](#-getting-started)
- [Ways to Contribute](#-ways-to-contribute)
- [Development Setup](#-development-setup)
- [Pull Request Workflow](#-pull-request-workflow)
- [Commit Guidelines](#-commit-guidelines)
- [Code Style](#-code-style)
- [Reporting Bugs](#-reporting-bugs)
- [Requesting Features](#-requesting-features)
- [Community](#-community)

---

## 🚀 Getting Started

1. **Find an issue** — Browse the [issue tracker](https://github.com/fossee/esim/issues) for bugs or features you'd like to work on
2. **Claim it** — Comment on the issue with *"I would like to work on this"* so maintainers can assign it to you
3. **Fork & code** — Follow the [Pull Request Workflow](#-pull-request-workflow) below
4. **Submit a PR** — Every pull request **must reference an issue**

> **💡 First-time contributor?** Look for issues labeled [`good first issue`](https://github.com/fossee/esim/labels/good%20first%20issue) — these are beginner-friendly tasks curated by maintainers.

---

## 🤝 Ways to Contribute

| Type | Description | Difficulty |
|:-----|:------------|:----------:|
| 🐛 **Bug Fixes** | Fix reported issues from the [issue tracker](https://github.com/fossee/esim/issues) | ⭐ – ⭐⭐ |
| ✨ **New Features** | Implement new functionality or enhance existing modules | ⭐⭐ – ⭐⭐⭐ |
| 📝 **Documentation** | Improve docs, docstrings, README, or Sphinx docs in `docs/` | ⭐ |
| 🧪 **Testing** | Add test cases or report bugs with reproducible steps | ⭐ – ⭐⭐ |
| 🎨 **UI/UX** | Improve the PyQt6 user interface and user experience | ⭐⭐ |
| 📚 **Examples** | Add new example circuits to the `Examples/` directory | ⭐ |
| 📦 **Packaging** | Help with Flatpak, Snap, AppImage, or Docker builds | ⭐⭐⭐ |
| 🌐 **Integration** | Improve KiCad, Ngspice, GHDL, or Makerchip integration | ⭐⭐⭐ |

---

## 🔧 Development Setup

### Prerequisites

| Tool | Version | Purpose |
|:-----|:--------|:--------|
| Python | 3.6+ | Core application runtime |
| PyQt6 | ≥ 6.5.0 | GUI framework |
| KiCad | Latest | Schematic & PCB editor |
| Ngspice | 35+ | Circuit simulation engine |
| Git | Latest | Version control |

### Setup Steps

```bash
# 1. Fork the repository on GitHub, then clone your fork
git clone https://github.com/<your-username>/eSim.git
cd eSim

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. (Optional) Install additional tools for full functionality
# See INSTALL file for KiCad, Ngspice, and GHDL setup
```

---

## 📬 Pull Request Workflow

```mermaid
flowchart LR
    A["🍴 Fork"] --> B["🌿 Branch"]
    B --> C["💻 Code"]
    C --> D["✅ Commit"]
    D --> E["⬆️ Push"]
    E --> F["📬 PR"]

    style A fill:#6c5ce7,color:#fff
    style B fill:#00b894,color:#fff
    style C fill:#0984e3,color:#fff
    style D fill:#fdcb6e,color:#333
    style E fill:#e17055,color:#fff
    style F fill:#d63031,color:#fff
```

### Step-by-Step

**1. Fork & Clone**

```bash
# Fork via GitHub UI, then:
git clone https://github.com/<your-username>/eSim.git
cd eSim
```

**2. Create a Feature Branch**

```bash
# Always branch from master — never commit directly to master
git checkout -b fix/issue-42-rectifier-bug
```

> **Branch naming convention:**
> - `fix/issue-<number>-short-description` — for bug fixes
> - `feature/issue-<number>-short-description` — for new features
> - `docs/short-description` — for documentation changes

**3. Make Your Changes**

- Write clean, well-commented code
- Follow the [Code Style](#-code-style) guidelines
- Test your changes locally

**4. Commit Your Changes**

```bash
git add <path-to-changed-files>
git commit -m "Fixes issue #42 - Fix half-wave rectifier simulation error"
```

> ⚠️ **One commit per pull request.** If you have multiple commits, squash them before submitting.

**5. Push & Open a PR**

```bash
git push origin fix/issue-42-rectifier-bug
```

Then open a Pull Request on GitHub targeting the `master` branch.

---

## 📝 Commit Guidelines

### Commit Message Format

```
Fixes issue #<issue_number> - <one-line summary of what you did>

<optional detailed description>
- What was the problem?
- What did you change?
- Why this approach?
```

### Examples

```
Fixes issue #42 - Fix AC analysis crash when frequency range is empty

The AC analysis module threw an unhandled exception when the user
left the frequency range fields blank. Added input validation in
Analysis.py to show an error dialog instead of crashing.
```

```
Fixes issue #87 - Add 4-bit counter example circuit

Added a new example project under Examples/4_bit_counter with
schematic, netlist, and simulation configuration files.
```

### Rules

| Rule | Details |
|:-----|:--------|
| **Reference an issue** | Every PR must link to an existing GitHub issue |
| **One commit per PR** | Squash multiple commits before submitting |
| **Clear subject line** | Format: `Fixes issue #N - Brief description` |
| **Add a body** | Explain *what* you changed and *why* |

---

## 🎨 Code Style

eSim follows **[PEP 8](https://www.python.org/dev/peps/pep-0008/)** — the Python community's style guide.

| Rule | Details |
|:-----|:--------|
| **Style** | PEP 8 compliant |
| **Indentation** | 4 spaces (no tabs) |
| **Line length** | Max 79 characters |
| **Docstrings** | Required for all public functions and classes |
| **Imports** | Group by stdlib → third-party → local; one per line |
| **Naming** | `snake_case` for functions/variables, `PascalCase` for classes |

### Linting

```bash
# Check your code before submitting
flake8 src/
```

---

## 🐛 Reporting Bugs

Found a bug? Please [open an issue](https://github.com/fossee/esim/issues/new) with:

1. **Title** — Clear, concise summary of the problem
2. **Environment** — OS, Python version, eSim version
3. **Steps to reproduce** — Exact steps to trigger the bug
4. **Expected behavior** — What should happen
5. **Actual behavior** — What actually happens
6. **Screenshots/Logs** — If applicable, attach console output or screenshots

---

## 💡 Requesting Features

Have an idea for a new feature? [Open an issue](https://github.com/fossee/esim/issues/new) with:

1. **Title** — Prefix with `[Feature Request]`
2. **Problem** — What problem does this solve?
3. **Proposed solution** — How should it work?
4. **Alternatives considered** — Any other approaches you thought of?
5. **Additional context** — Mockups, references, or related issues

---

## 💬 Community

| Channel | Link |
|:--------|:-----|
| 📧 **Email** | [contact-esim@fossee.in](mailto:contact-esim@fossee.in) |
| 💬 **Forum** | [forums.fossee.in](https://forums.fossee.in/) |
| 🌐 **Website** | [esim.fossee.in](https://esim.fossee.in/) |
| 📚 **Dev Docs** | [esim.readthedocs.io](https://esim.readthedocs.io/en/latest/) |

---

<p align="center">
  <strong>Thank you for contributing to eSim! ❤️</strong><br/>
  <sub>Every contribution, no matter how small, makes a difference.</sub>
</p>
