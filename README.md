# practical-2.3
Interactive SVG Drawing Tool with Mouse Event Handlers
# practicle-2.3
Interactive SVG Drawing Tool with Mouse Event Handlers
<img width="548" height="532" alt="Screenshot 2025-09-08 122100" src="https://github.com/user-attachments/assets/0ed65ee7-7219-4fd7-97ae-64170e54d220" />
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SVG Drawing Tool</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      margin: 20px;
    }

    .container {
      width: 600px;
      border: 2px solid black;
      padding: 15px;
    }

    h2 {
      text-align: center;
      margin-bottom: 10px;
    }

    svg {
      width: 100%;
      height: 400px;
      border: 2px solid black;
      background-color: white;
      cursor: crosshair;
    }
  </style>
</head>
<body>

  <div class="container">
    <h2>SVG Drawing Tool</h2>
    <svg id="drawingArea"></svg>
  </div>

  <script>
    const svg = document.getElementById("drawingArea");

    let isDrawing = false;
    let path = null;

    // Mouse down → start drawing
    svg.addEventListener("mousedown", (e) => {
      isDrawing = true;

      const x = e.offsetX;
      const y = e.offsetY;

      path = document.createElementNS("http://www.w3.org/2000/svg", "path");
      path.setAttribute("stroke", "blue");
      path.setAttribute("stroke-width", "2");
      path.setAttribute("fill", "none");
      path.setAttribute("d", `M${x} ${y}`);
      svg.appendChild(path);
    });

    // Mouse move → draw
    svg.addEventListener("mousemove", (e) => {
      if (!isDrawing) return;

      const x = e.offsetX;
      const y = e.offsetY;

      let d = path.getAttribute("d");
      path.setAttribute("d", `${d} L${x} ${y}`);
    });

    // Mouse up → stop drawing
    svg.addEventListener("mouseup", () => {
      isDrawing = false;
    });

    // Mouse leaves SVG → stop drawing
    svg.addEventListener("mouseleave", () => {
      isDrawing = false;
    });
  </script>
</body>
</html>
