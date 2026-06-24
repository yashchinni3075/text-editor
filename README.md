# Text Editor

A browser-based text editor built with **HTML**, **CSS**, and **JavaScript**. Users can type text in a textarea and apply formatting using a toolbar — each button updates the editor's styles through DOM manipulation.

No build step or backend required. Open `index.html` in any modern browser to run the app.

---

## Features

| Button | Description | CSS Property Used |
|--------|-------------|-------------------|
| **Bold** | Applies bold font weight | `fontWeight: bold` |
| **Italic** | Applies italic font style | `fontStyle: italic` |
| **Left Align** | Aligns text to the left | `textAlign: left` |
| **Center Align** | Centers the text | `textAlign: center` |
| **Right Align** | Aligns text to the right | `textAlign: right` |
| **Upper Case** | Converts text to uppercase | `textTransform: uppercase` |
| **Lower Case** | Converts text to lowercase | `textTransform: lowercase` |
| **Capitalize** | Capitalizes the first letter of each word | `textTransform: capitalize` |
| **Clear Text** | Resets all styles and clears the textarea | Resets styles + `value = ""` |

> Formatting is applied to the **entire textarea** via inline styles, not to a selected portion of text.

---

## Tech Stack

| Technology | Role |
|------------|------|
| HTML5 | Page structure, `<textarea>`, and toolbar buttons |
| CSS3 | Custom styling, layout, and background image |
| JavaScript (Vanilla) | DOM access and style updates on button click |
| Bootstrap 4.5.3 (CDN) | Responsive grid layout (`col-md-*`) |
| Font Awesome 5 (CDN) | Icon library (loaded via CDN) |

---

## Project Structure

```
TextEditor/
├── index.html       # Main UI — toolbar buttons + textarea (#textarea1)
├── script.js        # Formatting functions f1() through f9()
├── style.css        # Custom theme and component styles
├── background.jpg   # Full-page background image
└── README.md
```

---

## How to Run

### Requirements
- Any modern browser (Chrome, Firefox, Edge, Safari)
- No Node.js, npm, or package manager needed

### Steps

1. Clone or download this repository.
2. Place `background.jpg` in the project root (referenced in `style.css`).
3. Open the project:

   **Direct open** — Double-click `index.html`

   **Local server (optional):**
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000`

---

## How It Works

Each toolbar button uses an `onclick` handler that calls a function in `script.js`. That function selects the textarea by ID and updates its inline styles:

```javascript
function f1() {
    document.getElementById("textarea1").style.fontWeight = "bold";
}
```

| Button | Function | Target Element |
|--------|----------|----------------|
| Bold | `f1()` | `#textarea1` |
| Italic | `f2()` | `#textarea1` |
| Left Align | `f3()` | `#textarea1` |
| Center Align | `f4()` | `#textarea1` |
| Right Align | `f5()` | `#textarea1` |
| Upper Case | `f6()` | `#textarea1` |
| Lower Case | `f7()` | `#textarea1` |
| Capitalize | `f8()` | `#textarea1` |
| Clear Text | `f9()` | `#textarea1` |

The **Clear Text** function (`f9()`) resets `fontWeight`, `fontStyle`, `textAlign`, and `textTransform` back to default values, then clears the textarea content.

---

## Usage

1. Type or paste text into the textarea.
2. Click a toolbar button to apply the corresponding style.
3. Use **Clear Text** to reset formatting and start fresh.

---


