<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Flores para Camila</title>
<style>
  body {
    margin: 0;
    background: #ffeff5;
    overflow: hidden;
    text-align: center;
    font-family: 'Comic Sans MS', sans-serif;
  }
  h1 {
    margin-top: 2rem;
    color: #e60073;
    text-shadow: 2px 2px #fff;
  }
  p {
    font-size: 1.2rem;
    color: #cc0066;
    padding: 0 1rem;
  }
  .flower {
    position: absolute;
    width: 80px;
    height: 80px;
    background-image: url('https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Yellow_flower_icon.svg/768px-Yellow_flower_icon.svg.png');
    background-size: cover;
    animation: fall 10s linear infinite;
  }
  @keyframes fall {
    0% {transform: translateY(-100px) rotate(0deg);}
    100% {transform: translateY(110vh) rotate(360deg);}
  }
</style>
</head>
<body>

<h1>AMOR de mi vida prechicha mi gordita cachentonsita my peppa pig</h1>
<p>
Ya que no nos vemos mi gordita y te quiero dar esto x virtual mi amor de mi alma
y que sepas lo mucho que te amo, que eres lo mejor que me ha pasado,
mi prioridad toda mi vida, mi amor, te amo muchísimo Camila.
</p>
<p>
Más hermosa que las flores eres tú mi amor, te amo muchísimo mi amor,
te lo digo con todo el corazón, te amo, no sabes cuánto daría por ti mi niña gordita, te amo… 💗
</p>

<audio autoplay loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_b70c1b46b8.mp3?filename=romantic-piano-ambient-10957.mp3" type="audio/mpeg">
  Tu navegador no soporta el audio.
</audio>

<script>
function createFlower(){
  const flower = document.createElement('div');
  flower.classList.add('flower');
  flower.style.left = Math.random() * 100 + 'vw';
  flower.style.animationDuration = (5 + Math.random() * 5) + 's';
  document.body.appendChild(flower);
  setTimeout(() => flower.remove(), 10000);
}
setInterval(createFlower, 500);
</script>

</body>
</html>