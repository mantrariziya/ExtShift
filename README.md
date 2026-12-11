# MantOS ExtShift

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![Pillow](https://img.shields.io/badge/Pillow-Icon_Support-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

A bulk file-extension converter utility built with Python and Tkinter for shifting filenames across a folder from one extension to another with exact file counts.

![MantOS ExtShift Preview](screenshots/preview.png)

---

## Why This Project?

Updating extensions across hundreds of files (such as `.jpeg` to `.jpg` or `.htm` to `.html`) manually in File Explorer is slow and error-prone.

* Normalizes leading dots automatically and renames every matching extension across the selected directory in one click.
* Reports exact converted file counts upon completion.

---

## Features

| Feature | Description | Status |
|---|---|---|
| Batch Extension Shift | Matches source extension case-insensitively across all files in a folder and updates them to the target extension. | Complete |
| Input Validation | Validates folder path and handles optional leading dots cleanly. | Complete |
| Responsive Dark Slate UI | High-DPI window with custom icon, taskbar integration, and built-in Help dialog. | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI | Python `tkinter` (`filedialog`, `messagebox`) | Input fields, folder selection, completion count popup, and Help window |
| File Operations | Python `os` | Directory traversal and extension rewriting via `os.rename` |
| App Icon | `Pillow` (`Image`, `ImageTk`) | High-DPI window and taskbar icon rendering |

---

## Project Structure

```text
MantOS ExtShift/
├── MantOS_ExtShift.py                     # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - ExtShift Setup.exe        # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/ExtShift.git
   cd ExtShift
   ```
2. Install required Python packages:
   ```bash
   pip install pillow
   ```
3. Run the application:
   ```bash
   python MantOS_ExtShift.py
   ```
4. Optional (Windows): Install via `MantOS - ExtShift Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
