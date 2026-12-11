<template>
  <div class="airin-world" @click="handleWorldClick">
    <!-- Luces de Navidad parpadeantes arriba -->
    <div class="fairy-lights" aria-hidden="true">
      <span
        v-for="n in 16"
        :key="'light-' + n"
        class="bulb"
        :class="'bulb-' + (n % 4)"
        :style="{ animationDelay: (n * 0.25) + 's' }"
      />
    </div>

    <!-- Adornos navideños colgando (clickables) -->
    <div class="ornaments">
      <span class="ornament orn-1" @click.stop="triggerFirework($event)" title="¡Haz clic!">🎄</span>
      <span class="ornament orn-2" @click.stop="triggerFirework($event)" title="¡Haz clic!">🔔</span>
      <span class="ornament orn-3" @click.stop="triggerFirework($event)" title="¡Haz clic!">⭐</span>
      <span class="ornament orn-4" @click.stop="triggerFirework($event)" title="¡Haz clic!">❄️</span>
    </div>

    <!-- Nieve cayendo y destellos dorados -->
    <div class="snow-layer" aria-hidden="true">
      <span
        v-for="n in 26"
        :key="'snow-' + n"
        class="snowflake"
        :style="snowStyle(n)"
      >
        {{ n % 5 === 0 ? '✦' : '❄' }}
      </span>
    </div>

    <!-- 1. Pantalla de acceso (Usuario y contraseña) -->
    <transition name="fade-slide" mode="out-in">
      <section v-if="!authenticated" key="login" class="festive-card login-panel">
        <div class="emblem-pulse">💌</div>
        <h1 class="romantic-title">Solo para ti, Irene</h1>
        <p class="subtitle">Introduce tu usuario y contraseña para abrir tu regalo de Navidad</p>

        <form class="login-form" @submit.prevent="handleLogin">
          <div class="field">
            <label for="airin-user">Usuario</label>
            <input
              id="airin-user"
              v-model.trim="username"
              type="text"
              placeholder="Tu usuario..."
              autocomplete="username"
              required
            />
          </div>

          <div class="field">
            <label for="airin-pass">Contraseña</label>
            <div class="password-wrap">
              <input
                id="airin-pass"
                v-model="password"
                :type="showPassword ? 'text' : 'password'"
                placeholder="••••••••"
                autocomplete="current-password"
                required
              />
              <button
                type="button"
                class="eye-btn"
                @click="showPassword = !showPassword"
                :aria-label="showPassword ? 'Ocultar contraseña' : 'Ver contraseña'"
              >
                {{ showPassword ? '🙈' : '👁️' }}
              </button>
            </div>
          </div>

          <p v-if="loginError" class="error-msg">{{ loginError }}</p>

          <button type="submit" class="btn-festive-love">
            Entrar ✨
          </button>
        </form>
      </section>

      <!-- 2. Pantalla inicial del regalo -->
      <section v-else-if="!opened" key="intro" class="festive-card intro-panel">
        <div class="gift-wobble" @click="opened = true">🎁</div>
        <h1 class="romantic-title">Para Irene ❤️</h1>
        <p class="subtitle">Tengo algo muy especial preparado para ti esta Navidad...</p>
        <button class="btn-festive-love" @click="opened = true">
          Abrir regalo ✨
        </button>
      </section>

      <!-- 3. Contenido principal -->
      <main v-else key="content" class="festive-card main-panel" :class="{ 'goal-glow': isCelebrating }">
        <header class="hero">
          <span class="xmas-love-badge">🎄 Feliz Navidad, mi amor ❤️</span>
          <h1 class="romantic-title main-title">Feliz Navidad, Irene</h1>
          <p class="love-letter">
            Solo quería recordarte lo increíblemente feliz que me hace estar a tu lado.
            Espero de corazón que te haya gustado tu regalo de Navidad, y sobre todo
            espero pasar muchas más Navidades contigo. Cada momento a tu lado es el mejor regalo.
          </p>
        </header>

        <!-- Galería con marco festivo -->
        <section class="gallery-wrap">
          <div class="photo-frame" @contextmenu.prevent>
            <transition name="fade-slide" mode="out-in">
              <img
                :key="currentPhoto.url"
                :src="currentPhoto.url"
                :alt="currentPhoto.caption"
                class="photo-img"
                draggable="false"
                @contextmenu.prevent
              />
            </transition>
            <p class="photo-caption">{{ currentPhoto.caption }}</p>

            <button class="arrow-btn left" @click="prevPhoto" aria-label="Foto anterior">‹</button>
            <button class="arrow-btn right" @click="nextPhoto" aria-label="Siguiente foto">›</button>
          </div>

          <div class="dots-row">
            <button
              v-for="(photo, index) in photos"
              :key="index"
              class="dot-item"
              :class="{ active: index === currentIndex }"
              @click="currentIndex = index"
              :aria-label="`Ver foto ${index + 1}`"
            />
          </div>
        </section>

        <!-- Motivos interactivos -->
        <section class="note-card">
          <span class="note-tag">✨ Un motivo más ✨</span>
          <transition name="fade-slide" mode="out-in">
            <p :key="reasonIndex" class="note-quote">“{{ reasons[reasonIndex] }}”</p>
          </transition>
          <div class="note-actions">
            <button class="btn-gold-outline" @click="nextReason">
              Otro motivo 💫
            </button>
            <button class="btn-heart-glow" @click="sendHug($event)">
              Te quiero ❤️ ({{ hugs }})
            </button>
          </div>
          <transition name="fade-slide">
            <p v-if="milestoneMessage" class="milestone-banner">
              {{ milestoneMessage }}
            </p>
          </transition>
        </section>
        <!-- Reproductor de Spotify integrado -->
        <div class="spotify-wrap">
          <div class="spotify-header">
            <span class="music-pulse">🎵</span>
            <span>Nuestra banda sonora</span>
            <span class="music-pulse">✨</span>
          </div>
          <iframe
            class="dock-iframe"
            :src="`https://open.spotify.com/embed/playlist/${spotifyPlaylistId}?utm_source=generator&theme=0`"
            width="100%"
            height="152"
            frameborder="0"
            scrolling="no"
            allowfullscreen=""
            allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
            loading="lazy"
          ></iframe>
        </div>
      </main>
    </transition>

    <!-- Partículas de fuegos artificiales / copos al hacer clic -->
    <div class="burst-layer" aria-hidden="true">
      <span
        v-for="p in burstParticles"
        :key="p.id"
        class="burst-particle"
        :class="{ 'burst-large': p.large }"
        :style="{
          left: p.x + 'px',
          top: p.y + 'px',
          '--dx': p.dx + 'px',
          '--dy': p.dy + 'px',
        }"
      >
        {{ p.symbol }}
      </span>
    </div>

    <!-- Corazones flotantes al pulsar "Te quiero" -->
    <div class="hearts-layer" aria-hidden="true">
      <span
        v-for="heart in floatingHearts"
        :key="heart.id"
        class="heart-particle"
        :style="{ left: heart.left + '%' }"
      >
        ❤️
      </span>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// ==========================================
