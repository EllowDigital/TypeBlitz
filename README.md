<div align="center">

# TypeBlitz

**Typing Made Smarter.**

A Windows desktop application for typing speed, accuracy and measurable progress.

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Download-0078D4?style=for-the-badge)](https://apps.microsoft.com/detail/9NC8MKGL2Q2B)
[![Release](https://img.shields.io/badge/Release-1.0.0.0-2563EB?style=for-the-badge)](https://github.com/EllowDigital/TypeBlitz/releases/tag/1.0.0.0)

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square)
![GUI](https://img.shields.io/badge/GUI-Tkinter-475569?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-SQLite-003B57?style=flat-square)

<img src="assets/gifs/TypeBlitz_gif.gif" alt="TypeBlitz startup animation" width="320">

[Features](#features) · [Installation](#installation) · [Development](#development) · [Data and privacy](#data-and-privacy)

</div>

---

## Features

| Mode / capability | Description |
| :--- | :--- |
| Word typing | Random words, 60-second practice, correct entries, mistakes and score |
| Paragraph typing | Timed passages, early completion and character-level accuracy |
| Performance | WPM, net/gross WPM in paragraph history, accuracy and word counts |
| Progress | Session history, average accuracy, best WPM and days of practice |
| Local storage | Encrypted SQLite snapshots and supported legacy history migration |

Paragraph mode uses a five-character word equivalent and accuracy against the reference passage; word-mode scores are not directly interchangeable.

## Installation

Install or update from the [Microsoft Store](https://apps.microsoft.com/detail/9NC8MKGL2Q2B). The initial stable release, [1.0.0.0](https://github.com/EllowDigital/TypeBlitz/releases/tag/1.0.0.0), is dated 5 December 2026 in the application metadata.

Windows is the target platform. Recommended display resolution: **1366 × 768**. Larger resolutions may trigger a warning; 4K-class displays are rejected by the startup check. Refer to the Store listing for supported Windows versions.

## Development

Requires Python 3.11+ with Tkinter and SQLite serialization support. The application embeds its original artwork and prepares assets at runtime.

```powershell
git clone https://github.com/EllowDigital/TypeBlitz.git
cd TypeBlitz
git switch dev
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe TypeBlitz.py
```

### Build a standalone Windows executable

```powershell
.\.venv\Scripts\python.exe -m pip install pyinstaller
.\.venv\Scripts\python.exe -m PyInstaller --onefile --windowed --collect-data ttkthemes --name TypeBlitz --icon assets/icons/TypeBlitz_Icon.ico TypeBlitz.py
```

Output: `dist\TypeBlitz.exe`. This is not a Microsoft Store submission package. A non-Windows storage fallback requires `cryptography`; full non-Windows compatibility is not established.

| Path | Responsibility |
| :--- | :--- |
| `TypeBlitz.py` | Application, assessment engine and embedded artwork |
| `assets/` | Icons, images and startup animation |
| `requirements.txt` | Runtime dependencies |

## Data and privacy

Typing history is local, stored under `%PUBLIC%\EllowDigital\TypeBlitz` on Windows. Machine-scoped DPAPI protects snapshots on Windows; this is not separate per-user account protection. Do not commit history or encryption keys. Installation, updates and external links may require internet access.

## Support & license

Report reproducible issues with Windows version, display resolution and app version via [GitHub Issues](https://github.com/EllowDigital/TypeBlitz/issues). The repository contains an [MIT License](LICENSE), while the application metadata identifies the software as proprietary. Contact EllowDigital to clarify distribution and reuse rights.

---

<div align="center">
<sub>Developed by EllowLabs · Published by <a href="https://github.com/EllowDigital">EllowDigital</a></sub>
</div>
