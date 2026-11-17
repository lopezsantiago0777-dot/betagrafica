<template>
  <main class="totem-page">
    <div class="page-shell">
      <div class="page-topline">
        <span class="chapter-label"><i></i> BETA GRÁFICA / SOLUCIONES DIGITALES</span>
        <span class="topline-index">01 — TÓTEMS FULL LED</span>
      </div>

      <section class="intro-section" aria-labelledby="page-title">
        <div class="intro-copy">
          <p class="eyebrow">DESARROLLO</p>
          <h1 id="page-title">Una nueva forma <span>de comunicar</span></h1>
          <p>
            En Beta Gráfica incorporamos tótems digitales Full LED, una solución tecnológica e innovadora que amplía
            las posibilidades de comunicación y exhibición de contenidos.
          </p>
          <p>
            Gracias a su pantalla táctil y conectividad, permiten presentar información, mostrar productos, promocionar
            servicios e interactuar con el público. Su versatilidad los convierte en una herramienta útil para distintos
            sectores, como comercios, empresas, instituciones, espacios gastronómicos, centros de atención y eventos.
          </p>
          <p>
            Una propuesta novedosa que combina tecnología, funcionalidad e innovación para transformar la manera de comunicar.
          </p>
        </div>
        <div class="intro-visual">
          <img
            src="/imagenes/totem1.jpeg"
            alt="Tótem digital Full LED de Beta Gráfica"
            fetchpriority="high"
          />
          <span class="visual-caption">TECNOLOGÍA INTERACTIVA <b>01 / 05</b></span>
          <span class="visual-mark" aria-hidden="true">BG</span>
        </div>
      </section>

      <section class="quote-band" aria-label="Frase destacada">
        <div class="quote-copy">
          <p>«Una herramienta, múltiples posibilidades. Tecnología interactiva para comunicar, informar y conectar».</p>
        </div>
        <span class="quote-rule" aria-hidden="true"></span>
      </section>

      <section class="specs-section" aria-labelledby="specs-title">
        <div class="section-heading">
          <span class="section-index">01 / EQUIPAMIENTO</span>
          <h2 id="specs-title">Características <span>técnicas</span></h2>
        </div>
        <div class="specs-card">
          <div class="specs-feature">
            <span class="specs-label">PANTALLA INTERACTIVA</span>
            <h3>Tótem digital Full LED <span>de 43 pulgadas</span></h3>
          </div>
          <div class="specs-details">
            <h3>Equipamiento y conectividad</h3>
            <dl>
              <div><dt>Sistema operativo</dt><dd>Android 13</dd></div>
              <div><dt>Pantalla</dt><dd>Full LED de 43"</dd></div>
              <div><dt>Tecnología</dt><dd>Touch</dd></div>
              <div><dt>Procesador</dt><dd>527</dd></div>
              <div><dt>Memoria RAM</dt><dd>4 GB</dd></div>
              <div><dt>Almacenamiento interno</dt><dd>32 GB</dd></div>
              <div><dt>Conectividad</dt><dd>Wi-Fi</dd></div>
              <div><dt>Entradas</dt><dd>HDMI y USB</dd></div>
            </dl>
          </div>
        </div>
      </section>

      <section class="applications-section" aria-labelledby="applications-title">
        <div class="section-heading">
          <span class="section-index">02 / POSIBILIDADES</span>
          <h2 id="applications-title">Una solución, <span>múltiples aplicaciones</span></h2>
        </div>
        <div class="applications-grid">
          <article class="application-card">
            <span class="application-number">01</span>
            <h3>Comercios y locales</h3>
            <p>Exhibición de productos, promociones, ofertas y catálogos digitales.</p>
          </article>
          <article class="application-card">
            <span class="application-number">02</span>
            <h3>Gastronomía</h3>
            <p>Menús digitales, promociones y presentación de productos.</p>
          </article>
          <article class="application-card">
            <span class="application-number">03</span>
            <h3>Empresas y oficinas</h3>
            <p>Comunicación institucional, información y recepción de visitantes.</p>
          </article>
          <article class="application-card">
            <span class="application-number">04</span>
            <h3>Instituciones y centros de atención</h3>
            <p>Orientación al público, información de servicios y consultas interactivas.</p>
          </article>
          <article class="application-card">
            <span class="application-number">05</span>
            <h3>Hoteles y espacios turísticos</h3>
            <p>Información para visitantes, servicios disponibles y recomendaciones.</p>
          </article>
          <article class="application-card">
            <span class="application-number">06</span>
            <h3>Eventos y exposiciones</h3>
            <p>Presentación de marcas, difusión de contenidos e interacción con los asistentes.</p>
          </article>
        </div>
      </section>

      <section class="gallery-section" aria-labelledby="gallery-title">
        <div class="section-heading gallery-heading">
          <div>
            <span class="section-index">03 / EN IMÁGENES</span>
            <h2 id="gallery-title">Conocé <span>el tótem</span></h2>
          </div>
          <p>Diseñado para captar la atención y acercar tus contenidos a cada persona.</p>
        </div>
        <div class="image-gallery">
          <figure v-for="image in images" :key="image.src" class="gallery-image">
            <img :src="image.src" :alt="image.alt" loading="lazy" decoding="async" />
            <figcaption><span>{{ image.label }}</span><span>FULL LED / 43"</span></figcaption>
          </figure>
        </div>
      </section>

      <section class="video-section" aria-labelledby="video-title">
        <div class="section-heading">
          <span class="section-index">04 / EN MOVIMIENTO</span>
          <h2 id="video-title">Tecnología para <span>interactuar</span></h2>
        </div>
        <div class="video-grid">
          <article v-for="video in videos" :key="video.src" class="video-card">
            <video autoplay muted controls loop playsinline preload="metadata" :poster="video.poster">
              <source :src="video.src" type="video/mp4" />
              Tu navegador no soporta la reproducción de video.
            </video>
            <h3>{{ video.title }}</h3>
          </article>
        </div>
      </section>

      <div class="page-footer">
        <span>BETA GRÁFICA</span>
        <span>COMUNICAR · INFORMAR · CONECTAR</span>
      </div>
    </div>
  </main>
  <SiteFooter />
