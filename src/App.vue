<template>
  <main>
    <div class="glass-card">
      <h1 class="name">Niklas Daute</h1>
      <p class="subtitle">Augmented Navigation System</p>
    </div>
  </main>
</template>

<style>
:root {
  --primary: #00dcff;
  --bg: #050505;
}

body {
  margin: 0;
  background: var(--bg);
  color: white;
  font-family: 'Inter', -apple-system, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.name {
  font-size: clamp(3rem, 10vw, 6rem);
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin: 0;
  background: linear-gradient(to right, #fff 20%, var(--primary) 80%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 0 15px rgba(0, 220, 255, 0.3));
}

.subtitle {
  font-size: 0.8rem;
  letter-spacing: 0.5em;
  text-transform: uppercase;
  color: #444;
  margin-top: 10px;
}

.glass-card {
  text-align: center;
  padding: 40px;
  border-radius: 20px;
  /* Ein dezenter Glas-Effekt */
  background: rgba(255, 255, 255, 0.02);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.05);
}
</style>