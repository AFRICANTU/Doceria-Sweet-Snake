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
    <img src=" https://www.google.com/aclk?sa=L&ai=DChsSEwjLp_HJk9aSAxU_D7MAHZgKPLsYACICCAEQNRoCeW0&ae=1&co=1&ase=2&gclid=CjwKCAiAtLvMBhB_EiwA1u6_PgWzWgxZ95IK9Qhq0uZp7ySUJn9cXwbXer30uMjFvDmJdoYL_7lXjBoC6cIQAvD_BwE&cid=CAASpwLkaMmoPYJ1SQYlOaQqwPPAiWiDsp7CPRLV9L8-lGIU6uBDYexjDbSOUVH1Ltz4Qg9635OeiU1MyG9Mh2pP-21x6lj3fWmlykyXHKJYr4Gu5i0p838iCM2k64KR61XQ3phDkBsvlHJGuMa_kUoSFOlWjPDKP34IGfp62yY5GunRUnN44-XVD8fNyOlWYVUCvhDlWanHADA3fVgHLcvOYTEHzOCqJ0odcqAUz-lC5DFIBUt07GuqwTT8mV4MOX16EQ9CwBveUrKzuR_WsRiSPvriuUkRu15Ur-YWLc4r_V4IvOmD-w2CakzWnokjjg1mCY9KpMzuWIuMPZzQm166hQSZY_HYcVgQyHh3kgUU-tvulbJE4Q4FCAhFVdHCH0SOjY2pgA38bml8&cce=2&category=acrcp_v1_34&sig=AOD64_0UDIC-j39F3libM2yvZF42-39sHA&ctype=70&q=&nis=4&ved=2ahUKEwiN2ujJk9aSAxWKKrkGHXm1EAgQ8w4oAHoFCNcCEAE&adurl=https://shopee.com.br/lp/1531952811/23793943586%3Fmodel%3D139650274236%26exp%3Dmain%26__mobile__%3D1%26gad_source%3D1%26gad_campaignid%3D22458599979%26gbraid%3D0AAAAACoEtRlBF5KfkOx0VxlR_UwngCA_a%26gclid%3DCjwKCAiAtLvMBhB_EiwA1u6_PgWzWgxZ95IK9Qhq0uZp7ySUJn9cXwbXer30uMjFvDmJdoYL_7lXjBoC6cIQAvD_BwE "> 
    <h2>Conjunto Power Black</h2>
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