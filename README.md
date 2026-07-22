# ⌨️ Keyboard Distance Calculator

A lightweight web application that estimates how far your fingers travel while typing on a standard ANSI keyboard. As you type, the calculator measures the distance between consecutive keys and displays the total in keyboard units, inches, and meters.

---

## 📖 Overview

The Keyboard Distance Calculator tracks finger movement across a keyboard by assigning every key a position on a virtual keyboard grid. Every time you press a key, the program calculates the straight-line (Euclidean) distance from the previous key to the current one.

Unlike simple character counters, this application also tracks:

- ⌫ Backspace usage
- ↵ Enter key presses
- 📋 Pasted text
- 🔠 Uppercase and lowercase letters

This provides a more realistic estimate of total finger movement while typing.

---

## ✨ Features

- Real-time keyboard distance calculation
- Estimates distance in:
  - Keyboard Units
  - Inches
  - Meters
- Supports standard ANSI keyboard layout
- Counts typing corrections using Backspace
- Handles pasted text correctly
- Responsive modern interface
- Reset button to start a new session
- Accessible design with screen-reader support
- No external libraries required

---

## 🛠 Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript

No frameworks or dependencies are required.

---

## 📐 How It Works

Each keyboard key is assigned an `(x, y)` coordinate representing its physical position.

For every consecutive key press, the program calculates the Euclidean distance:

```
distance = √((x₂ - x₁)² + (y₂ - y₁)²)
```

The distances are accumulated to produce a running total.

The application then converts keyboard units into:

- Inches
- Meters

using an estimated key pitch of **19 mm** per key unit.

---

## 📊 Measurements

| Measurement | Description |
|------------|-------------|
| Keyboard Units | Raw distance between keys |
| Inches | Approximate finger travel in inches |
| Meters | Approximate finger travel in meters |

---

## ⌨ Supported Inputs

- Letters (A–Z)
- Numbers (0–9)
- Symbols
- Spacebar
- Enter
- Backspace
- Paste operations

---

## 📁 Project Structure

```
KeyboardDistanceCalculator/
│
├── index.html      # Complete application
└── README.md
```

---

## 🚀 Running the Project

1. Download the project.
2. Open `index.html` in any modern web browser.
3. Begin typing inside the text box.
4. Watch the statistics update in real time.

No installation or internet connection is required.

---

## 🎯 Example

Typing:

```
hello world
```

will calculate the cumulative distance between:

```
h → e → l → l → o → space → w → o → r → l → d
```

and display the estimated finger travel.

---

## 💡 Possible Future Improvements

- Support different keyboard layouts (ISO, ANSI, AZERTY, DVORAK, Colemak)
- Separate left-hand and right-hand statistics
- Heatmap showing frequently used keys
- Typing speed (WPM)
- Keystroke counter
- Finger usage analysis
- Typing efficiency score
- Session history
- Export statistics to CSV or PDF
- Dark mode

---

## 🎓 Educational Value

This project demonstrates concepts including:

- Coordinate systems
- Euclidean distance
- Event-driven programming
- DOM manipulation
- Accessibility
- Incremental algorithms
- Real-time user interface updates
- Keyboard event handling

---

## 📄 License

This project is free to use for educational and personal purposes.

---

## 👨‍💻 Author

Created as a web-based JavaScript project demonstrating real-time keyboard movement analysis and distance estimation.
