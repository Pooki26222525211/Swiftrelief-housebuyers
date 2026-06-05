<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Swift Relief House Buyers</title>  
  
<style>  
* {  
    margin: 0;  
    padding: 0;  
    box-sizing: border-box;  
    font-family: Arial, sans-serif;  
}  
  
body {  
    background: #f8f8f8;  
    color: #333;  
}  
  
header {  
    background: #111;  
    color: white;  
    padding: 20px 8%;  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
}  
  
.logo {  
    font-size: 1.8rem;  
    font-weight: bold;  
    color: gold;  
}  
  
nav a {  
    color: white;  
    text-decoration: none;  
    margin-left: 25px;  
}  
  
.hero {  
    min-height: 90vh;  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    text-align: center;  
    padding: 50px 8%;  
    background: linear-gradient(rgba(0,0,0,.65), rgba(0,0,0,.65)),  
    url("https://images.unsplash.com/photo-1568605114967-8130f3a36994?auto=format&fit=crop&w=1600&q=80");  
    background-size: cover;  
    background-position: center;  
    color: white;  
}  
  
.hero-content {  
    max-width: 700px;  
}  
  
.hero h1 {  
    font-size: 3.5rem;  
    margin-bottom: 20px;  
}  
  
.hero p {  
    font-size: 1.2rem;  
    margin-bottom: 30px;  
}  
  
.cta-btn {  
    background: gold;  
    color: black;  
    padding: 15px 35px;  
    text-decoration: none;  
    border-radius: 8px;  
    font-weight: bold;  
    transition: .3s;  
}  
  
.cta-btn:hover {  
    background: #ffd700;  
    transform: translateY(-2px);  
}  
  
.section {  
    padding: 80px 8%;  
}  
  
.section-title {  
    text-align: center;  
    font-size: 2.5rem;  
    margin-bottom: 50px;  
}  
  
.features {  
    display: grid;  
    grid-template-columns: repeat(auto-fit,minmax(250px,1fr));  
    gap: 30px;  
}  
  
.feature-card {  
    background: white;  
    padding: 30px;  
    border-radius: 10px;  
    box-shadow: 0 5px 15px rgba(0,0,0,.08);  
    text-align: center;  
}  
  
.feature-card h3 {  
    margin-bottom: 15px;  
    color: #111;  
}  
  
.process {  
    display: flex;  
    flex-wrap: wrap;  
    gap: 25px;  
    justify-content: center;  
}  
  
.step {  
    background: white;  
    width: 300px;  
    padding: 30px;  
    text-align: center;  
    border-radius: 10px;  
    box-shadow: 0 5px 15px rgba(0,0,0,.08);  
}  
  
.lead-form {  
    background: #111;  
    color: white;  
    text-align: center;  
}  
  
form {  
    max-width: 500px;  
    margin: auto;  
}  
  
input {  
    width: 100%;  
    padding: 15px;  
    margin-bottom: 15px;  
    border: none;  
    border-radius: 6px;  
}  
  
button {  
    width: 100%;  
    padding: 15px;  
    background: gold;  
    border: none;  
    font-weight: bold;  
    cursor: pointer;  
    border-radius: 6px;  
}  
  
button:hover {  
    background: #ffd700;  
}  
  
footer {  
    background: #000;  
    color: white;  
    text-align: center;  
    padding: 25px;  
}  
  
@media(max-width:768px) {  
    .hero h1 {  
        font-size: 2.5rem;  
    }  
  
    nav {  
        display: none;  
    }  
}  
</style>  
</head>  
<body>  
  
<header>  
    <div class="logo">Swift Relief House Buyers</div>  
  
    <nav>  
        <a href="#about">About</a>  
        <a href="#process">Process</a>  
        <a href="#offer">Get Offer</a>  
    </nav>  
</header>  
  
<section class="hero">  
    <div class="hero-content">  
        <h1>Sell Your House Fast For Cash</h1>  
  
        <p>  
            No Repairs. No Commissions. No Waiting.  
            Get a Fair Cash Offer Today.  
        </p>  
  
        <a href="#offer" class="cta-btn">  
            Get My Cash Offer  
        </a>  
    </div>  
</section>  
  
<section class="section">  
    <h2 class="section-title">Why Homeowners Choose Us</h2>  
  
    <div class="features">  
  
        <div class="feature-card">  
            <h3>Fast Closings</h3>  
            <p>Close in as little as 7 days.</p>  
        </div>  
  
        <div class="feature-card">  
            <h3>No Repairs Needed</h3>  
            <p>We buy houses in any condition.</p>  
        </div>  
  
        <div class="feature-card">  
            <h3>No Fees</h3>  
            <p>No commissions or hidden costs.</p>  
        </div>  
  
        <div class="feature-card">  
            <h3>Stress Free</h3>  
            <p>Simple process from start to finish.</p>  
        </div>  
  
    </div>  
</section>  
  
<section class="section" id="process">  
    <h2 class="section-title">How It Works</h2>  
  
    <div class="process">  
  
        <div class="step">  
            <h3>1. Submit Property</h3>  
            <p>Tell us about your house.</p>  
        </div>  
  
        <div class="step">  
            <h3>2. Get An Offer</h3>  
            <p>We'll evaluate and send a cash offer.</p>  
        </div>  
  
        <div class="step">  
            <h3>3. Choose Closing Date</h3>  
            <p>Pick the timeline that works for you.</p>  
        </div>  
  
    </div>  
</section>  
  
<section class="section" id="about">  
    <h2 class="section-title">About Swift Relief House Buyers</h2>  
  
    <p style="max-width:800px;margin:auto;text-align:center;font-size:1.1rem;">  
        We help homeowners sell quickly without repairs,  
        agent commissions, or lengthy listings. Our goal is  
        to provide fair offers and a smooth selling experience.  
    </p>  
</section>  
  
<section class="section lead-form" id="offer">  
    <h2 class="section-title">Get Your Cash Offer</h2>  
  
    <form>  
        <input type="text" placeholder="Full Name" required>  
  
        <input type="email" placeholder="Email Address" required>  
  
        <input type="tel" placeholder="Phone Number" required>  
  
        <input type="text" placeholder="Property Address" required>  
  
        <button type="submit">  
            Get My Offer  
        </button>  
    </form>  
</section>  
  
<footer>  
    <p>© 2026 Swift Relief House Buyers. All Rights Reserved.</p>  
</footer>  
  
</body>  
</html>  
