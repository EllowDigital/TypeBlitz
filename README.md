<div align="center">

# TypeBlitz

### Typing Made Smarter.

**A desktop typing speed and accuracy assessment application for focused practice, measurable progress, and everyday productivity.**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Download-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9NC8MKGL2Q2B)
[![Release](https://img.shields.io/badge/Release-1.0.0.0-2563EB?style=for-the-badge)](https://github.com/EllowDigital/TypeBlitz/releases/tag/1.0.0.0)
[![Platform](https://img.shields.io/badge/Platform-Windows-24292F?style=for-the-badge)](https://apps.microsoft.com/detail/9NC8MKGL2Q2B)

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
![GUI](https://img.shields.io/badge/GUI-Tkinter-475569)
![Storage](https://img.shields.io/badge/Storage-SQLite-003B57?logo=sqlite&logoColor=white)

[Overview](#overview) · [Features](#features) · [Installation](#installation) · [Usage](#usage) · [Development](#development) · [Support](#support)

<br>

<img src="assets/gifs/TypeBlitz_gif.gif" alt="TypeBlitz application startup animation" width="360">

<sub>Developed by EllowLabs · Published by EllowDigital</sub>

</div>

---

## Overview

TypeBlitz is a Windows-focused desktop application designed to help students, professionals, and everyday computer users assess and improve their typing skills.

With dedicated word and paragraph practice modes, timed assessments, detailed performance reports, and locally stored session history, TypeBlitz makes it easy to build a consistent typing routine and understand how your speed and accuracy change over time.

## Features

| Feature | Description |
| :--- | :--- |
| **Word typing** | Practise with randomly presented words in a 60-second session. Track correct entries, missed words, accuracy, WPM, and score. |
| **Paragraph typing** | Reproduce a randomly selected passage in a timed session, with early completion when the entire passage matches. |
| **Performance reporting** | Review words per minute (WPM), accuracy, word counts, and mode-specific results. Paragraph history includes net and gross WPM. |
| **Session history** | Revisit previous assessments through dedicated history panels, including average accuracy and best WPM. |
| **Progress overview** | View aggregate typing speed, accuracy, and days of practice across recorded sessions. |
| **Local data protection** | Store typing history locally in encrypted SQLite snapshots, using Windows Data Protection API (DPAPI) on Windows. |
| **Desktop experience** | A dedicated graphical interface with original artwork, an animated startup screen, and integrated navigation. |

## Practice modes

| Word mode | Paragraph mode |
| :--- | :--- |
| Focus on individual words and quick, accurate entry. | Focus on continuous text, punctuation, and typing consistency. |
| Measures correctly entered words and mistakes. | Measures character-level accuracy, net WPM, gross WPM, and word counts. |
| Useful for short speed-building exercises. | Useful for practising longer, more realistic typing tasks. |

> **Understanding your results:** WPM means words per minute. Paragraph mode uses a five-character word equivalent and measures matching characters against the reference passage. Word mode uses word-level results, so scores from the two modes are not directly interchangeable.

## Installation

### Microsoft Store (recommended)

TypeBlitz is distributed through the Microsoft Store.

1. Open the [TypeBlitz Microsoft Store listing](https://apps.microsoft.com/detail/9NC8MKGL2Q2B).
2. Select **Get** or **Install**, as available.
3. Launch **TypeBlitz** from the Windows Start menu.

<div align="center">

[![Get TypeBlitz](https://img.shields.io/badge/Get%20TypeBlitz-Microsoft%20Store-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9NC8MKGL2Q2B)

</div>

### System requirements

| Component | Requirement |
| :--- | :--- |
| Operating system | Windows; see the Microsoft Store listing for supported Windows versions and device requirements. |
| Display | Optimised for 1366 × 768. Some larger resolutions display a compatibility notice; 4K-class displays are currently rejected by the application. |
| Input | Keyboard and pointing device. |
| Source execution | Python 3.11 or newer with Tkinter and SQLite serialization support. Not required for the Store installation. |

The application performs a display compatibility check at startup. For the best experience, use the recommended resolution.

## Usage

1. Launch TypeBlitz and select **Word** or **Paragraph** mode.
2. In word mode, type the displayed word and submit it. In paragraph mode, select **Start** and reproduce the displayed passage.
3. Complete the timed assessment and review your speed, accuracy, and other results.
4. Open the relevant history panel to compare recorded sessions.
5. Practise regularly to build consistency and improve your performance.

## Data and privacy

Typing results are stored locally. On Windows, TypeBlitz uses machine-scoped DPAPI to protect its encrypted history snapshots; this is machine-bound protection rather than a separate private account for each Windows user.

The current Windows application data location is:

```text
%PUBLIC%\EllowDigital\TypeBlitz
```

The application can also migrate supported legacy history from the previous per-user data directory. The history file is created when data is persisted; it is not a repository file. Avoid committing personal history or local application data to Git.

Typing practice and result storage use local resources. Microsoft Store installation, updates, and external links may require internet access.

## Development

### Technology stack

| Technology | Purpose |
| :--- | :--- |
| Python 3.11+ | Application logic and assessment engine |
| Tkinter / ttk / ttkthemes | Desktop interface and styling |
| Pillow | Artwork and image processing |
| SQLite | Local session history |
| Windows DPAPI | Encryption of history snapshots on Windows |
| Requests | HTTP client dependency |
| PyInstaller | Optional standalone Windows executable packaging |

### Run from source

The following commands use Windows PowerShell. Ensure that Python includes Tkinter and SQLite serialization support.

```powershell
git clone https://github.com/EllowDigital/TypeBlitz.git
cd TypeBlitz

python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe TypeBlitz.py
```

### Build a standalone executable

```powershell
.\.venv\Scripts\python.exe -m pip install pyinstaller
.\.venv\Scripts\python.exe -m PyInstaller --onefile --windowed --collect-data ttkthemes --name TypeBlitz --icon assets/icons/TypeBlitz_Icon.ico TypeBlitz.py
```

PyInstaller places the resulting executable in `dist\TypeBlitz.exe`. The application source includes embedded artwork and prepares its required assets at runtime. This command builds a standalone executable; it does not create a Microsoft Store submission package.

The project is Windows-focused. The source contains a non-Windows storage fallback that requires the additional `cryptography` package, but full compatibility outside Windows is not established.

### Repository structure

```text
TypeBlitz/
├── assets/
│   ├── gifs/              # Startup animation
│   ├── icons/             # Application icon
│   └── images/            # Interface artwork
├── TypeBlitz.py           # Application source and embedded assets
├── requirements.txt       # Python dependencies
├── LICENSE                # Repository license text
└── README.md              # Project documentation
```

Development changes should target the `dev` branch before being reviewed and merged into `main`.

## Release information

| Property | Details |
| :--- | :--- |
| Product | TypeBlitz |
| Version | 1.0.0.0 |
| Release | Initial stable release |
| Release date | 5 December 2026 |
| Developer | EllowLabs, an initiative of EllowDigital |
| Publisher | EllowDigital |
| Distribution | Microsoft Store |

See the [release notes](https://github.com/EllowDigital/TypeBlitz/releases/tag/1.0.0.0) for details. The built-in updater has been removed; obtain application updates through the Microsoft Store.

## Support

For bug reports, include the application version, Windows version, display resolution, and steps to reproduce the issue. Do not attach personal typing history or encryption keys.

- [Report an issue](https://github.com/EllowDigital/TypeBlitz/issues/new)
- [Browse existing issues](https://github.com/EllowDigital/TypeBlitz/issues)
- [Contact EllowDigital](mailto:ellowdigitalindia@gmail.com)
- [GitHub organisation](https://github.com/EllowDigital)

## License

The repository contains an [MIT License](LICENSE), while the application metadata identifies the software as proprietary. These notices are reproduced as found in the project; contact EllowDigital for clarification regarding distribution, licensing, or commercial use.

---

<div align="center">

**TypeBlitz — Typing Made Smarter.**

Developed by **EllowLabs** · Published by **[EllowDigital](https://github.com/EllowDigital)**

<sub>Copyright © 2026 EllowDigital Enterprise (as stated in the application metadata).</sub>

</div>