// CREDENCIALES DE ACCESO
// ==========================================
const VALID_USER = 'airin';
const VALID_PASS = 'tinytiny';

const authenticated = ref(false);
const username = ref('');
const password = ref('');
const showPassword = ref(false);
const loginError = ref('');

function handleLogin() {
  if (username.value.toLowerCase() === VALID_USER && password.value === VALID_PASS) {
    loginError.value = '';
    authenticated.value = true;
  } else {
    loginError.value = 'Usuario o contraseña incorrectos ❤️';
  }
}

// ==========================================
// FOTOS DE MUESTRA (cámbialas por las tuyas)
// ==========================================
const photos = ref([
  {
    url: 'https://picsum.photos/seed/irene-xmas-1/800/520',
    caption: 'Nuestros momentos juntos ✨',
  },
  {
    url: 'https://picsum.photos/seed/irene-xmas-2/800/520',
    caption: 'Contigo todo es más bonito ❤️',
  },
  {
    url: 'https://picsum.photos/seed/irene-xmas-3/800/520',
    caption: 'Por muchas Navidades más a tu lado 🎄',
  },
]);

// ==========================================
// PLAYLIST DE SPOTIFY
// ==========================================
const spotifyPlaylistId = '5In8ESR793BDC4dPJ9SZwN';

