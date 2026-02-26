# QuickSort Visualization

An interactive, browser-based visualization of the **QuickSort** algorithm, built with plain HTML, CSS and JavaScript.

🔗 **Live demo:** https://alexsantini10.github.io/quick-sort-visualization/

---

## What is QuickSort?

QuickSort is a divide-and-conquer sorting algorithm. It works by selecting a **pivot** element from the array and partitioning the remaining elements into two groups:

- elements **less than** the pivot (moved to the left)
- elements **greater than or equal to** the pivot (moved to the right)

The two sub-arrays are then sorted recursively until the entire array is in order.  
Average time complexity: **O(n log n)** — Worst case: **O(n²)**

📖 More on Wikipedia: https://it.wikipedia.org/wiki/Quicksort

---

## Color Legend

| Color | Meaning |
|-------|---------|
| ⬜ White | Elements currently being examined |
| 🟣 Purple | Current **pivot** element |
| 🟢 Green | Element placed in its **final sorted** position |

---

## How It Works

1. A random array of bars is generated to fill the canvas on page load.
2. QuickSort is run asynchronously on the array.
3. After every swap the canvas is redrawn so you can follow each step of the algorithm in real time.
4. A short `50 ms` delay between swaps makes the animation easy to follow.

---

## Project Structure

```
quick-sort-visualization/
├── index.html   # Entry point – creates the canvas element
├── script.js    # Initializes the array and triggers the sort
├── lib.js       # QuickSort & partition logic (async, with swap animation)
├── draw.js      # Canvas drawing helpers (columns, borders, colors)
└── style.css    # Minimal dark-background styling
```

---

## Running Locally

No build tools or dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/AlexSantini10/quick-sort-visualization.git
   ```
2. Open `index.html` directly in your browser:
   ```bash
   open index.html          # macOS
   xdg-open index.html      # Linux
   start index.html         # Windows
   ```

The visualization starts automatically when the page loads.

---

## Technologies

- **HTML5 Canvas** – rendering the bars
- **Vanilla JavaScript** – algorithm logic and animation (`async/await`)
- **CSS3** – dark background styling