</template>

<script setup lang="ts">
const images = [
  { src: '/imagenes/totem1.jpeg', alt: 'Vista frontal del tótem digital Full LED', label: 'TÓTEM ' },
  { src: '/imagenes/totem2.jpeg', alt: 'Tótem digital Full LED en detalle', label: 'TÓTEM ' },
  { src: '/imagenes/totem3.jpeg', alt: 'Tótem digital interactivo', label: 'TÓTEM ' },
  { src: '/imagenes/totem4.jpeg', alt: 'Pantalla táctil del tótem digital', label: 'TÓTEM ' },
  { src: '/imagenes/totem5.jpeg', alt: 'Tótem digital Full LED en su entorno', label: 'TÓTEM ' }
]

const videos = [
  { src: '/imagenes/totemvideo.mp4', poster: '/imagenes/totem1.jpeg', title: 'Tótem digital' },
  { src: '/imagenes/videototem2.mp4', poster: '/imagenes/totem4.jpeg', title: 'Tótem digital' }
]
</script>

<style scoped>
.totem-page {
  --page-bg: #101214;
  --surface: #171a1d;
  --text: #f1f3f4;
  --muted: #aeb6bc;
  --line: #353b40;
  --accent: #9c1938;
  min-height: 100vh;
  padding: 86px clamp(22px, 6vw, 92px) 32px;
  overflow: hidden;
  color: var(--text);
  background:
    radial-gradient(ellipse at 86% 13%, rgba(156, 25, 56, 0.13), transparent 29%),
    var(--page-bg);
  font-family: Inter, "Helvetica Neue", Arial, sans-serif;
}

.page-shell {
  width: min(100%, 1320px);
  margin: 0 auto;
}

.page-topline,
.chapter-label,
.section-index,
.visual-caption,
.page-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.page-topline {
  padding-bottom: 18px;
  border-bottom: 1px solid var(--line);
  color: var(--muted);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.8px;
}

.chapter-label {
  justify-content: flex-start;
  gap: 10px;
}

.chapter-label i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--accent);
  box-shadow: 0 0 14px rgba(156, 25, 56, 0.8);
}

.topline-index {
  font-variant-numeric: tabular-nums;
}

.intro-section {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(320px, 0.86fr);
  align-items: center;
  gap: clamp(42px, 8vw, 120px);
  padding: clamp(58px, 9vw, 120px) 0 94px;
}

.intro-copy {
  max-width: 650px;
}

.eyebrow,
.section-index,
.specs-label {
  color: #d34a68;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 2.4px;
}

.eyebrow {
  margin: 0 0 20px;
}