const reasons = [
  'Tu sonrisa ilumina hasta los días más grises.',
  'Haces que cualquier plan sencillo se vuelva inolvidable.',
  'Estar a tu lado me da la paz y la alegría más grande del mundo.',
  'Contigo siempre tengo ganas de celebrar la vida.',
];

const opened = ref(false);
const playerOpen = ref(true);
const currentIndex = ref(0);
const reasonIndex = ref(0);
const hugs = ref(0);
const milestoneMessage = ref('');
const isCelebrating = ref(false);
const floatingHearts = ref([]);
const burstParticles = ref([]);

const currentPhoto = computed(() => photos.value[currentIndex.value]);

function spawnBurst(x, y, symbols, large = false) {
  const count = large ? 42 : 14;
  const created = [];
  for (let i = 0; i < count; i++) {
    const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.5;
    const distance = large ? 120 + Math.random() * 280 : 45 + Math.random() * 85;
    created.push({
      id: Date.now() + Math.random() + i,
      x,
      y,
      dx: Math.cos(angle) * distance,
      dy: Math.sin(angle) * distance,
      symbol: symbols[i % symbols.length],
      large,
    });
  }
  burstParticles.value.push(...created);
  const ids = new Set(created.map((c) => c.id));
  setTimeout(() => {
    burstParticles.value = burstParticles.value.filter((p) => !ids.has(p.id));
  }, large ? 1750 : 950);
}

function handleWorldClick(e) {
  if (e.target.closest('button, input, label, iframe, a')) return;
  const isGoalReached = hugs.value >= 10;
  const symbols = isGoalReached ? ['❄️', '✨', '❤️', '⭐', '🎆'] : ['❄️', '✦', '✨', '🤍'];
  spawnBurst(e.clientX, e.clientY, symbols, isGoalReached);
}

function triggerFirework(e) {
  spawnBurst(e.clientX, e.clientY, ['🎆', '✨', '⭐', '❤️', '🎄']);
}

function nextPhoto() {
  currentIndex.value = (currentIndex.value + 1) % photos.value.length;
}

function prevPhoto() {
  currentIndex.value = (currentIndex.value - 1 + photos.value.length) % photos.value.length;
}

function nextReason() {
  reasonIndex.value = (reasonIndex.value + 1) % reasons.length;
}

function sendHug(e) {
  hugs.value++;
  if (e && e.clientX) {
    spawnBurst(e.clientX, e.clientY, ['❤️', '💖', '💕', '✨']);
  }
  const id = Date.now() + Math.random();
  const left = 20 + Math.random() * 60;
  floatingHearts.value.push({ id, left });
  setTimeout(() => {
    floatingHearts.value = floatingHearts.value.filter((h) => h.id !== id);
  }, 1500);

  if (hugs.value === 10) {
    milestoneMessage.value = '✨ ¡10 Te quieros! Eres lo mejor de mi vida ❤️';
    celebrate(5, ['❤️', '✨', '💖', '💕']);
  } else if (hugs.value === 25) {
    milestoneMessage.value = '🎄 ¡25 Te quieros! Contigo cada día es Navidad 💫';
    celebrate(9, ['🎄', '❤️', '⭐', '✨', '🎆']);
  } else if (hugs.value === 50) {
    milestoneMessage.value = '🎆 ¡50 Te quieros! Te quiero hoy, mañana y siempre, Irene 💖';
    celebrate(15, ['🎆', '💖', '❤️', '✨', '🎄', '🎇']);
  }
}

