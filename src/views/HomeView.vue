<template>
  <main class="stage">
    <div class="sky" aria-hidden="true">
      <span class="star s1"></span>
      <span class="star s2"></span>
      <span class="star s3"></span>
      <span class="star s4"></span>
      <span class="star s5"></span>
      <span class="star s6"></span>
    </div>

    <article class="card">
      <div class="column">
      <figure class="photo">
        <img :src="photo" alt="Picnic en la viña, entre parras y mantas">
      </figure>

      <footer class="foot">
        <p class="place-line">
          <span class="address">Camino Aculeo Km 2,5, sector Mansel · Champa, Paine</span>
          <span class="routes">
            Cómo llegar
            <a
              href="https://www.google.com/maps/dir/?api=1&destination=Mujer%20Andina%20Wines%20Champa%20Paine"
              target="_blank"
              rel="noopener"
            >Google Maps</a>
            <a
              href="https://www.waze.com/ul?q=Mujer%20Andina%20Wines%20Champa&navigate=yes"
              target="_blank"
              rel="noopener"
            >Waze</a>
          </span>
        </p>

        <div class="wa-block">
          <p class="wa-note">Contáctanos para comprar y personalizar tu gift card</p>
          <div class="wa-links">
            <a
              class="wa"
              href="https://wa.me/56996450950?text=Hola%2C%20me%20regalaron%20una%20Gift%20Card%20de%20Mujer%20Andina%20Wines%20y%20quisiera%20coordinar%20la%20visita."
              target="_blank"
              rel="noopener"
            >
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12.04 2C6.58 2 2.15 6.4 2.15 11.83c0 1.74.46 3.44 1.34 4.94L2 22l5.39-1.4a10.1 10.1 0 0 0 4.65 1.12h.01c5.46 0 9.89-4.4 9.89-9.83C21.94 6.4 17.5 2 12.04 2zm5.76 14.12c-.24.68-1.4 1.3-1.94 1.38-.5.08-1.12.11-1.81-.11-.41-.14-.95-.31-1.64-.61-2.89-1.25-4.77-4.16-4.91-4.35-.14-.19-1.16-1.54-1.16-2.94s.73-2.08 1-2.37c.26-.28.57-.35.76-.35h.55c.17 0 .41-.07.64.49.24.58.82 2 .89 2.15.07.14.12.31.02.5-.1.19-.14.31-.28.48-.14.17-.3.37-.42.5-.14.14-.28.29-.12.56.16.28.72 1.18 1.54 1.91 1.06.94 1.95 1.23 2.23 1.37.28.14.44.12.6-.07.17-.19.7-.81.88-1.09.19-.28.37-.23.62-.14.26.09 1.62.76 1.9.9.28.14.46.21.53.33.07.12.07.68-.17 1.36z"/>
              </svg>
              +56 9 9645 0950
            </a>
            <a
              class="wa"
              href="https://wa.me/56998241579?text=Hola%2C%20me%20regalaron%20una%20Gift%20Card%20de%20Mujer%20Andina%20Wines%20y%20quisiera%20coordinar%20la%20visita."
              target="_blank"
              rel="noopener"
            >
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12.04 2C6.58 2 2.15 6.4 2.15 11.83c0 1.74.46 3.44 1.34 4.94L2 22l5.39-1.4a10.1 10.1 0 0 0 4.65 1.12h.01c5.46 0 9.89-4.4 9.89-9.83C21.94 6.4 17.5 2 12.04 2zm5.76 14.12c-.24.68-1.4 1.3-1.94 1.38-.5.08-1.12.11-1.81-.11-.41-.14-.95-.31-1.64-.61-2.89-1.25-4.77-4.16-4.91-4.35-.14-.19-1.16-1.54-1.16-2.94s.73-2.08 1-2.37c.26-.28.57-.35.76-.35h.55c.17 0 .41-.07.64.49.24.58.82 2 .89 2.15.07.14.12.31.02.5-.1.19-.14.31-.28.48-.14.17-.3.37-.42.5-.14.14-.28.29-.12.56.16.28.72 1.18 1.54 1.91 1.06.94 1.95 1.23 2.23 1.37.28.14.44.12.6-.07.17-.19.7-.81.88-1.09.19-.28.37-.23.62-.14.26.09 1.62.76 1.9.9.28.14.46.21.53.33.07.12.07.68-.17 1.36z"/>
              </svg>
              +56 9 9824 1579
            </a>
          </div>
        </div>
      </footer>
      </div>

      <section class="panel">
        <p class="kicker">Gift Card</p>

        <p class="wish">¿Buscando algo diferente</p>
        <h1>para regalarle a esa persona especial?</h1>
        <p class="here">¡Aquí lo tienes!</p>
        <p class="promise">Una experiencia única, que nunca olvidará...</p>
        <p v-if="experienceName" class="name">{{ experienceName }}</p>

        <p class="detail">
          Un tour con degustación guiada de cuatro galardonados espumantes y vinos de autor en viña Mujer Andina Wines, reconocida como Mejor Viña Emergente en los Premios Enoturismo Chile de Corfo y por guías nacionales e internacionales. Empresa certificada por Women Owned International.
        </p>

        <ul class="prices">
          <li><span>1 pax</span><span class="amount">$60.000</span></li>
          <li><span>2 pax</span><span class="amount">$110.000</span></li>
          <li><span>3 pax</span><span class="amount">$150.000</span></li>
          <li><span>Desde 4 pax</span><span class="amount">$45.000 <span class="per">por pax</span></span></li>
        </ul>
        <p class="includes">
          <span>Incluye</span> tabla de quesos, frutos secos y frutas de la estación.<br>
          <span>No incluye</span> transporte a la viña.
        </p>
      </section>

      <div class="identity">
        <p class="motto">
          Los Andes nuestra inspiración,<br>
          las burbujas y el vino nuestra mayor motivación.
        </p>
        <p class="about">
          Viña boutique familiar del Valle del Maipo, fundada en 2012 en Champa, Paine, especializada en espumantes de método tradicional con uvas orgánicas y en vinos de autor de cuatro terroirs chilenos. Dirigida por su enóloga fundadora, Andrea Jure Duarte. Reconocida como Mejor Viña Emergente en los Premios Enoturismo Chile de Corfo y por guías nacionales e internacionales. Empresa de capital mayoritariamente femenino certificada por Women Owned International.
        </p>
        <img class="seal" :src="seal" alt="Mujer Andina Wines">
        <p class="social">
          <a
            class="icon ig"
            href="https://www.instagram.com/mujerandinawines/"
            target="_blank"
            rel="noopener"
            aria-label="Instagram de Mujer Andina Wines"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <defs>
                <linearGradient id="ig-brand" x1="2" y1="22" x2="22" y2="2" gradientUnits="userSpaceOnUse">
                  <stop offset="0" stop-color="#fccc63"/>
                  <stop offset="0.35" stop-color="#f77737"/>
                  <stop offset="0.65" stop-color="#e1306c"/>
                  <stop offset="1" stop-color="#833ab4"/>
                </linearGradient>
              </defs>
              <rect x="3.2" y="3.2" width="17.6" height="17.6" rx="5" fill="none" stroke="url(#ig-brand)" stroke-width="1.7"/>
              <circle cx="12" cy="12" r="4" fill="none" stroke="url(#ig-brand)" stroke-width="1.7"/>
              <circle cx="17.3" cy="6.7" r="1" fill="url(#ig-brand)" stroke="none"/>
            </svg>
          </a>
          <a
            class="site"
            href="https://www.mujerandinawines.cl/"
            target="_blank"
            rel="noopener"
          >www.mujerandinawines.cl</a>
          <a
            class="icon fb"
            href="https://www.facebook.com/mujerandinawines"
            target="_blank"
            rel="noopener"
            aria-label="Facebook de Mujer Andina Wines"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M14.2 8.5V6.9c0-.7.2-1.2 1.3-1.2H17V3.1h-2c-2.5 0-3.6 1.2-3.6 3.4v2H9.2v2.7h2.2V21h3.2v-9.8h2.2l.3-2.7h-2.9z"/>
            </svg>
          </a>
        </p>
      </div>
    </article>
  </main>
