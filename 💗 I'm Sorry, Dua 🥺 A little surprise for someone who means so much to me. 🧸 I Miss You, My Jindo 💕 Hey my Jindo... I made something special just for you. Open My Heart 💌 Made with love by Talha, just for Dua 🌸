
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Jindo Dua 💗</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}

body{
  min-height:100vh;
  font-family:Georgia,serif;
  background:linear-gradient(145deg,#ffdce9,#fff5f8,#f7c2d9);
  color:#914b68;
  text-align:center;
  overflow-x:hidden;
}

.container{
  width:92%;
  max-width:460px;
  margin:30px auto;
  padding:25px 19px;
  background:#ffffffad;
  border:1px solid white;
  border-radius:28px;
  box-shadow:0 10px 35px #d88aa855;
  position:relative;
  z-index:2;
}

h1{
  font-size:29px;
  color:#d45d8c;
  margin:15px 0;
}

h2{
  color:#d45d8c;
  margin:18px 0;
}

p{
  line-height:1.8;
  font-size:16px;
}

button{
  border:0;
  background:linear-gradient(135deg,#ed8bb0,#cc5486);
  color:white;
  padding:13px 22px;
  border-radius:30px;
  font-size:15px;
  font-family:Georgia,serif;
  margin:9px 4px;
  cursor:pointer;
  box-shadow:0 5px 15px #d77c9d55;
}

button:active{transform:scale(.95)}

.teddy{
  font-size:85px;
  margin:17px;
  animation:bounce 2s infinite;
}

.heart{
  font-size:35px;
  animation:beat 1s infinite;
}

@keyframes beat{
  50%{transform:scale(1.25)}
}

@keyframes bounce{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-12px)}
}

.divider{
  height:1px;
  background:#e9b2c8;
  margin:25px 0;
}

.hidden{display:none}

.message{
  background:#fff0f5;
  border:1px solid #f4c5d7;
  padding:19px;
  border-radius:20px;
  margin-top:17px;
  animation:appear .7s ease;
}

@keyframes appear{
  from{opacity:0;transform:translateY(15px)}
  to{opacity:1;transform:translateY(0)}
}

.floating{
  position:fixed;
  bottom:-30px;
  font-size:21px;
  animation:floatUp 7s linear forwards;
  pointer-events:none;
  z-index:1;
}

@keyframes floatUp{
  to{transform:translateY(-110vh) rotate(360deg);opacity:0}
}

.footer{
  font-size:14px;
  margin-top:25px;
  color:#bd6588;
}

.small{
  font-size:13px;
  color:#bd7893;
}
</style>
</head>

<body>

<div class="container">

<div class="heart">💗</div>

<h1>I'm Sorry, Dua 🥺</h1>

<p>
A little surprise for someone<br>
who means so much to me.
</p>

<div class="teddy">🧸</div>

<h2>I Miss You, My Jindo 💕</h2>

<p>
Hey my Jindo...<br>
I made something special just for you.
</p>

<button id="openBtn" onclick="openLetter()">
Open My Heart 💌
</button>

<div id="letter" class="hidden">

<div class="divider"></div>

<h2>A Little Letter For You 🌷</h2>

<div style="font-size:65px">💌</div>

<p>
Dear Dua ❤️<br><br>

I don't know the perfect words to express
everything, but I genuinely want to say
that I'm sorry if I hurt you.<br><br>

I never wanted to make you feel upset
or unimportant. Your feelings matter
to me, and I hope you know that.<br><br>

I can't change what happened,
but I can learn from it and try
to do better.<br><br>

Please don't ever think that
you aren't special. 💗
</p>

<div class="divider"></div>

<h2>I Miss You, My Jindo 🥺</h2>

<div class="teddy">🧸💗</div>

<p>
My Jindo, I miss you more than words
can explain.<br><br>

I miss our little conversations,
your presence, your smile
and all those tiny moments
that made my day special.<br><br>

I wish I could send you
a thousand hugs through this screen.<br><br>

I MISS YOU SO MUCH, MY JINDO! 💕
</p>

<div class="divider"></div>

<h2>Three Little Surprises 🎁</h2>

<button onclick="showMessage(1)">
A Little Wish 🌸
</button>

<button onclick="showMessage(2)">
Open My Feelings 🥺
</button>

<button onclick="showMessage(3)">
A Gift For You 🧸
</button>

<div id="surprise" class="message hidden"></div>

<div class="divider"></div>

<h2>A Little Promise 💗</h2>

<div style="font-size:55px">🌷✨🌷</div>

<p>
I promise to listen more,
understand better and respect
your feelings.<br><br>

I don't expect everything to be
okay instantly. I just hope
we can have more beautiful
moments ahead.
</p>

<div class="divider"></div>

<h2>One Last Thing... ❤️</h2>

<div class="teddy">🧸</div>

<p>
Dua, you're special to me.<br>
I'm sorry, and I miss you.<br><br>

Take your time, my Jindo.<br>
Your happiness matters.
</p>

<h1 style="margin-top:25px">
I MISS YOU, MY JINDO! 💗
</h1>

<p>
Lots of love and care,<br>
<b>From Your Talha ❤️</b>
</p>

<div class="heart">💗</div>

</div>

<div class="footer">
Made with love by Talha, just for Dua 🌸
</div>

</div>

<script>

function openLetter(){
  document.getElementById("letter").style.display="block";
  document.getElementById("openBtn").style.display="none";

  document.getElementById("letter").scrollIntoView({
    behavior:"smooth"
  });
}

function showMessage(number){

  const box=document.getElementById("surprise");

  const messages={
    1:"My Jindo Dua 🌸 I wish you endless happiness, beautiful smiles and peaceful days. You deserve all the beautiful things in this world. 💗",

    2:"I miss you, Dua. I miss talking to you, sharing little moments and making memories. I'm genuinely sorry if I made you sad. 🥺❤️",

    3:"🎁 A special teddy just for you! 🧸 Imagine this little teddy holding a heart that says: I MISS YOU, MY JINDO! And I'm truly sorry, Dua. 💕"
  };

  box.innerHTML=messages[number];
  box.style.display="block";

  box.scrollIntoView({
    behavior:"smooth",
    block:"nearest"
  });
}

const symbols=["💗","💕","🌸","💖","✨","🧸"];

function createHeart(){

  const heart=document.createElement("div");

  heart.className="floating";
  heart.innerHTML=symbols[
    Math.floor(Math.random()*symbols.length)
  ];

  heart.style.left=Math.random()*100+"vw";
  heart.style.animationDuration=(5+Math.random()*5)+"s";

  document.body.appendChild(heart);

  setTimeout(()=>heart.remove(),10000);
}

setInterval(createHeart,650);

</script>

</body>
</html>