function celebrate(bursts, symbols) {
  isCelebrating.value = true;
  setTimeout(() => {
    isCelebrating.value = false;
  }, 1600);
  for (let i = 0; i < bursts; i++) {
    setTimeout(() => {
      const x = window.innerWidth * (0.15 + Math.random() * 0.7);
      const y = window.innerHeight * (0.15 + Math.random() * 0.55);
      spawnBurst(x, y, symbols, true);
    }, i * 200);
  }
}

function snowStyle(n) {
  const left = (n * 13) % 100;
  const duration = 6 + (n % 6);
  const delay = -(n % 7);
  const size = 0.75 + (n % 4) * 0.22;
  return {
    left: `${left}%`,
    animationDuration: `${duration}s`,
    animationDelay: `${delay}s`,
    fontSize: `${size}rem`,
  };
}
</script>

<style scoped>
/* Estilo Apple: Frosted Glass (saturate + blur), tipografía SF Pro, squircles y luz ambiental */
.airin-world {
  height: 100dvh;
  width: 100%;
  background:
    radial-gradient(circle at 18% 18%, rgba(255, 92, 122, 0.28), transparent 44%),
    radial-gradient(circle at 82% 22%, rgba(255, 200, 110, 0.2), transparent 42%),
    radial-gradient(circle at 50% 88%, rgba(168, 38, 72, 0.32), transparent 52%),
    linear-gradient(165deg, #12070c 0%, #1c0b13 50%, #0d060a 100%);
  color: #f5f5f7;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 28px 16px 14px;
  position: relative;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text', system-ui, sans-serif;
  -webkit-font-smoothing: antialiased;
  user-select: none;
  -webkit-user-select: none;
}

/* Guirnalda de luces navideñas arriba */
.fairy-lights {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 28px;
  display: flex;
  justify-content: space-around;
  align-items: flex-start;
  pointer-events: none;
  z-index: 5;
  border-top: 2px solid rgba(255, 224, 150, 0.25);
}

.bulb {
  width: 12px;
  height: 16px;
  border-radius: 50% 50% 60% 60%;
  margin-top: -2px;
  animation: glowBlink 2s ease-in-out infinite alternate;
}

.bulb-0 { background: #ffd166; box-shadow: 0 0 12px #ffd166; }
.bulb-1 { background: #ff6b8b; box-shadow: 0 0 12px #ff6b8b; }
.bulb-2 { background: #6ee7b7; box-shadow: 0 0 12px #6ee7b7; }
.bulb-3 { background: #fff3b0; box-shadow: 0 0 12px #fff3b0; }

/* Adornos navideños colgando con balanceo */
.ornaments {
  position: fixed;
  top: 18px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 28px;
  pointer-events: none;
  z-index: 4;
}

.ornament {
  font-size: 1.7rem;
  display: inline-block;
  transform-origin: top center;
  animation: swayOrnament 3.5s ease-in-out infinite;
  filter: drop-shadow(0 4px 10px rgba(0, 0, 0, 0.45));
  pointer-events: auto;
  cursor: pointer;
  user-select: none;
  transition: transform 0.15s;
}

.ornament:active {
  transform: scale(1.25);
}

.orn-2 { animation-delay: 0.6s; }
.orn-3 { animation-delay: 1.2s; }
.orn-4 { animation-delay: 1.8s; }

@keyframes swayOrnament {
  0%, 100% { transform: rotate(-7deg); }
  50% { transform: rotate(7deg); }
}

@keyframes glowBlink {
  0% { opacity: 0.45; transform: scale(0.92); }
  100% { opacity: 1; transform: scale(1.1); }
}

/* Nieve y destellos */
.snow-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}

.snowflake {
  position: absolute;
  top: -10%;
  color: rgba(255, 238, 220, 0.65);
  animation: snowFall linear infinite;
  user-select: none;
}

@keyframes snowFall {
  0% { transform: translateY(0) rotate(0deg); opacity: 0; }
  12% { opacity: 0.85; }
  88% { opacity: 0.85; }
  100% { transform: translateY(115vh) rotate(360deg); opacity: 0; }
}

/* Tarjeta principal estilo Apple Frosted Glass */
.festive-card {
  position: relative;
  z-index: 2;
  background: rgba(30, 22, 26, 0.56);
  backdrop-filter: saturate(180%) blur(28px);
  -webkit-backdrop-filter: saturate(180%) blur(28px);
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 32px;
  box-shadow:
    0 30px 70px rgba(0, 0, 0, 0.55),
    inset 0 1px 0 rgba(255, 255, 255, 0.18);
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.hero,
.gallery-wrap,
.note-card,
.login-form {
  width: 100%;
}

.login-panel,
.intro-panel {
  max-width: 420px;
  padding: 44px 30px;
}

.main-panel {
  max-width: 680px;
  padding: 20px 24px;
}

/* Animaciones de emblemas */
.emblem-pulse {
  font-size: 3.4rem;
  display: inline-block;
  margin-bottom: 10px;
  animation: heartbeat 2s ease-in-out infinite;
}

@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  25% { transform: scale(1.1); }
  45% { transform: scale(1); }
  65% { transform: scale(1.08); }
}

.gift-wobble {
  font-size: 4rem;
  display: inline-block;
  cursor: pointer;
  margin-bottom: 10px;
  animation: giftDance 2.2s ease-in-out infinite;
}

@keyframes giftDance {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  25% { transform: translateY(-8px) rotate(-4deg); }
  75% { transform: translateY(-8px) rotate(4deg); }
}

.romantic-title {
  font-size: 2rem;
  color: #f5f5f7;
  margin: 0 0 10px;
  font-weight: 700;
  letter-spacing: -0.025em;
  text-shadow: 0 2px 18px rgba(255, 217, 142, 0.18);
}

.main-title {
  font-size: clamp(1.55rem, 4vw, 2.15rem);
  margin-bottom: 6px;
}

.subtitle {
  color: #f3d8d4;
  font-size: 0.98rem;
  margin-bottom: 24px;
  font-family: system-ui, -apple-system, sans-serif;
  text-align: center !important;
  width: 100%;
}

/* Formulario */
.login-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
  text-align: left;
  font-family: system-ui, -apple-system, sans-serif;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.field label {
  font-size: 0.85rem;
  font-weight: 600;
  color: #ffd98e;
}

.field input {
  padding: 12px 14px;
  border-radius: 12px;
  border: 1px solid rgba(255, 209, 128, 0.3);
  background: rgba(255, 255, 255, 0.08);
  color: #fff;
  font-size: 1rem;
  outline: none;
  user-select: text;
  -webkit-user-select: text;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.field input::placeholder {
  color: rgba(255, 230, 230, 0.45);
}

.field input:focus {
  border-color: #ffd98e;
  box-shadow: 0 0 0 3px rgba(255, 217, 142, 0.18);
}

.password-wrap {
  position: relative;
  display: flex;
  align-items: center;
}

.password-wrap input {
  width: 100%;
  padding-right: 44px;
}

.eye-btn {
  position: absolute;
  right: 10px;
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 1.15rem;
  line-height: 1;
  padding: 4px;
  opacity: 0.8;
  transition: opacity 0.2s, transform 0.15s;
}

.eye-btn:hover {
  opacity: 1;
  transform: scale(1.1);
}

.error-msg {
  color: #ff9aa8;
  font-size: 0.9rem;
  text-align: center;
  margin: 0;
}

/* Botones */
.btn-festive-love,
.btn-gold-outline,
.btn-heart-glow {
  border: none;
  border-radius: 999px;
  padding: 13px 26px;
  font-size: 0.98rem;
  font-weight: 600;
  letter-spacing: -0.01em;
  cursor: pointer;
  font-family: inherit;
  transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s, background 0.2s;
}

.btn-festive-love:active,
.btn-gold-outline:active,
.btn-heart-glow:active {
  transform: scale(0.96);
}

.btn-festive-love {
  background: linear-gradient(135deg, #d49b38, #ffd98e);
  color: #2b0b14;
  box-shadow: 0 8px 24px rgba(255, 217, 142, 0.3);
}

.btn-gold-outline {
  background: rgba(255, 255, 255, 0.08);
  color: #ffd98e;
  border: 1px solid rgba(255, 217, 142, 0.35);
}

.btn-heart-glow {
  background: linear-gradient(135deg, #c92a49, #ff5c7a);
  color: #fff;
  box-shadow: 0 8px 22px rgba(255, 92, 122, 0.35);
}

.btn-festive-love:hover,
.btn-gold-outline:hover,
.btn-heart-glow:hover {
  transform: translateY(-2px) scale(1.02);
}

/* Contenido */
.xmas-love-badge {
  display: inline-block;
  background: rgba(255, 92, 122, 0.16);
  color: #ffd6de;
  border: 1px solid rgba(255, 130, 154, 0.35);
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 0.82rem;
  font-family: system-ui, -apple-system, sans-serif;
  margin-bottom: 6px;
}

.love-letter {
  font-size: 0.94rem;
  line-height: 1.48;
  color: #f9e8e4;
  max-width: 560px;
  margin: 0 auto 14px;
  text-align: center !important;
  width: 100%;
}

/* Galería */
.gallery-wrap {
  margin-bottom: 12px;
}

.photo-frame {
  position: relative;
  width: 100%;
  border-radius: 22px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.16);
  background: #14080d;
  height: 23vh;
  min-height: 150px;
  max-height: 240px;
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
}

.photo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  user-select: none;
  -webkit-user-select: none;
  -webkit-user-drag: none;
  pointer-events: none;
}

.photo-caption {
  position: absolute;
  bottom: 12px;
  left: 50%;
  transform: translateX(-50%);
  margin: 0;
  padding: 7px 16px;
  border-radius: 999px;
  background: rgba(20, 14, 18, 0.62);
  backdrop-filter: saturate(180%) blur(16px);
  -webkit-backdrop-filter: saturate(180%) blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #f5f5f7;
  font-size: 0.9rem;
  font-weight: 500;
  text-align: center !important;
  width: auto !important;
  max-width: calc(100% - 28px);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.arrow-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255, 255, 255, 0.18);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.22);
  width: 38px;
  height: 38px;
  border-radius: 50%;
  font-size: 1.35rem;
  cursor: pointer;
  display: grid;
  place-items: center;
  transition: transform 0.15s, background 0.2s;
}

.arrow-btn:hover {
  background: rgba(255, 255, 255, 0.28);
}

.arrow-btn:active {
  transform: translateY(-50%) scale(0.92);
}

.arrow-btn.left { left: 12px; }
.arrow-btn.right { right: 12px; }

.dots-row {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 12px;
}

.dot-item {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 255, 255, 0.25);
  cursor: pointer;
  padding: 0;
}

.dot-item.active {
  background: #ffd98e;
  transform: scale(1.25);
}

/* Tarjeta de motivos */
.note-card {
  background: rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 22px;
  padding: 12px 16px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1);
}

.note-tag {
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #ffd98e;
  font-family: system-ui, -apple-system, sans-serif;
  font-weight: 700;
}

.note-quote {
  font-size: 0.98rem;
  color: #fff6f2;
  margin: 4px 0 10px;
  min-height: 2.2em;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center !important;
  width: 100%;
}

.note-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
}

