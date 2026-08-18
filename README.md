# Math-arcade
an website with a whole loy of math
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MathTextBooks Sports Arcade</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Arial, sans-serif;
    background:
        radial-gradient(circle at top, #172554, #020617 60%);
    color: white;
    min-height: 100vh;
}

header {
    text-align: center;
    padding: 25px 15px;
    background: rgba(0,0,0,.35);
    border-bottom: 2px solid #334155;
}

header h1 {
    font-size: clamp(35px, 6vw, 70px);
    background: linear-gradient(90deg,#38bdf8,#a78bfa,#f472b6);
    -webkit-background-clip: text;
    color: transparent;
}

header p {
    color: #cbd5e1;
    margin-top: 8px;
}

#difficulty {
    text-align: center;
    padding: 18px;
}

.difficulty {
    display: inline-block;
    padding: 10px 18px;
    margin: 5px;
    border: 2px solid #475569;
    border-radius: 999px;
    cursor: pointer;
    background: #0f172a;
    transition: .2s;
}

.difficulty:hover,
.difficulty.active {
    background: #2563eb;
    border-color: #60a5fa;
    transform: scale(1.08);
}

#games {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
    gap: 18px;
    padding: 20px;
    max-width: 1200px;
    margin: auto;
}

.game-card {
    min-height: 170px;
    border: 2px solid #334155;
    border-radius: 22px;
    padding: 25px;
    background: linear-gradient(145deg,#111827,#1e293b);
    cursor: pointer;
    transition: .25s;
}

.game-card:hover {
    transform: translateY(-8px) scale(1.02);
    border-color: #60a5fa;
    box-shadow: 0 15px 40px rgba(37,99,235,.25);
}

.game-icon {
    font-size: 50px;
}

.game-card h2 {
    margin: 10px 0 5px;
}

.game-card p {
    color: #94a3b8;
}

#gameScreen {
    display: none;
    max-width: 1000px;
    margin: 20px auto;
    padding: 20px;
}

#gameTop {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    flex-wrap: wrap;
    margin-bottom: 15px;
}

.stat {
    background: #0f172a;
    padding: 10px 15px;
    border-radius: 12px;
    border: 1px solid #334155;
}

#arena {
    position: relative;
    height: 550px;
    overflow: hidden;
    border-radius: 25px;
    border: 3px solid #475569;
    background: #0f172a;
}

#instructions {
    text-align: center;
    padding: 15px;
    color: #cbd5e1;
}

#back {
    display: inline-block;
    margin-top: 15px;
    padding: 12px 20px;
    border-radius: 12px;
    background: #1e293b;
    border: 1px solid #475569;
    cursor: pointer;
}

#message {
    position: absolute;
    left: 50%;
    top: 45%;
    transform: translate(-50%,-50%);
    font-size: 45px;
    font-weight: bold;
    text-align: center;
    pointer-events: none;
    text-shadow: 0 5px 20px black;
}

.ball {
    position: absolute;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    background: white;
    color: black;
    display: grid;
    place-items: center;
    font-size: 23px;
    box-shadow: 0 5px 15px #000;
}

.target {
    position: absolute;
    border: 4px dashed #38bdf8;
    border-radius: 50%;
    width: 100px;
    height: 100px;
}

.player {
    position: absolute;
    font-size: 70px;
}

.goal {
    position: absolute;
    border: 8px solid white;
    border-bottom: 0;
    width: 300px;
    height: 180px;
    left: 50%;
    transform: translateX(-50%);
    top: 40px;
}

.basket {
    position: absolute;
    font-size: 100px;
    left: 50%;
    top: 40px;
    transform: translateX(-50%);
}

.hole {
    position: absolute;
    width: 80px;
    height: 35px;
    border-radius: 50%;
    background: black;
    left: 50%;
    top: 60px;
    transform: translateX(-50%);
}

