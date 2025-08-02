# PercolationDetectorAlgo-GUI

A visual and interactive implementation of the **Union-Find (Disjoint Set)** algorithm in **C** that detects **grid percolation** in real-time using a fast and optimized GUI built with **SDL2**.

This application helps demonstrate how large-scale percolation problems—such as determining if fluid can pass through porous material—can be efficiently solved with computer science algorithms.

---

## 🔍 What is Percolation?

Percolation occurs when a path of **connected open cells** exists from the **top row** to the **bottom row** of a grid. This project visualizes the process and instantly detects when such a path is formed.

> ⚠️ Diagonal connections **do not** count. Only vertical and horizontal neighbors are valid.

> ℹ️ Learn more:

* [Disjoint-set data structure](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)
* [Percolation theory](https://en.wikipedia.org/wiki/Percolation_theory)

---

## ⚙️ How It Works

* Each grid cell is either **blocked** or **open**.
* A **Disjoint Set (Union-Find)** structure tracks which open cells are connected.
* When you click on a cell (or run in random mode), the system checks for connections and uses:

  * **Path Compression** (for faster root finding)
  * **Union by Size/Weighting** (to keep trees shallow)
* Once a connected path from top to bottom is formed, the grid is declared **percolating** and highlighted in **blue**.

---

## 🚀 Features

* 🎯 Real-time visual percolation detection
* 🖱️ User interaction: Click to open grid cells
* 🎲 Random mode to auto-fill until percolation occurs
* ⚡ Highly optimized using classic Union-Find enhancements
* 🖼️ SDL2-powered GUI rendering
* 🧠 Tested with millions of cells

---

## 🖼️ Demo Screenshots

### Random Mode

<img src="./screenshots/Percolation Random.gif" alt="Percolation Random Mode" width="400" />

### User Mode

<img src="./screenshots/Percolation User.gif" alt="Percolation User Mode" width="400" />

---

## 💻 Usage Instructions

> ⚠ **Note:** Grid size must be ≤ 1/2 of the window size. To use a larger grid, increase `WINDOW_SIZE` in `rendering.c`.

### Build

```bash
make
```

### Run (User Mode)

```bash
./bin user [grid_size]
```

### Run (Random Mode)

```bash
./bin random [interval_ms] [grid_size]
```

* `interval_ms = 0` runs simulation at max speed
* You can also set values in the `Makefile` and run:

```bash
make run
```

---

## 🛠️ Dev Setup (Windows – MinGW + SDL2)

1. Install the **SDL2** development libraries for MinGW
2. Create a `/src` folder in your project root
3. Copy:

   * `include/` and `lib/` folders into `/src`
   * `SDL2.dll` into your project root from the SDL `/bin` folder
4. Build and run:

```bash
make
make run
```

---

## 🧪 Algorithms Used

* **Disjoint Set / Union-Find**
* **Path Compression**
* **Union by Size (Tree Weighting)**

---

## 📄 License

Licensed under **GNU General Public License v2.0 (GPL-2.0)**.

---

## 👤 Author

Developed by **Amay Tripathi**
GitHub: [@AmayTrip29](https://github.com/AmayTrip29)

---
