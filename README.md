# Aviator-pridiction
Free prediction
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Aviator - Virtual Coins</title>

<style>
*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

body{
    font-family:Arial,Helvetica,sans-serif;
    background:#080b12;
    color:#fff;
    min-height:100vh;
}

.header{
    min-height:65px;
    background:#101521;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:15px;
    padding:10px 20px;
    border-bottom:1px solid #222938;
}

.logo{
    font-size:24px;
    font-weight:900;
}

.logo span{
    color:#ff3d71;
}

.account-area{
    display:flex;
    align-items:center;
    gap:10px;
}

.balance{
    background:#191f2d;
    padding:11px 16px;
    border-radius:10px;
    white-space:nowrap;
}

.deposit{
    background:#229ED9;
    color:#fff;
    border:0;
    padding:11px 16px;
    border-radius:10px;
    font-weight:bold;
    cursor:pointer;
}

.container{
    max-width:1250px;
    margin:auto;
    padding:15px;
}

.game-area{
    display:grid;
    grid-template-columns:1fr 300px;
    gap:15px;
}

.game{
    min-height:560px;
    background:
        radial-gradient(circle at 50% 45%,
        #202c44 0%,
        #0c111c 58%,
        #070a10 100%);
    border-radius:15px;
    position:relative;
    overflow:hidden;
    border:1px solid #242c3b;
}

.stars{
    position:absolute;
    inset:0;
    opacity:.35;
    background-image:
        radial-gradient(#fff 1px,transparent 1px),
        radial-gradient(#fff 1px,transparent 1px);
    background-size:70px 70px,110px 110px;
    background-position:10px 20px,50px 70px;
    animation:starsMove 12s linear infinite;
}

@keyframes starsMove{
    from{background-position:10px 20px,50px 70px}
    to{background-position:-70px 100px,-110px 180px}
}

.top-status{
    position:absolute;
    top:15px;
    left:15px;
    right:15px;
    display:flex;
    justify-content:space-between;
    z-index:8;
}

.badge{
    background:rgba(10,14,23,.8);
    border:1px solid #30394b;
    padding:8px 12px;
    border-radius:20px;
    font-size:12px;
    color:#aeb7c6;
}

.multiplier{
    position:absolute;
    top:30%;
    width:100%;
    text-align:center;
    font-size:70px;
    font-weight:900;
    color:#fff;
    text-shadow:0 0 30px rgba(255,255,255,.25);
    z-index:3;
    transition:transform .15s;
}

.multiplier.pulse{
    transform:scale(1.05);
}

.crashed{
    color:#ff3d5f;
    text-shadow:0 0 30px rgba(255,61,95,.5);
}

.countdown{
    position:absolute;
    inset:0;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:75px;
    font-weight:900;
    z-index:20;
    background:rgba(0,0,0,.2);
    opacity:0;
    pointer-events:none;
}

.countdown.show{
    opacity:1;
}

.plane{
    position:absolute;
    left:10%;
    bottom:15%;
    font-size:58px;
    z-index:5;
    filter:drop-shadow(0 0 14px #ff3d71);
    transition:left .05s linear,bottom .05s linear;
}

.plane.shake{
    animation:planeShake .12s infinite;
}

@keyframes planeShake{
    0%{transform:translate(0,0) rotate(-2deg)}
    50%{transform:translate(2px,-2px) rotate(2deg)}
    100%{transform:translate(-2px,2px) rotate(-1deg)}
}

.trail{
    position:absolute;
    height:4px;
    background:#ff3d71;
    left:5%;
    bottom:14%;
    width:10%;
    box-shadow:0 0 15px #ff3d71;
    z-index:2;
}

.crash-effect{
    position:absolute;
    left:50%;
    top:48%;
    transform:translate(-50%,-50%) scale(.2);
    font-size:80px;
    opacity:0;
    z-index:15;
    pointer-events:none;
}

.crash-effect.show{
    animation:crashPop .8s ease-out;
}

@keyframes crashPop{
    0%{opacity:0;transform:translate(-50%,-50%) scale(.2)}
    30%{opacity:1;transform:translate(-50%,-50%) scale(1.3)}
    100%{opacity:0;transform:translate(-50%,-50%) scale(1.8)}
}

.controls{
    position:absolute;
    bottom:20px;
    left:20px;
    right:20px;
    background:#111725;
    padding:15px;
    border-radius:12px;
    display:flex;
    gap:10px;
    align-items:center;
    z-index:10;
    border:1px solid #242c3b;
}

input,select{
    background:#080c14;
    border:1px solid #30394b;
    color:#fff;
    padding:13px;
    border-radius:8px;
    font-size:16px;
}

input{
    width:130px;
}

button{
    border:0;
    border-radius:8px;
    padding:13px 20px;
    font-weight:bold;
    cursor:pointer;
    font-size:15px;
}

.bet{
    background:#25d366;
    color:#061008;
}

.cashout{
    background:#ffb52e;
    color:#1b1200;
}

.auto{
    background:#6c63ff;
    color:#fff;
}

.auto.active{
    background:#ff3d71;
}

button:disabled{
    opacity:.4;
    cursor:not-allowed;
}

.side{
    display:flex;
    flex-direction:column;
    gap:15px;
}

.panel{
    background:#101521;
    border:1px solid #242c3b;
    border-radius:15px;
    padding:18px;
}

.panel h3{
    margin-bottom:15px;
    font-size:17px;
}

.prediction{
    background:#171e2c;
    border-radius:10px;
    padding:18px;
    text-align:center;
}

.prediction .value{
    font-size:28px;
    font-weight:bold;
    color:#45e0ff;
    margin:8px 0;
}

.note{
    color:#929baa;
    font-size:11px;
    line-height:1.4;
}

.history{
    display:flex;
    flex-wrap:wrap;
    gap:7px;
}

.history span{
    background:#1b2230;
    padding:7px 10px;
    border-radius:7px;
    font-size:13px;
}

.history span.low{
    color:#ff4d6d;
}

.history span.high{
    color:#25d366;
}

.status{
    text-align:center;
    color:#aab2c0;
    margin-top:10px;
}

.profit{
    margin-top:8px;
    color:#25d366;
    font-weight:bold;
    text-align:center;
}

.loss{
    color:#ff4d6d!important;
}

.players{
    max-height:210px;
    overflow:auto;
}

.player{
    display:flex;
    justify-content:space-between;
    padding:9px 0;
    border-bottom:1px solid #202838;
    font-size:13px;
}

.player:last-child{
    border-bottom:0;
}

.player-name{
    color:#b8c0cd;
}

.player-bet{
    color:#fff;
}

.cashout-text{
    color:#25d366;
}

.bet-log{
    max-height:150px;
    overflow:auto;
}

.log-item{
    display:flex;
    justify-content:space-between;
    padding:7px 0;
    border-bottom:1px solid #202838;
    font-size:12px;
}

.virtual-label{
    text-align:center;
    color:#7f8999;
    font-size:10px;
    margin-top:8px;
}

@media(max-width:800px){

    .header{
        flex-wrap:wrap;
    }

    .account-area{
        width:100%;
        justify-content:flex-end;
    }

    .game-area{
        grid-template-columns:1fr;
    }

    .game{
        min-height:540px;
    }

    .multiplier{
        font-size:50px;
    }

    .controls{
        flex-wrap:wrap;
    }

    input,select{
        width:100%;
    }

    button{
        flex:1;
        min-width:100px;
    }
}
</style>
</head>

<body>

<header class="header">

    <div class="logo">
        ✈ <span>AVIATOR</span>
    </div>

    <div class="account-area">

        <div class="balance">
            Coins: <b id="balance">100</b>
        </div>

        <button class="deposit" id="depositBtn">
            DEPOSIT
        </button>

    </div>

</header>

<div class="container">

<div class="game-area">

<div class="game">

    <div class="stars"></div>

    <div class="top-status">
        <div class="badge" id="roundNumber">
            Round #1
        </div>

        <div class="badge">
            Virtual Coins
        </div>
    </div>

    <div id="countdown" class="countdown"></div>

    <div id="multiplier" class="multiplier">
        1.00x
    </div>

    <div id="trail" class="trail"></div>

    <div id="plane" class="plane">
        ✈️
    </div>

    <div id="crashEffect" class="crash-effect">
        💥
    </div>

    <div class="controls">

        <input
            id="betAmount"
            type="number"
            min="40"
            step="1"
            value="40"
            placeholder="Min 40"
        >

        <button id="betBtn" class="bet">
            BET
        </button>

        <button id="cashoutBtn"
                class="cashout"
                disabled>
            CASH OUT
        </button>

        <button id="autoBtn"
                class="auto">
            AUTO
        </button>

    </div>

</div>

<div class="side">

    <div class="panel">

        <h3>🔮 Next Round Estimate</h3>

        <div class="prediction">

            <div>Estimated range</div>

            <div id="prediction" class="value">
                1.60x – 2.00x
            </div>

            <div class="note">
                Random virtual-game estimate.
                It does not predict the actual result.
            </div>

        </div>

    </div>

    <div class="panel">

        <h3>👥 Simulated Players</h3>

        <div id="players" class="players"></div>

        <div class="virtual-label">
            Simulated activity
        </div>

    </div>

    <div class="panel">

        <h3>📊 Recent Multipliers</h3>

        <div id="history" class="history"></div>

    </div>

    <div class="panel">

        <h3>💰 Bet History</h3>

        <div id="betLog" class="bet-log">
            <div class="note">
                No bets yet.
            </div>
        </div>

    </div>

    <div class="panel">

        <h3>📌 Round Status</h3>

        <div id="status" class="status">
            Ready for next round.
        </div>

        <div id="profit" class="profit"></div>

    </div>

</div>

</div>
</div>

<script>

/* =========================
   VARIABLES
========================= */

let balance = 100;

let multiplier = 1;

let crashPoint = 2;

let gameRunning = false;

let playerBet = 0;

let cashedOut = false;

let startTime = 0;

let animationFrame = null;

let roundNumber = 1;

let autoBet = false;

let autoTimer = null;


/* =========================
   ELEMENTS
========================= */

const balanceEl =
document.getElementById("balance");

const multiplierEl =
document.getElementById("multiplier");

const predictionEl =
document.getElementById("prediction");

const planeEl =
document.getElementById("plane");

const trailEl =
document.getElementById("trail");

const statusEl =
document.getElementById("status");

const profitEl =
document.getElementById("profit");

const betBtn =
document.getElementById("betBtn");

const cashoutBtn =
document.getElementById("cashoutBtn");

const betAmountEl =
document.getElementById("betAmount");

const historyEl =
document.getElementById("history");

const playersEl =
document.getElementById("players");

const betLogEl =
document.getElementById("betLog");

const countdownEl =
document.getElementById("countdown");

const crashEffect =
document.getElementById("crashEffect");

const roundNumberEl =
document.getElementById("roundNumber");

const autoBtn =
document.getElementById("autoBtn");

const depositBtn =
document.getElementById("depositBtn");


/* =========================
   SOUND
========================= */

let audioCtx = null;

function getAudio(){

    if(!audioCtx){

        audioCtx =
            new (
                window.AudioContext ||
                window.webkitAudioContext
            )();

    }

    return audioCtx;
}

function beep(
    frequency,
    duration,
    type="sine"
){

    try{

        const ctx = getAudio();

        const osc =
            ctx.createOscillator();

        const gain =
            ctx.createGain();

        osc.type = type;

        osc.frequency.value =
            frequency;

        gain.gain.setValueAtTime(
            .06,
            ctx.currentTime
        );

        gain.gain.exponentialRampToValueAtTime(
            .001,
            ctx.currentTime + duration
        );

        osc.connect(gain);

        gain.connect(ctx.destination);

        osc.start();

        osc.stop(
            ctx.currentTime + duration
        );

    }catch(e){}

}


/* =========================
   DEPOSIT
========================= */

depositBtn.addEventListener(
    "click",
    function(){

        window.open(
            "https://t.me/DELHIFOODHELP",
            "_blank"
        );

    }
);


/* =========================
   BALANCE
========================= */

function updateBalance(){

    balanceEl.textContent =
        Math.floor(balance);

}


/* =========================
   CRASH POINT
========================= */

function generateCrashPoint(){

    const r =
        Math.random();

    let point;

    if(r < .55){

        point =
            1.05 +
            Math.random() * 1.20;

    }

    else if(r < .85){

        point =
            2.25 +
            Math.random() * 3;

    }

    else if(r < .97){

        point =
            5.25 +
            Math.random() * 8;

    }

    else{

        point =
            13 +
            Math.random() * 20;

    }

    return Number(
        point.toFixed(2)
    );
}


/* =========================
   PREDICTION
========================= */

function generatePrediction(){

    const low =
        1.30 +
        Math.random() * .9;

    const high =
        low +
        .4 +
        Math.random() * 1.8;

    predictionEl.textContent =
        low.toFixed(2) +
        "x – " +
        high.toFixed(2) +
        "x";

}


/* =========================
   HISTORY
========================= */

function addHistory(value){

    const item =
        document.createElement("span");

    item.textContent =
        value.toFixed(2) + "x";

    if(value < 2){

        item.classList.add("low");

    }else{

        item.classList.add("high");

    }

    historyEl.prepend(item);

    while(
        historyEl.children.length > 12
    ){

        historyEl.removeChild(
            historyEl.lastChild
        );

    }

}


/* =========================
   SIMULATED PLAYERS
========================= */

const names = [
    "Rahul",
    "Aman",
    "Vikas",
    "Rohit",
    "SK",
    "Neha",
    "Arjun",
    "Vivek",
    "Piyush",
    "Karan"
];

function generatePlayers(){

    playersEl.innerHTML = "";

    names.slice(0,7).forEach(
        function(name){

            const row =
                document.createElement("div");

            row.className =
                "player";

            const amount =
                Math.floor(
                    40 +
                    Math.random() * 700
                );

            row.innerHTML =
                `
                <span class="player-name">
                    ${name}
                </span>

                <span class="player-bet">
                    ${amount} Coins
                </span>
                `;

            playersEl.appendChild(row);

        }
    );

}


/* =========================
   BET LOG
========================= */

function addBetLog(
    amount,
    result,
    payout
){

    const item =
        document.createElement("div");

    item.className =
        "log-item";

    item.innerHTML =
        `
        <span>
            ${amount} Coins
        </span>

        <span>
            ${result}
        </span>

        <span>
            ${payout}
        </span>
        `;

    betLogEl.prepend(item);

    while(
        betLogEl.children.length > 8
    ){

        betLogEl.removeChild(
            betLogEl.lastChild
        );

    }

}


/* =========================
   COUNTDOWN
========================= */

function countdown(){

    return new Promise(
        function(resolve){

            let n = 3;

            countdownEl.classList.add(
                "show"
            );

            countdownEl.textContent =
                n;

            beep(500,.15);

            const timer =
                setInterval(
                    function(){

                        n--;

                        if(n > 0){

                            countdownEl.textContent =
                                n;

                            beep(650,.15);

                        }else{

                            clearInterval(timer);

                            countdownEl.textContent =
                                "GO!";

                            beep(
                                900,
                                .2
                            );

                            setTimeout(
                                function(){

                                    countdownEl.classList.remove(
                                        "show"
                                    );

                                    resolve();

                                },
                                300
                            );

                        }

                    },
                    700
                );

        }
    );

}


/* =========================
   START ROUND
========================= */

async function startRound(){

    if(gameRunning)
        return;

    await countdown();

    multiplier = 1;

    crashPoint =
        generateCrashPoint();

    gameRunning = true;

    cashedOut = false;

    startTime =
        performance.now();

    multiplierEl.classList.remove(
        "crashed"
    );

    multiplierEl.textContent =
        "1.00x";

    statusEl.textContent =
        "🚀 Flying...";

    profitEl.textContent =
        "";

    profitEl.classList.remove(
        "loss"
    );

    cashoutBtn.disabled =
        playerBet <= 0;

    betBtn.disabled = true;

    betAmountEl.disabled = true;

    generatePrediction();

    generatePlayers();

    planeEl.classList.add(
        "shake"
    );

    animationFrame =
        requestAnimationFrame(
            updateGame
        );

}


/* =========================
   GAME LOOP
========================= */

function updateGame(time){

    if(!gameRunning)
        return;

    const elapsed =
        (time - startTime) / 1000;

    multiplier =
        Math.pow(
            1.055,
            elapsed * 10
        );

    multiplier =
        Number(
            multiplier.toFixed(2)
        );

    if(
        multiplier >= crashPoint
    ){

        multiplier =
            crashPoint;

        multiplierEl.textContent =
            crashPoint.toFixed(2) +
            "x";

        crashGame();

        return;

    }

    multiplierEl.textContent =
        multiplier.toFixed(2) +
        "x";

    multiplierEl.classList.toggle(
        "pulse",
        Math.random() > .7
    );

    const progress =
        Math.min(
            multiplier / 10,
            1
        );

    const x =
        10 +
        progress * 75;

    const y =
        15 +
        progress * 55;

    planeEl.style.left =
        x + "%";

    planeEl.style.bottom =
        y + "%";

    trailEl.style.width =
        (x - 5) + "%";

    animationFrame =
        requestAnimationFrame(
            updateGame
        );

}


/* =========================
   CRASH
========================= */

function crashGame(){

    gameRunning = false;

    cancelAnimationFrame(
        animationFrame
    );

    planeEl.classList.remove(
        "shake"
    );

    multiplierEl.classList.add(
        "crashed"
    );

    statusEl.textContent =
        "💥 CRASHED @ " +
        crashPoint.toFixed(2) +
        "x";

    crashEffect.classList.remove(
        "show"
    );

    void crashEffect.offsetWidth;

    crashEffect.classList.add(
        "show"
    );

    beep(130,.35,"sawtooth");

    addHistory(
        crashPoint
    );

    if(playerBet > 0){

        profitEl.textContent =
            "❌ Bet lost: " +
            playerBet +
            " Coins";

        profitEl.classList.add(
            "loss"
        );

        addBetLog(
            playerBet,
            "CRASH",
            "0"
        );

    }

    playerBet = 0;

    cashoutBtn.disabled = true;

    betBtn.disabled = false;

    betAmountEl.disabled = false;

    roundNumber++;

    roundNumberEl.textContent =
        "Round #" +
        roundNumber;

    setTimeout(
        prepareNextRound,
        2500
    );

}


/* =========================
   NEXT ROUND
========================= */

function prepareNextRound(){

    planeEl.style.left =
        "10%";

    planeEl.style.bottom =
        "15%";

    trailEl.style.width =
        "10%";

    multiplierEl.classList.remove(
        "crashed"
    );

    multiplierEl.textContent =
        "1.00x";

    statusEl.textContent =
        "Place your next virtual bet.";

    profitEl.textContent =
        "";

    profitEl.classList.remove(
        "loss"
    );

    generatePrediction();

    generatePlayers();

    if(autoBet){

        setTimeout(
            autoPlaceBet,
            700
        );

    }

}


/* =========================
   BET
========================= */

async function placeBet(){

    if(gameRunning)
        return;

    const amount =
        Number(
            betAmountEl.value
        );

    if(!Number.isFinite(amount)){

        alert(
            "Enter a valid bet."
        );

        return;

    }

    if(amount < 40){

        alert(
            "Minimum bet is 40 Coins."
        );

        return;

    }

    if(amount > balance){

        alert(
            "Insufficient Coins."
        );

        return;

    }

    balance -= amount;

    playerBet =
        amount;

    updateBalance();

    beep(750,.12);

    startRound();

}


betBtn.addEventListener(
    "click",
    placeBet
);


/* =========================
   CASH OUT
========================= */

cashoutBtn.addEventListener(
    "click",
    function(){

        if(
            !gameRunning ||
            playerBet <= 0 ||
            cashedOut
        ){

            return;

        }

        cashedOut = true;

        const payout =
            playerBet *
            multiplier;

        const profit =
            payout -
            playerBet;

        balance += payout;

        updateBalance();

        profitEl.textContent =
            "✅ Cashed out " +
            payout.toFixed(2) +
            " Coins | Profit " +
            profit.toFixed(2);

        profitEl.classList.remove(
            "loss"
        );

        statusEl.textContent =
            "💰 CASHED OUT @ " +
            multiplier.toFixed(2) +
            "x";

        cashoutBtn.disabled = true;

        addBetLog(
            playerBet,
            multiplier.toFixed(2)+"x",
            payout.toFixed(2)
        );

        beep(1000,.18);

        playerBet = 0;

    }
);


/* =========================
   AUTO BET
========================= */

autoBtn.addEventListener(
    "click",
    function(){

        autoBet =
            !autoBet;

        autoBtn.classList.toggle(
            "active",
            autoBet
        );

        autoBtn.textContent =
            autoBet
            ? "AUTO ON"
            : "AUTO";

        if(autoBet && !gameRunning){

            autoPlaceBet();

        }

    }
);


function autoPlaceBet(){

    if(!autoBet)
        return;

    if(gameRunning)
        return;

    const amount =
        Number(
            betAmountEl.value
        );

    if(
        amount < 40 ||
        amount > balance
    ){

        autoBet = false;

        autoBtn.classList.remove(
            "active"
        );

        autoBtn.textContent =
            "AUTO";

        return;

    }

    placeBet();

}


/* =========================
   INITIAL DATA
========================= */

updateBalance();

generatePrediction();

generatePlayers();


for(
    let i = 0;
    i < 8;
    i++
){

    addHistory(
        generateCrashPoint()
    );

}

</script>

</body>
</html>
