# PHOTOGRAPHY
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi Galería</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #111;
      color: white;
      overflow-x: hidden;
    }

    /* Portada */
    .portada {
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #ff0047, #2c34ff);
      animation: fondo 10s infinite alternate;
      text-align: center;
    }

    .portada h1 {
      font-size: 4rem;
      text-transform: uppercase;
      letter-spacing: 5px;
      background: linear-gradient(90deg, #fff, #ffcc00, #ff0047);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: brillo 3s infinite linear;
    }

    @keyframes fondo {
      from { filter: hue-rotate(0deg); }
      to { filter: hue-rotate(360deg); }
    }

    @keyframes brillo {
      from { background-position: 0%; }
      to { background-position: 200%; }
    }

    /* Galería */
    .galeria {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 15px;
      padding: 50px;
      background: #181818;
    }

    .galeria img {
      width: 100%;
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.5);
      transition: transform 0.3s;
    }

    .galeria img:hover {
      transform: scale(1.05);
    }
  </style>
</head>
<body>

  <!-- Portada -->
  <section class="portada">
    <h1>Mi Galería</h1>
  </section>

  <!-- Galería -->
  <section class="galeria">
    <img src="https://picsum.photos/500/300?random=1" alt="foto 1">
    <img src="https://picsum.photos/500/300?random=2" alt="foto 2">
    <img src="https://picsum.photos/500/300?random=3" alt="foto 3">
    <img src="https://picsum.photos/500/300?random=4" alt="foto 4">
    <img src="https://picsum.photos/500/300?random=5" alt="foto 5">
  </section>

</body>
</html>
