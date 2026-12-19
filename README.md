# Asiyas-Birthday-

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Asiya ❤️</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@300;400;500;600;700&display=swap');

*{
 margin:0;
 padding:0;
 box-sizing:border-box;
}

body{
 font-family:'Poppins',sans-serif;
 background:linear-gradient(135deg,#170b2b,#48204f,#8b356b,#32134f);
 background-size:400% 400%;
 animation:bg 12s ease infinite;
 color:white;
 min-height:100vh;
 overflow-x:hidden;
 text-align:center;
}

@keyframes bg{
 0%{background-position:0% 50%}
 50%{background-position:100% 50%}
 100%{background-position:0% 50%}
}

#particles{
 position:fixed;
 inset:0;
 pointer-events:none;
 overflow:hidden;
 z-index:0;
}

.container{
 position:relative;
 z-index:2;
 width:100%;
 max-width:700px;
 margin:auto;
 padding:35px 18px 60px;
}

.top-icon{
 font-size:45px;
 margin-top:10px;
 animation:float 3s infinite ease-in-out;
}

@keyframes float{
 50%{transform:translateY(-15px)}
}

.tag{
 display:inline-block;
 padding:9px 20px;
 border:1px solid #ffb8dd77;
 border-radius:30px;
 background:#ffffff13;
 color:#ffd1e9;
 font-size:12px;
 letter-spacing:3px;
 margin-top:25px;
}

h1{
 font-family:'Pacifico',cursive;
 font-size:clamp(38px,9vw,65px);
 line-height:1.5;
 margin:20px 0 5px;
 color:#ffc0e2;
 text-shadow:0 0 15px #ff70bd,0 0 35px #ff399d;
}

.name{
 font-family:'Pacifico',cursive;
 font-size:clamp(45px,11vw,80px);
 color:#fff;
 text-shadow:0 0 15px #ff69b4,0 0 40px #ff69b4;
}

.subtitle{
 font-size:14px;
 color:#ffdaed;
 letter-spacing:1px;
 margin-top:15px;
}

.line{
 width:100px;
 height:3px;
 background:#ff9bcf;
 border-radius:10px;
 margin:25px auto;
 box-shadow:0 0 15px #ff69b4;
}

/* CAKE */

.cake-section{
 margin:100px auto 35px;
 position:relative;
 width:280px;
 height:230px;
}

.cake{
 position:absolute;
 bottom:15px;
 left:50%;
 transform:translateX(-50%);
 width:250px;
}

