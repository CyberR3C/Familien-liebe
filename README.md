
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mama Anne ❤️</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ffb6d5, #ffe5ef, #ffc4dc);
    color: #71334e;
    text-align: center;
    min-height: 100vh;
}

header {
    padding: 25px 10px;
}

h1 {
    font-size: 38px;
    color: #d63384;
    text-shadow: 2px 2px white;
}

.container {
    max-width: 650px;
    margin: auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 25px;
    margin: 20px 0;
    border-radius: 25px;
    box-shadow: 0 8px 25px #c76b9160;
}

.mama {
    font-size: 100px;
}

h2 {
    color: #d63384;
}

.love-bar {
    background: #eee;
    height: 28px;
    border-radius: 20px;
    overflow: hidden;
    margin: 20px 0;
}

#loveFill {
    background: linear-gradient(90deg, #ff4d94, #ff9ac2);
    height: 100%;
    width: 0%;
    transition: width 0.6s;
}

#loveText {
    font-size: 32px;
    font-weight: bold;
    color: #e83e8c;
}

.gifts {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
}

.gift {
    background: #fff0f6;
    border: 2px solid #ffb6d5;
    border-radius: 18px;
    padding: 18px 8px;
    cursor: pointer;
    font-size: 20px;
    transition: 0.2s;
}

.gift:hover {
    transform: scale(1.05);
    background: #ffd6e7;
}

.gift span {
    display: block;
    font-size: 45px;
    margin-bottom: 8px;
}

#message {
    font-size: 19px;
    min-height: 55px;
    color: #d63384;
    font-weight: bold;
}

button {
    font-family: inherit;
}

#surprise {
    display: none;
    background: #fff0f6;
    border: 3px dashed #ff4d94;
    border-radius: 25px;
    padding: 25px;
    margin-top: 20px;
    animation: pop 0.7s;
}

@keyframes pop {
    from {
        transform: scale(0);
    }
    to {
        transform: scale(1);
    }
}

.heart {
    position: fixed;
    pointer-events: none;
    animation: fly 2s forwards;
    font-size: 30px;
}

@keyframes fly {
    to {
        transform: translateY(-350px) rotate(360deg);
        opacity: 0;
    }
}

footer {
    padding: 25px;
    color: #a64d73;
}
</style>
</head>

<body>

<header>
    <h1>❤️ Mama Anne Simulator ❤️</h1>
    <p>Ein Spiel voller Liebe von Raphi für Mama!</p>
</header>

<div class="container">

    <div class="card">
        <div class="mama">👩🏻</div>
        <h2>Mama Anne</h2>
        <p>„Hallo Raphi! Was hast du mir heute mitgebracht?“</p>

        <div id="loveText">0 % Liebe</div>

        <div class="love-bar">
            <div id="loveFill"></div>
        </div>

        <p id="loveStatus">Mama Anne wartet auf eine Überraschung! 💗</p>
    </div>

    <div class="card">
        <h2>🎁 Geschenke für Mama</h2>
        <p>Wähle ein Geschenk für Mama Anne:</p>

        <div class="gifts">

            <button class="gift" onclick="giveGift(10, 'Blumen')">
                <span>💐</span>
                Blumen
                <small>+10 % Liebe</small>
            </button>

            <button class="gift" onclick="giveGift(15, 'Pralinen')">
                <span>🍫</span>
                Pralinen
                <small>+15 % Liebe</small>
            </button>

            <button class="gift" onclick="giveGift(20, 'Geschenk')">
                <span>🎁</span>
                Geschenk
                <small>+20 % Liebe</small>
            </button>

            <button class="gift" onclick="giveGift(25, 'Liebesbrief')">
                <span>💌</span>
                Liebesbrief
                <small>+25 % Liebe</small>
            </button>

            <button class="gift" onclick="giveGift(10, 'Kuschelherz')">
                <span>🧸</span>
                Kuscheltier
                <small>+10 % Liebe</small>
            </button>

            <button class="gift" onclick="giveGift(30, 'Umarmung')">
                <span>🤗</span>
                Umarmung
                <small>+30 % Liebe</small>
            </button>

        </div>
    </div>

    <div class="card">
        <h2>💬 Mama sagt:</h2>
        <div id="message">
            „Ich freue mich, dass du da bist, Raphi!“ ❤️
        </div>
    </div>

    <div id="surprise">
        <h1>🎉 100 % LIEBE! 🎉</h1>
        <div style="font-size:70px">👩🏻 ❤️ 👦🏻</div>
        <h2>Raphi, du bist der beste Sohn!</h2>
        <p>
            „Danke für all deine Geschenke und deine Liebe.
            Ich hab dich ganz doll lieb!“
        </p>
        <h1>❤️❤️❤️</h1>
    </div>

</div>

<footer>
    Mit ganz viel Liebe programmiert für Mama Anne ❤️
    <br>
    Von Raphi
</footer>

<script>

let love = 0;

const messages = {
    Blumen: "„Ohhh, wunderschöne Blumen! Danke, Raphi!“ 💐",
    Pralinen: "„Mmmh! Meine Lieblingspralinen! 🍫“",
    Geschenk: "„Ein Geschenk! Wie lieb von dir!“ 🎁",
    Liebesbrief: "„Das ist ja ein wunderschöner Brief!“ 💌",
    Kuscheltier: "„Wie süß! Das bekommt einen Ehrenplatz!“ 🧸",
    Umarmung: "„Eine ganz feste Umarmung zurück!“ 🤗"
};

function giveGift(points, gift) {

    if (love >= 100) {
        return;
    }

    love = Math.min(100, love + points);

    document.getElementById("loveFill").style.width =
        love + "%";

    document.getElementById("loveText").innerText =
        love + "% Liebe";

    document.getElementById("message").innerText =
        messages[gift];

    document.getElementById("loveStatus").innerText =
        "Mama Anne freut sich riesig! ❤️";

    createHearts();

    if (love >= 100) {
        document.getElementById("surprise").style.display =
            "block";

        document.getElementById("loveStatus").innerText =
            "Mama Anne ist überglücklich! 🎉";

        document.getElementById("message").innerText =
            "„Ich hab dich unendlich lieb, Raphi!“ ❤️";
    }
}

function createHearts() {

    for (let i = 0; i < 12; i++) {

        const heart = document.createElement("div");

        heart.className = "heart";
        heart.innerText = ["❤️", "💗", "💕", "💖"][
            Math.floor(Math.random() * 4)
        ];

        heart.style.left = Math.random() * 100 + "vw";
        heart.style.bottom = "0";

        document.body.appendChild(heart);

        setTimeout(() => heart.remove(), 2000);
    }
}

</script>

</body>
</html>
