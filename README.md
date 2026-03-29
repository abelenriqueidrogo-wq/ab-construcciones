[index.html](https://github.com/user-attachments/files/26334355/index.html)

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AB Construcciones</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #000000;
      color: #ffffff;
    }

    header {
      background: #000000;
      padding: 40px 20px;
      text-align: center;
      border-bottom: 3px solid #facc15;
    }

    header h1 {
      margin: 0;
      font-size: 2.5em;
      color: #facc15;
    }

    nav {
      background-color: #111111;
      padding: 15px;
      text-align: center;
    }

    nav a {
      color: #ffffff;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover {
      color: #facc15;
    }

    section {
      padding: 50px 20px;
      max-width: 1100px;
      margin: auto;
    }

    h2 {
      color: #facc15;
    }

    .services, .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: #1a1a1a;
      padding: 20px;
      border-radius: 15px;
      border: 1px solid #333;
      transition: transform 0.3s;
    }

    .card:hover {
      transform: translateY(-5px);
      border-color: #facc15;
    }

    .btn {
      display: inline-block;
      margin-top: 15px;
      padding: 12px 18px;
      background-color: #facc15;
      color: #000000;
      text-decoration: none;
      border-radius: 8px;
      font-weight: bold;
    }

    .btn:hover {
      background-color: #eab308;
    }

    /* BOTÓN WHATSAPP */
    .whatsapp-float {
      position: fixed;
      width: 60px;
      height: 60px;
      bottom: 20px;
      right: 20px;
      background-color: #25D366;
      color: white;
      border-radius: 50%;
      text-align: center;
      font-size: 30px;
      box-shadow: 2px 2px 10px rgba(0,0,0,0.3);
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
    }

    footer {
      background-color: #000000;
      text-align: center;
      padding: 20px;
      border-top: 2px solid #facc15;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 1.8em;
      }

      nav a {
        display: block;
        margin: 10px 0;
      }
    }

  </style>
</head>
  <meta name="google-site-verification" content="oLpdEME1s7RgyJsxNiuRY7zWpbvaKlDmcHKL-iWVVlI" />
</head>
<body>

<header>
  <img src="logo.png" alt="Logo AB Construcciones" style="width:120px; margin-bottom:10px;">
  <h1>AB Construcciones</h1>
  <p>Construcción, remodelación y acabados profesionales</p>
</header>

<nav>
  <a href="#inicio">Inicio</a>
  <a href="#servicios">Servicios</a>
  <a href="#galeria">Galería</a>
  <a href="#contacto">Contacto</a>
</nav>

<section id="inicio">
  <h2>Bienvenido</h2>
  <p>Especialistas en construcción y remodelaciones. Trabajos garantizados con responsabilidad y calidad.</p>
</section>

<section id="servicios">
  <h2>Servicios</h2>
  <div class="services">
    <div class="card">
      <h3>Construcción</h3>
      <p>Casas y obras desde cero.</p>
    </div>
    <div class="card">
      <h3>Remodelaciones</h3>
      <p>Renovamos tus espacios.</p>
    </div>
    <div class="card">
      <h3>Acabados</h3>
      <p>Detalles profesionales.</p>
    </div>
  </div>
</section>

<section id="galeria">
  <h2>Galería</h2>
  <div class="gallery">
    <div class="card">Proyecto 1</div>
    <div class="card">Proyecto 2</div>
    <div class="card">Proyecto 3</div>
  </div>
</section>

<section id="contacto">
  <h2>Contacto</h2>
  <p>Solicita tu cotización sin compromiso</p>
  <a class="btn" href="https://wa.me/51963792338" target="_blank">Escribir por WhatsApp</a>
</section>

<footer>
  <p>© 2026 AB Construcciones</p>
</footer>

<a href="https://wa.me/51963792338" class="whatsapp-float" target="_blank">💬</a>

</body>
</html>
