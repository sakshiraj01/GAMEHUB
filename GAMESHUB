
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RACING AVENGERS</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080b14;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
    overflow: hidden;
}

h1 {
    color: #00eaff;
    padding: 12px;
    letter-spacing: 4px;
    text-shadow: 0 0 15px #00eaff;
}

#gameContainer {
    position: relative;
    width: min(100vw, 420px);
    margin: auto;
}

canvas {
    display: block;
    width: 100%;
    height: auto;
    background: #222;
    border: 3px solid #00eaff;
    border-radius: 8px;
}

#hud {
    position: absolute;
    top: 10px;
    left: 10px;
    right: 10px;
    display: flex;
    justify-content: space-between;
    font-weight: bold;
    font-size: 13px;
    pointer-events: none;
}

#overlay {
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,.82);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    gap: 15px;
}

#overlay h2 {
    color: #00eaff;
    font-size: 30px;
}

button {
    padding: 12px 22px;
    background: #00d9ff;
    color: #001018;
    border: none;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
    font-size: 15px;
}

.controls {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin: 12px;
}

.controls button {
    width: 75px;
    font-size: 24px;
    touch-action: none;
}

#nitro {
    background: #ff8a00;
}
</style>
</head>

<body>

<h1>RACING AVENGERS</h1>

<div id="gameContainer">

<canvas id="game" width="420" height="650"></canvas>

<div id="hud">
    <span id="score">SCORE: 0</span>
    <span id="speed">SPEED: 0</span>
    <span id="distance">DIST: 0</span>
</div>

<div id="overlay">
    <h2>RACING AVENGERS</h2>
    <p>Race. Dodge. Survive.</p>
    <p>Use arrow keys to drive.</p>
    <button id="startBtn">START RACE</button>
</div>

</div>

<div class="controls">
    <button id="left">◀</button>
    <button id="nitro">NITRO</button>
    <button id="right">▶</button>
</div>

<div class="controls">
    <button id="brake">BRAKE</button>
    <button id="pauseBtn">PAUSE</button>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const W = canvas.width;
const H = canvas.height;

const road = {
    x: 55,
    width: 310,
    laneWidth: 103.33
};

let player;
let enemies = [];
let particles = [];
let score = 0;
let distance = 0;
let speed = 4;
let maxSpeed = 10;
let nitro = 100;
let running = false;
let gameOver = false;
let paused = false;
let roadOffset = 0;
let lastTime = 0;
let spawnTimer = 0;
let keys = {};

const overlay = document.getElementById("overlay");
const startBtn = document.getElementById("startBtn");

function resetGame() {
    player = {
        x: W / 2 - 20,
        y: H - 115,
        width: 40,
        height: 75
    };

    enemies = [];
    particles = [];
    score = 0;
    distance = 0;
    speed = 4;
    nitro = 100;
    spawnTimer = 0;
    roadOffset = 0;
    gameOver = false;
    paused = false;

    updateHUD();
}

function updateHUD() {
    document.getElementById("score").textContent =
        "SCORE: " + Math.floor(score);

    document.getElementById("speed").textContent =
        "SPEED: " + Math.floor(speed * 20);

    document.getElementById("distance").textContent =
        "DIST: " + Math.floor(distance) + "m";
}

function drawRoad() {
    ctx.fillStyle = "#17612d";
    ctx.fillRect(0, 0, W, H);

    ctx.fillStyle = "#292d35";
    ctx.fillRect(road.x, 0, road.width, H);

    // Road edges
    ctx.fillStyle = "#fff";
    ctx.fillRect(road.x, 0, 5, H);
    ctx.fillRect(road.x + road.width - 5, 0, 5, H);

    // Lane markings
    ctx.strokeStyle = "#eee";
    ctx.lineWidth = 4;
    ctx.setLineDash([35, 30]);

    ctx.lineDashOffset = -roadOffset;

    for (let i = 1; i < 3; i++) {
        let x = road.x + i * road.laneWidth;

        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, H);
        ctx.stroke();
    }

    ctx.setLineDash([]);
}

function drawCar(car, color, isPlayer = false) {

    ctx.save();

    ctx.translate(car.x, car.y);

    // Wheels
    ctx.fillStyle = "#080808";
    ctx.fillRect(-4, 12, 8, 19);
    ctx.fillRect(car.width - 4, 12, 8, 19);
    ctx.fillRect(-4, 52, 8, 19);
    ctx.fillRect(car.width - 4, 52, 8, 19);

    // Car body
    ctx.fillStyle = color;
    ctx.beginPath();
    ctx.roundRect(0, 0, car.width, car.height, 9);
    ctx.fill();

    // Windshield
    ctx.fillStyle = "#101b2d";
    ctx.fillRect(6, 13, car.width - 12, 19);

    // Rear glass
    ctx.fillStyle = "#101b2d";
    ctx.fillRect(6, 45, car.width - 12, 13);

    // Lights
    ctx.fillStyle = isPlayer ? "#00eaff" : "#ff3030";
    ctx.fillRect(5, 3, 9, 5);
    ctx.fillRect(car.width - 14, 3, 9, 5);

    // Rear lights
    ctx.fillStyle = "#ff2525";
    ctx.fillRect(5, car.height - 7, 9, 5);
    ctx.fillRect(car.width - 14, car.height - 7, 9, 5);

    if (isPlayer) {
        ctx.shadowColor = "#00eaff";
        ctx.shadowBlur = 15;
        ctx.strokeStyle = "#00eaff";
        ctx.lineWidth = 2;
        ctx.strokeRect(1, 1, car.width - 2, car.height - 2);
    }

    ctx.restore();
}

