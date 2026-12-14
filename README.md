# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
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
smiley.html

<html>
    <head>
        <title> CANVAS SMILEY</title>
        <link href="sakthi.css" rel="stylesheet">
    </head>
    <body>
    
    <h1 align="center"> CANVAS SMILEY </h1>
    <h3> Meganath.G  {(26019301)} </h3>
    <canvas id="graph" width="600" height="620"></canvas>
    
    <script>
        var c = document.getElementById("graph");
        var ctx = c.getContext("2d");
        ctx.beginPath();
        ctx.fillStyle = "yellow";
        ctx.arc(275, 275, 220, 0, 2 * Math.PI);
        ctx.fill();
        ctx.stroke();
        ctx.beginPath();
        ctx.fillStyle = "black";
        ctx.arc(190, 190, 20, 0, 2 * Math.PI);
        ctx.fill();
        ctx.beginPath();
        ctx.arc(360, 190, 20, 0, 2 * Math.PI);
        ctx.fill();
        ctx.beginPath();
        ctx.fillStyle = "red";
        ctx.arc(275, 275, 130, 0, Math.PI);
        ctx.fill();
        ctx.stroke(); 
    </script>
    </body>
</html>

smiley.css

body {
    background-color: lightblue;
}

canvas {
    border: 6px solid rgb(52, 1, 1);
    background-color: white;
}
```




## OUTPUT
<img width="1672" height="941" alt="Canvas Smiley with Durgesh D" src="https://github.com/user-attachments/assets/85de35c2-c5d4-4d2d-bb03-8d714578a350" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
