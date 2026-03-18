<!DOCTYPE html>
<html>
<head>
  <title>MUEL</title>

  <style>
    body {
      margin: 0;
      font-family: Arial;
      background: linear-gradient(black, #111);
      color: white;
      text-align: center;
    }

    header {
      padding: 30px;
      font-size: 40px;
      font-weight: bold;
    }

    .produtos {
      display: flex;
      justify-content: center;
      gap: 20px;
      padding: 20px;
      flex-wrap: wrap;
    }

    .card {
      background: #222;
      padding: 15px;
      border-radius: 15px;
      width: 220px;
      transition: 0.3s;
    }

    .card:hover {
      transform: scale(1.05);
    }

    .card img {
      width: 100%;
      border-radius: 10px;
    }

    .botao {
      display: inline-block;
      margin-top: 10px;
      padding: 10px;
      background: green;
      color: white;
      text-decoration: none;
      border-radius: 8px;
    }

    .botao:hover {
      background: limegreen;
    }
  </style>
</head>

<body>

<header> MUEL </header>
<p>Roupas exclusivas para se destacar no Roblox</p>

<div class="produtos">

  <div class="card">
    <img src="https://via.placeholder.com/200">
    <h3>Camisa MUEL</h3>
    <p>10 Robux</p>
    <a class="botao" href="LINK_DO_ROBLOX" target="_blank">Comprar</a>
  </div>

  <div class="card">
    <img src="https://via.placeholder.com/200">
    <h3>Calça MUEL</h3>
    <p>8 Robux</p>
    <a class="botao" href="LINK_DO_ROBLOX" target="_blank">Comprar</a>
  </div>

</div>

</body>
</html>
