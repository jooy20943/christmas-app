<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Christmas App 🎄</title>

<style>
* { box-sizing: border-box; margin:0; padding:0; font-family: Arial, sans-serif; }
body, html { height: 100%; overflow: hidden; }
body { 
  background: linear-gradient(180deg, #b30000, #006600); 
  color: white; 
  text-align: center; 
  position: relative;
}
header { padding: 40px 15px; }
h1 { font-size: 2.2em; }
.card { background: rgba(255,255,255,0.15); margin: 15px; padding: 20px; border-radius: 20px; }
.tree { font-size: 100px; margin: 20px 0; }
button { background: gold; border: none; padding: 15px 25px; font-size: 18px; border-radius: 30px; cursor: pointer; }
button:active { transform: scale(0.95); }
footer { padding: 15px; font-size: 14px; opacity: 0.8; }

/* صفحة الرسالة */
.message-page { display: none; height: 100%; width: 100%; position: absolute; top:0; left:0; background: linear-gradient(180deg, #b30000, #006600); color:white; text-align:center; padding: 30px; overflow-y: auto; }
.message-page h2 { font-size: 2em; margin-bottom:20px; }
.message-page p { font-size: 1.2em; line-height:1.6; }

/* القلوب والتلج */
.snowflake, .heart { position: absolute; top: -50px; font-size: 20px; pointer-events: none; animation: fall linear infinite; }
.heart { color: pink; }
@keyframes fall { 0% { transform: translateY(0) rotate(0deg); opacity:1; } 100% { transform: translateY(110vh) rotate(360deg); opacity:0; } }
</style>
</head>
<body>

<!-- الصفحة الرئيسية -->
<div id="main-page">
  <header>
    <h1>🎄 Merry Christmas 🎄</h1>
    <p>I love you, Rawan ♥️</p>
  </header>

  <div class="tree">🎄</div>

  <div class="card">
    <h2>🎁 Christmas Wish</h2>
    <p>Wishing you happiness and joy</p>
  </div>

  <div class="card">
    <button onclick="showMessagePage()">Tap Me 🎅</button>
  </div>

  <footer>
    <p>© 2025 Christmas App</p>
  </footer>
</div>

<!-- صفحة الرسالة -->
<div id="message-page" class="message-page">
  <h2>💖 Happy New Year! 💖</h2>
  <p>Since there are only a few days left until the start of the new year, I wanted to tell you, "Happy New Year, my love! You light up my life every year, my world! I love you so much, you're the best thing in my life. May God keep you for me and may you always light up my life. Next Christmas, we'll celebrate together, engaged and by the side, and it will be the best day of my whole life. I promise you that I will always live for your life, your happiness, your joy, your comfort, and to make you happy in every way in life, my darling. I love you, Rawan ♥️"</p>
</div>

<script>
// تحويل الصفحة للرسالة
function showMessagePage() {
  document.getElementById("main-page").style.display = "none";
  document.getElementById("message-page").style.display = "block";
}

// توليد تلج وقلوب
function createFlakes() {
  const body = document.body;
  for(let i=0;i<25;i++){
    const snow = document.createElement('div');
    snow.className = 'snowflake';
    snow.style.left = Math.random()*100+'vw';
    snow.style.animationDuration = 5 + Math.random()*5+'s';
    snow.style.fontSize = 10 + Math.random()*20+'px';
    snow.innerText = '❄';
    body.appendChild(snow);
  }
  for(let i=0;i<15;i++){
    const heart = document.createElement('div');
    heart.className = 'heart';
    heart.style.left = Math.random()*100+'vw';
    heart.style.animationDuration = 5 + Math.random()*5+'s';
    heart.style.fontSize = 15 + Math.random()*25+'px';
    heart.innerText = '❤️';
    body.appendChild(heart);
  }
}

createFlakes();
</script>

</body>
</html>
