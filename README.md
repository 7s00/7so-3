# 7so-3 <!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Matrix</title>
<style>
  body{margin:0;background:#000;overflow:hidden}
  canvas{display:block}
  h1{
    position:absolute;top:45%;width:100%;text-align:center;
    color:#00ff41;font-family:monospace;letter-spacing:6px;
    text-shadow:0 0 20px #00ff41;
  }
</style>
</head>
<body>
<h1>SYSTEM ONLINE</h1>
<canvas id="c"></canvas>

<script>
const canvas=document.getElementById('c');
const ctx=canvas.getContext('2d');

canvas.width=innerWidth;
canvas.height=innerHeight;

const chars='01ABCDEFGHIJKLMNOPQRSTUVWXYZ$#@%';
const fontSize=16;
const columns=canvas.width/fontSize;
const drops=Array(Math.floor(columns)).fill(1);

function draw(){
  ctx.fillStyle='rgba(0,0,0,0.05)';
  ctx.fillRect(0,0,canvas.width,canvas.height);

  ctx.fillStyle='#00ff41';
  ctx.font=fontSize+'px monospace';

  for(let i=0;i<drops.length;i++){
    const text=chars[Math.floor(Math.random()*chars.length)];
    ctx.fillText(text,i*fontSize,drops[i]*fontSize);

    if(drops[i]*fontSize>canvas.height && Math.random()>0.975){
      drops[i]=0;
    }
    drops[i]++;
  }
}
setInterval(draw,33);
</script>
</body>
</html>