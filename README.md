# Simple-calculator

A completely client-side HTML/CSS/JS calculator. No build step needed—just open `index.html` in any modern web browser.

## Features

- **Basic calculations**: AC, DEL, percent, ± sign toggle, decimal point, and all arithmetic operators (+, −, ×, ÷)
- **Scientific keypad**: 2nd/INV, sin, cos, tan, asin, acos, atan, ln, log, sqrt, abs, factorial, x^y, π, e, 1/x, Ans, and DEG/RAD toggle
- **Mode indicator**: Shows current angle mode (DEG/RAD) and shift state
- **Preview line**: Displays partial results or expressions under the input
- **Dark neon-red theme**: Modern, high-contrast UI with glowing borders and shadows
- **Responsive layout**: Full-width display, scientific keypad in a 5-column grid, main keypad in a 4-column grid with equal-sized buttons and small gaps; adapts to narrow screens

## UI layout

- **Display**: Full width, dark background, neon-red border, greenyellow mode/preview text
- **Scientific keypad**: 18 buttons in a 5-column grid (top section)
- **Main keypad**: 20 buttons in a 4-column grid (bottom section)
- **No absolute positioning or floats**—uses CSS Grid for consistent alignment

## File list

- `index.html` — structure, display, scientific keypad (buttons with IDs/classes), main keypad
- `style.css` — dark neon-red theme, responsive grids, display sizing, button styling
- `script.js` — basic button logic (number, operator, clear, delete, equals, basic math)
- `README.md` — this file

**Note**: The scientific keypad buttons are defined in `index.html` and styled in `style.css`, but `script.js` currently only contains logic for the original basic calculator functions.