#powerBar {
    position: absolute;
    bottom: 25px;
    left: 10%;
    width: 80%;
    height: 25px;
    border: 2px solid white;
    border-radius: 20px;
    overflow: hidden;
}

#power {
    height: 100%;
    width: 50%;
    background: linear-gradient(90deg,#22c55e,#eab308,#ef4444);
}

#keyboard {
    text-align:center;
    color:#94a3b8;
    margin-top:10px;
}

@media(max-width:600px) {
    #arena {
        height: 500px;
    }
}
</style>
</head>

<body>

<header>
    <h1>⚡ SPORTS ARCADE ⚡</h1>
    <p>Play. Compete. Get better. Become the GOAT.</p>
</header>

<section id="difficulty">
    <strong>DIFFICULTY:</strong>
    <div class="difficulty active" data-level="1">Rookie</div>
    <div class="difficulty" data-level="2">Amateur</div>
    <div class="difficulty" data-level="3">Pro</div>
    <div class="difficulty" data-level="4">Elite</div>
    <div class="difficulty" data-level="5">GOAT 🔥</div>
</section>

<section id="games">

    <div class="game-card" data-game="soccer">
        <div class="game-icon">⚽</div>
        <h2>Penalty King</h2>
        <p>Beat the goalkeeper and score!</p>
    </div>

    <div class="game-card" data-game="basketball">
        <div class="game-icon">🏀</div>
        <h2>Hoop Shot</h2>
        <p>Time your shot and drain the bucket.</p>
    </div>

    <div class="game-card" data-game="football">
        <div class="game-icon">🏈</div>
        <h2>Field Goal</h2>
        <p>Kick through the uprights.</p>
    </div>

    <div class="game-card" data-game="hockey">
        <div class="game-icon">🏒</div>
        <h2>Hockey Sniper</h2>
        <p>Hit the target past the goalie.</p>
    </div>

    <div class="game-card" data-game="baseball">
        <div class="game-icon">⚾</div>
        <h2>Home Run</h2>
        <p>Time your swing perfectly.</p>
    </div>

    <div class="game-card" data-game="tennis">
        <div class="game-icon">🎾</div>
        <h2>Tennis Ace</h2>
        <p>Serve into the perfect zone.</p>
    </div>

    <div class="game-card" data-game="racing">
        <div class="game-icon">🏎️</div>
        <h2>Turbo Racer</h2>
        <p>Dodge traffic and survive.</p>
    </div>

    <div class="game-card" data-game="reaction">
        <div class="game-icon">⚡</div>
        <h2>Reaction Test</h2>
        <p>React faster than your opponent.</p>
    </div>

</section>

<section id="gameScreen">

    <div id="gameTop">
        <div class="stat">Score: <span id="score">0</span></div>
        <div class="stat">Streak: <span id="streak">0</span> 🔥</div>
        <div class="stat">Difficulty: <span id="levelName">Rookie</span></div>
    </div>

    <div id="arena"></div>

    <div id="instructions"></div>

    <div id="keyboard">
        🖱️ Mouse + ⌨️ Keyboard supported
    </div>

    <div id="back">← Back to Sports</div>
</section>

<script>

let difficulty = 1;
let score = 0;
let streak = 0;
let currentGame = "";
let gameTimer;
let animation;
let power = 50;
let powerDirection = 1;

const arena = document.getElementById("arena");
const games = document.getElementById("games");
const gameScreen = document.getElementById("gameScreen");

const difficultyNames = [
    "",
    "Rookie",
    "Amateur",
    "Pro",
    "Elite",
    "GOAT 🔥"
];

document.querySelectorAll(".difficulty").forEach(el => {

    el.addEventListener("click", () => {

        difficulty = Number(el.dataset.level);

        document.querySelectorAll(".difficulty")
            .forEach(x => x.classList.remove("active"));

        el.classList.add("active");

        document.getElementById("levelName").textContent =
            difficultyNames[difficulty];
    });
});


