<template>
  <div class="app-wrapper">
    <nav class="navbar">
      <div class="nav-container">
        <div class="brand">Augmented Nav</div>
        <div class="nav-links">
          <a href="#research">Research</a>
          <a href="#team">Team</a>
          <a href="#contact">Contact</a>
        </div>
      </div>
    </nav>

    <header class="hero">
      <div class="hero-content">
        <h1>Spatial Guidance.<br><span class="highlight">Redefined.</span></h1>
        <p class="subtitle">An immersive navigation experience.</p>
      </div>
    </header>

    <section id="research" class="section">
      <div class="container">
        <h2 class="section-title">Research</h2>
        <div class="card">
          <p>Exploring the intersection of AR and spatial awareness to reduce cognitive load in complex environments. Our focus lies on intuitive pathfinding and real-time environment mapping.</p>
        </div>
      </div>
    </section>

    <section id="team" class="section alt-bg">
      <div class="container">
        <h2 class="section-title">The Team</h2>
        <div class="team-member">
          <div class="avatar">ND</div>
          <h3>Niklas Daute</h3>
          <p>Project Lead & Visionary</p>
        </div>
      </div>
    </section>

    <section id="contact" class="section">
      <div class="container">
        <h2 class="section-title">Contact</h2>
        <p>Interested in the future of navigation? Let's connect.</p>
        <a href="mailto:niklas@example.com" class="btn">Send Message</a>
      </div>
    </section>
  </div>
</template>

<style>
/* GLOBAL STYLES */
:root {
  --primary: #00dcff;
  --bg: #050505;
  --bg-alt: #0a0a0a;
  --text: #ffffff;
  --text-dim: #888888;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  padding: 0;
  background: var(--bg);
  color: var(--text);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  -webkit-font-smoothing: antialiased;
}

/* NAVBAR FIX */
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 80px;
  background: rgba(5, 5, 5, 0.9);
  backdrop-filter: blur(15px);
  z-index: 1000;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  align-items: center;
}

.nav-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
  display: flex;
  justify-content: space-between; /* Brand Left, Links Right */
  align-items: center;
}

.brand {
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 3px;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.nav-links {
  display: flex;
  gap: 30px;
}

.nav-links a {
  color: var(--text-dim);
  text-decoration: none;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  transition: 0.3s ease;
}

.nav-links a:hover {
  color: var(--primary);
}

/* HERO */
.hero {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 0 20px;
}

.hero h1 {
  font-size: clamp(2.5rem, 10vw, 5.5rem);
  line-height: 0.95;
  margin: 0;
  font-weight: 900;
  text-transform: uppercase;
}

.highlight {
  color: var(--primary);
  text-shadow: 0 0 30px rgba(0, 220, 255, 0.3);
}

.subtitle {
  margin-top: 20px;
  color: var(--text-dim);
  text-transform: uppercase;
  letter-spacing: 0.5em;
  font-size: 0.8rem;
}

/* SECTIONS */
.section {
  padding: 120px 20px;
  display: flex;
  justify-content: center;
}

.alt-bg {
  background: var(--bg-alt);
}

.container {
  max-width: 800px;
  width: 100%;
  text-align: center;
}

.section-title {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.6em;
  color: var(--primary);
  margin-bottom: 60px;
}

.card {
  padding: 40px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 20px;
  line-height: 1.8;
  color: #ccc;
}

/* TEAM */
.avatar {
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, var(--primary), #0055ff);
  border-radius: 50%;
  margin: 0 auto 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 800;
  font-size: 1.5rem;
  color: #000;
}

/* BUTTON */
.btn {
  display: inline-block;
  margin-top: 20px;
  padding: 18px 40px;
  border: 1px solid var(--primary);
  color: var(--primary);
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.75rem;
  font-weight: bold;
  border-radius: 50px;
  transition: 0.3s;
}

.btn:hover {
  background: var(--primary);
  color: #000;
  box-shadow: 0 0 40px rgba(0, 220, 255, 0.4);
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .nav-container { padding: 0 20px; }
  .nav-links { gap: 15px; }
  .nav-links a { font-size: 0.65rem; }
  .brand { font-size: 0.9rem; }
}
</style>