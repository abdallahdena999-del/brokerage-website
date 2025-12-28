<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>General Brokerage Services</title>
  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      margin: 0;
      padding: 0;
      background: #f4f4f4;
      color: #333;
    }
    header {
      background: #0f172a;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    nav a {
      color: #fff;
      margin: 0 10px;
      text-decoration: none;
      font-weight: bold;
    }
    .container {
      padding: 30px;
      max-width: 1000px;
      margin: auto;
      background: #fff;
    }
    h2 {
      color: #0f172a;
    }
    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
    }
    .card {
      padding: 20px;
      border: 1px solid #ddd;
      border-radius: 8px;
      background: #fafafa;
    }
    footer {
      background: #0f172a;
      color: #fff;
      text-align: center;
      padding: 15px;
      margin-top: 30px;
    }
    button, input, textarea {
      background: #2563eb;
      color: #fff;
      border: none;
      padding: 10px 15px;
      border-radius: 5px;
      cursor: pointer;
      margin-top: 5px;
    }
    button:hover, input:hover, textarea:hover {
      background: #1d4ed8;
    }
    input, textarea {
      width: 100%;
      color: #333;
      padding: 10px;
      margin-bottom: 10px;
    }
    .whatsapp {
      margin-top: 15px;
      display: inline-block;
      text-decoration: none;
      background: #25D366;
      color: #fff;
      padding: 10px 20px;
      border-radius: 5px;
    }
  </style>
</head>
<body>

  <header>
    <h1>General Brokerage Services</h1>
    <p>Connecting Buyers and Sellers Across Markets</p>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="container">
    <section id="about">
      <h2>About Us</h2>
      <p>
        We are a general brokerage business, facilitating transactions between buyers
        and sellers in various markets. We handle negotiation, coordination, and ensure
        smooth deals for all parties involved, providing trust and professionalism.
      </p>
    </section>

    <section id="services">
      <h2>Our Services</h2>
      <div class="services">
        <div class="card">Buyer & Seller Matching</div>
        <div class="card">Price Negotiation</div>
        <div class="card">Transaction Coordination</div>
        <div class="card">Market Research & Sourcing</div>
        <div class="card">Consulting & Advice</div>
      </div>
    </section>

    <section id="contact">
      <h2>Contact Us</h2>
      <form action="mailto:abdallahdena999@gmail.com" method="post" enctype="text/plain">
        <input type="text" name="name" placeholder="Your Name" required />
        <input type="email" name="email" placeholder="Your Email" required />
        <textarea name="message" placeholder="Your Message" rows="5" required></textarea>
        <button type="submit">Send Message</button>
      </form>
      <a class="whatsapp" href="https://wa.me/254758556337" target="_blank">Chat on WhatsApp</a>
    </section>
  </div>

  <footer>
    <p>&copy; 2025 General Brokerage Services. All rights reserved.</p>
  </footer>

</body>
</html>
