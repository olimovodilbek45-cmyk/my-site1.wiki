
<!doctype html>
<html lang="uz">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Men yaratgan sayt</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1>Salom! Bu mening birinchi sayt</h1>
      <nav>
        <a href="#home">Bosh sahifa</a>
        <a href="#about">Haqida</a>
        <a href="#contact">Kontakt</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section id="home">
      <h2>Xush kelibsiz</h2>
      <p>Bu oddiy HTML/CSS/JS misoli.</p>
      <button id="magicBtn">Bos</button>
    </section>

    <section id="about">
      <h2>Haqida</h2>
      <p>Bu bo‘lim loyihaning qisqacha tavsifi uchun.</p>
    </section>

    <section id="contact">
      <h2>Kontakt</h2>
      <form id="contactForm">
        <label>Ism: <input type="text" name="name" required></label>
        <label>Email: <input type="email" name="email" required></label>
        <button type="submit">Yuborish</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      © <span id="year"></span> Mening Saytim
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>

