<div align="center">

# ⏱️ Stopwatch Web Application

**A clean, gradient-styled digital stopwatch with Start, Pause, Reset, and Lap tracking built with vanilla HTML, CSS, and JavaScript.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

[Features](#-features) • [Controls](#-controls) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## 📖 Overview

**Stopwatch Web Application** is a lightweight, zero-dependency browser stopwatch styled with a vibrant purple-blue gradient (`#4e54c8` → `#8f94fb`) and a crisp centered card layout. It tracks elapsed time in **`HH:MM:SS`** format with full lap recording support.

---

## ✨ Features

- ⏲️ **Zero-Padded Digital Display** — Smoothly formatted `HH:MM:SS` readout updated every second.
- ▶️ **Duplicate-Safe Start** — Prevents spawning overlapping `setInterval` timers if **Start** is clicked repeatedly.
- ⏸️ **Instant Pause** — Halts the timer cleanly without losing the elapsed count.
- 🔁 **Complete Reset** — Stops the clock, zeroes out `00:00:00`, and clears all recorded laps.
- 🏁 **Lap Recording** — Appends timestamped lap entries (`Lap: HH:MM:SS`) to an on-screen list while the stopwatch is running.
- 🎨 **Modern Gradient UI** — Soft shadowed white card set over a full-viewport gradient with hover-responsive buttons.

---

## 🎮 Controls

| Button | Action |
| :---: | :--- |
| **Start** | Begins counting elapsed time (ignored if already running) |
| **Pause** | Pauses the timer while preserving the current time |
| **Reset** | Stops the timer, resets display to `00:00:00`, and clears all laps |
| **Lap** | Records the current timestamp to the lap list (only while running) |

---

## 🚀 Getting Started

```bash
git clone https://github.com/satyananda-123/Stopwatch-web-application.git
cd Stopwatch-web-application
```

Open **`Stopwatchwebapp.html`** directly in your browser — no installation or server needed!

---

## 📁 Project Structure

```text
Stopwatch-web-application/
├── Stopwatchwebapp.html   # Stopwatch card markup & button controls
├── Stopwatchwebapp.css    # Gradient background, card & button styling
├── Stopwatchwebapp.js     # Interval timer, formatting & lap tracking logic
└── README.md              # Project documentation
```

---

## 💡 Ideas for Future Enhancement

- Add millisecond precision using `Date.now()` / `performance.now()` to avoid interval drift.
- Add lap numbers and split-time differences between consecutive laps.
- Add keyboard shortcuts (`Space` to Start/Pause, `L` for Lap, `R` to Reset).

---

## 👨‍💻 Author

**Satyananda Sahoo** — [@satyananda-123](https://github.com/satyananda-123)

<div align="center">

⭐ *If you found this project neat and helpful, consider giving it a star!*

</div>
