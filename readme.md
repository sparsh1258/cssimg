# Responsive Image Card UI

## Overview

This project implements a simple responsive UI component consisting of an image and a button enclosed within a bordered container. The layout is designed using viewport units (`vw`, `vh`) to ensure proper spacing and responsiveness across different screen sizes.

---

## Features

* Responsive layout using `vw` and `vh`
* Centered container with equal spacing on left and right
* Top spacing using viewport height
* Image scales to container width
* Gradient button with full-width styling
* No use of flexbox or positioning (as per constraints)

---

## Project Structure

```
project-folder/
│── index.html
│── style.css
│── OIP (1).jpg
```

---

## Implementation Details

### HTML

* Contains a container `<div>` with:

  * An image element
  * A button element

### CSS

* Global reset using `*`
* `box-sizing: border-box` for layout consistency
* Viewport units for spacing and sizing
* Container width set to `50vw`
* Horizontal margins of `25vw` for centering
* Top margin of `10vh`
* Gradient button using `linear-gradient`

---

## How to Run

1. Download or clone the repository
2. Ensure the image file is in the same directory
3. Open `index.html` in a browser

---

## Key Concepts Used

* Viewport units (`vw`, `vh`)
* Responsive design principles
* CSS box model
* Linear gradients

---

## Notes

* Layout avoids overflow and scrolling issues
* Designed as per assignment constraints (no flexbox, no positioning)
* Works best at standard zoom levels

---
