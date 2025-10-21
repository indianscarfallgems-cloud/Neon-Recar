# Neon-Recar<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>Neon Car Racer 🏎️</title>
  <style>
    html, body {
      margin: 0; padding: 0;
      background: #000;
      overflow: hidden;
      touch-action: none;
      font-family: 'Orbitron', sans-serif;
    }
    canvas {
      display: block;
      background: linear-gradient(to top, #050505, #111);
    }
    #hud {
      position: fixed;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      color: cyan;
      font-size: 18px;
      text-shadow: 0 0 10px cyan;
      display: none;
      gap: 20px;
    }
    #gameover, #menu, #car-select {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      text-align: center;
      color: white;
    }
    #menu h1, #car-select h1, #gameover h1 {
      color: cyan;
      text-shadow: 0 0 20px cyan;
      font-size: 2.5em;
      margin-bottom: 20px;
    }
    button {
      padding: 12px 25px;
      margin: 8px;
      font-size: 18px;
      cursor: pointer;
      background: cyan;
      color: #000;
      border: none;
      border-radius: 8px;
      box-shadow: 0 0 10px cyan;
    }
    .car-option {
      display: inline-block;
      padding: 10px;
      margin: 10px;
      background: rgba(255,255,255,0.1);
      border: 2px solid cyan;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.3s;
    }
    .car-option:hover, .car-option.selected {
      background: cyan;
      color: #000;
    }
  </style>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500&display=swap" rel="stylesheet">
</head>
<body>
  <canvas id="game"></canvas>

  <!-- HUD -->
  <div id="hud">
    <div>🏎️ कार: <span id="hudCar"></span></div>
    <div>🚀 Speed: <span id="speed">0</span></div>
    <div>❤️ Lives: <span id="lives">3</span></div>
    <div>🏁 Score: <span id="score">0</span></div>
    <div>📊 Level: <span id="level">1</span></div>
  </div>

  <!-- Main Menu -->
  <div id="menu">
    <h1>NEON RACER 🚘</h1>
    <button onclick="openCarSelect()">Select Car</button>
    <button onclick="startRace()">Start Race</button>
  </div>

  <!-- Car Selection -->
  <div id="car-select" style="display:none;">
    <h1>🚗 Car Selection</h1>
    <div id="cars"></div>
    <button onclick="backToMenu()">Back</button>
  </div>

  <!-- Game Over -->
  <div id="gameover" style="display:none;">
    <h1>GAME OVER 💥</h1>
    <p>Final Score: <span id="finalScore"></span></p>
    <button onclick="restartGame()">Restart</button>
    <button onclick="backToMenu()">Main Menu</button>
  </div>

<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
canvas.width = innerWidth;
canvas.height = innerHeight;

let car = { x: canvas.width/2 - 25, y: canvas.height - 120, w: 50, h: 100, speed: 6 };
let lives = 3;
let score = 0;
let level = 1;
let gameOver = false;
let gameRunning = false;
let selectedCar = null;
let obstacles = [];
let roadSpeed = 6;
let touchX = null;

// Car Options
const carsData = [
  { name: "Speedster", color: "cyan", speed: 6 },
  { name: "Blazer", color: "magenta", speed: 8 },
  { name: "Storm", color: "yellow", speed: 10 }
];

// UI Init
const carsContainer = document.getElementById('cars');
carsData.forEach((c,i)=>{
  const div = document.createElement('div');
  div.className = 'car-option';
  div.innerHTML = `<strong>${c.name}</strong><br>🚀 Speed: ${c.speed}`;
  div.onclick = ()=>selectCar(i);
  carsContainer.appendChild(div);
});

// Car Select
function selectCar(i){
  selectedCar = carsData[i];
  document.querySelectorAll('.car-option').forEach(el=>el.classList.remove('selected'));
  document.querySelectorAll('.car-option')[i].classList.add('selected');
}

