<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Dr. Mateus | Clínica Odontológica</title>

<meta name="description" content="Clínica odontológica do Dr. Mateus. Endodontia, clareamento e próteses com atendimento moderno e seguro.">

<link rel="stylesheet" href="style.css">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
</head>

<body>

<!-- NAVBAR -->
<nav>
  <h1>Dr. Mateus</h1>

  <ul>
    <li><a href="#inicio">Início</a></li>
    <li><a href="#sobre">Sobre</a></li>
    <li><a href="#servicos">Tratamentos</a></li>
    <li><a href="#portfolio">Resultados</a></li>
    <li><a href="#contato">Contato</a></li>
  </ul>
</nav>

<!-- HERO -->
<header id="inicio" class="hero">

  <img src="img/dr-mateus.jpg" class="hero-photo" alt="Dr. Mateus">

  <h1>Seu sorriso em boas mãos</h1>

  <p>
    Especialista em Endodontia e Dentística com 11 anos de experiência.
    Atendimento moderno, seguro e focado no seu conforto.
  </p>

  <button class="btn" onclick="irLogin()">
    Agendar Consulta Online
  </button>

</header>

<!-- SOBRE -->
<section id="sobre">

  <div class="sobre-box">

    <img src="img/dr-mateus.jpg" class="sobre-img" alt="Dr. Mateus">

    <div>
      <h2>Sobre o Dr. Mateus</h2>

      <p>
        Mateus Rodrigues Portes, CRO 43331,
        especialista em Endodontia e Dentística,
        com mais de 11 anos de experiência.
      </p>
    </div>

  </div>

</section>

<!-- SERVIÇOS -->
<section id="servicos">

  <h2>Tratamentos</h2>

  <div class="cards">

    <div class="card" onclick="irLogin()">
      <h3>Próteses</h3>
      <p>Reabilitação completa com estética e conforto.</p>
    </div>

    <div class="card" onclick="irLogin()">
      <h3>Endodontia</h3>
      <p>Tratamento de canal moderno e confortável.</p>
    </div>

    <div class="card" onclick="irLogin()">
      <h3>Clareamento</h3>
      <p>Sorriso mais branco e saudável.</p>
    </div>

  </div>

</section>

<!-- PORTFÓLIO (PREPARADO PRA CARROSSEL) -->
<section id="portfolio">

  <h2>Resultados Reais</h2>
  <p class="subtitle">Casos atendidos no consultório</p>

  <div class="carousel">

    <button class="carousel-btn prev">‹</button>

    <div class="carousel-track">

      <img src="img/portfolio/1.jpg" class="carousel-item">
      <img src="img/portfolio/2.jpg" class="carousel-item">
      <img src="img/portfolio/3.jpg" class="carousel-item">
      <img src="img/portfolio/4.jpg" class="carousel-item">
      <img src="img/portfolio/5.jpg" class="carousel-item">
      <img src="img/portfolio/6.jpg" class="carousel-item">

    </div>

    <button class="carousel-btn next">›</button>

  </div>

  <a href="https://instagram.com/drmateusportes" target="_blank" class="btn" style="margin-top:30px;">
    Ver mais no Instagram
  </a>

</section>

<!-- CONTATO -->
<section id="contato">

  <h2>Contato</h2>

  <p>📞 (21) 99993-6906</p>

  <button class="btn" onclick="irLogin()">
    Agendar Agora
  </button>

</section>

<!-- WHATSAPP -->
<div class="whatsapp-fixo">
  <a href="https://wa.me/5521999936906" target="_blank">
    💬
  </a>
</div>

<!-- FOOTER -->
<footer>
  <p>© 2026 Dr. Mateus Rodrigues Portes</p>
</footer>

<!-- SCRIPT -->
<script src="script.js"></script>

<!-- SCRIPT DO CARROSSEL -->
<script>
const track = document.querySelector('.carousel-track');
const prevBtn = document.querySelector('.prev');
const nextBtn = document.querySelector('.next');

let index = 0;

nextBtn.addEventListener('click', () => {
  index++;
  track.style.transform = `translateX(-${index * 220}px)`;
});

prevBtn.addEventListener('click', () => {
  if(index > 0){
    index--;
    track.style.transform = `translateX(-${index * 220}px)`;
  }
});

// FUNÇÃO LOGIN
function irLogin(){
  window.location.href = "login.html";
}
</script>

</body>
</html>