</template>

<script>
import seal from '@/assets/logo-maw-blanco.png'

export default {
  name: 'HomeView',
  data() {
    return {
      seal,
      photo: `${process.env.BASE_URL}enoturismo.jpg`,
      experienceName: ''
    }
  }
}
</script>

<style scoped>
.stage {
  min-height: 100vh;
  min-height: 100dvh;
  display: grid;
  place-items: center;
  position: relative;
  padding: 28px 20px 48px;
  overflow: hidden;
  background:
    radial-gradient(circle at 12% 8%, rgba(232, 201, 138, 0.22), transparent 22%),
    radial-gradient(circle at 88% 18%, rgba(255, 244, 214, 0.14), transparent 18%),
    radial-gradient(circle at 70% 92%, rgba(232, 201, 138, 0.12), transparent 24%),
    linear-gradient(180deg, #1c4a36 0%, #143528 42%, #0e291f 100%);
}

.sky {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.star {
  position: absolute;
  width: 8px;
  height: 8px;
  background: #e7c98a;
  transform: rotate(45deg);
  filter: drop-shadow(0 0 4px rgba(231, 201, 138, 0.9));
}

.star::before,
.star::after {
  content: "";
  position: absolute;
  left: 50%;
  top: 50%;
  background: #f8e7c0;
  transform: translate(-50%, -50%);
}

.star::before {
  width: 1px;
  height: 220%;
}

.star::after {
  width: 220%;
  height: 1px;
}

.s1 { top: 46%; left: 5%; }
.s2 { top: 12%; right: 10%; width: 6px; height: 6px; }
.s3 { bottom: 14%; left: 12%; width: 6px; height: 6px; }
.s4 { top: 38%; left: 4%; width: 5px; height: 5px; }
.s5 { bottom: 22%; right: 18%; }
.s6 { top: 18%; left: 48%; width: 5px; height: 5px; }

.card {
  position: relative;
  z-index: 1;
  width: min(1040px, 100%);
  display: grid;
  grid-template-columns: 1.25fr 0.85fr;
  align-items: start;
  column-gap: 8px;
  background: transparent;
}

.column {
  grid-column: 1;
  grid-row: 1;
  align-self: stretch;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  min-width: 0;
}

.photo {
  grid-column: 1;
  grid-row: 1;
  margin: 0;
  display: flex;
  flex-direction: column;
}

.photo img {
  width: 100%;
  height: auto;
  display: block;
  -webkit-mask-image:
    linear-gradient(to right, transparent 0%, #000 12%, #000 52%, transparent 98%),
    linear-gradient(to bottom, transparent 0%, #000 12%, #000 88%, transparent 100%);
  -webkit-mask-composite: source-in;
  mask-image:
    linear-gradient(to right, transparent 0%, #000 12%, #000 52%, transparent 98%),
    linear-gradient(to bottom, transparent 0%, #000 12%, #000 88%, transparent 100%);
  mask-composite: intersect;
}

.panel {
  grid-column: 2;
  grid-row: 1;
  align-self: start;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  text-align: left;
  margin-top: 0;
  padding: 12px 8px 12px 0;
  color: #f4f7f1;
  background: transparent;
}

.seal {
  position: static;
  width: 136px;
  height: auto;
  margin: 4px 0 -24px;
  mix-blend-mode: screen;
}

.social {
  position: static;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 18px;
  margin: 0;
  color: #f3e6c4;
}

.social .icon {
  display: flex;
  flex: none;
  color: inherit;
  text-decoration: none;
}

.social svg {
  width: 28px;
  height: 28px;
  display: block;
}

.social .fb svg {
  fill: #1877f2;
}

.site {
  font-family: "Raleway", sans-serif;
  font-size: 18px;
  font-weight: 400;
  letter-spacing: 0.02em;
  line-height: 1;
  color: inherit;
  text-decoration: none;
  white-space: nowrap;
  border-bottom: 1px solid rgba(228, 201, 138, 0.45);
}

.kicker {
  margin: 0 0 14px;
  font-family: "Raleway", sans-serif;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.42em;
  text-transform: uppercase;
  color: #e4c98a;
}

.wish {
  margin: 0;
  max-width: 11ch;
  font-family: "Great Vibes", cursive;
  font-size: clamp(36px, 3.4vw, 46px);
  line-height: 1.05;
  color: #f3e6c4;
}

h1 {
  margin: 10px 0 0;
  max-width: 18ch;
  font-family: "Cormorant Garamond", serif;
  font-weight: 500;
  font-style: italic;
  font-size: clamp(26px, 2.5vw, 32px);
  line-height: 1.15;
}

.here {
  margin: 16px 0 0;
  font-family: "Great Vibes", cursive;
  font-size: clamp(34px, 3.2vw, 42px);
  line-height: 1;
  color: #f3e6c4;
}

.promise {
  margin: 6px 0 0;
  max-width: 22ch;
  font-family: "Cormorant Garamond", serif;
  font-weight: 500;
  font-style: italic;
  font-size: clamp(20px, 2vw, 24px);
  line-height: 1.25;
  color: #f4f7f1;
}

.name {
  margin: 10px 0 0;
  font-family: "Cormorant Garamond", serif;
  font-style: italic;
  font-size: 20px;
  color: #e4c98a;
}

.detail {
  margin: 16px 0 0;
  max-width: 32ch;
  font-family: "Raleway", sans-serif;
  font-size: 13px;
  font-weight: 300;
  line-height: 1.55;
  color: rgba(244, 247, 241, 0.82);
}

.prices {
  list-style: none;
  margin: 18px 0 0;
  padding: 0;
  width: 100%;
  max-width: 19rem;
  display: grid;
  gap: 3px;
}

.prices li {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 18px;
  font-family: "Raleway", sans-serif;
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(244, 247, 241, 0.72);
}

.amount {
  font-family: "Cormorant Garamond", serif;
  font-style: italic;
  font-size: 20px;
  font-weight: 500;
  letter-spacing: 0;
  text-transform: none;
  color: #e4c98a;
}

.per {
  font-family: "Raleway", sans-serif;
  font-style: italic;
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.04em;
  color: rgba(228, 201, 138, 0.9);
}

.includes {
  margin: 14px 0 0;
  max-width: 32ch;
  font-family: "Raleway", sans-serif;
  font-size: 12px;
  font-weight: 300;
  font-style: italic;
  line-height: 1.5;
  color: rgba(244, 247, 241, 0.78);
}

.includes span {
  font-style: normal;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: #e4c98a;
}

.address {
  margin: 0;
  font-family: "Raleway", sans-serif;
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.06em;
  line-height: 1.5;
  text-transform: uppercase;
  color: rgba(244, 247, 241, 0.55);
}

.foot {
  grid-column: 1;
  grid-row: 2;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  width: 100%;
  gap: 14px;
  margin-top: auto;
  margin-bottom: auto;
  padding: 0 8% 0 0;
  text-align: left;
}

.identity {
  position: relative;
  grid-column: 1 / -1;
  grid-row: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 28px;
  padding: 0;
  text-align: center;
}

.motto {
  margin: 0;
  font-family: "Cormorant Garamond", serif;
  font-style: italic;
  font-size: clamp(18px, 2vw, 22px);
  line-height: 1.35;
  color: #f3e6c4;
}

.about {
  display: none;
  margin: 10px 0 0;
  font-family: "Raleway", sans-serif;
  font-size: 11px;
  font-weight: 300;
  line-height: 1.6;
  color: rgba(244, 247, 241, 0.62);
}

.place-line {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: flex-start;
  gap: 8px 16px;
  margin: 0;
}

.routes {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 10px;
  margin: 0;
  font-family: "Raleway", sans-serif;
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(244, 247, 241, 0.5);
}

.routes a {
  color: #f3e6c4;
  text-decoration: none;
  border-bottom: 1px solid rgba(228, 201, 138, 0.45);
}

.wa-block {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  margin: 10px 0 0;
}

.wa-note {
  margin: 0;
  max-width: none;
  font-family: "Raleway", sans-serif;
  font-size: clamp(11px, 3.5vw, 14px);
  font-weight: 400;
  font-style: italic;
  line-height: 1.4;
  white-space: nowrap;
  color: rgba(244, 247, 241, 0.86);
}

.wa-links {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
}

.wa {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 10px;
  margin: 0;
  max-width: none;
  font-family: "Raleway", sans-serif;
  font-size: 14px;
  font-weight: 400;
  font-style: normal;
  letter-spacing: 0.02em;
  line-height: 1.4;
  color: rgba(244, 247, 241, 0.86);
  text-decoration: none;
}

.wa svg {
  width: 34px;
  height: 34px;
  flex: none;
  fill: #25d366;
}

@media (max-width: 1199px) {
  .stage {
    padding: 18px 16px 292px;
  }

  .column {
    display: contents;
  }

  .card {
    position: static;
    grid-template-columns: 1fr;
    row-gap: 0;
  }

  .seal {
    position: absolute;
    left: 50%;
    top: auto;
    bottom: 28px;
    width: 160px;
    margin: 0;
    transform: translateX(-50%);
  }

  .social {
    position: absolute;
    left: 50%;
    top: auto;
    bottom: 26px;
    transform: translateX(-50%);
  }

  .photo,
  .panel,
  .identity,
  .foot {
    grid-column: 1;
  }

  .photo { grid-row: 1; }
  .panel {
    grid-column: 1;
    grid-row: 2;
    justify-self: center;
    align-self: start;
    align-items: center;
    text-align: center;
    width: min(34rem, 100%);
    padding: 12px 28px 16px;
  }
  .identity { grid-row: 3; }
  .foot {
    grid-row: 4;
    align-items: center;
    margin-top: 4px;
    margin-bottom: 0;
    padding: 0 12px 8px;
    text-align: center;
  }

  .place-line,
  .routes,
  .wa,
  .wa-block,
  .wa-links {
    align-items: center;
    justify-content: center;
  }

  .wa-note {
    max-width: none;
    white-space: nowrap;
  }

  .prices,
  .includes {
    margin-left: auto;
    margin-right: auto;
  }

  .wish,
  .here,
  .promise {
    max-width: none;
  }

  .panel h1,
  .detail,
  .name,
  .promise {
    margin-left: auto;
    margin-right: auto;
  }

  .identity {
    position: static;
    margin-top: 0;
    padding: 0;
  }

  .motto {
    position: absolute;
    left: 50%;
    right: auto;
    width: min(28rem, calc(100% - 48px));
    bottom: 178px;
    transform: translateX(-50%);
    text-align: center;
  }
}

@media (max-width: 800px) {
  .s3 {
    top: auto;
    left: 18px;
    bottom: 40px;
  }

  .s5 {
    top: 38%;
    right: 8%;
    bottom: auto;
  }

  .stage {
    padding: 18px 8px 240px;
  }

  .motto {
    left: 20px;
    right: 20px;
    width: auto;
    bottom: 150px;
    transform: none;
  }

  .seal {
    width: 132px;
    bottom: 26px;
  }

  .social {
    bottom: 18px;
  }

  .photo img {
    -webkit-mask-image:
      linear-gradient(to bottom, transparent 0%, #000 14%, #000 64%, transparent 100%),
      linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
    mask-image:
      linear-gradient(to bottom, transparent 0%, #000 14%, #000 64%, transparent 100%),
      linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
  }

  .wish {
    font-size: 40px;
  }

  .here {
    font-size: 38px;
  }
}

@media (max-width: 700px) {
  .panel {
    align-items: flex-start;
    justify-self: start;
    align-self: start;
    justify-content: flex-start;
    text-align: left;
    width: auto;
    padding: 4px 22px 12px;
  }
}
</style>
