# malindeal

<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MalinDeal - Les bons plans au meilleur prix</title>
  <meta name="description" content="Découvrez les meilleurs bons plans, promotions et réductions avec MalinDeal.">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f4f6fa;
      color: #222;
    }

    header {
      background: #14213d;
      color: white;
      padding: 22px 15px;
      text-align: center;
    }

    header h1 {
      font-size: 32px;
    }

    header span {
      color: #ffb703;
    }

    header p {
      margin-top: 8px;
      color: #ddd;
    }

    nav {
      background: #20365e;
      padding: 14px;
      text-align: center;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 12px;
      font-weight: bold;
    }

    .hero {
      background: #ffb703;
      text-align: center;
      padding: 45px 20px;
    }

    .hero h2 {
      font-size: 29px;
      margin-bottom: 12px;
    }

    .hero p {
      font-size: 17px;
    }

    .container {
      max-width: 1000px;
      margin: 30px auto;
      padding: 0 15px;
    }

    .container h2 {
      margin-bottom: 20px;
    }

    .deals {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .deal {
      background: white;
      border-radius: 12px;
      padding: 22px;
      box-shadow: 0 3px 12px #00000012;
    }

    .deal h3 {
      color: #14213d;
      margin-bottom: 12px;
    }

    .deal p {
      color: #555;
      margin-bottom: 15px;
    }

    .price {
      color: #e63946;
      font-size: 22px;
      font-weight: bold;
      margin-bottom: 15px;
    }

    .deal a {
      display: inline-block;
      background: #14213d;
      color: white;
      padding: 11px 17px;
      border-radius: 7px;
      text-decoration: none;
    }

    .deal a:hover {
      background: #ffb703;
      color: #14213d;
    }

    footer {
      background: #14213d;
      color: white;
      text-align: center;
      padding: 25px;
      margin-top: 40px;
    }
  </style>
</head>

<body>

  <header>
    <h1>Malin<span>Deal</span></h1>
    <p>Les bons plans pour acheter malin !</p>
  </header>

  <nav>
    <a href="#accueil">Accueil</a>
    <a href="#bonsplans">Bons plans</a>
    <a href="#contact">Contact</a>
  </nav>

  <section class="hero" id="accueil">
    <h2>Bienvenue sur MalinDeal !</h2>
    <p>Découvre les meilleures offres et économise sur tes achats.</p>
  </section>

  <main class="container" id="bonsplans">
    <h2>🔥 Nos bons plans</h2>

    <div class="deals">

      <article class="deal">
        <h3>Électronique</h3>
        <p>Retrouve les bonnes affaires sur les produits high-tech.</p>
        <div class="price">Bons plans</div>
        <a href="#contact">Découvrir</a>
      </article>

      <article class="deal">
        <h3>Maison</h3>
        <p>Équipe ta maison au meilleur prix.</p>
        <div class="price">Bons plans</div>
        <a href="#contact">Découvrir</a>
      </article>

      <article class="deal">
        <h3>Mode</h3>
        <p>Découvre les offres sur les vêtements et accessoires.</p>
        <div class="price">Bons plans</div>
        <a href="#contact">Découvrir</a>
      </article>

    </div>
  </main>

  <footer id="contact">
    <p>© 2026 MalinDeal - Tous droits réservés.</p>
    <p>Les bons plans pour acheter malin !</p>
  </footer>

</body>
</html>
