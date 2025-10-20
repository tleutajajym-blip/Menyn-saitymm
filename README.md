# Menyn-saitymm
<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Менің сайтым</title>
  <style>
    body { font-family: sans-serif; margin: 20px; }
    nav a { margin: 10px; text-decoration: none; }
    section { margin-top: 40px; }
  </style>
</head>
<body>
  <nav>
    <a href="#basty">Басты бет</a>
    <a href="#baylanys">Байланыс</a>
  </nav>

  <section id="basty">
    <h1>Сәлем! Бұл менің сайтым 👋</h1>
    <p>Мұнда мен өзім туралы жазамын.</p>
  </section>

  <section id="baylanys">
    <h2>Байланыс</h2>
    <form>
      <label>Аты-жөніңіз:</label><br>
      <input type="text" required><br><br>

      <label>Электронды пошта:</label><br>
      <input type="email" required><br><br>

      <label>Хабарлама:</label><br>
      <textarea rows="3" required></textarea><br><br>

      <button type="submit">Жіберу</button>
    </form>
  </section>
</body>
</html>