document.querySelectorAll(".game-card").forEach(card => {

    card.addEventListener("click", () => {

        currentGame = card.dataset.game;

        games.style.display = "none";
        document.getElementById("difficulty").style.display = "none";
        gameScreen.style.display = "block";

        score = 0;
        streak = 0;
        updateStats();

        startGame();
    });

});


document.getElementById("back").onclick = () => {

    clearInterval(gameTimer);
    cancelAnimationFrame(animation);

    gameScreen.style.display = "none";
    games.style.display = "grid";
    document.getElementById("difficulty").style.display = "block";

};


function updateStats() {

    document.getElementById("score").textContent = score;
    document.getElementById("streak").textContent = streak;

}


function startGame() {

    arena.innerHTML = "";

    if(currentGame === "soccer") soccer();
    if(currentGame === "basketball") basketball();
    if(currentGame === "football") football();
    if(currentGame === "hockey") hockey();
    if(currentGame === "baseball") baseball();
    if(currentGame === "tennis") tennis();
    if(currentGame === "racing") racing();
    if(currentGame === "reaction") reaction();

}


/* ---------------- SOCCER ---------------- */

function soccer() {

    document.getElementById("instructions").textContent =
        "Click where you want to shoot. Beat the goalkeeper!";

    arena.style.background =
        "linear-gradient(#15803d,#166534)";

    arena.innerHTML = `
        <div class="goal"></div>
        <div class="player" style="bottom:35px;left:50%;transform:translateX(-50%)">⚽</div>
        <div id="keeper" style="position:absolute;top:100px;left:50%;font-size:70px;transform:translateX(-50%)">🧤</div>
        <div id="message"></div>
    `;

    arena.onclick = e => {

        const rect = arena.getBoundingClientRect();

        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;

        const keeper = document.getElementById("keeper");

        let keeperX =
            100 +
            Math.random() *
            (rect.width - 200);

        keeper.style.left = keeperX + "px";

        let distance =
            Math.abs(x - keeperX);

        let chance =
            difficulty === 1 ? 120 :
            difficulty === 2 ? 100 :
            difficulty === 3 ? 80 :
            difficulty === 4 ? 60 : 45;

        if(distance > chance) {

            score += 100 * difficulty;
            streak++;

            document.getElementById("message").textContent =
                "⚽ GOOOOAL!";

        } else {

            streak = 0;

            document.getElementById("message").textContent =
                "🧤 SAVED!";

        }

        updateStats();

        setTimeout(() => {
            document.getElementById("message").textContent = "";
        },700);

    };

}


/* ---------------- BASKETBALL ---------------- */

function basketball() {

    document.getElementById("instructions").textContent =
        "Click the ball to shoot. Get the timing right!";

    arena.style.background =
        "linear-gradient(#92400e,#78350f)";

    arena.innerHTML = `
        <div class="basket">🏀</div>
        <div class="hole"></div>
        <div id="ball" class="ball" style="left:50%;bottom:50px">🏀</div>
        <div id="message"></div>
    `;

    const ball = document.getElementById("ball");

    ball.onclick = () => {

        let accuracy =
            Math.random() * 100;

        let required =
            30 + difficulty * 10;

        if(accuracy < required) {

            score += 150 * difficulty;
            streak++;

            document.getElementById("message").textContent =
                "🏀 SWISH!";

        } else {

            streak = 0;

            document.getElementById("message").textContent =
                "BRICK 💥";

        }

        updateStats();

        ball.style.bottom =
            Math.random()*300 + 100 + "px";

        setTimeout(() => {
            document.getElementById("message").textContent = "";
        },700);

    };

}


/* ---------------- FOOTBALL ---------------- */

