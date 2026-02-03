<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>💖 Свидание Жании</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: linear-gradient(135deg, #fce4ec, #f8bbd0, #ff80ab);
    height: 100vh;
    overflow: hidden;
    font-family: Arial, sans-serif;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
}

/* Падающие сердечки */
.heart {
    position: absolute;
    width: 18px;
    height: 18px;
    background: #ff4081;
    transform: rotate(45deg);
    animation: fall linear infinite;
}
.heart::before,
.heart::after {
    content: "";
    position: absolute;
    width: 18px;
    height: 18px;
    background: #ff4081;
    border-radius: 50%;
}
.heart::before { top: -9px; left: 0; }
.heart::after { left: 9px; top: 0; }

@keyframes fall {
    0% { transform: translateY(-50px) rotate(45deg); opacity: 1; }
    100% { transform: translateY(100vh) rotate(45deg); opacity: 0; }
}

.card {
    background: rgba(255,255,255,0.9);
    padding: 16px;
    border-radius: 20px;
    text-align: center;
    width: 320px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.25);
    margin-top: 20px;
}

img {
    width: 250px;
    border-radius: 15px;
}

h2 {
    margin: 12px 0;
    font-size: 18px;
    color: #333;
}

.buttons {
    display: flex;
    justify-content: space-around;
    margin-top: 10px;
}

button {
    padding: 10px 22px;
    border: none;
    border-radius: 20px;
    font-size: 16px;
    cursor: pointer;
}

#yes { background: #ff4081; color: white; }
#no { background: #e0e0e0; }

footer {
    font-size: 20px;
    color: #ff1744;
    margin-bottom: 20px;
    font-weight: bold;
    text-shadow: 1px 1px 2px #fff;
}
</style>
</head>

<body>

<!-- Картинка сверху -->
<img src="https://cdn.pixabay.com/photo/2017/12/29/21/32/heart-3049091_960_720.png" alt="Heart top" style="width:100px; margin-top:20px;">

<!-- Падающие сердечки -->
<script>
function createHeart() {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = 4 + Math.random() * 4 + "s";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 8000);
}
setInterval(createHeart, 250);
</script>

<div class="card">
    <!-- Гифка Лелуш + C.C. -->
    <img src="https://media.tenor.com/247d19c221c14eb18732332e32d2eb50/tenor.gif" alt="Lelouch and C.C.">

    <h2>Жания, пойдёшь со мной на свидание 14 февраля? 💕</h2>

    <div class="buttons">
        <button id="yes" onclick="yesClick()">Да 💖</button>
        <button id="no" onmouseover="moveNo()">Нет 😢</button>
    </div>
</div>

<footer>Ждем 14 февраля! 💌</footer>

<script>
function yesClick() {
    document.body.innerHTML = `
        <h1 style="
            text-align:center;
            margin-top:40vh;
            font-size:3em;
            color:#ff1744;
            text-shadow: 1px 1px 2px #fff;">
            Ураа 🥰
        </h1>`;
}

function moveNo() {
    const no = document.getElementById("no");
    no.style.position = "absolute";
    no.style.left = Math.random() * 80 + "vw";
    no.style.top = Math.random() * 80 + "vh";
}
</script>

</body>
</html>
