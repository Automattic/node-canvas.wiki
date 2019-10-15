var Canvas = require("canvas"), 
    Image = Canvas.Image, 
    canvas = new Canvas.Canvas(500, 200), 
    fs = require("fs"), 
    ctx = canvas.getContext("2d");

ctx.font = `30px "Microsoft YaHei"`; 
ctx.rotate(.1); 
ctx.fillStyle = "#F7F8F9"
ctx.fillText("Live Awesomely!", 50, 100); 
ctx.fillText("Love Awesomely!", 50, 150);

var te = ctx.measureText("Live Awesomely!"); 

ctx.strokeStyle = "#c3c3c3"; 
ctx.beginPath(); 
ctx.lineTo(50, 102); 
ctx.lineTo(50 + te.width, 102); 
ctx.stroke();

fs.writeFile("out.png", canvas.toBuffer(), function (err, data) {
    if (err) console.log("Error ", err);
});