.intro-copy h1,
.section-heading h2 {
  margin: 0;
  font-size: clamp(38px, 6.1vw, 78px);
  font-weight: 850;
  letter-spacing: -0.055em;
  line-height: 0.98;
  text-transform: uppercase;
}

.intro-copy h1 span,
.section-heading h2 span {
  color: var(--muted);
}

.intro-copy > p:not(.eyebrow) {
  max-width: 620px;
  color: var(--muted);
  font-size: 15px;
  line-height: 1.8;
}

.intro-copy > p:nth-of-type(2) {
  margin-top: 30px;
}

.intro-visual {
  position: relative;
  min-height: 440px;
  padding: 12px;
  border: 1px solid rgba(255, 255, 255, 0.13);
  background: linear-gradient(140deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.015));
}

.intro-visual::before {
  position: absolute;
  z-index: 0;
  inset: -18px 22px 22px -18px;
  border: 1px solid rgba(156, 25, 56, 0.65);
  content: "";
}

.intro-visual img {
  position: relative;
  z-index: 1;
  display: block;
  width: 100%;
  height: 440px;
  object-fit: cover;
  background: var(--surface);
}

.visual-caption {
  position: absolute;
  z-index: 2;
  right: 12px;
  bottom: 12px;
  left: 12px;
  padding: 16px 18px;
  color: white;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.88));
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 1.8px;
}

.visual-caption b {
  color: #e36a82;
}

.visual-mark {
  position: absolute;
  z-index: 2;
  top: -34px;
  right: -14px;
  color: rgba(255, 255, 255, 0.12);
  font-size: 72px;
  font-weight: 900;
  letter-spacing: -8px;
}

.quote-band {
  position: relative;
  display: flex;
  align-items: center;
  gap: 28px;
  margin: 0 0 108px;
  padding: 35px clamp(24px, 5vw, 70px);
  border-left: 3px solid var(--accent);
  background: linear-gradient(100deg, #1a1d20, rgba(23, 26, 29, 0.35));
}

.quote-mark {
  color: var(--accent);
  font-family: Georgia, serif;
  font-size: 72px;
  line-height: 0.7;
}

.quote-copy {
  max-width: 880px;
}

.quote-label {
  display: block;
  margin-bottom: 12px;
  color: #d34a68;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 2px;
}

.quote-copy p {
  margin: 0;
  font-size: clamp(19px, 2.6vw, 30px);
  font-weight: 650;
  line-height: 1.42;
}

.quote-rule {
  width: 44px;
  height: 1px;
  margin-left: auto;
  background: #d34a68;
}

.specs-section,
.applications-section,
.gallery-section,
.video-section {
  padding-bottom: 112px;
}

.section-heading {
  margin-bottom: 34px;
}

.section-index {
  display: block;
  margin-bottom: 16px;
  font-size: 10px;
}

.section-heading h2 {
  max-width: 900px;
  font-size: clamp(32px, 4.7vw, 58px);
}

.specs-card {
  display: grid;
  grid-template-columns: 0.78fr 1.22fr;
  border: 1px solid var(--line);
  background: linear-gradient(125deg, #191c1f, #131517);
}

.specs-feature {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  min-height: 370px;
  padding: clamp(28px, 5vw, 64px);
  border-right: 1px solid var(--line);
  background:
    linear-gradient(0deg, rgba(10, 11, 12, 0.85), rgba(10, 11, 12, 0.15)),
    url("/imagenes/totem4.jpeg") center 35% / cover;
}

.specs-feature h3 {
  max-width: 390px;
  margin: 14px 0 0;
  font-size: clamp(28px, 3.6vw, 46px);
  line-height: 1.07;
}

.specs-feature h3 span {
  color: #d4d9dc;
}

.specs-details {
  padding: clamp(28px, 4.5vw, 58px);
}

.specs-details h3 {
  margin: 0 0 24px;
  font-size: 18px;
}

.specs-details dl {
  margin: 0;
}

.specs-details dl > div {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 14px 0;
  border-top: 1px solid var(--line);
  font-size: 13px;
}

.specs-details dt {
  color: var(--muted);
}

.specs-details dd {
  margin: 0;
  font-weight: 700;
  text-align: right;
}

.applications-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  border-top: 1px solid var(--line);
  border-left: 1px solid var(--line);
}

.application-card {
  min-height: 190px;
  padding: 26px 28px;
  border-right: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
  background: rgba(255, 255, 255, 0.015);
  transition: background 180ms ease, transform 180ms ease;
}

.application-card:hover {
  transform: translateY(-3px);
  background: rgba(156, 25, 56, 0.11);
}

.application-number {
  color: #d34a68;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 1.5px;
}

.application-card h3 {
  margin: 24px 0 9px;
  font-size: 17px;
}

.application-card p {
  margin: 0;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.65;
}

.gallery-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 30px;
}

