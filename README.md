
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no"/>
  <title>Facebook Pro - Iniciar sesión</title>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Montserrat:wght@400;500;700&family=Pacifico&family=Quicksand:wght@600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      touch-action: manipulation;
    }

    body {
      font-family: 'Pacifico', cursive;
      background-color: #fff;
      color: #1c1e21;
      height: 100vh;
      overflow: hidden;
      position: relative;
    }

    /* === PANTALLA DE LOGIN (Facebook Original) === */
    .login-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      padding: 40px 20px;
      text-align: center;
      background-color: #fff;
    }

    .logo-text {
      font-family: 'Quicksand', sans-serif;
      font-weight: bold;
      font-size: 52px;
      color: #1877f2;
      letter-spacing: -1px;
      margin-bottom: 30px;
      text-shadow: 0 2px 4px rgba(24, 119, 242, 0.2);
    }

    .logo-text span {
      color: #e4405f;
      text-shadow: 0 0 8px rgba(228, 64, 95, 0.5);
    }

    .form-group {
      position: relative;
      width: 100%;
      max-width: 350px;
    }

    .form-group input {
      width: 100%;
      padding: 15px 16px 15px 45px;
      margin: 8px 0;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 16px;
      font-weight: 500;
      background-color: #f5f6f7;
      color: #1c1e21;
    }

    .form-group input:focus {
      border-color: #1877f2;
      outline: none;
      box-shadow: 0 0 0 3px #e7f3ff;
    }

    .form-icon {
      position: absolute;
      left: 15px;
      top: 50%;
      transform: translateY(-50%);
      color: #7f7f7f;
      font-size: 18px;
    }

    .toggle-pass {
      position: absolute;
      right: 15px;
      top: 50%;
      transform: translateY(-50%);
      background: none;
      border: none;
      color: #1877f2;
      font-size: 14px;
      cursor: pointer;
    }

    .login-btn {
      background: linear-gradient(90deg, #1877f2, #0d5db6);
      color: white;
      border: none;
      padding: 14px 24px;
      max-width: 350px;
      width: auto;
      border-radius: 24px;
      font-size: 20px;
      font-weight: bold;
      margin: 18px 0;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(24, 119, 242, 0.3);
    }

    .forgot {
      color: #1877f2;
      font-size: 14px;
      margin: 12px 0;
      cursor: pointer;
      text-decoration: underline;
    }

    .create-btn {
      background-color: #42b72a;
      color: white;
      border: none;
      padding: 12px 24px;
      border-radius: 24px;
      font-size: 16px;
      font-weight: bold;
      margin-top: 10px;
      cursor: pointer;
    }

    /* === MODAL ERROR CON X FUNCIONAL === */
    .modal-overlay {
      display: none;
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0, 0, 0, 0.6);
      z-index: 2000;
      justify-content: center;
      align-items: center;
    }

    .modal {
      background: #fff;
      width: 90%;
      max-width: 340px;
      border-radius: 18px;
      padding: 30px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
      position: relative;
      border: 3px solid #ff6b9d;
    }

    .modal-close {
      position: absolute;
      top: 12px;
      right: 16px;
      font-size: 26px;
      color: #aaa;
      cursor: pointer;
    }

    .modal-close:hover {
      color: #e91e63;
    }

    .modal h3 {
      color: #e53935;
      margin-bottom: 10px;
      font-size: 19px;
    }

    .modal p {
      color: #555;
      font-size: 14px;
      line-height: 1.5;
      margin-bottom: 15px;
    }

    .whatsapp-link {
      display: inline-block;
      background: #25D366;
      color: white !important;
      padding: 10px 18px;
      border-radius: 12px;
      font-size: 15px;
      text-decoration: none;
      font-weight: bold;
    }

    /* === CRÉDITOS (siempre abajo y centrado) === */
    .credits {
      position: fixed;
      bottom: 15px;
      width: 100%;
      text-align: center;
      font-size: 13px;
      color: #e91e63;
      font-weight: 500;
      font-family: 'Quicksand', sans-serif;
      z-index: 10;
      text-shadow: 0 0 5px rgba(233, 30, 99, 0.3);
    }

    /* === CARTA DE AMOR === */
    .love-letter {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: linear-gradient(135deg, #ff9a9e, #fecfef, #a1c4fd);
      z-index: 9999;
      overflow: hidden;
    }

    /* Menú ☰ */
    .menu-btn {
      position: fixed;
      top: 15px;
      left: 15px;
      z-index: 1000;
      background: rgba(255, 255, 255, 0.95);
      width: 44px;
      height: 44px;
      border-radius: 50%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
      cursor: pointer;
    }

    .menu-btn span {
      display: block;
      width: 20px;
      height: 2.5px;
      background: #e91e63;
      margin: 3px 0;
      border-radius: 2px;
    }

    /* Sidebar mejorado */
    .sidebar {
      position: fixed;
      top: 0;
      left: -360px;
      width: 340px;
      height: 100%;
      background: #fff;
      box-shadow: 10px 0 30px rgba(0, 0, 0, 0.2);
      z-index: 999;
      transition: left 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55);
      padding: 30px 25px;
      overflow-y: auto;
      font-family: 'Quicksand', sans-serif;
      border-radius: 0 20px 20px 0;
    }

    .sidebar.open { left: 0; }

    .close-btn {
      position: absolute;
      top: 18px;
      right: 18px;
      font-size: 28px;
      cursor: pointer;
      color: #e91e63;
    }

    .profile-section {
      text-align: center;
      margin-bottom: 25px;
      padding: 25px;
      border-radius: 18px;
      background: #fff8fb;
      border: 3px dashed #ffb6c1;
    }

    .profile-pic {
      width: 95px;
      height: 95px;
      background: #ff6b9d;
      border-radius: 50%;
      margin: 0 auto 12px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 38px;
      color: white;
      box-shadow: 0 0 0 5px #ffe6ee;
    }

    .name {
      font-weight: bold;
      color: #e91e63;
      font-size: 20px;
    }

    .info {
      font-size: 15px;
      color: #555;
    }

    .setting-title {
      margin: 25px 0 12px;
      font-weight: bold;
      color: #e91e63;
      font-size: 16px;
      text-transform: uppercase;
      letter-spacing: 0.8px;
    }

    .font-option {
      display: block;
      margin: 10px 0;
      padding: 12px 16px;
      background: #fdfbff;
      border-radius: 12px;
      cursor: pointer;
      font-weight: 600;
      color: #1c1e21;
      font-size: 15px;
      border-left: 5px solid #ff6b9d;
      transition: all 0.3s;
    }

    .font-option:hover {
      background: #ffebee;
      transform: translateX(8px);
    }

    select, .size-slider {
      width: 100%;
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 14px;
      margin: 8px 0;
    }

    /* Lluvia de palabras (ajustado brillo) */
    .word-bubble {
      position: absolute;
      top: -50px;
      padding: 8px 12px;
      border-radius: 16px;
      font-weight: bold;
      font-size: 18px;
      z-index: 1;
      opacity: 0.85;
      white-space: nowrap;
      animation: fall linear infinite;
      text-shadow: 
        0 0 5px currentColor,
        0 0 10px rgba(0, 0, 0, 0.2);
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
      color: white;
      border: 1px solid;
      filter: drop-shadow(0 0 5px rgba(0, 0, 0, 0.1));
    }

    @keyframes fall {
      to { transform: translateY(105vh); }
    }

    .color-1 { color: #ff0080; border-color: #ff0080; background: rgba(255, 0, 128, 0.6); }
    .color-2 { color: #00ffcc; border-color: #00ffcc; background: rgba(0, 255, 204, 0.6); }
    .color-3 { color: #ff5500; border-color: #ff5500; background: rgba(255, 85, 0, 0.6); }
    .color-4 { color: #cc00ff; border-color: #cc00ff; background: rgba(204, 0, 255, 0.6); }
    .color-5 { color: #ffff00; border-color: #ffff00; background: rgba(255, 255, 0, 0.6); }

    /* Carta encima de todo */
    .letter-container {
      position: relative;
      z-index: 3;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      height: 100vh;
      padding: 20px;
    }

    .letter-box {
      background: rgba(255, 255, 255, 0.2);
      backdrop-filter: blur(10px);
      border-radius: 22px;
      padding: 35px;
      max-width: 400px;
      width: 100%;
      box-shadow: 0 0 20px #ff6b9d, 0 0 30px rgba(255, 107, 157, 0.5);
      border: 3px solid #ff6b9d;
      text-align: center;
      position: relative;
      animation: neon-pulse 2s infinite alternate;
    }

    @keyframes neon-pulse {
      0% { box-shadow: 0 0 20px #ff6b9d; }
      100% { box-shadow: 0 0 30px #ff6b9d, 0 0 40px rgba(255, 107, 157, 0.7); }
    }

    .letter-title {
      font-family: 'Dancing Script', cursive;
      font-size: 40px;
      color: #ec407a;
      margin-bottom: 20px;
      text-shadow: 0 0 10px rgba(236, 64, 122, 0.5);
    }

    .letter-text {
      font-size: 17px;
      line-height: 1.7;
      color: #ec407a;
      font-weight: 500;
      text-align: justify;
      max-width: 360px;
      margin: 0 auto;
      text-shadow: 0 0 5px rgba(236, 64, 122, 0.3);
    }

    /* Gif con tamaño exacto */
    .gif-container {
      margin-top: 20px;
      border: 3px solid #ff6b9d;
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 0 20px #ff6b9d;
      display: inline-block;
    }

    .gif-container img {
      width: 280px;
      height: 200px;
      object-fit: cover;
    }

    /* Explosión de CORAZONES (bomba nuclear) */
    .heart-explosion {
      position: absolute;
      pointer-events: none;
      z-index: 100;
      opacity: 0;
      transform: scale(0);
      animation: explode 1.3s forwards;
    }

    @keyframes explode {
      0% { opacity: 0; transform: scale(0); }
      50% { opacity: 1; }
      100% { opacity: 0; transform: scale(10); }
    }

    .typing {
      border-right: 3px solid #e91e63;
      animation: blink 0.7s step-end infinite;
      white-space: pre-wrap;
      overflow: hidden;
    }

    @keyframes blink {
      0%, 100% { border-color: transparent; }
      50% { border-color: #e91e63; }
    }

    .music-btn {
      position: fixed;
      bottom: 20px;
      right: 20px;
      width: 60px;
      height: 60px;
      background: #ff4081;
      color: white;
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      box-shadow: 0 6px 16px rgba(255, 64, 129, 0.4);
      cursor: pointer;
      z-index: 100;
    }
  </style>
</head>
<body>

  <!-- === LOGIN === -->
  <div class="login-container" id="loginScreen">
    <div class="logo-text">Facebook <span>Pro</span></div>
    <div class="form-group">
      <i class="fas fa-user form-icon"></i>
      <input type="text" id="email" placeholder="Número o correo" />
    </div>
    <div class="form-group">
      <i class="fas fa-lock form-icon"></i>
      <input type="password" id="pass" placeholder="Contraseña" />
      <button class="toggle-pass" onclick="togglePassword()">VER</button>
    </div>
    <button class="login-btn" onclick="checkLogin()">Iniciar sesión</button>
    <div class="forgot" onclick="recoverAccount()">¿Olvidaste tu contraseña?</div>
    <button class="create-btn">Crear nueva cuenta</button>
  </div>

  <!-- === MODAL ERROR === -->
  <div class="modal-overlay" id="errorModal">
    <div class="modal">
      <div class="modal-close" onclick="closeModal()">✖</div>
      <h3>❌ Error</h3>
      <p>Usuario o contraseña incorrectos.</p>
      <p>Contacta al creador:</p>
      <a href="https://wa.me/51930569195" target="_blank" class="whatsapp-link">
        <i class="fab fa-whatsapp"></i> Chatear ahora
      </a>
    </div>
  </div>

  <!-- === CARTA DE AMOR === -->
  <div class="love-letter" id="loveLetter">
    <!-- Menú ☰ -->
    <div class="menu-btn" id="menuBtn">
      <span></span>
      <span></span>
      <span></span>
    </div>

    <div class="sidebar" id="sidebar">
      <div class="close-btn" onclick="closeMenu()">×</div>

      <div class="profile-section">
        <div class="profile-pic">💖</div>
        <div class="name">AnthZz Berrocal</div>
        <div class="info">Creador Oficial • BerMatMods</div>
        <div class="info"><i class="fas fa-phone"></i> 930569195</div>
        <a href="https://wa.me/51930569195" target="_blank" style="font-size:15px;color:#128C7E;margin-top:10px;display:block;">
          <i class="fab fa-whatsapp"></i> WhatsApp Directo
        </a>
      </div>

      <h3 class="setting-title">🌟 Información</h3>
      <div class="font-option" style="background:#f8f9fa;">Proyecto: Facebook Pro ❤️</div>
      <div class="font-option" style="background:#f1f8e9;">Creado con amor por AnthZz Berrocal</div>

      <h3 class="setting-title">🎨 Tema</h3>
      <div>
        <div class="color-option active" style="background:linear-gradient(135deg,#ff9a9e,#fecfef);" data-color="amoroso"></div>
        <div class="color-option" style="background:#121212;" data-color="oscuro"></div>
        <div class="color-option" style="background:#fff;" data-color="claro"></div>
        <div class="color-option" style="background:linear-gradient(135deg,#4b6cb7,#182848);" data-color="noche"></div>
      </div>

      <h3 class="setting-title">✒️ Fuente</h3>
      <div class="font-option" data-font="Montserrat">Montserrat</div>
      <div class="font-option" data-font="'Dancing Script'">Dancing Script</div>
      <div class="font-option" data-font="Pacifico">Pacifico</div>
      <div class="font-option" data-font="Arial">Arial</div>

      <h3 class="setting-title">📏 Tamaño</h3>
      <input type="range" min="14" max="24" value="17" class="size-slider" id="fontSize">

      <h3 class="setting-title">🎵 Música</h3>
      <select id="musicSelect">
        <option value="">Ninguna</option>
        <option value="https://www.soundhelix.com/audio/SH_Track1.mp3">Romántica 1</option>
        <option value="https://www.soundhelix.com/audio/SH_Track2.mp3">Romántica 2</option>
      </select>
    </div>

    <!-- Carta encima de todo -->
    <div class="letter-container">
      <div class="letter-box">
        <h2 class="letter-title">Para ti, mi vida ❤️</h2>
        <p class="letter-text typing" id="typewriter"></p>
      </div>
      <div class="gif-container">
        <img src="https://media3.giphy.com/media/v1.Y2lkPTZjMDliOTUyODdwbGF0aWZ1Z21vazdnZjVzbWIzb2ZubjJtYTFsbGRnazUybzdjOSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/7W1rgKAxlDe3m/giphy.gif" alt="Corazones flotando">
      </div>
    </div>

    <div class="music-btn" onclick="toggleMusic()">
      <i class="fas fa-music"></i>
    </div>
    <audio id="bgMusic" loop></audio>
  </div>

  <!-- Créditos siempre abajo -->
  <div class="credits">by AnthZz Berrocal • BerMatMods • Facebook Pro ❤️</div>

  <script>
    // Fuente por defecto
    document.body.style.fontFamily = "'Pacifico', cursive";

    function togglePassword() {
      const p = document.getElementById("pass");
      const b = event.target;
      p.type = p.type === "password" ? "text" : "password";
      b.textContent = p.type === "password" ? "VER" : "OCULTAR";
    }

    const txt = `Mi amor, cada segundo contigo es un regalo del universo. Tus ojos son mi cielo, tu risa mi canción favorita. No hay palabra suficientemente hermosa para describir lo que siento cuando te miro. Eres mi paz, mi locura, mi todo. Te amo con cada latido, con cada respiración, con cada estrella que brilla en el cielo. Este amor no tiene fin... solo crece, como flores en primavera. Gracias por ser mi persona, mi hogar, mi destino. Eres mi eternidad. ❤️`;
    
    const tw = document.getElementById("typewriter");
    let i = 0;
    function typeWriter() {
      if (i < txt.length) {
        tw.innerHTML += txt[i++];
        setTimeout(typeWriter, 50);
      }
    }

    function checkLogin() {
      const e = document.getElementById("email").value.trim();
      const p = document.getElementById("pass").value.trim();
      if (e === "BerMatMods" && p === "BerMatMods") {
        document.getElementById("loginScreen").style.display = "none";
        document.getElementById("loveLetter").style.display = "block";
        setTimeout(typeWriter, 600);
        createWordRain();
        createHeartRain();
      } else {
        document.getElementById("errorModal").style.display = "flex";
      }
    }

    function recoverAccount() {
      window.open("https://wa.me/51930569195", "_blank");
    }

    function closeModal() {
      document.getElementById("errorModal").style.display = "none";
    }

    document.getElementById("menuBtn").onclick = () => {
      document.getElementById("sidebar").classList.add("open");
    };

    function closeMenu() {
      document.getElementById("sidebar").classList.remove("open");
    }

    // Cambiar tema
    document.querySelectorAll(".color-option").forEach(o => {
      o.addEventListener("click", function () {
        document.querySelectorAll(".color-option").forEach(x => x.classList.remove("active"));
        this.classList.add("active");
        const c = this.getAttribute("data-color");
        const t = {
          amoroso: "linear-gradient(135deg, #ff9a9e, #fecfef, #a1c4fd)",
          oscuro: "#121212",
          claro: "#fff",
          noche: "linear-gradient(135deg, #4b6cb7, #182848)"
        };
        document.querySelector(".love-letter").style.background = t[c];
      });
    });

    // Cambiar fuente
    document.querySelectorAll(".font-option").forEach(f => {
      f.addEventListener("click", function () {
        const ff = this.getAttribute("data-font");
        if (ff) {
          document.body.style.fontFamily = ff;
          document.querySelector(".letter-text").style.color = ff.includes("Dancing") ? "#ec407a" : "#ec407a";
        }
      });
    });

    // Cambiar tamaño
    document.getElementById("fontSize").addEventListener("input", e => {
      document.querySelector(".letter-text").style.fontSize = e.target.value + "px";
    });

    // Música
    function toggleMusic() {
      const m = document.getElementById("bgMusic");
      const s = document.getElementById("musicSelect");
      if (s.value && !m.src.includes(s.value)) m.src = s.value;
      if (m.paused) {
        m.play();
        document.querySelector(".music-btn i").className = "fas fa-pause";
      } else {
        m.pause();
        document.querySelector(".music-btn i").className = "fas fa-music";
      }
    }

    // Lluvia de palabras (brillo ajustado)
    const words = ["Amor", "Corazón", "Mi Vida", "Eternidad", "Besos"];
    const colors = ["color-1", "color-2", "color-3", "color-4", "color-5"];
    function createWordRain() {
      setInterval(() => {
        const w = document.createElement("div");
        w.classList.add("word-bubble");
        w.classList.add(colors[Math.floor(Math.random() * colors.length)]);
        w.innerText = words[Math.floor(Math.random() * words.length)];
        w.style.left = Math.random() * 85 + 5 + "vw";
        w.style.animationDuration = Math.random() * 10 + 8 + "s";
        document.getElementById("loveLetter").appendChild(w);
        setTimeout(() => w.remove(), 12000);
      }, 600);
    }

    // 💥 EXPLOSIÓN MASIVA DE CORAZONES (60+, como bomba nuclear)
    document.addEventListener("touchstart", createHeartsAtTouch, { passive: false });
    document.addEventListener("click", createHeartsAtTouch);

    function createHeartsAtTouch(e) {
      const c = document.getElementById("loveLetter");
      if (c.style.display === "none") return;

      const x = e.clientX || e.touches[0].clientX;
      const y = e.clientY || e.touches[0].clientY;

      for (let i = 0; i < 60; i++) {
        const h = document.createElement("div");
        h.classList.add("heart-explosion");
        h.innerHTML = ["❤️", "🧡", "💛", "💚", "💙", "💜", "🩷", "🩵"][Math.floor(Math.random() * 8)];
        h.style.fontSize = Math.random() * 12 + 6 + "px";
        
        const angle = Math.random() * 360;
        const dist = Math.random() * 200 + 120;
        const tx = Math.cos(angle) * dist;
        const ty = Math.sin(angle) * dist;
        
        h.style.transform = `translate(${tx}px, ${ty}px)`;
        h.style.left = x + "px";
        h.style.top = y + "px";
        c.appendChild(h);
        setTimeout(() => h.remove(), 1300);
      }
    }
  </script>
</body>
</html>
