
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CYBER COMMAND</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #050912;
    color: #00f7ff;
    font-family: Consolas, monospace;
    overflow-x: hidden;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    background:
      linear-gradient(rgba(0,247,255,.035) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,247,255,.035) 1px, transparent 1px);
    background-size: 35px 35px;
    pointer-events: none;
    z-index: -1;
}

header {
    padding: 25px;
    text-align: center;
    border-bottom: 1px solid #00f7ff55;
    box-shadow: 0 0 20px #00f7ff22;
}

h1 {
    font-size: 38px;
    letter-spacing: 8px;
    text-shadow: 0 0 20px #00f7ff;
}

header p {
    color: #718b9c;
    margin-top: 10px;
}

nav {
    display: flex;
    justify-content: center;
    gap: 20px;
    padding: 20px;
    flex-wrap: wrap;
}

nav a {
    color: #00f7ff;
    text-decoration: none;
    transition: .3s;
}

nav a:hover {
    color: white;
    text-shadow: 0 0 15px #00f7ff;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 20px;
}

.status {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
    gap: 20px;
    margin-bottom: 25px;
}

.card {
    background: #0a1422;
    border: 1px solid #00f7ff55;
    padding: 22px;
    border-radius: 12px;
    box-shadow: 0 0 15px #00f7ff12;
    transition: .3s;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 0 25px #00f7ff44;
}

.card h3 {
    color: #8ba9bd;
    font-size: 14px;
    margin-bottom: 15px;
}

.value {
    font-size: 27px;
    color: #00ff9d;
}

.section {
    margin-top: 25px;
}

.section h2 {
    margin-bottom: 15px;
    font-size: 20px;
}

.terminal {
    background: #02070c;
    border: 1px solid #00ff9d77;
    border-radius: 12px;
    padding: 20px;
    height: 300px;
    overflow-y: auto;
    box-shadow: 0 0 20px #00ff9d12;
}

#output {
    color: #00ff9d;
    line-height: 1.8;
    white-space: pre-wrap;
}

.terminal-input {
    display: flex;
    margin-top: 15px;
    gap: 10px;
}

input {
    background: #08121c;
    border: 1px solid #00f7ff66;
    padding: 13px;
    color: #00f7ff;
    flex: 1;
    outline: none;
    border-radius: 5px;
}

button {
    background: #00d9e8;
    border: none;
    padding: 12px 20px;
    cursor: pointer;
    color: #001014;
    font-weight: bold;
    border-radius: 5px;
    transition: .2s;
}

button:hover {
    background: white;
    box-shadow: 0 0 15px #00f7ff;
}

.progress {
    height: 8px;
    background: #152638;
    margin-top: 12px;
    border-radius: 10px;
    overflow: hidden;
}

.progress div {
    height: 100%;
    background: #00ff9d;
    box-shadow: 0 0 10px #00ff9d;
}

footer {
    text-align: center;
    color: #526a7c;
    padding: 35px;
}

.green {
    color: #00ff9d;
}

</style>
</head>

<body>

<header>
    <h1>CYBER COMMAND</h1>
    <p>ADVANCED DIGITAL CONTROL CENTER</p>
</header>

<nav>
    <a href="#dashboard">DASHBOARD</a>
    <a href="#terminal">TERMINAL</a>
    <a href="#tools">TOOLS</a>
</nav>

<div class="container">

<section id="dashboard">

    <h2>◈ SYSTEM OVERVIEW</h2>

    <div class="status">

        <div class="card">
            <h3>SYSTEM STATUS</h3>
            <div class="value">ONLINE</div>
        </div>

        <div class="card">
            <h3>LOKALE UHRZEIT</h3>
            <div class="value" id="clock">00:00:00</div>
        </div>

        <div class="card">
            <h3>DATUM</h3>
            <div class="value" id="date">--.--.----</div>
        </div>

        <div class="card">
            <h3>ZUFALLS-ID</h3>
            <div class="value" id="random">000000</div>
        </div>

    </div>

</section>

<section class="section">
    <h2>◈ SYSTEM AUSLASTUNG</h2>

    <div class="card">
        <h3>CPU SIMULATION</h3>
        <div class="progress"><div id="cpu"></div></div>
        <p id="cpuText">0%</p>

        <br>

        <h3>MEMORY SIMULATION</h3>
        <div class="progress"><div id="ram"></div></div>
        <p id="ramText">0%</p>
    </div>
</section>

