var Canvas = require(‘canvas‘)
    , Image = Canvas.Image
    , canvas = new Canvas(500, 200)
    ,fs = require("fs")
    , ctx = canvas.getContext(‘2d‘);

ctx.font = ‘30px "Microsoft YaHei"‘;
ctx.rotate(.1);
ctx.fillText("我写程序生成100万个!", 50, 100);
ctx.fillText("怕不怕", 50, 150);

var te = ctx.measureText(‘Awesome!‘);
ctx.strokeStyle = ‘rgba(0,0,0,0.5)‘;
ctx.beginPath();
ctx.lineTo(50, 102);
ctx.lineTo(50 + te.width, 102);
ctx.stroke();


fs.writeFile(‘out.png‘, canvas.toBuffer());