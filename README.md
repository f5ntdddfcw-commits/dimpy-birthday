<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Happy Birthday Dimpy My Love ❤️</title>

<style>
*{
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
}

body{
  margin:0;
  min-height:100vh;
  font-family:Georgia,serif;
  color:white;
  text-align:center;
  background:
    radial-gradient(circle at top,#ff9fc5,#8b2fc9 55%,#16051f);
  overflow-x:hidden;
}

.card{
  width:92%;
  max-width:680px;
  margin:30px auto;
  padding:38px 22px;
  border-radius:30px;
  background:rgba(255,255,255,.13);
  border:1px solid rgba(255,255,255,.3);
  backdrop-filter:blur(14px);
  box-shadow:0 20px 70px rgba(0,0,0,.5);
}

.heart{
  font-size:70px;
  animation:pulse 1.3s infinite;
}

h1{
  font-size:clamp(42px,10vw,70px);
  margin:10px 0;
  text-shadow:0 0 25px #ff4fa3;
}

h2{
  color:#ffe0ef;
  font-size:28px;
}

.subtitle{
  font-size:18px;
}

.shayari{
  margin:25px 0;
  padding:22px;
  border-radius:20px;
  background:rgba(0,0,0,.20);
  font-size:19px;
  line-height:1.9;
  box-shadow:0 8px 25px rgba(0,0,0,.15);
}

button{
  border:0;
  border-radius:30px;
  padding:14px 25px;
  margin:8px;
  font-size:17px;
  cursor:pointer;
  background:white;
  color:#a5165c;
  font-weight:bold;
  box-shadow:0 8px 25px rgba(0,0,0,.3);
}

button:active{
  transform:scale(.95);
}

#message{
  display:none;
  margin-top:25px;
  padding:20px;
  border-radius:20px;
  background:rgba(255,255,255,.12);
  font-size:19px;
  line-height:1.8;
}

.qrBox{
  margin:30px auto 10px;
  padding:25px;
  max-width:330px;
  background:white;
  border-radius:25px;
  color:#a5165c;
}

.qrBox img{
  width:230px;
  max-width:100%;
  border-radius:15px;
}

.qrTitle{
  color:#a5165c;
  font-size:21px;
  font-weight:bold;
  margin-bottom:12px;
}

.pop{
  position:fixed;
  top:45%;
  font-size:28px;
  pointer-events:none;
  animation:party 2s ease-out forwards;
  z-index:10;
}

.floating{
  position:fixed;
  bottom:-40px;
  font-size:25px;
  pointer-events:none;
  animation:floatUp 7s linear forwards;
}

@keyframes pulse{
  50%{
    transform:scale(1.18);
  }
}

@keyframes party{
  to{
    transform:
      translate(var(--x),var(--y))
      rotate(720deg);
    opacity:0;
  }
}

@keyframes floatUp{
  0%{
    transform:translateY(0);
    opacity:0;
  }

  20%{
    opacity:1;
  }

  100%{
    transform:translateY(-110vh);
    opacity:0;
  }
}
</style>
</head>

<body>

