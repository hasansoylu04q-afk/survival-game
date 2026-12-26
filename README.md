<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Survival World</title>
<style>
body{margin:0;background:#18251c;color:white;font-family:Arial;text-align:center}
h2{margin:12px}
canvas{width:100%;max-width:600px;background:#527b48;border:3px solid #a58a5a;touch-action:none}
button{padding:13px;margin:4px;background:#5c7547;color:white;border:1px solid #ddd;border-radius:8px}
#inventory{display:flex;justify-content:center;flex-wrap:wrap;gap:5px}
</style>
</head>
<body>
<h2>🌲 SURVIVAL WORLD</h2>
<p>🪵 Wood: <span id="wood">0</span> | 🪨 Stone: <span id="stone">0</span></p>
<canvas id="game" width="600" height="400"></canvas>
<div>
<button onclick="move(0,-1)">⬆️</button><br>
<button onclick="move(-1,0)">⬅️</button>
<button onclick="move(0,1)">⬇️</button>
<button onclick="move(1,0)">➡️</button>
</div>
<button onclick="collect()">Collect resource</button>
<button onclick="showInventory()">Inventory</button>
<div id="inventory"></div>
<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

let player={x:300,y:200};
let wood=0,stone=0;
let trees=[
{x:90,y:80},{x:480,y:100},
{x:180,y:310},{x:510,y:300}
];
let rocks=[
{x:200,y:100},{x:400,y:250}
];

function draw(){
ctx.clearRect(0,0,600,400);
ctx.fillStyle="#527b48";
ctx.fillRect(0,0,600,400);

trees.forEach(t=>{
ctx.fillStyle="#754b29";
ctx.fillRect(t.x-7,t.y,14,25);
ctx.fillStyle="#174d27";
ctx.beginPath();ctx.arc(t.x,t.y,22,0,7);ctx.fill();
});

rocks.forEach(r=>{
ctx.fillStyle="#888";
ctx.beginPath();ctx.arc(r.x,r.y,13,0,7);ctx.fill();
});

ctx.fillStyle="#e9d3a0";
ctx.beginPath();ctx.arc(player.x,player.y,12,0,7);ctx.fill();
}

function move(x,y){
player.x=Math.max(12,Math.min(588,player.x+x*20));
player.y=Math.max(12,Math.min(388,player.y+y*20));
draw();
}

function collect(){
let nearbyTree=trees.findIndex(t=>Math.hypot(t.x-player.x,t.y-player.y)<55);
let nearbyRock=rocks.findIndex(r=>Math.hypot(r.x-player.x,r.y-player.y)<45);

if(nearbyTree!==-1){
wood+=1;
trees.splice(nearbyTree,1);
}else if(nearbyRock!==-1){
stone+=1;
rocks.splice(nearbyRock,1);
}else{
alert("No resources nearby!");
}
update();
draw();
}

function update(){
document.getElementById("wood").textContent=wood;
document.getElementById("stone").textContent=stone;
}

function showInventory(){
document.getElementById("inventory").innerHTML=
`🪵 Wood: ${wood}<br>🪨 Stone: ${stone}`;
}

draw();
</script>
</body>
</html>