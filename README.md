# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
6/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM

```
<!DOCTYPE html>
<html>
<head>
<title>Drawing App</title>
<style>
  body { font-family: Arial; text-align: center; background: #e8f0ef; }
  h1 { color: #0f766e; }
  .tools { margin: 10px; }
  button, select, input { margin: 4px; padding: 6px; }
  button { background: #0f766e; color: white; border: none; border-radius: 5px; cursor: pointer; }
  canvas { background: white; border: 2px solid #0f766e; cursor: crosshair; }
</style>
</head>
<body>
  <h1>Drawing Application</h1>

  <div class="tools">
    Shape:
    <select id="shape">
      <option value="pen">Pen</option>
      <option value="line">Line</option>
      <option value="rect">Rectangle</option>
      <option value="circle">Circle</option>
    </select>
    Color: <input type="color" id="color" value="#000000">
    Width: <input type="range" id="width" min="1" max="30" value="3">
    <button id="eraser">Erase</button>
    <button id="clear">Clear Canvas</button>
  </div>

  <canvas id="canvas" width="800" height="450"></canvas>

<script>
  const canvas = document.getElementById("canvas");
  const ctx = canvas.getContext("2d");
  const shapeSelect = document.getElementById("shape");
  const colorInput = document.getElementById("color");
  const widthInput = document.getElementById("width");

  let drawing = false;
  let erasing = false;
  let startX, startY, saved;

  ctx.fillStyle = "white";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  canvas.onmousedown = function (e) {
    drawing = true;
    startX = e.offsetX;
    startY = e.offsetY;
    saved = ctx.getImageData(0, 0, canvas.width, canvas.height);
    ctx.lineWidth = widthInput.value;
    ctx.lineCap = "round";
    ctx.strokeStyle = erasing ? "white" : colorInput.value;
    ctx.beginPath();
    ctx.moveTo(startX, startY);
  };

  canvas.onmousemove = function (e) {
    if (!drawing) return;
    let x = e.offsetX;
    let y = e.offsetY;
    let shape = shapeSelect.value;

    if (erasing || shape === "pen") {
      ctx.lineTo(x, y);
      ctx.stroke();
    } else {
      ctx.putImageData(saved, 0, 0);
      ctx.beginPath();
      if (shape === "line") {
        ctx.moveTo(startX, startY);
        ctx.lineTo(x, y);
      } else if (shape === "rect") {
        ctx.rect(startX, startY, x - startX, y - startY);
      } else if (shape === "circle") {
        let r = Math.hypot(x - startX, y - startY);
        ctx.arc(startX, startY, r, 0, 2 * Math.PI);
      }
      ctx.stroke();
    }
  };

  canvas.onmouseup = function () { drawing = false; };
  canvas.onmouseleave = function () { drawing = false; };

  shapeSelect.onchange = function () { erasing = false; };
  colorInput.onchange = function () { erasing = false; };

  document.getElementById("eraser").onclick = function () { erasing = true; };

  document.getElementById("clear").onclick = function () {
    ctx.fillStyle = "white";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
  };
</script>
</body>
</html>
```

## OUTPUT

<img width="1917" height="1017" alt="Screenshot 2026-12-06 172918" src="https://github.com/user-attachments/assets/195a6cde-1c97-45b7-b070-b58c5e8ec9da" />
<img width="1907" height="1073" alt="Screenshot 2026-12-06 173110" src="https://github.com/user-attachments/assets/86cdd6ea-8ee1-43eb-999d-f12cf7dbda13" />
<img width="1915" height="1078" alt="Screenshot 2026-12-06 173129" src="https://github.com/user-attachments/assets/fd6fcee9-cc23-4b5c-8cb7-7aead69d9699" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