function spawnEnemy() {
    const lane = Math.floor(Math.random() * 3);

    const colors = [
        "#ff3333",
        "#ffbb00",
        "#9b59ff",
        "#ffffff",
        "#00cc77"
    ];

    enemies.push({
        x: road.x + lane * road.laneWidth +
           road.laneWidth / 2 - 20,
        y: -100,
        width: 40,
        height: 75,
        color: colors[Math.floor(Math.random() * colors.length)],
        speed: 2 + Math.random() * 2
    });
}

function collision(a, b) {
    return (
        a.x < b.x + b.width - 5 &&
        a.x + a.width > b.x + 5 &&
        a.y < b.y + b.height - 5 &&
        a.y + a.height > b.y + 5
    );
}

function endGame() {
    running = false;
    gameOver = true;

    overlay.style.display = "flex";
    overlay.innerHTML = `
        <h2>GAME OVER!</h2>
        <p>Final Score: ${Math.floor(score)}</p>
        <p>Distance: ${Math.floor(distance)}m</p>
        <button onclick="startGame()">RACE AGAIN</button>
    `;
}

function update(dt) {
    if (!running || paused) return;

    const frame = Math.min(dt / 16.67, 2);

    let acceleration = keys.ArrowUp ? 0.12 : -0.025;

    if (keys.ArrowDown) acceleration = -0.12;

    speed += acceleration * frame;
    speed = Math.max(2, Math.min(maxSpeed, speed));

    if (keys.Space && nitro > 0) {
        speed = Math.min(15, speed + 0.2 * frame);
        nitro -= 0.7 * frame;
    } else {
        nitro = Math.min(100, nitro + 0.15 * frame);
    }

    // Steering
    const steering = 5 * frame;

    if (keys.ArrowLeft || keys.a) {
        player.x -= steering;
    }

    if (keys.ArrowRight || keys.d) {
        player.x += steering;
    }

    // Keep car on road
    player.x = Math.max(
        road.x + 8,
        Math.min(road.x + road.width - player.width - 8,
        player.x)
    );

    roadOffset += speed * frame;

    if (roadOffset > 65) roadOffset = 0;

    distance += speed * frame * 0.1;
    score += speed * frame * 0.08;

    // Spawn traffic
    spawnTimer += dt;

    const spawnDelay = Math.max(450, 1300 - score * 0.3);

    if (spawnTimer > spawnDelay) {
        spawnEnemy();
        spawnTimer = 0;
    }

    // Update enemy traffic
    enemies.forEach(enemy => {
        enemy.y += (speed + enemy.speed) * frame;

        if (collision(player, enemy)) {
            endGame();
        }

        if (enemy.y > H) {
            enemy.passed = true;
            score += 50;
        }
    });

    enemies = enemies.filter(enemy => enemy.y < H + 100);

    updateHUD();
}

function render() {
    drawRoad();

    // Draw enemies
    enemies.forEach(enemy => {
        drawCar(enemy, enemy.color);
    });

    // Draw player
    if (player) {
        drawCar(player, "#00aaff", true);
    }

    // Nitro bar
    ctx.fillStyle = "#111";
    ctx.fillRect(10, H - 20, 100, 8);

    ctx.fillStyle = "#ff8a00";
    ctx.fillRect(10, H - 20, nitro, 8);
}

function loop(timestamp) {
    const dt = lastTime ? timestamp - lastTime : 16.67;
    lastTime = timestamp;

    update(dt);
    render();

    requestAnimationFrame(loop);
}

function startGame() {
    resetGame();
    running = true;
    overlay.style.display = "none";
}

function togglePause() {
    if (!running) return;

    paused = !paused;

    if (paused) {
        overlay.style.display = "flex";
        overlay.innerHTML = `
            <h2>PAUSED</h2>
            <button onclick="togglePause()">RESUME</button>
        `;
    } else {
        overlay.style.display = "none";
    }
}

// Keyboard controls
document.addEventListener("keydown", e => {
    if (["ArrowUp", "ArrowDown", "ArrowLeft",
         "ArrowRight", "Space"].includes(e.code)) {
        e.preventDefault();
    }

    keys[e.code] = true;
    keys[e.key] = true;
});

document.addEventListener("keyup", e => {
    keys[e.code] = false;
    keys[e.key] = false;
});

// Mobile controls
function bindControl(id, key) {
    const button = document.getElementById(id);

    button.addEventListener("pointerdown", e => {
        e.preventDefault();
        keys[key] = true;
    });

    ["pointerup", "pointerleave", "pointercancel"].forEach(event => {
        button.addEventListener(event, () => {
            keys[key] = false;
        });
    });
}

bindControl("left", "ArrowLeft");
bindControl("right", "ArrowRight");
bindControl("nitro", "Space");
bindControl("brake", "ArrowDown");

startBtn.addEventListener("click", startGame);

document.getElementById("pauseBtn")
    .addEventListener("click", togglePause);

// Initial screen
resetGame();
render();
requestAnimationFrame(loop);

</script>
</body>
</html>