<section class="section" id="terminal">
    <h2>◈ COMMAND TERMINAL</h2>

    <div class="terminal">
        <div id="output">CYBER COMMAND TERMINAL v1.0
System erfolgreich gestartet.
Gib "help" ein, um Befehle anzuzeigen.

</div>

        <div class="terminal-input">
            <input id="command"
                   placeholder="Befehl eingeben..."
                   autocomplete="off">
            <button onclick="executeCommand()">SEND</button>
        </div>
    </div>
</section>

<section class="section" id="tools">
    <h2>◈ TOOLS</h2>

    <div class="status">

        <div class="card">
            <h3>PASSWORT GENERATOR</h3>
            <p id="password">********</p>
            <br>
            <button onclick="generatePassword()">GENERIEREN</button>
        </div>

        <div class="card">
            <h3>RANDOM NUMBER</h3>
            <div class="value" id="number">---</div>
            <br>
            <button onclick="randomNumber()">GENERIEREN</button>
        </div>

        <div class="card">
            <h3>SECRET MESSAGE</h3>
            <p id="secret">???</p>
            <br>
            <button onclick="secretMessage()">ENTDECKEN</button>
        </div>

    </div>
</section>

</div>

<footer>
    CYBER COMMAND © 2026 | ALL SYSTEMS OPERATIONAL
</footer>

<script>

// UHR
function updateClock() {
    const now = new Date();

    document.getElementById("clock").textContent =
        now.toLocaleTimeString("de-DE");

    document.getElementById("date").textContent =
        now.toLocaleDateString("de-DE");
}

setInterval(updateClock, 1000);
updateClock();

// RANDOM ID
document.getElementById("random").textContent =
    Math.floor(100000 + Math.random() * 900000);

// SYSTEM SIMULATION
function updateSystem() {
    const cpu = Math.floor(Math.random() * 80 + 10);
    const ram = Math.floor(Math.random() * 70 + 20);

    document.getElementById("cpu").style.width = cpu + "%";
    document.getElementById("ram").style.width = ram + "%";

    document.getElementById("cpuText").textContent = cpu + "%";
    document.getElementById("ramText").textContent = ram + "%";
}

setInterval(updateSystem, 2000);
updateSystem();

// TERMINAL
function print(text) {
    const output = document.getElementById("output");
    output.textContent += "\n> " + text;
    output.parentElement.scrollTop =
        output.parentElement.scrollHeight;
}

function executeCommand() {
    const input = document.getElementById("command");
    const cmd = input.value.trim().toLowerCase();

    if (!cmd) return;

    print(cmd);

    switch(cmd) {

        case "help":
            print("Verfügbare Befehle:");
            print("help - Befehlsliste");
            print("time - Uhrzeit");
            print("date - Datum");
            print("clear - Terminal leeren");
            print("hello - Begrüßung");
            print("matrix - Matrix-Modus");
            print("whoami - Benutzer anzeigen");
            print("secret - Geheimnis entdecken");
            break;

        case "time":
            print(new Date().toLocaleTimeString("de-DE"));
            break;

        case "date":
            print(new Date().toLocaleDateString("de-DE"));
            break;

        case "hello":
            print("Willkommen im CYBER COMMAND!");
            break;

        case "whoami":
            print("USER: COMMANDER");
            print("ACCESS: LOCAL DEMO");
            break;

        case "secret":
            print("Du hast das geheime Terminal gefunden!");
            break;

        case "matrix":
            document.body.style.color = "#00ff00";
            print("MATRIX MODE ACTIVATED");
            break;

        case "clear":
            document.getElementById("output").textContent = "";
            break;

        default:
            print("Unbekannter Befehl. Schreibe help.");
    }

    input.value = "";
}

document.getElementById("command").addEventListener("keydown", e => {
    if (e.key === "Enter") executeCommand();
});

// PASSWORT GENERATOR
function generatePassword() {
    const chars =
    "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%";

    let password = "";

    for(let i = 0; i < 16; i++) {
        password += chars[Math.floor(Math.random()*chars.length)];
    }

    document.getElementById("password").textContent = password;
}

// RANDOM NUMBER
function randomNumber() {
    document.getElementById("number").textContent =
        Math.floor(Math.random() * 100000);
}

// SECRET MESSAGE
function secretMessage() {
    document.getElementById("secret").textContent =
        "ACCESS GRANTED. Willkommen, Commander!";
}

</script>

</body>
</html>
