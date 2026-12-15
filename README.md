<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Moja prodavnica odeće</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #f2f2f2;
      color: #222;
    }
    header {
      background-color: #333;
      color: white;
      text-align: center;
      padding: 20px;
    }
    nav {
      background-color: #555;
      text-align: center;
      padding: 12px;
    }
    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-size: 15px;
    }
    .uvod {
      text-align: center;
      padding: 25px;
      background-color: white;
    }
    .uvod h2 {
      color: #333;
    }
    .proizvodi {
      padding: 20px;
      text-align: center;
    }
    .proizvodi h2 {
      margin-bottom: 20px;
    }
    .kartica {
      display: inline-block;
      background-color: white;
      width: 210px;
      margin: 10px;
      padding: 12px;
      border: 1px solid #ddd;
      vertical-align: top;
    }
    .kartica img {
      width: 100%;
      height: 190px;
      object-fit: cover;
    }
    .kartica h3 {
      margin: 10px 0;
    }
    .kartica p {
      color: #555;
    }
    button {
      background-color: #333;
      color: white;
      border: none;
      padding: 10px 15px;
      cursor: pointer;
    }
    button:hover {
      background-color: #777;
    }
    #korpa {
      background-color: white;
      margin: 20px;
      padding: 20px;
      text-align: center;
    }
    footer {
      background-color: #333;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 25px;
    }
  </style>
</head>
<body>

  <header>
    <h1>MOJA PRODAVNICA ODEĆE</h1>
    <p>Dobrodošli u moju online prodavnicu!</p>
  </header>

  <nav>
    <a href="#pocetna">Početna</a>
    <a href="#proizvodi">Proizvodi</a>
    <a href="#korpa">Korpa</a>
    <a href="#kontakt">Kontakt</a>
  </nav>

  <section class="uvod" id="pocetna">
    <h2>Odeća za svaki dan</h2>
    <p>Ovde možete pronaći majice, dukseve, pantalone i još mnogo toga.</p>
  </section>

  <section class="proizvodi" id="proizvodi">
    <h2>Naši proizvodi</h2>

    <div class="kartica">
      <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500" alt="Bela majica">
      <h3>Bela majica</h3>
      <p>Cena: 1.500 RSD</p>
      <button onclick="dodaj('Bela majica', 1500)">Dodaj u korpu</button>
    </div>

    <div class="kartica">
      <img src="https://images.unsplash.com/photo-1556821840-3a63f95609a7?w=500" alt="Duks">
      <h3>Crni duks</h3>
      <p>Cena: 3.500 RSD</p>
      <button onclick="dodaj('Crni duks', 3500)">Dodaj u korpu</button>
    </div>

    <div class="kartica">
      <img src="https://images.unsplash.com/photo-1542272604-787c3835535d?w=500" alt="Farmerke">
      <h3>Farmerke</h3>
      <p>Cena: 4.000 RSD</p>
      <button onclick="dodaj('Farmerke', 4000)">Dodaj u korpu</button>
    </div>

    <div class="kartica">
      <img src="https://images.unsplash.com/photo-1548126032-079a0fb0099d?w=500" alt="Jakna">
      <h3>Jakna</h3>
      <p>Cena: 6.000 RSD</p>
      <button onclick="dodaj('Jakna', 6000)">Dodaj u korpu</button>
    </div>
  </section>

  <section id="korpa">
    <h2>Korpa</h2>
    <ul id="stavke"></ul>
    <h3>Ukupno: <span id="ukupno">0</span> RSD</h3>
    <button onclick="obrisi()">Isprazni korpu</button>
  </section>

  <footer id="kontakt">
    <p>Kontakt: mojaprodavnica@gmail.com</p>
    <p>© 2026 Moja prodavnica odeće</p>
  </footer>

  <script>
    let ukupnaCena = 0;

    function dodaj(naziv, cena) {
      let stavka = document.createElement("li");
      stavka.textContent = naziv + " - " + cena + " RSD";
      document.getElementById("stavke").appendChild(stavka);

      ukupnaCena = ukupnaCena + cena;
      document.getElementById("ukupno").textContent = ukupnaCena;
    }

    function obrisi() {
      document.getElementById("stavke").innerHTML = "";
      ukupnaCena = 0;
      document.getElementById("ukupno").textContent = ukupnaCena;
    }
  </script>

</body>
</html>
