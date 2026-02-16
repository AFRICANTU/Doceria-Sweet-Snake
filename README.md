<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title> Kilembu Fitness </title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1> Boteco da Esquina</h1>
  <p>Faça seu pedido</p>
</header>

<!-- CARTÃO DE VISITA -->
<section class="cartao-visita">
  <h2>🔥 Marca Oficial Fitness</h2>
  <p>Moda fitness premium produzida no Brasil.</p>
  <p>Envio Nacional e Internacional ✈️</p>
  <p>Suporte via WhatsApp: (11) 99999-9999</p>
  <button>Fale Conosco</button>
</section>

<section id="produtos">

<section id="produtos">

  <div class="produto">
    <img src= " "> 
    <h2>Conjunt Power Black</h2>
    <p>Top + Legging Alta Compressão</p>
    <span>R$ 129,90</span>

    <div class="quantidade">
      <button onclick="diminuir('power')">-</button>
      <span id="qtd-power">1</span>
      <button onclick="aumentar('power')">+</button>
    </div>

    <button onclick="adicionarCarrinho('Conjunto Power Black',129.90,'power')">
      Adicionar ao Carrinho
    </button>
  </div>

</section>

<section id="carrinho">
  <h2>🛒 Seu Carrinho</h2>
  <ul id="listaCarrinho"></ul>
  <p id="total">Total: R$ 0,00</p>
</section>

<section id="frete">
  <h2>Calcular Frete</h2>
  <input type="text" id="cep" placeholder="Digite seu CEP">
  <select id="tipoEnvio">
    <option value="nacional">Brasil</option>
    <option value="internacional">Internacional</option>
  </select>
  <button onclick="calcularFrete()">Calcular</button>
  <p id="valorFrete"></p>
</section>

<script src="script.js"></script>

</body>
</html>