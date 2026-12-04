<!DOCTYPE html>  
<html lang="it">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>VOGEN Interactive</title>  
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.4/p5.min.js"></script>  
  <style>  
    * { box-sizing: border-box; margin: 0; padding: 0; }  
    html, body {  
      width: 100%;  
      height: 100%;  
      overflow: hidden;  
      background: #0e0e0e;  
    }  
    canvas { display: block; }  
  </style>  
</head>  
<body>  
  <script>  
    const spacing = 44;  
    let cols, rows;  
  
    function setup() {  
      createCanvas(windowWidth, windowHeight);  
      pixelDensity(min(windowDensity(), 2));  
      calcGrid();  
    }  
  
    function windowResized() {  
      resizeCanvas(windowWidth, windowHeight);  
      calcGrid();  
    }  
  
    function calcGrid() {  
      cols = floor(width / spacing);  
      rows = floor(height / spacing);  
    }  
  
    function draw() {  
      background(14, 14, 14);  
      const px = (mouseX === 0 && mouseY === 0) ? width * 0.5 : mouseX;  
      const py = (mouseX === 0 && mouseY === 0) ? height * 0.5 : mouseY;  
  
      const offsetX = (width - (cols - 1) * spacing) / 2;  
      const offsetY = (height - (rows - 1) * spacing) / 2;  
  
      for (let i = 0; i < cols; i++) {  
        for (let j = 0; j < rows; j++) {  
          const x = offsetX + i * spacing;  
          const y = offsetY + j * spacing;  
          const d = dist(px, py, x, y);  
          const inf = constrain(map(d, 0, 170, 1, 0), 0, 1);  
          const ang = atan2(py - y, px - x) * inf * 0.85;  
          const arm = lerp(3.5, 8.5, inf);  
          const alpha = lerp(55, 235, inf);  
  
          push();  
          translate(x, y);  
          rotate(ang);  
          stroke(240, 238, 233, alpha);  
          strokeWeight(lerp(0.8, 1.35, inf));  
          line(-arm, 0, arm, 0);  
          line(0, -arm, 0, arm);  
          pop();  
        }  
      }  
    }  
  </script>  
</body>  
</html>  
