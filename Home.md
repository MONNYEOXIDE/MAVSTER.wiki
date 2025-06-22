Welcome to the MAVSTER wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Smith & Partners Law Firm</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      line-height: 1.6;
      color: #333;
    }

    header {
      background-color: #111;
      color: #fff;
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 1.5rem;
      font-weight: bold;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 1.5rem;
      margin: 0;
      padding: 0;
    }

    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: bold;
    }

    .hero {
      background: #ececec;
      padding: 4rem 2rem;
      text-align: center;
    }

    .hero h1 {
      font-size: 2.5rem;
      margin-bottom: 1rem;
    }

    .btn {
      display: inline-block;
      margin-top: 1rem;
      padding: 0.75rem 1.5rem;
      background: #004aad;
      color: #fff;
      text-decoration: none;
      border-radius: 5px;
    }

    section {
      padding: 3rem 2rem;
    }

    h2 {
      margin-bottom: 1rem;
      color: #004aad;
    }

    .services {
      list-style: none;
      padding: 0;
      display: grid;
      gap: 1rem;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    }

    form {
      max-width: 500px;
      margin: auto;
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    form input, form textarea {
      padding: 0.75rem;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 1rem;
    }

    form button {
      background: #004aad;
      color: white;
      border: none;
      padding: 0.75rem;
      cursor: pointer;
      border-radius: 5px;
      font-size: 1rem;
    }

    footer {
      text-align: center;
      padding: 2rem;
      background: #111;
      color: #fff;
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">Smith & Partners</div>
    <nav>
      <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#practice">Practice Areas</a></li>
        <li><a href="#team">Our Team</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section class="hero">
    <h1>Your Trusted Legal Advisors</h1>
    <p>Over 30 years of experience in criminal, civil, and corporate law.</p>
    <a href="#contact" class="btn">Schedule a Consultation</a>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>Smith & Partners is a full-service law firm committed to delivering exceptional legal services across a wide range of practice areas.</p>
  </section>

  <section id="practice">
    <h2>Practice Areas</h2>
    <ul class="services">
      <li>Criminal Defense</li>
      <li>Family Law</li>
      <li>Corporate Law</li>
      <li>Real Estate</li>
    </ul>
  </section>

  <section id="team">
    <h2>Our Team</h2>
    <p>Meet our experienced attorneys who are here to fight for your rights.</p>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <form id="contactForm">
      <input type="text" placeholder="Your Name" required />
      <input type="email" placeholder="Your Email" required />
      <textarea placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2025 Smith & Partners Law Firm. All rights reserved.</p>
  </footer>

  <script>
    document.getElementById('contactForm').addEventListener('submit', function(e) {
      e.preventDefault();
      alert("Thank you for your message! We'll get back to you shortly.");
    });
  </script>
</body>
</html>

