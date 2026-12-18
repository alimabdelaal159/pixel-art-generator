# Pixel Art Generator

A simple browser tool for drawing pixel art. Choose the size of a grid, pick a color, and paint the cells by clicking or dragging. Built with plain HTML, CSS and JavaScript, with no libraries.

## What it does

- Set the grid size with two sliders: width and height, from 1 to 35 cells each.
- Create the grid with **Create Grid**, or remove it with **Clear Grid**.
- Pick any color with the color picker.
- Click a cell or hold and drag across the grid to paint.
- Switch between **Paint** and **Erase** modes. Erase turns cells back to empty.
- Works with a mouse and with touch screens.

## Built with

- HTML and CSS
- Vanilla JavaScript (DOM events for mouse and touch drawing)

## Run it locally

1. Clone the repository:
   ```bash
   git clone https://github.com/alimabdelaal159/pixel-art-generator.git
   cd pixel-art-generator
   ```
2. Open `index.html` in your browser. No install or build step is needed.

## How to use it

1. Move the **Grid Width** and **Grid Height** sliders to the size you want.
2. Press **Create Grid**.
3. Choose a color, then click or drag on the grid to paint.
4. Press **Erase** to remove cells, and **Paint** to go back to drawing.
5. Press **Clear Grid** to start over.

## Project structure

```text
index.html   page layout: sliders, buttons, color picker and the grid area
style.css    styling for the controls and the grid cells
index.js     builds the grid and handles painting, erasing and touch input
```

## Author

Ali Abdelaal, Digital Transformation Engineer. [GitHub profile](https://github.com/alimabdelaal159)