// Main Menu Buttons
function openCarSelect(){
  document.getElementById('menu').style.display='none';
  document.getElementById('car-select').style.display='block';
}
function backToMenu(){
  document.getElementById('menu').style.display='block';
  document.getElementById('car-select').style.display='none';
  document.getElementById('gameover').style.display='none';
}

// Start Race
function startRace(){
  if(!selectedCar) selectedCar = carsData[0];
  resetGame();
  document.getElementById('menu').style.display='none';
  document.getElementById('car-select').style.display='none';
  document.getElementById('hud').style.display='flex';
  document.getElementById('hudCar').innerText = selectedCar.name;
  car.speed = selectedCar.speed;
  roadSpeed = selectedCar.speed;
  gameRunning = true;
  loop();
}

// Input
window.addEventListener('keydown', e => {
  if (!gameRunning) return;
  if (e.key === 'ArrowLeft') car.x -= car.speed*2;
  if (e.key === 'ArrowRight') car.x += car.speed*2;
});
canvas.addEventListener('touchstart', e => touchX = e.touches[0].clientX);
canvas.addEventListener('touchmove', e => {
  if (touchX === null) return;
  let current = e.touches[0].clientX;
  let diff = current - touchX;
  car.x += diff * 0.2;
  touchX = current;
});
canvas.addEventListener('touchend', () => touchX = null);

// Obstacles
function createObstacle() {
  const width = 50 + Math.random() * 50;
  const x = Math.random() * (canvas.width - width);
  obstacles.push({ x, y: -100, w: width, h: 80 });
}
setInterval(() => { if (gameRunning) createObstacle(); }, 2000);

// Collision
function collision(a,b){
  return a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y;
}

// Loop
function loop(){
  if(!gameRunning) return;
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // सड़क
  ctx.strokeStyle = 'rgba(0,255,255,0.2)';
  ctx.lineWidth = 4;
  for (let i = 0; i < 20; i++) {
    ctx.beginPath();
    let y = (i*80 + (score*roadSpeed)%80) % canvas.height;
    ctx.moveTo(canvas.width/2-5, y);
    ctx.lineTo(canvas.width/2-5, y+40);
    ctx.stroke();
  }

  // कार
  ctx.fillStyle = selectedCar.color;
  ctx.fillRect(car.x, car.y, car.w, car.h);
  ctx.fillStyle = 'white';
  ctx.fillRect(car.x+10, car.y+10, 30, 30);

  // बाधाएं
  for(let i=0; i<obstacles.length; i++){
    let ob = obstacles[i];
    ob.y += roadSpeed;
    ctx.fillStyle = 'red';
    ctx.fillRect(ob.x, ob.y, ob.w, ob.h);

    if(collision(car, ob)){
      lives--;
      obstacles.splice(i,1);
      i--;
      if(lives <= 0) endGame();
    } else if(ob.y > canvas.height){
      obstacles.splice(i,1);
      i--;
      score++;
      if(score % 10 === 0) nextLevel();
    }
  }

  // सीमा
  if (car.x < 0) car.x = 0;
  if (car.x + car.w > canvas.width) car.x = canvas.width - car.w;

  // HUD
  document.getElementById('speed').innerText = roadSpeed*10;
  document.getElementById('lives').innerText = lives;
  document.getElementById('score').innerText = score;
  document.getElementById('level').innerText = level;

  requestAnimationFrame(loop);
}

// Level Up
function nextLevel(){
  level++;
  roadSpeed += 0.5;
}

// Game Over
function endGame(){
  gameRunning = false;
  gameOver = true;
  document.getElementById('hud').style.display='none';
  document.getElementById('gameover').style.display='block';
  document.getElementById('finalScore').innerText = score;
}

// Restart
function restartGame(){
  resetGame();
  document.getElementById('gameover').style.display='none';
  document.getElementById('hud').style.display='flex';
  gameRunning = true;
  loop();
}

// Reset Game
function resetGame(){
  lives = 3;
  score = 0;
  level = 1;
  car.x = canvas.width/2 - 25;
  obstacles = [];
  roadSpeed = selectedCar.speed;
  gameOver = false;
}
</script>
</body>
</html>
