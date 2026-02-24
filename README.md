<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EcoSnap+ | Smart Campus Recycling</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins', sans-serif;
    scroll-behavior:smooth;
}

body{
    background:#f4f9f4;
    color:#2e3d2f;
}

/* NAVIGATION */
nav{
    background:#1f6f4a;
    padding:15px 10%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    position:sticky;
    top:0;
}

nav h2{
    color:white;
}

nav ul{
    list-style:none;
    display:flex;
    gap:20px;
}

nav ul li a{
    color:white;
    text-decoration:none;
    font-size:14px;
}

nav ul li a:hover{
    text-decoration:underline;
}

/* HERO */
header{
    background:linear-gradient(135deg,#3ba55d,#66bb6a);
    color:white;
    text-align:center;
    padding:80px 20px;
}

header h1{
    font-size:42px;
    margin-bottom:15px;
}

section{
    padding:60px 10%;
}

.section-title{
    text-align:center;
    font-size:28px;
    margin-bottom:30px;
    color:#1f6f4a;
}

.card{
    background:white;
    padding:25px;
    border-radius:12px;
    box-shadow:0 4px 12px rgba(0,0,0,0.08);
    margin-bottom:20px;
}

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

/* Packages */
.package{
    background:#e8f5e9;
    padding:25px;
    border-radius:12px;
    text-align:center;
}

.package h3{
    margin-bottom:10px;
}

.price{
    font-size:24px;
    font-weight:bold;
    color:#2e7d32;
    margin:10px 0;
}

/* Testimonial */
.testimonial{
    background:#2e7d32;
    color:white;
    padding:30px;
    border-radius:15px;
}

/* Footer */
footer{
    background:#1f6f4a;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:40px;
}
</style>
</head>
<body>

<!-- NAVIGATION -->
<nav>
<h2>EcoSnap+</h2>
<ul>
<li><a href="#about">About</a></li>
<li><a href="#objective">Objective</a></li>
<li><a href="#how">How It Works</a></li>
<li><a href="#packages">Packages</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

<!-- HERO -->
<header>
<h1>Recycle Smart. Build a Green Campus.</h1>
<p>AI-powered smart recycling system designed for private schools.</p>
</header>

<!-- ABOUT -->
<section id="about">
<h2 class="section-title">What is EcoSnap+?</h2>
<div class="card">
EcoSnap+ is a smart campus recycling service combining AI bins, digital tracking,
rewards, sustainability analytics, and education campaigns.
Students use it for free, while private schools subscribe to the service.
</div>
</section>

<!-- OBJECTIVE -->
<section id="objective">
<h2 class="section-title">Objective</h2>
<div class="card">
Malaysia’s recycling rate is only 33%. EcoSnap+ aims to improve waste segregation
by using AI-powered bins, digital tracking, and EcoPoint rewards to create
measurable and sustainable recycling habits.
</div>
</section>

<!-- HOW IT WORKS -->
<section id="how">
<h2 class="section-title">How It Works</h2>

<div class="grid">
<div class="card">
<h3>Smart Bins</h3>
• Odour-controlled lids<br>
• Separate sections (paper, plastic, cans)<br>
• Fill-level sensors<br>
• Maintenance every 2 months
</div>

<div class="card">
<h3>Digital Rewards</h3>
• Scan QR code<br>
• Earn EcoPoints<br>
• Redeem vouchers & printing credits
</div>

<div class="card">
<h3>Competitions</h3>
• Monthly leaderboard<br>
• Class rewards<br>
• Encourages teamwork
</div>

<div class="card">
<h3>Reporting</h3>
• Monthly recycling reports<br>
• ESG & SDG dashboards<br>
• Accreditation support
</div>
</div>
</section>

<!-- PACKAGES -->
<section id="packages">
<h2 class="section-title">Service Packages</h2>

<div class="grid">

<div class="package">
<h3>First Time Purchase</h3>
<div class="price">RM 1000</div>
6 Years Service<br>
Maintenance Every 2 Months<br>
Insurance & Warranty (6 Years)
</div>

<div class="package">
<h3>Package 1</h3>
<div class="price">RM 1000</div>
3 Years Service<br>
Maintenance Every 2 Months<br>
Insurance (3 Years)
</div>

<div class="package">
<h3>Package 2</h3>
<div class="price">RM 1890</div>
6 Years Service<br>
Maintenance Every 2 Months<br>
Insurance (6 Years)
</div>

</div>
</section>

<!-- TESTIMONIAL -->
<section>
<h2 class="section-title">Testimonial</h2>
<div class="testimonial">
EcoSnap+ improved our campus recycling system significantly.
Students are more engaged, waste segregation is cleaner,
and sustainability reporting is easier and more professional.
</div>
</section>

<!-- CONTACT -->
<section id="contact">
<h2 class="section-title">Target Users</h2>
<div class="card">
Premier learning communities dedicated to nurturing environmentally-conscious future leaders.
</div>
</section>

<footer>
© 2026 EcoSnap+ | School Project Presentation 🌱
</footer>

</body>
</html>