.gallery-heading > p {
  max-width: 340px;
  margin: 0 0 6px;
  color: var(--muted);
  font-size: 14px;
  line-height: 1.7;
}

.image-gallery {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 14px;
}

.gallery-image {
  position: relative;
  grid-column: span 2;
  min-width: 0;
  margin: 0;
  overflow: hidden;
  border: 1px solid var(--line);
  background: var(--surface);
}

.gallery-image:nth-child(4) {
  grid-column: 2 / span 2;
}

.gallery-image img {
  display: block;
  width: 100%;
  height: clamp(210px, 26vw, 340px);
  object-fit: cover;
  transition: transform 350ms ease;
}

.gallery-image:hover img {
  transform: scale(1.035);
}

.gallery-image figcaption {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding: 13px 15px;
  color: var(--muted);
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 1.2px;
}

.gallery-image figcaption span:first-child {
  color: var(--text);
}

.video-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.video-card {
  min-width: 0;
  padding: 12px;
  border: 1px solid var(--line);
  background: var(--surface);
}

.video-card video {
  display: block;
  width: 100%;
  max-height: 480px;
  aspect-ratio: 16 / 10;
  background: #090a0b;
  object-fit: cover;
}

.video-card h3 {
  margin: 16px 5px 5px;
  font-size: 13px;
  letter-spacing: 0.8px;
  text-transform: uppercase;
}

.page-footer {
  padding: 20px 0 4px;
  border-top: 1px solid var(--line);
  color: var(--muted);
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 1.6px;
}

@media (max-width: 850px) {
  .intro-section {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .intro-visual {
    width: min(100% - 18px, 580px);
    min-height: 0;
    margin-left: 18px;
  }

  .intro-visual img {
    height: min(68vw, 440px);
  }

  .specs-card {
    grid-template-columns: 1fr;
  }

  .specs-feature {
    min-height: 280px;
    border-right: 0;
    border-bottom: 1px solid var(--line);
  }

  .applications-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .gallery-image:nth-child(4) {
    grid-column: span 2;
  }
}

@media (max-width: 560px) {
  .totem-page {
    padding: 76px 20px 24px;
  }

  .topline-index {
    display: none;
  }

  .page-topline {
    justify-content: flex-start;
  }

  .intro-section {
    padding: 54px 0 68px;
  }

  .intro-copy h1 {
    font-size: clamp(38px, 12vw, 58px);
  }

  .intro-copy > p:not(.eyebrow) {
    font-size: 14px;
  }

  .intro-visual img {
    height: 320px;
  }

  .quote-band {
    gap: 14px;
    margin-bottom: 78px;
    padding: 26px 18px;
  }

  .quote-mark {
    font-size: 48px;
  }

  .quote-rule {
    display: none;
  }

  .specs-section,
  .applications-section,
  .gallery-section,
  .video-section {
    padding-bottom: 78px;
  }

  .specs-feature {
    min-height: 240px;
    padding: 25px;
  }

  .specs-details {
    padding: 24px 20px;
  }

  .specs-details dl > div {
    gap: 12px;
    font-size: 12px;
  }

  .applications-grid,
  .video-grid {
    grid-template-columns: 1fr;
  }

  .application-card {
    min-height: 0;
    padding: 22px;
  }

  .application-card h3 {
    margin-top: 15px;
  }

  .gallery-heading {
    display: block;
  }

  .gallery-heading > p {
    margin-top: 16px;
  }

  .image-gallery {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
  }

  .gallery-image,
  .gallery-image:nth-child(4) {
    grid-column: span 1;
  }

  .gallery-image:nth-child(5) {
    grid-column: 1 / -1;
  }

  .gallery-image img {
    height: 220px;
  }

  .gallery-image:nth-child(5) img {
    height: 270px;
  }

  .gallery-image figcaption {
    display: block;
    padding: 10px;
    font-size: 8px;
  }

  .gallery-image figcaption span {
    display: block;
  }

  .gallery-image figcaption span + span {
    margin-top: 6px;
  }

  .page-footer {
    align-items: flex-start;
    flex-direction: column;
    gap: 10px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .application-card,
  .gallery-image img {
    transition: none;
  }
}
</style>
