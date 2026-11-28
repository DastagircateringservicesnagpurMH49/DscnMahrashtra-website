<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#100d09">

<title>DCSN | Dastagir Catering Service Nagpur</title>

<meta name="description" content="Premium Indian, Mughlai, Arabian, Chinese, Italian and Mexican catering in Nagpur.">

<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
* {
margin:0;
padding:0;
box-sizing:border-box;
}

html {
scroll-behavior:smooth;
}

body {
background:#100d09;
color:white;
font-family:'Poppins',sans-serif;
}

:root {
--gold:#d6ad60;
}

header {
position:sticky;
top:0;
z-index:100;
background:#100d09;
padding:16px 7%;
display:flex;
justify-content:space-between;
align-items:center;
border-bottom:1px solid #604a27;
}

.logo {
font:700 26px 'Cinzel',serif;
color:var(--gold);
}

nav {
display:flex;
gap:22px;
}

nav a {
color:white;
text-decoration:none;
font-size:12px;
}

nav a:hover {
color:var(--gold);
}

.menu {
display:none;
background:none;
border:0;
color:var(--gold);
font-size:26px;
}

.hero {
min-height:90vh;
display:flex;
flex-direction:column;
align-items:center;
justify-content:center;
text-align:center;
padding:35px 5%;
background:radial-gradient(ellipse at center,#30200e,#090705 75%);
}

.hero img {
width:min(100%,650px);
max-height:75vh;
object-fit:contain;
border:1px solid var(--gold);
box-shadow:0 15px 55px #000;
}

.btn {
display:inline-block;
margin:12px 5px 0;
padding:14px 27px;
background:var(--gold);
color:#17100a;
text-decoration:none;
font-weight:600;
font-size:13px;
transition:.3s;
}

.btn:hover {
background:white;
transform:translateY(-3px);
}

section {
padding:80px 8%;
}

.title {
text-align:center;
margin-bottom:40px;
}

.title small {
color:var(--gold);
letter-spacing:4px;
}

.title h2 {
font:600 34px 'Cinzel',serif;
margin-top:12px;
}

.title span {
color:var(--gold);
}

.about {
display:grid;
grid-template-columns:1fr 1fr;
gap:40px;
align-items:center;
}

.about img {
width:100%;
border:1px solid var(--gold);
}

.about h2 {
font:600 30px 'Cinzel',serif;
color:var(--gold);
margin-bottom:18px;
}

.about p {
color:#ccc;
font-size:14px;
line-height:1.9;
}

.dark {
background:#19140e;
}

.grid {
display:grid;
grid-template-columns:repeat(3,1fr);
gap:20px;
}

.card {
background:#241c12;
border:1px solid #554020;
overflow:hidden;
transition:.3s;
}

.card:hover {
transform:translateY(-6px);
border-color:var(--gold);
}

.card img {
width:100%;
height:190px;
object-fit:cover;
}

.card h3 {
font:600 18px 'Cinzel',serif;
color:var(--gold);
padding:17px 17px 7px;
}

.card p {
color:#ccc;
font-size:13px;
padding:0 17px 20px;
line-height:1.7;
}

.services {
display:grid;
grid-template-columns:repeat(2,1fr);
gap:18px;
}

.service {
padding:28px;
border:1px solid #604a27;
text-align:center;
}

.service h3 {
font:600 19px 'Cinzel',serif;
color:var(--gold);
margin-bottom:10px;
}

.service p {
color:#ccc;
font-size:13px;
line-height:1.8;
}

.gallery {
display:grid;
grid-template-columns:repeat(3,1fr);
gap:12px;
}

.gallery img {
width:100%;
height:210px;
object-fit:cover;
}

/* CONTACT SECTION */

.contact {
background:#19140e;
text-align:center;
}

.contact p {
color:#ccc;
line-height:2;
font-size:14px;
}

.contact-numbers {
display:flex;
justify-content:center;
align-items:stretch;
flex-wrap:wrap;
gap:20px;
margin-top:30px;
}

.contact-card {
background:#241c12;
border:1px solid var(--gold);
padding:25px 20px;
width:260px;
}

.contact-card h3 {
font:600 19px 'Cinzel',serif;
color:var(--gold);
margin-bottom:12px;
}

.contact-card .number {
color:white;
font-size:17px;
font-weight:600;
margin-bottom:10px;
}

.contact-card .btn {
margin-top:10px;
}

footer {
text-align:center;
padding:30px;
color:#aaa;
font-size:12px;
border-top:1px solid #49371e;
line-height:2;
}

footer span {
color:var(--gold);
}

/* FLOATING WHATSAPP */

.whatsapp {
position:fixed;
right:17px;
bottom:17px;
z-index:200;
background:#25d366;
color:white;
padding:14px 20px;
border-radius:30px;
text-decoration:none;
font-size:13px;
font-weight:bold;
box-shadow:0 5px 20px #0009;
}

@media(max-width:750px) {

header {
padding:14px 5%;
}

.menu {
display:block;
}

nav {
display:none;
position:absolute;
top:60px;
left:0;
width:100%;
background:#100d09;
flex-direction:column;
text-align:center;
padding:20px;
}

nav.active {
display:flex;
}

nav a {
padding:8px;
}

section {
padding:60px 6%;
}

.about {
grid-template-columns:1fr;
}

.grid {
grid-template-columns:repeat(2,1fr);
gap:12px;
}

.card img {
height:145px;
}

.card h3 {
font-size:15px;
}

.card p {
font-size:11px;
}

.gallery {
grid-template-columns:repeat(2,1fr);
}

.gallery img {
height:145px;
}
}

@media(max-width:420px) {

.grid,.services {
grid-template-columns:1fr;
}

.contact-card {
width:100%;
}
}
</style>
</head>

<body>

<header>

<div class="logo">DCSN</div>

<button class="menu" onclick="toggleMenu()">☰</button>

<nav id="nav">
<a href="#home" onclick="closeMenu()">Home</a>
<a href="#about" onclick="closeMenu()">About</a>
<a href="#cuisines" onclick="closeMenu()">Cuisines</a>
<a href="#services" onclick="closeMenu()">Services</a>
<a href="#gallery" onclick="closeMenu()">Gallery</a>
<a href="#contact" onclick="closeMenu()">Contact</a>
</nav>

</header>

<main>

<!-- HOME -->

<section class="hero" id="home">

<img src="dcsn-poster.png" alt="DCSN Dastagir Catering Service Nagpur">

<a class="btn" href="#services">
EXPLORE OUR SERVICES
</a>

<a class="btn" href="#contact">
BOOK YOUR EVENT
</a>

</section>

<!-- ABOUT -->

<section id="about">

<div class="about">

<img src="https://images.unsplash.com/photo-1555244162-803834f70033?w=1000" alt="Catering presentation">

<div>

<h2>A Taste of Excellence</h2>

<p>
Welcome to Dastagir Catering Service Nagpur.
We believe every celebration deserves exceptional food,
beautiful presentation and unforgettable hospitality.
</p>

<br>

<p>
From traditional Indian delicacies to international cuisines,
we bring a world of flavours to your special occasions.
</p>

<br>

<p>
<strong style="color:#d6ad60">Our Promise:</strong>
Quality, taste and memorable experiences.
</p>

</div>

</div>

</section>

<!-- CUISINES -->

<section class="dark" id="cuisines">

<div class="title">
<small>EXPLORE OUR FLAVOURS</small>
<h2>Our <span>Cuisines</span></h2>
</div>

<div class="grid">

<div class="card">
<img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe?w=700" alt="Indian food">
<h3>Indian Cuisine</h3>
<p>Traditional Indian dishes and authentic flavours.</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1544025162-d76694265947?w=700" alt="Mughlai food">
<h3>Mughlai Cuisine</h3>
<p>Royal preparations, aromatic spices and rich flavours.</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=700" alt="Arabian food">
<h3>Arabian Cuisine</h3>
<p>Middle Eastern specialities and delicious grills.</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1563245372-f21724e3856d?w=700" alt="Chinese food">
<h3>Chinese Cuisine</h3>
<p>Popular Asian dishes with bold flavours.</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=700" alt="Italian food">
<h3>Italian Cuisine</h3>
<p>Italian favourites, pasta and classic creations.</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1551504734-5ee1c4a1479b?w=700" alt="Mexican food">
<h3>Mexican Cuisine</h3>
<p>Colourful dishes and vibrant Mexican flavours.</p>
</div>

</div>

</section>

<!-- SERVICES -->

<section id="services">

<div class="title">
<small>MAKE EVERY OCCASION SPECIAL</small>
<h2>Our <span>Services</span></h2>
</div>

<div class="services">

<div class="service">
<h3>Wedding Catering</h3>
<p>Make your special day unforgettable.</p>
</div>

<div class="service">
<h3>Birthday Parties</h3>
<p>Celebrate with delicious food and great hospitality.</p>
</div>

<div class="service">
<h3>Corporate Events</h3>
<p>Professional catering for business occasions.</p>
</div>

<div class="service">
<h3>Private Events</h3>
<p>Personalised catering for your celebrations.</p>
</div>

<div class="service">
<h3>Engagement Ceremonies</h3>
<p>Celebrate beautiful moments with exceptional food.</p>
</div>

<div class="service">
<h3>Special Functions</h3>
<p>Catering for your memorable occasions.</p>
</div>

</div>

</section>

<!-- GALLERY -->

<section id="gallery">

<div class="title">
<small>A FEAST FOR THE EYES</small>
<h2>Food <span>Gallery</span></h2>
</div>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1547592180-85f173990554?w=700" alt="Food presentation" loading="lazy">

<img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=700" alt="Fresh cuisine" loading="lazy">

<img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=700" alt="Prepared meal" loading="lazy">

<img src="https://images.unsplash.com/photo-1515003197210-e0cd7184f8b5?w=700" alt="Food spread" loading="lazy">

<img src="https://images.unsplash.com/photo-1490645935967-10de6ba17061?w=700" alt="Food platter" loading="lazy">

<img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=700" alt="Dining setup" loading="lazy">

</div>

</section>

<!-- CONTACT -->

<section class="contact" id="contact">

<div class="title">
<small>LET'S PLAN YOUR EVENT</small>
<h2>Contact <span>Us</span></h2>
</div>

<p>Looking for exceptional catering in Nagpur?</p>
<p>Tell us about your event and let's make it memorable.</p>

<div class="contact-numbers">

<!-- FIRST WHATSAPP NUMBER -->

<div class="contact-card">

<h3>Contact Number 1</h3>

<p class="number">+91 95958 44962</p>

<a class="btn"
href="https://wa.me/919595844962?text=Hello%20DCSN%2C%20I%20want%20to%20enquire%20about%20catering."
target="_blank"
rel="noopener">

WHATSAPP NOW

</a>

</div>

<!-- SECOND WHATSAPP NUMBER -->

<div class="contact-card">

<h3>Contact Number 2</h3>

<p class="number">+91 70300 01126</p>

<a class="btn"
href="https://wa.me/917030001126?text=Hello%20DCSN%2C%20I%20want%20to%20enquire%20about%20catering."
target="_blank"
rel="noopener">

WHATSAPP NOW

</a>

</div>

</div>

</section>

</main>

<footer>

<p>© 2026 <span>DCSN – Dastagir Catering Service</span></p>

<p>Nagpur, Maharashtra | All Rights Reserved</p>

</footer>

<!-- FLOATING BUTTON GOES TO CONTACT SECTION -->

<a class="whatsapp" href="#contact">
WhatsApp Booking
</a>

<script>

function toggleMenu() {
document.getElementById('nav').classList.toggle('active');
}

function closeMenu() {
document.getElementById('nav').classList.remove('active');
}

</script>

</body>
</html>