.milestone-banner {
  margin: 16px auto 0;
  padding: 10px 16px;
  border-radius: 14px;
  background: linear-gradient(135deg, rgba(255, 217, 142, 0.18), rgba(255, 92, 122, 0.22));
  border: 1px solid rgba(255, 217, 142, 0.45);
  color: #ffe8b8;
  font-size: 0.98rem;
  font-weight: 600;
  text-align: center !important;
  width: 100%;
  box-shadow: 0 6px 20px rgba(255, 92, 122, 0.2);
}

/* Reproductor de Spotify estilizado */
.spotify-wrap {
  width: 100%;
  margin-top: 12px;
  padding: 10px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow:
    0 12px 30px rgba(0, 0, 0, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);
}

.spotify-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: #ffd98e;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  font-family: system-ui, -apple-system, sans-serif;
  margin-bottom: 10px;
}

.music-pulse {
  display: inline-block;
  animation: heartbeat 1.8s ease-in-out infinite;
}

.dock-iframe {
  border-radius: 12px;
  display: block;
  overflow: hidden;
  opacity: 0.94;
}

/* Partículas de fuegos artificiales / copos */
.burst-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 25;
}

.burst-particle {
  position: fixed;
  font-size: 1.25rem;
  transform: translate(-50%, -50%);
  animation: burstOut 0.9s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.burst-particle.burst-large {
  font-size: 2.8rem;
  animation: burstOutLarge 1.7s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes burstOut {
  0% {
    transform: translate(-50%, -50%) scale(0.5);
    opacity: 1;
  }
  100% {
    transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.2);
    opacity: 0;
  }
}

@keyframes burstOutLarge {
  0% {
    transform: translate(-50%, -50%) scale(0.4) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(2.1) rotate(540deg);
    opacity: 0;
  }
}

.goal-glow {
  animation: cardPulseGlow 1.5s ease-out;
}

@keyframes cardPulseGlow {
  0% {
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55), 0 0 0 0 rgba(255, 217, 142, 0.65);
  }
  50% {
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55), 0 0 55px 14px rgba(255, 92, 122, 0.45);
  }
  100% {
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55), 0 0 0 0 rgba(255, 217, 142, 0);
  }
}

