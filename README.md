<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Transforme Seu Relacionamento</title>
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    line-height: 1.6;
    color: #333;
    background: #fdfdfd;
  }
  header {
    background: linear-gradient(to right, #ff416c, #ff4b2b);
    color: #fff;
    text-align: center;
    padding: 60px 20px;
  }
  header h1 {
    font-size: 2.5rem;
    margin-bottom: 15px;
  }
  header p {
    font-size: 1.2rem;
    margin-bottom: 25px;
  }
  .btn {
    display: inline-block;
    padding: 15px 25px;
    background: #fff;
    color: #ff4b2b;
    font-weight: bold;
    text-decoration: none;
    border-radius: 30px;
    transition: 0.3s;
  }
  .btn:hover {
    background: #ffeaea;
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    transform: translateY(-2px);
  }
  section {
    padding: 60px 20px;
    max-width: 1000px;
    margin: auto;
    text-align: center;
  }
  section img {
    max-width: 100%;
    border-radius: 12px;
    margin-bottom: 20px;
  }
  h2 {
    color: #ff4b2b;
    margin-bottom: 20px;
  }
  ul {
    text-align: left;
    max-width: 800px;
    margin: 20px auto;
    padding: 0;
    list-style: none;
  }
  ul li {
    background: #ffeaea;
    margin: 10px 0;
    padding: 15px;
    border-radius: 8px;
  }
  .oferta {
    background: #ff4b2b;
    color: #fff;
    padding: 40px 20px;
    border-radius: 12px;
  }
  .oferta h2 {
    color: #fff;
  }
  footer {
    text-align: center;
    padding: 20px;
    background: #222;
    color: #aaa;
  }
  /* Carrossel de depoimentos */
  .carousel {
    max-width: 800px;
    margin: auto;
    overflow: hidden;
    position: relative;
  }
  .carousel-inner {
    display: flex;
    transition: transform 0.5s ease-in-out;
  }
  .carousel-item {
    min-width: 100%;
    box-sizing: border-box;
    padding: 20px;
  }
  .carousel-controls {
    position: absolute;
    top: 50%;
    width: 100%;
    display: flex;
    justify-content: space-between;
    transform: translateY(-50%);
  }
  .carousel-controls span {
    background: rgba(255,255,255,0.7);
    padding: 10px 15px;
    cursor: pointer;
    border-radius: 50%;
    font-weight: bold;
  }
  /* Mobile */
  @media(max-width: 768px){
    header h1 { font-size: 2rem; }
    section { padding: 40px 15px; }
  }
</style>
</head>
<body>

<!-- Cabeçalho -->
<header>
  <h1>Descubra os 40 Desafios que Podem Transformar Seu Relacionamento</h1>
  <p>Reviva a paixão, fortaleça a cumplicidade e crie momentos inesquecíveis ao lado de quem você ama.</p>
  <a href="#oferta" class="btn">Quero Transformar Meu Relacionamento!</a>
</header>

<!-- Introdução -->
<section>
  <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e" alt="Casal feliz ao pôr do sol">
  <p>Você sente que a rotina está apagando a chama do seu relacionamento?  
  Este ebook exclusivo traz <strong>40 desafios práticos</strong> que irão renovar a forma como você e seu parceiro(a) se conectam diariamente.</p>
</section>

<!-- Benefícios -->
<section>
  <h2>O Que Você Vai Ganhar</h2>
  <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1" alt="Casal sorrindo juntos">
  <ul>
    <li>Descobrir novas maneiras de demonstrar amor e carinho.</li>
    <li>Fortalecer a confiança e a cumplicidade.</li>
    <li>Transformar a rotina em momentos especiais.</li>
    <li>Melhorar a comunicação e a conexão emocional.</li>
  </ul>
</section>

<!-- Como Funciona -->
<section>
  <h2>Como Funciona</h2>
  <img src="https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e" alt="Casal caminhando juntos">
  <p>Cada desafio foi criado para ser simples, prático e altamente eficaz.  
  Você terá atividades diárias que ajudam a redescobrir o amor e fortalecer os laços do relacionamento.</p>
</section>

<!-- Depoimentos com carrossel -->
<section>
  <h2>Depoimentos</h2>
  <div class="carousel">
    <div class="carousel-inner" id="carouselInner">
      <div class="carousel-item">
        <img src="https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e" alt="Casal apaixonado sorrindo">
        <p><em>"Nunca pensei que pequenos gestos fariam tanta diferença. Nossa relação nunca esteve tão forte!"</em> – Mariana, 29 anos</p>
      </div>
      <div class="carousel-item">
        <img src="https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e" alt="Casal feliz sorrindo">
        <p><em>"Estamos mais unidos e felizes. Foi o melhor investimento que fizemos no nosso relacionamento."</em> – Rafael, 36 anos</p>
      </div>
    </div>
    <div class="carousel-controls">
      <span onclick="prevSlide()">&#10094;</span>
      <span onclick="nextSlide()">&#10095;</span>
    </div>
  </div>
</section>

<!-- Oferta Especial -->
<section id="oferta" class="oferta">
  <h2>Oferta Especial</h2>
  <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f" alt="Ebook sobre relacionamentos em tablet">
  <p>De <s>R$109,99</s> por apenas:</p>
  <h1>R$9,99</h1>
  <p>Receba agora mesmo o ebook completo e comece hoje a transformar seu relacionamento.</p>
  <p>Oferta termina em: <span id="contador"></span></p>
  <a href="#" class="btn">Quero Meu Ebook Agora!</a>
</section>

<!-- Garantia -->
<section>
  <h2>Garantia Total</h2>
  <img src="https://images.unsplash.com/photo-1605902711622-cfb43c44367f" alt="Selo de garantia">
  <p>Se em até 7 dias você não sentir melhorias no seu relacionamento aplicando os desafios, devolvemos 100% do seu dinheiro.</p>
</section>

<!-- Rodapé -->
<footer>
  <p>&copy; 2025 Seu Produto Digital. Todos os direitos reservados.</p>
</footer>

<script>
  // Contador regressivo
  let deadline = new Date().getTime() + 48*60*60*1000;
  let x = setInterval(function() {
    let now = new Date().getTime();
    let t = deadline - now;
    let h = Math.floor((t%(1000*60*60*24))/(1000*60*60));
    let m = Math.floor((t%(1000*60*60))/(1000*60));
    let s = Math.floor((t%(1000*60))/1000);
    document.getElementById("contador").innerHTML = h + "h " + m + "m " + s + "s";
    if(t < 0) { clearInterval(x); document.getElementById("contador").innerHTML = "Oferta Expirada"; }
  }, 1000);

  // Carrossel de depoimentos
  let index = 0;
  const slides = document.getElementById("carouselInner");
  function nextSlide() {
    index = (index + 1) % slides.children.length;
    slides.style.transform = `translateX(-${index * 100}%)`;
  }
  function prevSlide() {
    index = (index - 1 + slides.children.length) % slides.children.length;
    slides.style.transform = `translateX(-${index * 100}%)`;
  }
</script>

</body>
</html>
