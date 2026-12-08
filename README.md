# Ex07 Smiley Drawing using HTML5 Canvas
## Date:05.12.2026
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
<html>
<head>
    <title>Happy Smiley</title>
</head>

<body>

<canvas id="myCanvas" width="750" height="500"
style="border:5px solid blue;"></canvas>

<script>

var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");


ctx.beginPath();
ctx.arc(350,250,120,0,2*Math.PI);
ctx.fillStyle = "orange";
ctx.fill();
ctx.stroke();


ctx.beginPath();
ctx.arc(305,210,12,0,2*Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();
ctx.arc(395,210,12,0,2*Math.PI);
ctx.fill();


ctx.beginPath();
ctx.arc(350,260,60,0,Math.PI);
ctx.lineWidth = 5;
ctx.strokeStyle = "black";
ctx.stroke();

ctx.beginPath();
ctx.arc(275,270,15,0,2*Math.PI);
ctx.fillStyle = "pink";
ctx.fill();

ctx.beginPath();
ctx.arc(425,270,15,0,2*Math.PI);
ctx.fill();

ctx.font=" 20px Arial";
ctx.fillStyle="black";
ctx.textAlign="center";
ctx.fillText("GOPIKASRI V 26015690",350,400);
</script>

</body>
</html>



```




## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
