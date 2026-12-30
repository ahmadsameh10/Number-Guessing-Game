# 🎯 Interactive Number Guessing Web App

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.1.3-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Status](https://img.shields.io/badge/Status-Completed-success)](#features)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

---

## 📌 Overview
An interactive web-based Number Guessing game built with **Python (Flask)** on the backend and **HTML5/CSS3 (Jinja2)** on the frontend. Each round generates a random integer between **1 and 100**, tracks attempts and guess history, displays real-time hints, and keeps the player's best score across rounds.

---

## ⚙️ Features
- 🎲 **Random Number Generation:** Generates a target integer from `1` to `100`.
- 💡 **Instant Feedback:** Dynamic `"Too low!"` / `"Too high!"` hints and win celebration (confetti).
- 📊 **Attempts, History & Best Score:** Tracks valid guesses, guess history, and best score per session.
- 🛑 **Input Validation:** Handles out-of-range numbers and invalid input with `try/except`.

---

## 👥 Team Members
Project developed as part of **Programming-1** coursework:

| Name |
| :--- |
| Ahmed Mohamed Khater |
| Eyad Mohamed Hamed Gebril |
| Ahmad Sameh Talaat Abdelhadi |
| Ahmed Osama Mahmoud Mohamed |
| Islam Mahmoud Abdelrafea |

---

## 🛠 Tech Stack
- **Backend:** Python 3.x, Flask
- **Frontend:** HTML5, Jinja2 Templates, Custom CSS
- **Dependencies:** `blinker`, `click`, `colorama`, `Flask`, `itsdangerous`, `Jinja2`, `MarkupSafe`, `Werkzeug`

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ahmadsameh10/Number-Guessing-Game.git
   cd Number-Guessing-Game