function football() {

    document.getElementById("instructions").textContent =
        "Press SPACE when the power bar is in the green zone.";

    arena.style.background =
        "linear-gradient(#16a34a,#14532d)";

    arena.innerHTML = `
        <div style="position:absolute;top:30px;left:50%;transform:translateX(-50%);font-size:100px">🏈</div>
        <div id="football" style="position:absolute;bottom:80px;left:50%;font-size:65px;transform:translateX(-50%)">🏈</div>
        <div id="powerBar"><div id="power"></div></div>
        <div id="message"></div>
    `;

    power = 0;
    powerDirection = 1;

    clearInterval(gameTimer);

    gameTimer = setInterval(() => {

        power += powerDirection * (2 + difficulty);

        if(power >= 100) powerDirection = -1;
        if(power <= 0) powerDirection = 1;

        document.getElementById("power").style.width =
            power + "%";

    },30);

    document.onkeydown = e => {

        if(e.code !== "Space") return;

        let perfect =
            Math.abs(power - 50);

        if(perfect < 12) {

            score += 200 * difficulty;
            streak++;

            document.getElementById("message").textContent =
                "🏈 PERFECT KICK!";

        } else {

            streak = 0;

            document.getElementById("message").textContent =
                "MISSED!";

        }

        updateStats();

    };

}


/* ---------------- HOCKEY ---------------- */

function hockey() {

    document.getElementById("instructions").textContent =
        "Click the target to shoot the puck!";

    arena.style.background =
        "linear-gradient(#bae6fd,#e0f2fe)";

    arena.innerHTML = `
        <div id="target" class="target"></div>
        <div style="position:absolute;bottom:20px;left:50%;font-size:60px;transform:translateX(-50%)">🏒</div>
        <div id="message"></div>
    `;

    spawnTarget();

}


function spawnTarget() {

    let target = document.getElementById("target");

    let x =
        Math.random() *
        (arena.clientWidth - 100);

    let y =
        Math.random() *
        300 + 50;

    target.style.left = x + "px";
    target.style.top = y + "px";

    target.onclick = e => {

        e.stopPropagation();

        score += 125 * difficulty;
        streak++;

        document.getElementById("message").textContent =
            "🏒 SNIPER!";

        updateStats();

        setTimeout(() => {
            document.getElementById("message").textContent = "";
            spawnTarget();
        },500);

    };

}


/* ---------------- BASEBALL ---------------- */

function baseball() {

    document.getElementById("instructions").textContent =
        "Press SPACE when the ball reaches the hitting zone!";

    arena.style.background =
        "linear-gradient(90deg,#15803d,#166534)";

    arena.innerHTML = `
        <div id="pitcher" style="position:absolute;left:20px;top:45%;font-size:60px">⚾</div>
        <div id="pitch" class="ball" style="left:50px;top:47%">⚾</div>
        <div style="position:absolute;right:100px;top:42%;font-size:70px">🧑‍⚾</div>
        <div id="message"></div>
    `;

    let ball = document.getElementById("pitch");

    let x = 50;

    clearInterval(gameTimer);

    gameTimer = setInterval(() => {

        x += 2 + difficulty * 2;

        ball.style.left = x + "px";

        if(x > arena.clientWidth) {

            x = 50;

            streak = 0;

            updateStats();

        }

    },20);

    document.onkeydown = e => {

        if(e.code !== "Space") return;

        let ballX = parseInt(ball.style.left);

        let ideal = arena.clientWidth - 220;

        let difference = Math.abs(ballX - ideal);

        if(difference < 70) {

            score += 175 * difficulty;
            streak++;

            document.getElementById("message").textContent =
                difference < 25 ?
                "💥 HOME RUN!" :
                "⚾ HIT!";

        } else {

            streak = 0;

            document.getElementById("message").textContent =
                "STRIKE!";

        }

        x = 50;

        updateStats();

    };

}


/* ---------------- TENNIS ---------------- */