.layer-top{
 height:65px;
 background:linear-gradient(90deg,#ffb1d2,#ff73ad,#ffb1d2);
 border-radius:15px 15px 8px 8px;
 position:relative;
 box-shadow:inset 0 -8px #f45b9c;
}

.layer-top:before{
 content:"";
 position:absolute;
 width:100%;
 height:20px;
 top:0;
 border-radius:50%;
 background:#ffe2ef;
}

.layer-bottom{
 height:70px;
 background:linear-gradient(90deg,#f94c96,#ff9bc6,#ec3e89);
 border-radius:8px 8px 20px 20px;
 border-top:7px solid #ffe2ef;
}

.layer-bottom:after{
 content:"";
 position:absolute;
 width:100%;
 height:15px;
 background:#ffdaea;
 border-radius:50%;
 bottom:-4px;
 left:0;
}

.plate{
 position:absolute;
 bottom:4px;
 left:50%;
 transform:translateX(-50%);
 width:290px;
 height:18px;
 background:linear-gradient(white,#d9a4ca);
 border-radius:50%;
 box-shadow:0 5px 20px #ff85c566;
}

.cake-heart{
 position:absolute;
 top:18px;
 width:100%;
 font-size:24px;
}

/* CANDLE */

.candle{
 position:absolute;
 width:16px;
 height:65px;
 left:50%;
 transform:translateX(-50%);
 top:-65px;
 background:repeating-linear-gradient(45deg,#fff 0 8px,#ff8ebd 8px 16px);
 border-radius:5px;
}

.flame{
 position:absolute;
 width:20px;
 height:30px;
 background:linear-gradient(#fff3a1,#ffb400,#ff5900);
 border-radius:50% 50% 45% 45%;
 top:-31px;
 left:-2px;
 box-shadow:0 0 20px #ffb000,0 0 45px #ff8a00;
 animation:flicker .5s infinite alternate;
 transform-origin:bottom;
}

@keyframes flicker{
 from{transform:rotate(-8deg) scale(.9)}
 to{transform:rotate(8deg) scale(1.1)}
}

.cake-instruction{
 font-size:15px;
 color:#ffe1ef;
 margin:10px auto;
}

/* BUTTONS */

.btn{
 border:none;
 padding:15px 27px;
 border-radius:50px;
 background:linear-gradient(120deg,#ff69ae,#d34eff);
 color:white;
 font-weight:600;
 font-size:15px;
 cursor:pointer;
 margin:12px 5px;
 box-shadow:0 5px 25px #ff59bd55;
 transition:.3s;
}

.btn:hover{
 transform:translateY(-5px) scale(1.04);
 box-shadow:0 10px 35px #ff59bd88;
}

.btn:active{
 transform:scale(.95);
}

/* MESSAGE CARD */

.card{
 display:none;
 margin:35px auto;
 padding:30px 22px;
 max-width:550px;
 border:1px solid #ffffff55;
 border-radius:25px;
 background:linear-gradient(135deg,#ffffff1c,#ffffff09);
 backdrop-filter:blur(15px);
 box-shadow:0 10px 50px #ff7cbd20;
 animation:show 1.2s ease;
}

@keyframes show{
 from{opacity:0;transform:translateY(40px)}
 to{opacity:1;transform:translateY(0)}
}

.card h2{
 font-family:'Pacifico',cursive;
 font-size:30px;
 color:#ffadd7;
 margin:15px 0;
}

.card p{
 font-size:14px;
 line-height:2.1;
 color:#ffe8f4;
}

.card .big-heart{
 font-size:45px;
 margin:20px 0;
 animation:heart 1s infinite;
}

@keyframes heart{
 50%{transform:scale(1.3)}
}

.signature{
 font-family:'Pacifico',cursive;
 font-size:23px;
 color:#ffb9dc;
 margin-top:25px;
}

/* FLOATING HEARTS */

.heart{
 position:fixed;
 bottom:-50px;
 animation:up 7s linear forwards;
 pointer-events:none;
 z-index:1;
}

@keyframes up{
 0%{transform:translateY(0) rotate(0);opacity:0}
 10%{opacity:1}
 100%{transform:translateY(-110vh) rotate(360deg);opacity:0}
}

/* CONFETTI */

#confetti{
 position:fixed;
 inset:0;
 width:100%;
 height:100%;
 pointer-events:none;
 z-index:10;
}

.footer{
 margin-top:55px;
 color:#e8b9d7;
 font-size:12px;
 line-height:2;
}

.music-btn{
 background:#ffffff16;
 border:1px solid #ffffff55;
 padding:12px 20px;
 color:white;
 border-radius:30px;
 margin-top:15px;
 cursor:pointer;
}

@media(max-width:400px){
 .cake-section{transform:scale(.9);margin-top:75px}
 .card{padding:25px 16px}
}
</style>
</head>

<body>

<div id="particles"></div>
<canvas id="confetti"></canvas>

<div class="container">

 <div class="top-icon">🎀 🌷 🎀</div>

 <div class="tag">A SPECIAL DAY FOR SOMEONE SPECIAL</div>

 <h1>Happy Birthday</h1>
 <div class="name">Asiya ❤️</div>

 <p class="subtitle">
 Today the world celebrates someone truly special! ✨
 </p>

 <div class="line"></div>

 <p style="font-size:17px;color:#ffd9ec">
 A little surprise made with lots of love... 💗
 </p>

 <!-- CAKE -->

 <div class="cake-section">
  <div class="cake">

   <div class="candle">
    <div class="flame" id="flame"></div>
   </div>

   <div class="layer-top">
    <div class="cake-heart">💗 ✨ 💗</div>
   </div>

   <div class="layer-bottom"></div>
  </div>

  <div class="plate"></div>
 </div>

 <h3 id="instruction">🕯️ Make a Beautiful Wish!</h3>

 <p class="cake-instruction">
 Close your eyes, make a wish and blow the candle! 🌟
 </p>

 <button class="btn" id="blowBtn" onclick="blowCandle()">
 💨 Blow Out The Candle
 </button>

 <br>

 <button class="music-btn" onclick="toggleMusic()" id="musicBtn">
 🎵 Play Birthday Music
 </button>

 <!-- SURPRISE MESSAGE -->

 <div class="card" id="card">

  <div style="font-size:55px">🎉 🎂 🥳</div>

  <h2>Happy Birthday, Asiya! 💖</h2>

  <div class="line"></div>

  <p>
   Dear Asiya, 🌸
   <br><br>

   On your special day, I just want to wish you
   a life full of happiness, love, peace and endless
   beautiful moments. ❤️
   <br><br>

   May every little dream in your heart come true.
   May your smile never fade and may you always
   find a reason to be happy.
   <br><br>

   I hope this new chapter of your life brings you
   wonderful surprises, beautiful memories and
   countless blessings.
   <br><br>

   Keep smiling, keep shining and always be the
   amazing person you are. Never forget how special
   you are! 🦋
   <br><br>

   May Allah bless you with happiness, good health,
   success and a beautiful future. Ameen. 🤲
  </p>

  <div class="big-heart">❤️</div>

  <h2>You Deserve The Best!</h2>

  <p>
   Sending you lots of love, happiness and
   warmest wishes on your birthday. 💌
  </p>

  <div class="signature">
   With Best Wishes... ❤️
  </div>

  <div style="font-size:30px;margin-top:20px">
   🌹 🦋 🌷 💝
  </div>

 </div>

 <div class="footer">
  Made with ❤️ just for Asiya
  <br>
  A little website, a lot of good wishes. ✨
 </div>

</div>

<script>

/* FLOATING HEARTS */

function createHeart(){
 const heart=document.createElement("div");
 heart.className="heart";
 heart.innerHTML=["❤️","💗","💕","🌸","✨"][Math.floor(Math.random()*5)];
 heart.style.left=Math.random()*100+"vw";
 heart.style.fontSize=(15+Math.random()*25)+"px";
 heart.style.animationDuration=(5+Math.random()*5)+"s";
 document.body.appendChild(heart);

 setTimeout(()=>heart.remove(),10000);
}

setInterval(createHeart,700);


/* STARS */

for(let i=0;i<45;i++){
 let star=document.createElement("div");
 star.innerHTML="✦";
 star.style.position="absolute";
 star.style.left=Math.random()*100+"%";
 star.style.top=Math.random()*100+"%";
 star.style.color="#ffd6ec";
 star.style.opacity=Math.random();
 star.style.fontSize=(8+Math.random()*12)+"px";
 star.style.animation="float "+(2+Math.random()*4)+"s infinite";
 document.getElementById("particles").appendChild(star);
}


/* CANDLE BLOW */

let blown=false;

function blowCandle(){

 if(blown)return;
 blown=true;

 document.getElementById("flame").style.display="none";

 document.getElementById("instruction").innerHTML=
 "✨ Your Wish Has Been Sent To The Universe! ✨";

 document.getElementById("blowBtn").style.display="none";

 document.getElementById("card").style.display="block";

 startConfetti();

 setTimeout(()=>{
  document.getElementById("card").scrollIntoView({
   behavior:"smooth",
   block:"center"
  });
 },300);

}


/* CONFETTI ANIMATION */

function startConfetti(){

 const canvas=document.getElementById("confetti");
 const ctx=canvas.getContext("2d");

 canvas.width=window.innerWidth;
 canvas.height=window.innerHeight;

 let colors=["#ff69b4","#ffffff","#ffd700","#b86aff","#ffb6c1"];
 let pieces=[];

 for(let i=0;i<220;i++){
  pieces.push({
   x:Math.random()*canvas.width,
   y:Math.random()*-canvas.height,
   size:Math.random()*8+3,
   speed:Math.random()*5+2,
   color:colors[Math.floor(Math.random()*colors.length)],
   rotation:Math.random()*360
  });
 }

 let frame=0;

 function animate(){

  ctx.clearRect(0,0,canvas.width,canvas.height);

  pieces.forEach(p=>{
   ctx.save();
   ctx.translate(p.x,p.y);
   ctx.rotate(p.rotation);
   ctx.fillStyle=p.color;
   ctx.fillRect(-p.size/2,-p.size/2,p.size,p.size);
   ctx.restore();

   p.y+=p.speed;
   p.x+=Math.sin(p.y/25);
   p.rotation+=.05;

   if(p.y>canvas.height){
    p.y=-10;
    p.x=Math.random()*canvas.width;
   }
  });

  frame++;

  if(frame<500){
   requestAnimationFrame(animate);
  }else{
   ctx.clearRect(0,0,canvas.width,canvas.height);
  }
 }

 animate();
}


/* BIRTHDAY MUSIC - SIMPLE TUNE */

let audioContext=null;
let musicPlaying=false;
let musicTimer=null;

function toggleMusic(){

 const btn=document.getElementById("musicBtn");

 if(musicPlaying){
  clearTimeout(musicTimer);
  musicPlaying=false;
  btn.innerHTML="🎵 Play Birthday Music";
  return;
 }

 const AudioCtx=window.AudioContext||window.webkitAudioContext;

 if(!AudioCtx){
  alert("Audio is not supported in this browser.");
  return;
 }

 if(!audioContext){
  audioContext=new AudioCtx();
 }

 if(audioContext.state==="suspended"){
  audioContext.resume();
 }

 musicPlaying=true;
 btn.innerHTML="⏸ Pause Music";

 const notes=[
  [262,0.3],[262,0.3],[294,0.6],
  [262,0.6],[349,0.6],[330,1],
  [262,0.3],[262,0.3],[294,0.6],
  [262,0.6],[392,0.6],[349,1],
  [262,0.3],[262,0.3],[523,0.6],
  [440,0.6],[349,0.6],[330,0.6],[294,1]
 ];

 let index=0;

 function playNote(){

  if(!musicPlaying)return;

  if(index>=notes.length)index=0;

  let [frequency,duration]=notes[index++];

  let osc=audioContext.createOscillator();
  let gain=audioContext.createGain();

  osc.type="sine";
  osc.frequency.value=frequency;

  gain.gain.setValueAtTime(.0001,audioContext.currentTime);
  gain.gain.exponentialRampToValueAtTime(.12,audioContext.currentTime+.03);
  gain.gain.exponentialRampToValueAtTime(.0001,audioContext.currentTime+duration);

  osc.connect(gain);
  gain.connect(audioContext.destination);

  osc.start();
  osc.stop(audioContext.currentTime+duration);

  musicTimer=setTimeout(playNote,duration*1000+100);
 }

 playNote();
}

</script>

</body>
</html>
