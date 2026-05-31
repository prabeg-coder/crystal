<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>I Love U Crystall</title>

<style>
body{
    margin:0;
    background:#000;
    overflow:hidden;
}

canvas{
    display:block;
}

</style>
</head>

<body>

<canvas id="canvas"></canvas>

<script>

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

function resize(){
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
}
resize();
window.addEventListener("resize",resize);

function heartPoint(t){

    const x =
        16 * Math.pow(Math.sin(t),3);

    const y =
        13*Math.cos(t)
        -5*Math.cos(2*t)
        -2*Math.cos(3*t)
        -Math.cos(4*t);

    return {x,y};
}

function drawHeart(){

    ctx.clearRect(0,0,canvas.width,canvas.height);

    const scale = Math.min(canvas.width,canvas.height)*0.025;

    const pts = [];

    for(let i=0;i<720;i++){

        const t = (Math.PI*2*i)/720;

        const p = heartPoint(t);

        pts.push({
            x: canvas.width/2 + p.x*scale,
            y: canvas.height/2 - p.y*scale
        });
    }

    ctx.shadowColor="#ff3355";
    ctx.shadowBlur=10;

    for(let i=0;i<pts.length;i++){

        const p1 = pts[i];

        const p2 = pts[(i+120)%pts.length];

        ctx.beginPath();

        ctx.moveTo(p1.x,p1.y);
        ctx.lineTo(p2.x,p2.y);

        ctx.strokeStyle="rgba(255,40,80,0.45)";
        ctx.lineWidth=1;

        ctx.stroke();
    }

    ctx.shadowBlur=30;

    ctx.fillStyle="#ffffff";
    ctx.font="italic bold 70px Georgia";
    ctx.textAlign="center";

    ctx.fillText(
        "I Love U",
        canvas.width/2,
        canvas.height/2-20
    );

    ctx.fillStyle="#ff3366";

    ctx.font="italic bold 95px Georgia";

    ctx.fillText(
        "Crystall",
        canvas.width/2,
        canvas.height/2+85
    );

    ctx.font="80px Arial";

    ctx.fillText(
        "♡",
        canvas.width/2,
        canvas.height/2+180
    );
}

drawHeart();

</script>

</body>
</html>
