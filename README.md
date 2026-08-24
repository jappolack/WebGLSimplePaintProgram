# Simple Paint Program

A lightweight browser paint program built with HTML, CSS, and vanilla JavaScript. Draw directly on an HTML5 canvas using a selectable brush color and size.

## Features

- Draw freehand with the mouse
- Choose a brush color
- Adjust the brush size from 1 to 30 pixels
- Clear the canvas with one click
- No build tools or dependencies required

## Run the application

1. Clone or download this repository.
2. Open `SimplePaintProgram.html` in a modern web browser.
3. Click and drag inside the canvas to draw.

A local web server is optional because the application uses only local HTML and JavaScript files. For example, from the project directory you can run:

```bash
python3 -m http.server
```

Then open `http://localhost:8000/SimplePaintProgram.html`.

## Usage

- Use the **Color** picker to select a brush color.
- Use the **Brush Size** slider to change the line width.
- Press **Clear** to erase everything on the canvas.

## Project files

- `SimplePaintProgram.html` - Page structure, toolbar, canvas, and styles.
- `SimplePaintProgram.js` - Mouse drawing and canvas control logic.