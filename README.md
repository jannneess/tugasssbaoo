<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>My Coding Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: #333;
}

/* ===== HEADER ===== */
header {
  position: fixed;
  top: 0;
  width: 100%;
  background: rgba(255,255,255,0.95);
  padding: 18px 50px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 100;
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
}

header h1 {
  color: #6d28d9;
  font-size: 22px;
}

nav a {
  margin-left: 20px;
  text-decoration: none;
  color: #444;
  font-weight: 500;
}

nav a:hover {
  color: #7c3aed;
}

/* ===== SLIDE STYLE ===== */
.slide {
  min-height: 100vh;
  padding: 120px 70px;
  display: flex;
  align-items: center;
  justify-content: center;
  animation: fadeUp 1s ease;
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

/* ===== CARD ===== */
.card {
  background: white;
  border-radius: 24px;
  padding: 45px;
  max-width: 900px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.2);
  position: relative;
}

/* Decorative circles */
.card::before,
.card::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  opacity: 0.2;
}

.card::before {
  width: 120px;
  height: 120px;
  background: #8b5cf6;
  top: -30px;
  left: -30px;
}

.card::after {
  width: 80px;
  height: 80px;
  background: #ec4899;
  bottom: -20px;
  right: -20px;
}

/* ===== HERO ===== */
.hero {
  text-align: center;
  color: white;
}

.hero h2 {
  font-size: 50px;
}

.hero p {
  margin-top: 15px;
  font-size: 18px;
  opacity: 0.9;
}

/* ===== TITLES ===== */
h3 {
  font-size: 32px;
  color: #5b21b6;
  margin-bottom: 20px;
}

/* ===== SKILLS ===== */
.skills span {
  display: inline-block;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: white;
  padding: 10px 20px;
  border-radius: 30px;
  margin: 8px;
  box-shadow: 0 6px 15px rgba(0,0,0,0.25);
}

/* ===== PROJECTS ===== */
.projects {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 25px;
}

.project {
  background: linear-gradient(135deg, #f472b6, #fb7185);
  color: white;
  padding: 25px;
  border-radius: 20px;
  transition: transform 0.3s;
}

.project:hover {
  transform: translateY(-8px);
}

/* ===== FOOTER ===== */
footer {
  background: rgba(255,255,255,0.9);
  text-align: center;
  padding: 30px;
  font-size: 14px;
}
</style>
</head>

<body>

<header>
  <h1>janesyarifi</h1>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<!-- SLIDE 1 -->
<section id="home" class="slide hero">
  <div>
    <h2>My Coding Portfolio</h2>
    <p>AI + Content Creation • Final Project BAO</p>
  </div>
</section>

<!-- SLIDE 2 -->
<section id="about" class="slide">
  <div class="card">
    <h3>About Me</h3>
    <p>
      Halo! Saya <strong>janesyarifi</strong>, saya seorang siswa SMA yang sedang belajar coding dan
    teknologi. Protofolio ini berisi proyek dan perjalanan belajar saya di bidang ini sebagai bagian
      dari proses bersama brain academy online skill up
      .
    </p>
  </div>
</section>

<!-- SLIDE 3 -->
<section id="skills" class="slide">
  <div class="card skills">
    <h3>My Skills</h3>
    <span>HTML</span>
    <span>CSS</span>
    <span>Basic JavaScript</span>
    <span>Web Design</span>
    <span>AI Tools</span>
    <span>Content Creation</span>
  </div>
</section>

<!-- SLIDE 4 -->
<section id="projects" class="slide">
  <div class="card">
    <h3>My Projects</h3>
    <div class="projects">
      <div class="project">Portfolio Website</div>
      <div class="project">Form Data Diri</div>
      <div class="project">Learning Journey</div>
    </div>
  </div>
</section>

<!-- SLIDE 5 -->
<section id="contact" class="slide">
  <div class="card">
    <h3>Contact</h3>
    <p>Email: janessekayu27@gmail.com</p>
    <p>Instagram: @jnsyarflea__</p>
  </div>
</section>

<footer>
  © 2025 janesyarifi • Final Project BAO • AI + CC 🚀
</footer>

</body>
</html>