<div class="card">

  <div class="heart">🎂❤️</div>

  <h1>Happy Birthday</h1>

  <h2>Dimpy My Love 💕</h2>

  <p class="subtitle">
    ✨ आज का दिन मेरे लिए सबसे खास है, क्योंकि आज तुम आई थीं इस दुनिया में ✨
  </p>


  <!-- SHAYARI 1 -->

  <div class="shayari">

    🌹

    <br>

    <b>
    तेरी मुस्कान मेरी हर खुशी की वजह बन जाए,<br>
    तेरी हर ख्वाहिश मेरी दुआ बन जाए।<br>
    मिले हर जन्म में तेरा साथ मुझे,<br>
    बस इतनी सी मेरी जिंदगी की वजह बन जाए। ❤️
    </b>

  </div>


  <!-- SHAYARI 2 -->

  <div class="shayari">

    💕 

    <br>

    चाँद भी फीका लगे तेरी मुस्कान के सामने,<br>
    फूल भी कम खूबसूरत लगें तेरे नाम के सामने।<br>
    क्या लिखूँ तेरे लिए इस खास दिन पर,<br>
    तू खुद एक खूबसूरत कविता है मेरी जान। ❤️

  </div>


  <!-- SHAYARI 3 -->

  <div class="shayari">

    🎂❤️

    <br>

    Birthday तेरा है,<br>
    लेकिन सबसे बड़ी खुशी मेरी है...<br>
    क्योंकि मेरी दुनिया में<br>
    सबसे खूबसूरत इंसान तू है। 💖

  </div>


  <button onclick="showMessage()">
    💌 Open My Special Message
  </button>

  <button onclick="playMusic()">
    🎵 Play Birthday Music
  </button>


  <!-- SECRET MESSAGE -->

  <div id="message">

    <h2>💖 For My Dimpy 💖</h2>

    <p>
      मेरी प्यारी Dimpy ❤️
      <br><br>

      मैं चाहता हूँ कि तुम्हारी जिंदगी का हर दिन
      आज की तरह खूबसूरत हो।
      तुम्हारी आँखों में हमेशा खुशी रहे,
      तुम्हारे चेहरे पर हमेशा मुस्कान रहे
      और तुम्हारे सारे सपने पूरे हों। ✨
      <br><br>

      जिंदगी कितनी भी बदल जाए,
      मेरी दुआ हमेशा तुम्हारे साथ रहेगी। ❤️
      <br><br>

      <b>
      Happy Birthday My Love ❤️🎂
      </b>
      <br><br>

      Forever Yours 💋
    </p>

  </div>


  <!-- QR CODE -->

  <div class="qrBox">

    <div class="qrTitle">
      ❤️ Scan For Your Birthday Surprise ❤️
    </div>

    <img
      src="https://api.qrserver.com/v1/create-qr-code/?size=500x500&data=https%3A%2F%2Ff5ntdddfcw-commits.github.io%2Fdimpy-birthday%2F"
      alt="Dimpy Birthday QR Code"
    >

    <p style="color:#a5165c;font-family:Arial">
      📱 इस QR को scan करो<br>
      और मेरा special surprise खोलो ❤️
    </p>

  </div>

  <p>
    🌸 Made with Love for Dimpy 🌸
  </p>

</div>


<!-- MUSIC -->

<audio id="birthdayMusic" loop>
  <source src="birthday.mp3" type="audio/mpeg">
</audio>


<script>

/* Surprise message */

function showMessage(){

  document.getElementById("message").style.display="block";

  window.scrollTo({
    top:document.body.scrollHeight,
    behavior:"smooth"
  });

}


/* Music */

function playMusic(){

  const music=document.getElementById("birthdayMusic");

  if(music.paused){

    music.play();

  }else{

    music.pause();

  }

}


/* Party Poppers */

const partyIcons=[
  "🎉",
  "🎊",
  "❤️",
  "💕",
  "✨",
  "💖",
  "🌸",
  "🎂"
];

for(let i=0;i<60;i++){

  let e=document.createElement("span");

  e.className="pop";

  e.textContent=
    partyIcons[
      i%partyIcons.length
    ];

  e.style.left=
    (45+Math.random()*10)+"%";

  e.style.setProperty(
    "--x",
    ((Math.random()-.5)*1000)+"px"
  );

  e.style.setProperty(
    "--y",
    ((Math.random()-.5)*800)+"px"
  );

  e.style.animationDelay=
    (Math.random()*.6)+"s";

  document.body.appendChild(e);

  setTimeout(
    ()=>e.remove(),
    2800
  );

}


/* Floating Hearts */

function createHeart(){

  const heart=
    document.createElement("div");

  heart.className="floating";

  heart.innerHTML=
    ["❤️","💕","💖","💗","🌹","✨"]
    [Math.floor(Math.random()*6)];

  heart.style.left=
    Math.random()*100+"vw";

  heart.style.animationDuration=
    (5+Math.random()*5)+"s";

  document.body.appendChild(heart);

  setTimeout(
    ()=>heart.remove(),
    10000
  );

}

setInterval(
  createHeart,
  700
);

</script>

</body>
</html>
