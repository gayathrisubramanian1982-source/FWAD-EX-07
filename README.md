EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
```
index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">
   <title>Drawing Application</title>
    {% load static %}
    <link rel="stylesheet"
          href="{% static 'canvasapp/style.css' %}">
</head>
<body>
<div class="container">

    <header>
        <h1>🎨 My Drawing Studio</h1>
        <p>Create your imagination on canvas</p>
    </header>
    <div class="toolbar">
        <div class="tool-group">
            <label for="shape">Select Shape</label>
            <select id="shape">
                <option value="freehand">Freehand</option>
                <option value="line">Line</option>
                <option value="rectangle">Rectangle</option>
                <option value="circle">Circle</option>
            </select>
        </div>
        <div class="tool-group">
            <label for="color">Drawing Color</label>
            <input type="color" id="color"
                   value="#000000">
        </div>
        <div class="tool-group">
            <label for="width">Line Width</label>
            <input type="range" id="width"
                   min="1" max="30" value="5">
            <span id="widthValue">5 px</span>
        </div>
        <button id="erase">Eraser</button>
        <button id="clear" class="clear-btn">
            Clear Canvas
        </button>
    </div>
    <div class="canvas-container">
        <canvas id="drawingCanvas"
                width="1000"
                height="600">
        </canvas>
    </div>
    <footer>
        <p>Draw • Create • Imagine</p>
    </footer>
</div>
<script src="{% static 'canvasapp/script.js' %}">
</script>
</body>
</html>

style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #667eea, #764ba2);
    min-height: 100vh;
    padding: 30px 15px;
}
.container {
    max-width: 1100px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}
header {
    text-align: center;
    margin-bottom: 25px;
}
header h1 {
    color: #333;
    margin-bottom: 10px;
}
header p {
    color: #777;
}
.toolbar {
    display: flex;
    flex-wrap: wrap;
    align-items: end;
    justify-content: center;
    gap: 15px;
    padding: 20px;
    background: #f1f3f8;
    border-radius: 10px;
    margin-bottom: 20px;
}
.tool-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
}
.tool-group label {
    font-weight: bold;
    font-size: 14px;
    color: #333;
}
select {
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
    background: white;
}
input[type="color"] {
    width: 65px;
    height: 38px;
    border: none;
    cursor: pointer;
}
input[type="range"] {
    width: 120px;
    cursor: pointer;
}
button {
    padding: 11px 18px;
    border: none;
    border-radius: 6px;
    background: #667eea;
    color: white;
    cursor: pointer;
    font-weight: bold;
}
button:hover {
    background: #4c5fd0;
}
.clear-btn {
    background: #e74c3c;
}
.clear-btn:hover {
    background: #c0392b;
}
.canvas-container {
    width: 100%;
    border: 3px solid #667eea;
    border-radius: 10px;
    overflow: hidden;
    background: white;
}
canvas {
    display: block;
    width: 100%;
    height: auto;
    background: white;
    cursor: crosshair;
    touch-action: none;
}
footer {
    text-align: center;
    margin-top: 20px;
    color: #777;
}
@media (max-width: 600px) {
    .container {
        padding: 12px;
    }
    .toolbar {
        justify-content: flex-start;
    }
}
script.js
const canvas = document.getElementById("drawingCanvas");
const ctx = canvas.getContext("2d");
const shape = document.getElementById("shape");
const color = document.getElementById("color");
const width = document.getElementById("width");
const widthValue = document.getElementById("widthValue");
const eraseBtn = document.getElementById("erase");
const clearBtn = document.getElementById("clear");
let drawing = false;
let startX = 0;
let startY = 0;
let lastX = 0;
let lastY = 0;
let savedImage = null;
let erasing = false;
ctx.lineCap = "round";
ctx.lineJoin = "round";
function getPosition(event) {
    const rect = canvas.getBoundingClientRect();
    return {
        x: (event.clientX - rect.left) *
           (canvas.width / rect.width),

        y: (event.clientY - rect.top) *
           (canvas.height / rect.height)
    };
}
function setStyle() {
    ctx.lineWidth = width.value;
    ctx.strokeStyle = color.value;
    ctx.fillStyle = color.value;
}
width.addEventListener("input", () => {
    widthValue.textContent = width.value + " px";
});
eraseBtn.addEventListener("click", () => {
    erasing = !erasing;
    eraseBtn.textContent = erasing
        ? "Stop Erasing"
        : "Eraser";
});
canvas.addEventListener("pointerdown", (event) => {
    drawing = true;
    canvas.setPointerCapture(event.pointerId);
    const pos = getPosition(event);
    startX = pos.x;
    startY = pos.y;
    lastX = pos.x;
    lastY = pos.y;
    savedImage = ctx.getImageData(
        0, 0, canvas.width, canvas.height
    );
    if (shape.value === "freehand" || erasing) {
        drawFreehandStart();
    }
});
function drawFreehandStart() {
    ctx.beginPath();
    ctx.moveTo(lastX, lastY);
}
canvas.addEventListener("pointermove", (event) => {
    if (!drawing) return;
    const pos = getPosition(event);
    setStyle();
    if (erasing) {
        ctx.globalCompositeOperation = "destination-out";
        ctx.beginPath();
        ctx.moveTo(lastX, lastY);
        ctx.lineTo(pos.x, pos.y);
        ctx.stroke();
        ctx.globalCompositeOperation = "source-over";
    }
    else if (shape.value === "freehand") {
        ctx.beginPath();
        ctx.moveTo(lastX, lastY);
        ctx.lineTo(pos.x, pos.y);
        ctx.stroke();
    }
    else {
        ctx.putImageData(savedImage, 0, 0);
        if (shape.value === "line") {
            ctx.beginPath();
            ctx.moveTo(startX, startY);
            ctx.lineTo(pos.x, pos.y);
            ctx.stroke();
        }
        else if (shape.value === "rectangle") {
            ctx.strokeRect(
                startX,
                startY,
                pos.x - startX,
                pos.y - startY
            );
        }
        else if (shape.value === "circle") {
          const radius = Math.hypot(
                pos.x - startX,
                pos.y - startY
            );
            ctx.beginPath();
            ctx.arc(
                startX,
                startY,
                radius,
                0,
                Math.PI * 2
            );
            ctx.stroke();
        }}
    lastX = pos.x;
    lastY = pos.y;
});
function stopDrawing() {
    drawing = false;
    savedImage = null;}
canvas.addEventListener("pointerup", stopDrawing);
canvas.addEventListener("pointercancel", stopDrawing);
clearBtn.addEventListener("click", () => {
    ctx.clearRect(
        0, 0, canvas.width, canvas.height);
});
```
OUTPUT
<img width="1532" height="912" alt="Screenshot 2026-12-23 101213" src="https://github.com/user-attachments/assets/04bbeaa9-04dc-4a53-be2b-625684a49d6f" />

RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
