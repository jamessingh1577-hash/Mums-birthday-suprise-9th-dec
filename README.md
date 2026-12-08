# Mums-birthday-suprise-9th-dec
A special birthday surprise for my mum ❤️

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>A Birthday Surprise for Mum ❤️</title>
<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(135deg,#ffe1ed,#f8bcd4,#fff1f6);
  font-family: Georgia,serif;
  color: #914568;
  text-align: center;
  overflow: hidden;
}

main {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 30px 20px 100px;
  position: relative;
  z-index: 2;
}

#slide {
  max-width: 750px;
  width: 100%;
  animation: fade 0.8s ease;
}

h1 {
  color: #c34e81;
  font-size: clamp(28px,6vw,45px);
}

p {
  font-size: clamp(17px,3vw,22px);
  line-height: 1.8;
  white-space: pre-line;
}

button {
  background: #d96f9b;
  color: white;
  border: none;
  padding: 15px 35px;
  border-radius: 30px;
  font-size: 18px;
  cursor: pointer;
  margin-top: 35px;
}

button:hover {
  background: #b94e7e;
  transform: scale(1.07);
}

.heart {
  position: fixed;
  bottom: -30px;
  pointer-events: none;
  animation: float 7s linear forwards;
  z-index: 1;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

@keyframes fade {
  from { opacity: 0; transform: translateY(25px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>

<body>

<main>
  <div id="slide"></div>
  <button id="next" onclick="nextSlide()">NEXT ➜</button>
</main>

<script>
const slides = [
  ["A SPECIAL SURPRISE... 💗",
   "I have made something just for you.\n\nSomeone very special deserves a very special day.\n\nAre you ready?"],
  ["HAPPY BIRTHDAY MUM!! 🎂",
   "Today is YOUR day!\n\nI hope it is filled with happiness, laughter and all the love in the world. ❤️"],
  ["YOU MEAN THE WORLD TO ME 🌷",
   "You are my biggest supporter, my comfort and my inspiration.\n\nI am so lucky to have you as my mum."],
  ["THANK YOU FOR EVERYTHING 🥹",
   "Thank you for every hug, every smile, every sacrifice and every little thing you do.\n\nThank you for always being there for me.\n\nI appreciate you more than you know. ❤️"],
  ["HOW MUCH I LOVE YOU ❤️",
   "There will never be enough words...\n\nor enough ways to show you...\n\njust how much I love you, Mum."]
];

const letter = `Dear Mum,

I honestly don't think words will ever be enough to explain how much you mean to me.

Thank you for absolutely everything you do for me, for your endless love, support, patience and kindness.

You have been my biggest supporter, my comfort, my guidance and one of the most important people in my life.

I feel so lucky that I get to call you my mum.

I love you more than you could ever imagine, and I hope I can make you as proud and happy as you make me.

You deserve all the happiness in the world, not just today but every single day.

Happy Birthday, Mum! ❤️
I love you endlessly. Thank you for being you.

All my love, always ♡`;

let page = 0;
let timer;

function showSlide() {
  clearTimeout(timer);
  const box = document.getElementById("slide");
  box.style.animation = "none";
  void box.offsetWidth;
  box.style.animation = "fade 0.8s ease";

  if (page < slides.length) {
    box.innerHTML =
      "<h1></h1><p></p>";
    box.querySelector("h1").textContent = slides[page][0];
    box.querySelector("p").textContent = slides[page][1];
    document.getElementById("next").textContent = "NEXT ➜";
  } else {
    box.innerHTML = '<h1>A LETTER JUST FOR YOU 💌</h1><p id="letter"></p>';
    document.getElementById("next").textContent = "START AGAIN ↻";
    typeLetter();
  }
}

function nextSlide() {
  page = page >= slides.length ? 0 : page + 1;
  showSlide();
}

function typeLetter() {
  const output = document.getElementById("letter");
  let i = 0;

  function type() {
    if (page !== slides.length || !output.isConnected) return;
    if (i < letter.length) {
      output.textContent += letter[i];
      i++;
      timer = setTimeout(type, 35);
    }
  }
  type();
}

function createHeart() {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.textContent = ["♥","♡","✿","✨"][Math.floor(Math.random()*4)];
  heart.style.left = Math.random()*100 + "vw";
  heart.style.fontSize = (18+Math.random()*20) + "px";
  heart.style.animationDuration = (5+Math.random()*5) + "s";
  heart.style.color = "#d96f9b";
  document.body.appendChild(heart);
  setTimeout(() => heart.remove(),10000);
}

setInterval(createHeart,350);
showSlide();
</script>

</body>
</html>
