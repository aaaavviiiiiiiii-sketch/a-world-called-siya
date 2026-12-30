
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A World Called Siya ❤️</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:Georgia,serif;
  color:white;
  min-height:100vh;
  overflow-x:hidden;
  background:linear-gradient(#101b48,#584a91,#e49cbd);
}
.scene{
  min-height:100vh;
  position:relative;
  overflow:hidden;
  display:flex;
  flex-direction:column;
  align-items:center;
  text-align:center;
  padding:65px 20px 30px;
}
.stars{
  position:absolute;inset:0;
  background-image:
  radial-gradient(white 1px,transparent 1px),
  radial-gradient(#fff9 1px,transparent 1px);
  background-size:65px 65px,95px 95px;
  background-position:0 0,30px 40px;
  animation:twinkle 4s infinite alternate;
}
@keyframes twinkle{to{opacity:.45}}
h1{
  position:relative;
  font-size:clamp(34px,8vw,55px);
  margin:35px 0 15px;
  text-shadow:0 0 25px #ffc9ee;
}
.subtitle{position:relative;font-size:17px;color:#ffe5f5}
.island{
  position:relative;
  margin-top:90px;
  width:min(330px,85vw);
  height:170px;
  border-radius:50%;
  background:linear-gradient(#8ce5c5,#318d91 55%,#17516f);
  box-shadow:0 25px 45px #10133b88,0 0 45px #a9ffe977;
  animation:float 4s ease-in-out infinite;
}
@keyframes float{
  50%{transform:translateY(-12px)}
}
.island:before{
  content:"";
  position:absolute;
  width:65%;height:65%;
  background:linear-gradient(#75d98b,#328b66);
  border-radius:50%;
  left:18%;top:-23px;
}
.tree{
  position:absolute;z-index:2;
  top:-82px;left:45%;
  font-size:65px;
}
.house{
  position:absolute;z-index:3;
  top:-45px;right:35px;
  font-size:48px;
}
.flower{
  position:absolute;z-index:3;
  top:12px;left:38px;font-size:30px;
}
.wave{
  position:absolute;bottom:0;left:-20%;
  width:140%;height:150px;
  border-radius:50% 50% 0 0;
  background:#58c8d055;
}
button{
  position:relative;
  margin-top:65px;
  padding:17px 32px;
  border:1px solid #ffffff99;
  border-radius:40px;
  background:linear-gradient(120deg,#ff8fc7,#a88bff);
  color:white;font-size:17px;
  font-weight:bold;
  box-shadow:0 8px 30px #d77ac777;
  cursor:pointer;
}
#message{
  position:relative;
  margin-top:25px;
  font-size:17px;
  line-height:1.7;
}
footer{
  position:relative;
  margin-top:auto;
  padding-top:55px;
  font-size:12px;color:#ffe5f5;
}
</style>
</head>
<body>
<div class="scene">
  <div class="stars"></div>
  <h1>A World Called Siya</h1>
  <p class="subtitle">A little universe full of beautiful moments ✨</p>

  <div class="island">
    <span class="tree">🌳</span>
    <span class="house">🏡</span>
    <span class="flower">🌸</span>
  </div>

  <button onclick="enterWorld()">Enter Our World ✨</button>

  <p id="message">A magical little world is waiting to be explored.</p>

  <footer>Made with care · New Year 2027 🌙</footer>
</div>

<script>
function enterWorld(){
  document.getElementById("message").innerHTML =
  "Welcome to this little magical world 🌸<br>Our adventure begins here!";
}
</script>
</body>
</html>
