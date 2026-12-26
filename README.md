<div align="center">

# 🛡️ Stark Protection Toolkit

### A sleek little toolkit for HTML workflows

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Termux-22C55E?style=for-the-badge&logo=linux&logoColor=white)](#-installation)
[![License](https://img.shields.io/badge/License-check%20repository-64748B?style=for-the-badge)](#)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1100&color=38BDF8&center=true&vCenter=true&width=520&lines=Extract+HTML+from+a+URL;Wrap+local+HTML+in+one+quick+flow;Built+for+your+terminal+%F0%9F%9A%80" alt="Animated toolkit intro" />

</div>

---

## ✨ What’s inside

| Tool | What it does | Output |
| --- | --- | --- |
| 🌐 **Extract** | Downloads a URL’s HTML response | `<domain>_source.html` |
| 🔒 **Protect** | Compresses and wraps a local HTML file | `protected_<filename>.html` |

Rich-powered prompts, tables, and progress indicators make both tools comfy
to use on Linux and Termux.

> **Heads-up:** Protect is obfuscation, not encryption or access control.
> Visitors can recover client-side HTML, CSS, and JavaScript, so keep secrets
> out of browser code. Extract saves the HTML response; it does not render the
> page or download linked assets.

## ⚡ Quick start

### 📦 Install

```bash
pkg update
pkg install python git
git clone https://github.com/itscryzix/Stark-Protection
cd Stark-Protection
python -m pip install -r requirements.txt
```

### 🚀 Extract a webpage

```bash
python Extract.py
```

Enter a URL when prompted. If you leave off the scheme, `https://` is added.
The returned HTML is saved in the current directory.

### 🧩 Protect a local file

Put your `.html` file in the project directory, then run:

```bash
python Protect.py
```

Choose a file and confirm. The wrapped output appears beside it with the
`protected_` prefix. Existing `protected_` files are skipped when listing
inputs. The generated page needs browser support for `DecompressionStream`.

## 🗂️ Project files

| File | Description |
| --- | --- |
| `Extract.py` | Fetches and saves a webpage’s HTML response |
| `Protect.py` | Compresses and wraps a local HTML file |
| `requirements.txt` | Python dependencies |

## 🧰 Requirements

- Python 3.8+
- `pip`
- Network access for dependency installation and Extract

<div align="center">

### Made with 💙 by Stark

</div>
