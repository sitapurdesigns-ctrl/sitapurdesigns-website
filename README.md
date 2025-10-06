<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sitapur Designs | Vinayak Dixit</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Poppins", sans-serif;
    }
    body {
      background-color: #0d0d0d;
      color: #fff;
    }
    header {
      background: linear-gradient(90deg, #ff007f, #ff66b3);
      text-align: center;
      padding: 30px 10px;
    }
    header h1 {
      font-size: 2.2rem;
      font-weight: 700;
    }
    header p {
      font-size: 1.1rem;
      opacity: 0.9;
    }
    nav {
      background-color: #1a1a1a;
      text-align: center;
      padding: 10px 0;
    }
    nav a {
      color: #ff66b3;
      text-decoration: none;
      margin: 0 15px;
      font-weight: 600;
      transition: 0.3s;
    }
    nav a:hover {
      color: #fff;
    }
    section {
      padding: 40px 20px;
      max-width: 900px;
      margin: auto;
    }
    h2 {
      color: #ff66b3;
      text-align: center;
      margin-bottom: 20px;
    }
    .gallery {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
    }
    .gallery img {
      width: 250px;
      border-radius: 12px;
      transition: 0.3s;
      box-shadow: 0 0 10px rgba(255, 0, 128, 0.4);
    }
    .gallery img:hover {
      transform: scale(1.05);
    }
    ul {
      list-style: none;
      text-align: center;
    }
    ul li {
      margin: 10px 0;
      font-size: 1.1rem;
    }
    footer {
      background: #111;
      text-align: center;
      padding: 15px;
      margin-top: 30px;
      font-size: 0.9rem;
      color: #aaa;
    }
    .contact a {
      color: #ff66b3;
      text-decoration: none;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <header>
    <h1>✨ Sitapur Designs ✨</h1>
    <p>by <b>Vinayak Dixit</b> — Graphics Designer & App Developer</p>
  </header>

  <nav>
    <a href="#home">Home</a>
    <a href="#gallery">Gallery</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>

  <section id="home">
    <h2>Welcome</h2>
    <p style="text-align:center;">
      We design stunning <b>Visiting Cards, Wedding Cards, Posters</b> and more.<br />
      Make your brand & moments shine with creative design.
    </p>
  </section>

  <section id="gallery" class="gallery">
    <h2>Our Work</h2>
    <img src="visiting-card-sample.jpg" alt="Visiting Card" />
    <img src="wedding-card-sample.jpg" alt="Wedding Card" />
    <img src="poster-sample.jpg" alt="Poster" />
  </section>

  <section id="services">
    <h2>Services & Pricing</h2>
    <ul>
      <li>🎨 Visiting Card Design — ₹199</li>
      <li>💌 Wedding Card Design — ₹499</li>
      <li>🖼️ Poster / Banner Design — ₹299</li>
      <li>⚙️ Logo Design — ₹399</li>
      <li>📱 App UI / Icon Design — ₹499</li>
    </ul>
  </section>

  <section id="contact" class="contact">
    <h2>Contact Us</h2>
    <p style="text-align:center;">
      📞 <b>WhatsApp:</b> <a href="https://wa.me/917880726097">7880726097</a><br />
      📧 <b>Email:</b> <a href="mailto:sitapurdesigns@gmail.com">sitapurdesigns@gmail.com</a><br />
      📸 <b>Instagram:</b> <a href="https://instagram.com/sitapur_designs">@sitapur_designs</a>
    </p>
  </section>

  <footer>
    © 2025 Sitapur Designs | Created by Vinayak Dixit
  </footer>
</body>
</html>
