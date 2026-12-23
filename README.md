# snake.html
贪吃蛇代码

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>贪吃蛇小游戏</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: #101820;
    color: white;
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 15px;
}

.game {
    width: 100%;
    max-width: 430px;
    text-align: center;
}

h1 {
    color: #39ff88;
    letter-spacing: 3px;
}

.score-board {
    display: flex;
    justify-content: space-between;
    margin: 15px 0;
    font-size: 17px;
}

canvas {
    width: 100%;
    background: #17232c;
    border: 2px solid #39ff88;
    border-radius: 10px;
    display: block;
}

button {
    border: none;
    border-radius: 10px;
    padding: 12px 20px;
    margin: 8px 4px;
    background: #39ff88;
    color: #102018;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
}

button:active {
    transform: scale(.95);
}

.controls {
    margin: 15px auto;
    width: 190px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 7px;
}

.controls button {
    font-size: 23px;
    padding: 12px 0;
    margin: 0;
    touch-action: none;
}

.controls .empty {
    visibility: hidden;
}

#message {
    color: #ffda65;
    min-height: 25px;
}
</style>
</head>

<body>

<div class="game">

<h1>🐍 SNAKE GAME</h1>

<div class="score-board">
    <span>分数：<b id="score">0</b></span>
    <span>最高分：<b id="best">0</b></span>
</div>

<canvas id="game" width="400" height="400"></canvas>

<p id="message">点击开始游戏</p>

<div>
    <button onclick="startGame()">开始游戏</button>
    <button onclick="togglePause()">暂停 / 继续</button>
    <button onclick="resetGame()">重新开始</button>
</div>

<div class="controls">
    <button class="empty"> </button>
    <button onclick="changeDirection('UP')">⬆️</button>
    <button class="empty"> </button>

    <button onclick="changeDirection('LEFT')">⬅️</button>
    <button onclick="changeDirection('DOWN')">⬇️</button>
    <button onclick="changeDirection('RIGHT')">➡️</button>
</div>

<p style="color:#8fa3b2;font-size:13px">
    电脑使用方向键或 WASD 控制，手机使用屏幕按钮控制
</p>

</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const grid = 20;
const count = canvas.width / grid;

let snake;
let food;
let direction;
let nextDirection;
let score = 0;
let best = Number(localStorage.getItem("snakeBest")) || 0;
let running = false;
let paused = false;
let timer = null;

document.getElementById("best").textContent = best;

function init() {
    snake = [
        {x: 5, y: 10},
        {x: 4, y: 10},
        {x: 3, y: 10}
    ];

    direction = "RIGHT";
    nextDirection = "RIGHT";
    score = 0;

    createFood();
    updateScore();
    draw();

    document.getElementById("message").textContent =
        "准备好了吗？开始挑战！";
}

function createFood() {
    do {
        food = {
            x: Math.floor(Math.random() * count),
            y: Math.floor(Math.random() * count)
        };
    } while (snake.some(p => p.x === food.x && p.y === food.y));
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // 绘制网格
    ctx.strokeStyle = "#22333e";
    ctx.lineWidth = 0.5;

    for (let i = 0; i <= count; i++) {
        ctx.beginPath();
        ctx.moveTo(i * grid, 0);
        ctx.lineTo(i * grid, canvas.height);
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(0, i * grid);
        ctx.lineTo(canvas.width, i * grid);
        ctx.stroke();
    }

    // 绘制食物
    ctx.fillStyle = "#ff5252";
    ctx.beginPath();
    ctx.arc(
        food.x * grid + grid / 2,
        food.y * grid + grid / 2,
        grid / 2 - 3,
        0,
        Math.PI * 2
    );
    ctx.fill();

    // 绘制蛇
    snake.forEach((p, index) => {
        ctx.fillStyle = index === 0 ? "#7dffb0" : "#39c978";

        ctx.beginPath();
        ctx.roundRect(
            p.x * grid + 2,
            p.y * grid + 2,
            grid - 4,
            grid - 4,
            5
        );
        ctx.fill();
    });

    // 蛇头眼睛
    const head = snake[0];
    ctx.fillStyle = "#102018";

    let eye1, eye2;

    if (direction === "RIGHT") {
        eye1 = [13, 6];
        eye2 = [13, 14];
    } else if (direction === "LEFT") {
        eye1 = [5, 6];
        eye2 = [5, 14];
    } else if (direction === "UP") {
        eye1 = [6, 5];
        eye2 = [14, 5];
    } else {
        eye1 = [6, 13];
        eye2 = [14, 13];
    }

    [eye1, eye2].forEach(e => {
        ctx.beginPath();
        ctx.arc(
            head.x * grid + e[0],
            head.y * grid + e[1],
            2,
            0,
            Math.PI * 2
        );
        ctx.fill();
    });
}

function changeDirection(dir) {
    if (!running || paused) return;

    const opposite = {
        UP: "DOWN",
        DOWN: "UP",
        LEFT: "RIGHT",
        RIGHT: "LEFT"
    };

    if (dir !== opposite[direction]) {
        nextDirection = dir;
    }
}

function update() {
    if (!running || paused) return;

    direction = nextDirection;

    const head = {...snake[0]};

    if (direction === "UP") head.y--;
    if (direction === "DOWN") head.y++;
    if (direction === "LEFT") head.x--;
    if (direction === "RIGHT") head.x++;

    // 撞墙检测
    if (
        head.x < 0 || head.x >= count ||
        head.y < 0 || head.y >= count
    ) {
        gameOver();
        return;
    }

    const eating = head.x === food.x && head.y === food.y;

    // 撞身体检测（未吃食物时允许进入尾巴即将离开的位置）
    const body = eating ? snake : snake.slice(0, -1);

    if (body.some(p => p.x === head.x && p.y === head.y)) {
        gameOver();
        return;
    }

    snake.unshift(head);

    if (eating) {
        score += 10;
        createFood();
        updateScore();
    } else {
        snake.pop();
    }

    draw();
}

function updateScore() {
    document.getElementById("score").textContent = score;

    if (score > best) {
        best = score;
        localStorage.setItem("snakeBest", best);
        document.getElementById("best").textContent = best;
    }
}

function startGame() {
    if (running && !paused) return;

    if (timer) clearInterval(timer);

    if (!running) init();

    running = true;
    paused = false;

    document.getElementById("message").textContent = "游戏进行中！";

    timer = setInterval(update, 120);
}

function togglePause() {
    if (!running) return;

    paused = !paused;

    document.getElementById("message").textContent =
        paused ? "游戏已暂停" : "继续挑战！";
}

function gameOver() {
    running = false;
    paused = false;
    clearInterval(timer);

    document.getElementById("message").textContent =
        "游戏结束！你的得分：" + score;

    draw();
}

function resetGame() {
    clearInterval(timer);
    running = false;
    paused = false;
    init();
}

document.addEventListener("keydown", e => {
    const keys = {
        ArrowUp: "UP",
        ArrowDown: "DOWN",
        ArrowLeft: "LEFT",
        ArrowRight: "RIGHT",
        w: "UP",
        s: "DOWN",
        a: "LEFT",
        d: "RIGHT"
    };

    if (keys[e.key]) {
        e.preventDefault();
        changeDirection(keys[e.key]);
    }
});

init();
</script>

</body>
</html>
