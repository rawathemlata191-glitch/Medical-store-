<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Akash Pal Nursing & Medical Store</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background-color: #f5f7fa;
      color: #333;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #0a7cff, #084c9e);
      color: white;
      padding: 30px 20px;
      text-align: center;
    }

    nav {
      background: #084c9e;
      display: flex;
      justify-content: center;
      gap: 25px;
      padding: 12px 0;
      flex-wrap: wrap;
    }

    nav a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover {
      text-decoration: underline;
    }

    .container {
      max-width: 1100px;
      margin: auto;
      padding: 20px;
    }

    .hero {
      background: white;
      padding: 40px 20px;
      border-radius: 8px;
      margin-bottom: 30px;
      text-align: center;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }

    .hero h2 {
      margin-top: 0;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      transition: transform 0.2s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    section h2 {
      margin-bottom: 10px;
      color: #084c9e;
    }

    .contact-box {
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }

    .contact-box p {
      margin: 8px 0;
    }

    footer {
      background: #084c9e;
      color: white;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
    }

    /* WhatsApp Button */
    .whatsapp {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #25d366;
      color: white;
      padding: 12px 16px;
      border-radius: 50px;
      text-decoration: none;
      font-weight: bold;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
  </style>
</head>

<body>

  <header>
    <h1>Akash Pal Nursing & Medical Store</h1>
    <p>Your Trusted Healthcare Partner</p>
  </header>

  <nav>
    <a href="#home">Home</a>
    <a href="#services">Services</a>
    <a href="#about">About Us</a>
    <a href="#contact">Contact</a>
  </nav>

  <div class="container">

    <section id="home" class="hero">
      <h2>Welcome</h2>
      <p>
        We provide genuine medicines, nursing supplies, and healthcare products
        at affordable prices. Your health is our priority.
      </p>
      <p><strong>⏰ Open:</strong> 8:00 AM – 10:00 PM (All Days)</p>
    </section>

    <section id="services">
      <h2>Our Services</h2>
      <div class="services">
        <div class="card">
          <h3>All Medicines Available</h3>
          <p>Prescription & over-the-counter medicines from trusted brands.</p>
        </div>
        <div class="card">
          <h3>Nursing Care Products</h3>
          <p>Syringes, bandages, BP machines, nebulizers & more.</p>
        </div>
        <div class="card">
          <h3>Home Delivery</h3>
          <p>Quick and safe delivery of medicines to your doorstep.</p>
        </div>
      </div>
    </section>

    <section id="about" style="margin-top:30px;">
      <h2>About Us</h2>
      <p>
        Akash Pal Nursing & Medical Store is dedicated to providing
        reliable healthcare solutions with genuine medicines and
        professional service to our community.
      </p>
    </section>

    <section id="contact" style="margin-top:30px;">
      <h2>Contact Us</h2>
      <div class="contact-box">
        <p><strong>📍 Address:</strong> Your Shop Address Here</p>
        <p><strong>📞 Phone:</strong> +91-XXXXXXXXXX</p>
        <p><strong>📧 Email:</strong> example@email.com</p>
      </div>
    </section>

  </div>

  <footer>
    <p>© 2026 Akash Pal Nursing & Medical Store. All rights reserved.</p>
  </footer>

  <!-- WhatsApp Button -->
  <a class="whatsapp" href="https://wa.me/91XXXXXXXXXX" target="_blank">
    💬 WhatsApp
  </a>

</body>
</html>
