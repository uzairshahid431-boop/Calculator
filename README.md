# 🧮 Calculator

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

A sleek, highly responsive, and fully functional web-based calculator. Built from the ground up to showcase clean architecture and modern design principles.

**This project is built purely with Vanilla JavaScript, Vanilla CSS, and HTML5. No external frameworks, libraries, or preprocessors were used.**

---

## ✨ Features

- **Pure Vanilla Stack**: Completely independent of libraries like React, Tailwind, or jQuery. Just pure, unadulterated web technologies.
- **Modern UI/UX**: Features a beautiful dark theme with glassmorphism effects, smooth gradients, and subtle hover/active animations.
- **Fluid Responsiveness**: Adapts seamlessly to different screen sizes and orientations (desktop, tablet, mobile, landscape phones) using modern CSS techniques like `clamp()`, Flexbox, and CSS Grid.
- **Full Mathematical Operations**: Supports standard arithmetic operations including addition, subtraction, multiplication, division, and modulo (`%`).
- **Robust Logic Engine**: Built with an Object-Oriented JavaScript approach (`class Calculator`). Handles floating-point arithmetic (including rounding to prevent standard JS float issues), negative numbers, and edge cases like division by zero.
- **Full Keyboard Accessibility**: Fully interactive via physical keyboard. Supports the number row/numpad, operators, `Enter` / `=` for calculation, `Backspace` for delete, and `Escape` for clearing.
- **Smart Formatting**: Automatically formats numbers with commas for better readability (e.g., `1,000,000`).

## 🛠️ Technologies Used

- **HTML5**: Semantic and accessible document structure.
- **Vanilla CSS3**: Custom CSS variables, CSS Grid, Flexbox, responsive design (`clamp()`), and visual effects (glassmorphism, gradients).
- **Vanilla JavaScript (ES6+)**: Object-Oriented programming, DOM manipulation, event handling, and keyboard event integration.
- **Google Fonts**: Uses the 'Inter' font family for a clean, modern, and highly legible look.

## 🚀 Getting Started

Since this project uses pure vanilla web technologies, there are no build steps, node modules, or dependencies.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. **Navigate to the directory:**
   ```bash
   cd Calculator
   ```
3. **Run the app:**
   Open the `index.html` file in any modern web browser. 

## 💡 Usage

- **Mouse/Touch**: Click or tap the on-screen buttons.
- **Keyboard**:
  - `0-9` and `.` for number entry.
  - `+`, `-`, `*`, `/`, `%` for mathematical operations.
  - `Enter` or `=` to calculate the result.
  - `Backspace` to delete the last digit.
  - `Escape` to clear the calculator.

## 📂 Project Structure

```text
├── index.html      # Main HTML structure
├── style.css       # Vanilla CSS styling
├── functional.js   # Vanilla JS calculator logic
└── README.md       # Project documentation
```
