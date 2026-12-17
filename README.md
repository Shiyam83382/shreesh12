

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0"> 
<title>Modern Creative Website</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #080b18;
    color: white;
}

/* Navbar */
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: rgba(15,20,40,0.9);
    position: sticky;
    top: 0;
    z-index: 100;
    backdrop-filter: blur(15px);
}

.logo {
    font-size: 27px;
    font-weight: bold;
    color: #00e5ff;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 30px;
}

nav ul a {
    color: white;
    text-decoration: none;
    transition: .3s;
}

nav ul a:hover {
    color: #00e5ff;
}

/* Hero */
.hero {
    min-height: 90vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 40px 20px;
    background:
    radial-gradient(circle at 20% 30%, #173d70, transparent 40%),
    radial-gradient(circle at 80% 70%, #491b75, transparent 40%),
    #080b18;
}

.hero-content {
    max-width: 800px;
    animation: fadeUp 1.2s ease;
}

.hero h1 {
    font-size: clamp(40px, 7vw, 75px);
    margin-bottom: 20px;
    line-height: 1.15;
}

.hero h1 span {
    color: #00e5ff;
}

.hero p {
    color: #c2c7d5;
    font-size: 18px;
    line-height: 1.8;
    margin-bottom: 35px;
}

.btn {
    display: inline-block;
    padding: 14px 32px;
    background: linear-gradient(90deg,#00c6ff,#8b5cf6);
    color: white;
    text-decoration: none;
    border-radius: 30px;
    font-weight: bold;
    transition: .3s;
}

.btn:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 30px #00c6ff66;
}

/* Services */
.services {
    padding: 90px 8%;
    text-align: center;
}

.section-title {
    font-size: 40px;
    margin-bottom: 15px;
}

.section-title span {
    color: #00e5ff;
}

.subtitle {
    color: #aab1c5;
    margin-bottom: 50px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 25px;
}

.card {
    background: #141a30;
    border: 1px solid #293451;
    padding: 40px 25px;
    border-radius: 18px;
    transition: .4s;
}

.card:hover {
    transform: translateY(-12px);
    border-color: #00e5ff;
    box-shadow: 0 10px 35px #00e5ff20;
}

.card .icon {
    font-size: 45px;
    margin-bottom: 20px;
}

.card h3 {
    margin-bottom: 15px;
    color: #00e5ff;
}

.card p {
    color: #b5bdd0;
    line-height: 1.7;
}

/* About */
.about {
    padding: 90px 10%;
    text-align: center;
    background: #10162a;
}

.about p {
    max-width: 700px;
    margin: 20px auto 30px;
    line-height: 1.9;
    color: #c2c7d5;
}

/* Contact */
.contact {
    padding: 90px 20px;
    text-align: center;
}

.contact p {
    color: #bdc5d6;
    margin: 20px 0 30px;
}

/* Footer */
footer {
    padding: 25px;
    text-align: center;
    background: #050711;
    color: #929bb0;
}

@keyframes fadeUp {
    from {
        opacity: 0;
        transform: translateY(40px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Mobile */
@media(max-width:600px) {
    nav {
        flex-direction: column;
        gap: 18px;
    }

    nav ul {
        gap: 15px;
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero {
        min-height: 75vh;
    }

    .section-title {
        font-size: 32px;
    }
}
</style>
</head>

<body>

<!-- Navbar -->
<nav>
    <div class="logo">NEXORA.</div>

    <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>

<!-- Hero Section -->
<section class="hero" id="home">
    <div class="hero-content">
        <h1>Build Your <span>Dream</span> Website</h1>

        <p>
            Welcome to our creative world.
            We create beautiful digital experiences
            with modern design and amazing technology.
        </p>

        <a href="#services" class="btn">Explore More →</a>
    </div>
</section>

<!-- Services -->
<section class="services" id="services">

    <h2 class="section-title">
        Our <span>Services</span>
    </h2>

    <p class="subtitle">
        We provide amazing digital solutions.
    </p>

    <div class="cards">

        <div class="card">
            <div class="icon">💻</div>
            <h3>Web Design</h3>
            <p>Beautiful and modern website designs for your business.</p>
        </div>

        <div class="card">
            <div class="icon">🚀</div>
            <h3>Development</h3>
            <p>Fast, responsive and powerful website development.</p>
        </div>

        <div class="card">
            <div class="icon">🎨</div>
            <h3>Creative Design</h3>
            <p>Unique designs that make your brand stand out.</p>
        </div>

    </div>
</section>

<!-- About -->
<section class="about" id="about">

    <h2 class="section-title">
        About <span>Us</span>
    </h2>

    <p>
        We believe every great idea deserves a beautiful digital home.
        Our goal is to create stunning websites that inspire people
        and help businesses grow.
    </p>

    <a href="#contact" class="btn">Know More</a>

</section>

<!-- Contact -->
<section class="contact" id="contact">

    <h2 class="section-title">
        Let's <span>Connect</span>
    </h2>

    <p>
        Have an amazing idea? Let's build something incredible together!
    </p>

    <a href="mailto:hello@example.com" class="btn">
        Contact Us →
    </a>

</section>

<!-- Footer -->
<footer>
    <p>© 2026 NEXORA. All Rights Reserved.</p>
</footer>

</body>
</html>
