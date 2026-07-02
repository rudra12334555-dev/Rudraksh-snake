<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width,initial-scale=1.0" />
<title>Procedural Plant Defender</title>
<style>
html,body{
    margin:0;
    overflow:hidden;
    background:#071016;
    font-family:system-ui,sans-serif;
}
canvas{
    display:block;
}
#ui{
    position:absolute;
    top:10px;
    left:10px;
    color:#bfffe5;
    font-size:14px;
    background:rgba(0,0,0,.25);
    padding:10px 12px;
    border-radius:10px;
    backdrop-filter:blur(4px);
}
</style>
</head>
<body>
<div id="ui">
<b>Procedural Plant Defender</b><br>
Consumed: <span id="eat">0</span><br>
Incoming: <span id="alive">0</span>
</div>

<canvas id="c"></canvas>

<script>
const canvas=document.getElementById("c");
const ctx=canvas.getContext("2d");
const eatText=document.getElementById("eat");
const aliveText=document.getElementById("alive");

function resize(){
    canvas.width=innerWidth;
    canvas.height=innerHeight;
}
addEventListener("resize",resize);
resize();

let time=0;
let eaten=0;

const plant={
    x:140,
    y:0,
    headRadius:26,
    mouthOpen:0,
    target:null
};

const circles=[];

function spawn(){
    circles.push({
        x:canvas.width+40,
        baseY:40+Math.random()*(canvas.height-80),
        y:0,
        phase:Math.random()*Math.PI*2,
        amp:25+Math.random()*85,
        freq:.8+Math.random()*2,
        vx:7+Math.random()*7,
        r:8+Math.random()*10,
        color:`hsl(${Math.random()*360} 80% 60%)`
    });
}

for(let i=0;i<18;i++)spawn();

function bezierPoint(p0,p1,p2,p3,t){
    const u=1-t;
    return {
        x:u*u*u*p0.x+3*u*u*t*p1.x+3*u*t*t*p2.x+t*t*t*p3.x,
        y:u*u*u*p0.y+3*u*u*t*p1.y+3*u*t*t*p2.y+t*t*t*p3.y
    };
}

function drawStem(base,head){
    ctx.lineWidth=14;
    ctx.strokeStyle="#2ca85d";
    ctx.lineCap="round";

    const cp1={
        x:base.x+40,
        y:base.y-140
    };

    const cp2={
        x:head.x-60,
        y:head.y+40*Math.sin(time*2)
    };

    ctx.beginPath();
    ctx.moveTo(base.x,base.y);
    ctx.bezierCurveTo(cp1.x,cp1.y,cp2.x,cp2.y,head.x,head.y);
    ctx.stroke();

    ctx.lineWidth=5;

    for(let i=.2;i<1;i+=.18){
        const p=bezierPoint(base,cp1,cp2,head,i);

        const a=Math.sin(time*4+i*12);

        const len=28;

        ctx.strokeStyle="#54d873";

        ctx.beginPath();
        ctx.moveTo(p.x,p.y);
        ctx.lineTo(
            p.x+Math.cos(a)*len,
            p.y+Math.sin(a)*len
        );
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(p.x,p.y);
        ctx.lineTo(
            p.x-Math.cos(a)*len,
            p.y-Math.sin(a)*len
        );
        ctx.stroke();
    }
}

function update(){

    time+=0.016;

    if(Math.random()<0.23)spawn();

    for(const c of circles){
        c.x-=c.vx;
        c.y=c.baseY+Math.sin(time*c.freq+c.phase)*c.amp;
    }

    // Target nearest threat
    let target=null;
    let best=Infinity;

    for(const c of circles){
        if(c.x<best){
            best=c.x;
            target=c;
        }
    }

    plant.target=target;

    if(target){

        const desiredY=target.y;

        plant.y+=(desiredY-plant.y)*0.18;

        const dx=target.x-plant.x;
        const dy=target.y-plant.y;

        const d=Math.hypot(dx,dy);

        plant.mouthOpen=Math.min(1,Math.max(0,(180-d)/180));

        if(d<target.r+plant.headRadius+8){
            eaten++;
            circles.splice(circles.indexOf(target),1);
            spawn();
        }

    }

    // emergency catch so nothing reaches left boundary
    for(let i=circles.length-1;i>=0;i--){
        if(circles[i].x<plant.x+10){
            eaten++;
            circles.splice(i,1);
            spawn();
        }
    }

    eatText.textContent=eaten;
    aliveText.textContent=circles.length;
}

function draw(){

    ctx.fillStyle="#071016";
    ctx.fillRect(0,0,canvas.width,canvas.height);

    // faint grid
    ctx.strokeStyle="rgba(255,255,255,.03)";
    ctx.lineWidth=1;
    for(let x=0;x<canvas.width;x+=50){
        ctx.beginPath();
        ctx.moveTo(x,0);
        ctx.lineTo(x,canvas.height);
        ctx.stroke();
    }

    for(let y=0;y<canvas.height;y+=50){
        ctx.beginPath();
        ctx.moveTo(0,y);
        ctx.lineTo(canvas.width,y);
        ctx.stroke();
    }

    // circles
    for(const c of circles){

        ctx.beginPath();
        ctx.fillStyle=c.color;
        ctx.arc(c.x,c.y,c.r,0,Math.PI*2);
        ctx.fill();

        ctx.beginPath();
        ctx.fillStyle="rgba(255,255,255,.35)";
        ctx.arc(c.x-c.r*.3,c.y-c.r*.3,c.r*.25,0,Math.PI*2);
        ctx.fill();
    }

    const base={
        x:110,
        y:canvas.height+20
    };

    const head={
        x:plant.x,
        y:plant.y
    };

    drawStem(base,head);

    // head
    ctx.save();
    ctx.translate(head.x,head.y);

    ctx.fillStyle="#4de07d";
    ctx.beginPath();
    ctx.arc(0,0,plant.headRadius,0,Math.PI*2);
    ctx.fill();

    // eyes
    ctx.fillStyle="#112";
    ctx.beginPath();
    ctx.arc(-7,-6,3,0,Math.PI*2);
    ctx.arc(7,-6,3,0,Math.PI*2);
    ctx.fill();

    // mouth
    const open=8+plant.mouthOpen*18;

    ctx.fillStyle="#260b10";

    ctx.beginPath();
    ctx.ellipse(0,8,14,open,0,0,Math.PI*2);
    ctx.fill();

    // teeth
    ctx.fillStyle="#fff";

    for(let i=-10;i<=10;i+=5){
        ctx.beginPath();
        ctx.moveTo(i,2);
        ctx.lineTo(i-2,8);
        ctx.lineTo(i+2,8);
        ctx.closePath();
        ctx.fill();
    }

    ctx.restore();

}

function loop(){
    update();
    draw();
    requestAnimationFrame(loop);
}

loop();
</script>
</body>
</html>
