#  TrackMyFunds

**TrackMyFunds** is a personal finance management system written in **C**, available in two versions:

*  **CLI (Terminal) Version**
*  **GTK-based GUI Version**

The project emphasizes **modular design**, **clean architecture**, and **file-based persistence**, making it a great example of structured C development.

---

##  Project Structure

```
TrackMyFunds/
├── cli/        # Terminal version
├── gtk/        # GTK GUI version
├── shared/     # Shared business logic
├── README.md
└── .gitignore
```

---

##  CLI Version (Terminal)

###  Features

* User login & registration
* Income and expense tracking
* Category-based financial reports
* Persistent data storage using files

###  Build & Run

```bash
gcc cli/main.c shared/*.c -I shared/include -o trackmyfunds
./trackmyfunds
```

---

##  GTK Version (GUI)

A desktop application built using **GTK+ 3** and **Cairo** for graphical visualization.

###  Features

* Graphical transaction management
* Real-time balance summary
* Visual charts for income vs expenses

###  Build & Run (MSYS2 – MINGW64)

```bash
cd gtk
make
./trackmyfunds_gtk
```

>  **Note:** The GTK version must be run using **MSYS2 (MINGW64)** or a **Linux environment**. It will not work in standard Windows Command Prompt.

---

##  Design Highlights

* Modular architecture with shared business logic
* Separation of CLI and GUI layers
* Reusable components in the `shared/` directory
* Lightweight and efficient C implementation

---

##  Getting Started

1. Clone the repository:

```bash
git clone https://github.com/yourusername/TrackMyFunds.git
cd TrackMyFunds
```

2. Choose your version:

* Run CLI for a simple terminal experience
* Run GTK version for a graphical interface

---

##  Future Improvements

* Database integration (SQLite)
* Enhanced UI/UX for GTK version
* Export reports (CSV/PDF)
* Multi-user support

---