/* Corazones flotantes */
.hearts-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 15;
}

.heart-particle {
  position: absolute;
  bottom: 15%;
  font-size: 1.8rem;
  animation: riseUp 1.5s ease-out forwards;
}

@keyframes riseUp {
  0% { transform: translateY(0) scale(0.8); opacity: 1; }
  100% { transform: translateY(-220px) scale(1.4); opacity: 0; }
}

.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-slide-enter-from,
.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(8px);
}

/* Ajustes responsive para móvil */
@media (max-width: 600px) {
  .airin-world {
    height: auto;
    min-height: 100dvh;
    overflow-y: auto;
    align-items: flex-start;
    padding: 58px 12px 28px;
  }

  .ornaments {
    padding: 0 12px;
  }

  .ornament {
    font-size: 1.3rem;
  }

  .orn-2,
  .orn-3 {
    display: none;
  }

  .login-panel,
  .intro-panel {
    margin: auto 0;
    padding: 32px 20px;
    border-radius: 24px;
  }

  .main-panel {
    padding: 22px 16px;
    border-radius: 24px;
  }

  .romantic-title {
    font-size: 1.65rem;
  }

  .love-letter,
  .note-quote {
    font-size: 0.95rem;
  }

  .photo-frame {
    height: auto;
    max-height: none;
    aspect-ratio: 4 / 3;
  }

  .arrow-btn {
    width: 34px;
    height: 34px;
    font-size: 1.2rem;
  }

  .note-actions {
    flex-direction: column;
  }

  .btn-gold-outline,
  .btn-heart-glow {
    width: 100%;
  }

  .spotify-wrap {
    padding: 10px;
  }
}
</style>