function tennis() {

    document.getElementById("instructions").textContent =
        "Click the ball when it enters the target zone.";

    arena.style.background =
        "linear-gradient(90deg,#15803d,#22c55e)";

    arena.innerHTML = `
        <div style="position:absolute;left:50%;top:0;height:100%;border-left:3px dashed white"></div>
        <div id="tennisTarget" class="target" style="right:70px;top:200px"></div>
        <div id="tennisBall" class="ball" style="left:70px;top:220px">🎾</div>
        <div id="message"></div>
    `;

    let ball = document.getElementById("tennisBall");
    let x = 70;

    clearInterval(gameTimer);

    gameTimer = setInterval(() => {

        x += 2 + difficulty * 2;

        ball.style.left = x + "px";

        if(x > arena.clientWidth - 50) {

            x = 70;
            streak = 0;

            updateStats();

        }

    },25);

    ball.onclick = () => {

        if(x > arena.clientWidth - 180) {

            score += 140 * difficulty;
            streak++;

            document.getElementById("message").textContent =
                "🎾 ACE!";

        } else {

            streak = 0;

            document.getElementById("message").textContent =
                "OUT!";

        }

        updateStats();

        x = 70;

    };

}


/* ---------------- RACING ---------------- */

function racing() {

    document.getElementById("instructions").textContent =
        "Use ← → or A/D to dodge the cars!";

    arena.style.background =
        "linear-gradient(90deg,#1f2937,#111827)";

    arena.innerHTML = `
        <div id="racePlayer"
             style="position:absolute;bottom:40px;left:50%;font-size:55px">
             🏎️
        </div>
        <div id="obstacle"
             style="position:absolute;top:-80px;left:30%;font-size:55px">
             🚗
        </div>
        <div id="message"></div>
    `;

    let player =
        document.getElementById("racePlayer");

    let obstacle =
        document.getElementById("obstacle");

    let playerX = arena.clientWidth / 2;
    let obstacleY = -80;

    function move(e) {

        if(e.key === "ArrowLeft" || e.key.toLowerCase() === "a")
            playerX -= 30;

        if(e.key === "ArrowRight" || e.key.toLowerCase() === "d")
            playerX += 30;

        playerX =
            Math.max(20,
            Math.min(arena.clientWidth - 70,playerX));

        player.style.left = playerX + "px";

    }

    document.onkeydown = move;

    function loop() {

        obstacleY += 3 + difficulty * 2;

        obstacle.style.top =
            obstacleY + "px";

        let obstacleX =
            parseInt(obstacle.style.left);

        if(obstacleY > arena.clientHeight) {

            obstacleY = -80;

            obstacle.style.left =
                Math.random()*80 + 10 + "%";

            score += 50 * difficulty;
            streak++;

            updateStats();

        }

        animation =
            requestAnimationFrame(loop);

    }

    loop();

}


/* ---------------- REACTION ---------------- */

function reaction() {

    document.getElementById("instructions").textContent =
        "Wait for GREEN... then click as fast as possible!";

    arena.style.background =
        "#991b1b";

    arena.innerHTML =
        `<div id="reactionBox"
              style="position:absolute;inset:0;
              display:grid;place-items:center;
              font-size:60px;font-weight:bold;
              cursor:pointer">
              WAIT...
         </div>`;

    let box =
        document.getElementById("reactionBox");

    let delay =
        1500 + Math.random()*3000;

    clearTimeout(gameTimer);

    gameTimer = setTimeout(() => {

        arena.style.background =
            "#166534";

        box.textContent =
            "CLICK! ⚡";

        box.dataset.ready = "yes";

        box.startTime = performance.now();

    },delay);

    box.onclick = () => {

        if(box.dataset.ready !== "yes") {

            box.textContent =
                "TOO EARLY!";

            streak = 0;

        } else {

            let reactionTime =
                performance.now() - box.startTime;

            let points =
                Math.max(
                    50,
                    Math.round(1000 - reactionTime)
                );

            points *= difficulty;

            score += points;
            streak++;

            box.innerHTML =
                `${Math.round(reactionTime)}ms<br>+${points}`;

        }

        updateStats();

        setTimeout(reaction,1000);

    };

}

</script>

</body>
</html>
