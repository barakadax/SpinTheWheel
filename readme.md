# Spin the Wheel
Spin the Wheel web application built with Vanilla JavaScript and pure CSS. Use it for raffles, decision making, or just for fun!

## Features
- Dynamic Customization: 
  - Add your own options via a simpler text input.
  - Supports between **2 to 20 options**.
  - **Case-insensitive deduplication** (e.g., "Apple" and "apple" are treated as the same).
- Smart Color Generation:
  - Automatically generates **distinct, vibrant HSL colors** for every new option.
  - Ensures no two adjacent colors look alike.
  - **State Persistence**: Existing options retain their assigned colors even when you add or remove other items.
- Fully Responsive: Optimized for all devices with fixed viewport handling to prevent scrolling issues.
- Lightweight: Zero dependencies. Built with standard web technologies.

## How to Use

1. **Enter Options**: Type your choices in the input box, separated by commas (e.g., `Pizza, Burger, Sushi`).
2. **Watch it Update**: The wheel updates instantly in real-time as you type.
3. **Spin**: Click the **SPIN** button.
4. **Win**: The wheel will spin smoothly for 5 seconds and display the winner below the button.

## Development

To run this project locally:

1. Clone the repository.
2. Open `src/index.html` in your browser.
3. That's it! No build step required.

---

*Enjoy spinning!* 🎰
