# prueba
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>¡Ven a mi cumpleaños! - Thelma</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Elegante Serif, Caligráfica y Sans-Serif limpia -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Great+Vibes&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            ballet: {
              50: '#FFF7F9',
              100: '#FCEBF0',
              200: '#F7D6E0',
              300: '#F0B6C8',
              400: '#E58FA9',
              500: '#D46B8C',
            },
            cream: {
              50: '#FFFCF7',
              100: '#FBF4E9',
              200: '#F2E5D2',
            },
            sage: {
              100: '#EBF2EC',
              200: '#D5E4D7',
              400: '#8EAE93',
              600: '#5C7C62',
            },
            gold: {
              200: '#F3E5AB',
              400: '#D4AF37',
              500: '#C5A059',
              600: '#A6833E',
            },
            capy: {
              light: '#D9B38C',
              main: '#B88456',
              dark: '#8C5B34',
              snout: '#6E4323',
            }
          },
          fontFamily: {
            script: ['"Great Vibes"', 'cursive'],
            serif: ['"Cormorant Garamond"', 'serif'],
            sans: ['"Quicksand"', 'sans-serif'],
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Quicksand', sans-serif;
      background: radial-gradient(circle at top, #FFF7F9 0%, #FBF4E9 55%, #F2E5D2 100%);
      color: #5C4738;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    /* Fondo sutil con textura de puntos dorados/rosa */
    .bg-pattern {
      background-image: radial-gradient(#E58FA9 0.75px, transparent 0.75px), radial-gradient(#C5A059 0.5px, transparent 0.5px);
      background-size: 28px 28px;
      background-position: 0 0, 14px 14px;
      opacity: 0.16;
    }

    /* === Estilos del Sobre Interactivo === */
    #envelope-overlay {
      transition: opacity 0.9s ease, visibility 0.9s ease;
    }
    #envelope-overlay.hidden-overlay {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .envelope-wrapper {
      perspective: 1200px;
      cursor: pointer;
    }

    .envelope-box {
      position: relative;
      width: min(88vw, 340px);
      height: min(60vw, 230px);
      background: linear-gradient(145deg, #F7D6E0 0%, #F0B6C8 100%);
      border-radius: 14px;
      box-shadow: 0 22px 45px rgba(140, 91, 52, 0.18), 0 4px 12px rgba(212, 107, 140, 0.2);
    }

    .envelope-flap {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 55%;
      background: linear-gradient(180deg, #F9E0E7 0%, #F0B6C8 100%);
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      transform-origin: top center;
      transition: transform 0.85s cubic-bezier(0.4, 0, 0.2, 1);
      z-index: 4;
      border-top-left-radius: 14px;
      border-top-right-radius: 14px;
      filter: drop-shadow(0 4px 6px rgba(140, 91, 52, 0.12));
    }

    .envelope-pocket-left {
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, #FCEBF0 0%, #F3C6D4 100%);
      clip-path: polygon(0 0, 52% 52%, 0 100%);
      z-index: 3;
      border-bottom-left-radius: 14px;
      border-top-left-radius: 14px;
    }

    .envelope-pocket-right {
      position: absolute;
      inset: 0;
      background: linear-gradient(225deg, #FCEBF0 0%, #F3C6D4 100%);
      clip-path: polygon(100% 0, 48% 52%, 100% 100%);
      z-index: 3;
      border-bottom-right-radius: 14px;
      border-top-right-radius: 14px;
    }

    .envelope-pocket-bottom {
      position: absolute;
      inset: 0;
      background: linear-gradient(0deg, #F4C8D6 0%, #FBE8EE 100%);
      clip-path: polygon(0 100%, 50% 45%, 100% 100%);
      z-index: 3;
      border-bottom-left-radius: 14px;
      border-bottom-right-radius: 14px;
    }

    .envelope-letter {
      position: absolute;
      left: 6%;
      right: 6%;
      bottom: 8%;
      height: 82%;
      background: #FFFCF7;
      border-radius: 10px;
      border: 1px solid #F2E5D2;
      z-index: 2;
      transition: transform 0.9s cubic-bezier(0.34, 1.56, 0.64, 1) 0.35s;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 14px rgba(140, 91, 52, 0.12);
    }

    .wax-seal {
      position: absolute;
      top: 48%;
      left: 50%;
      transform: translate(-50%, -50%);
      z-index: 5;
      transition: transform 0.5s ease, opacity 0.5s ease;
    }

    /* Estado abierto del sobre */
    .envelope-wrapper.open .envelope-flap {
      transform: rotateX(180deg);
      z-index: 1;
    }

    .envelope-wrapper.open .envelope-letter {
      transform: translateY(-65%);
      z-index: 5;
    }

    .envelope-wrapper.open .wax-seal {
      opacity: 0;
      transform: translate(-50%, -50%) scale(0.5);
    }

    /* Animaciones suaves */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }

    @keyframes pulseSoft {
      0%, 100% { transform: translate(-50%, -50%) scale(1); }
      50% { transform: translate(-50%, -50%) scale(1.07); }
    }

    @keyframes swayIdle {
      0%, 100% { transform: rotate(-2deg); }
      50% { transform: rotate(2deg); }
    }

    @keyframes pinataHit {
      0% { transform: rotate(0deg); }
      15% { transform: rotate(22deg) scale(1.06); }
      30% { transform: rotate(-20deg) scale(1.04); }
      45% { transform: rotate(15deg); }
      60% { transform: rotate(-11deg); }
      75% { transform: rotate(7deg); }
      90% { transform: rotate(-3deg); }
      100% { transform: rotate(0deg); }
    }

    @keyframes spinMusic {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .float-slow {
      animation: floatSlow 4s ease-in-out infinite;
    }

    .seal-pulse {
      animation: pulseSoft 2.4s ease-in-out infinite;
    }

    .pinata-rope {
      transform-origin: top center;
      animation: swayIdle 3.8s ease-in-out infinite;
      cursor: pointer;
    }

    .pinata-rope.swinging {
      animation: pinataHit 1.1s ease-out forwards;
    }

    .music-spinning {
      animation: spinMusic 6s linear infinite;
    }

    /* Tarjeta principal con entrada suave */
    #main-content {
      transition: opacity 1s ease, transform 1s cubic-bezier(0.22, 1, 0.36, 1);
    }
    #main-content.locked {
      opacity: 0;
      transform: translateY(30px) scale(0.98);
      pointer-events: none;
      max-height: 100vh;
      overflow: hidden;
    }
    #main-content.unlocked {
      opacity: 1;
      transform: translateY(0) scale(1);
    }

    /* Canvas de confeti */
    #confetti-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 60;
    }

    /* Partículas de caramelos al golpear piñata */
    .candy-pop {
      position: fixed;
      pointer-events: none;
      z-index: 55;
      font-size: 22px;
      animation: candyBurst 1.1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    @keyframes candyBurst {
      0% {
        opacity: 1;
        transform: translate(0, 0) scale(0.6) rotate(0deg);
      }
      100% {
        opacity: 0;
        transform: translate(var(--dx), var(--dy)) scale(1.2) rotate(var(--rot));
      }
    }

    /* Bordes ornamentales */
    .gold-border {
      border: 1.5px solid rgba(197, 160, 89, 0.45);
      box-shadow: 0 12px 35px rgba(140, 91, 52, 0.08), inset 0 0 0 5px rgba(255, 252, 247, 0.9), inset 0 0 0 6px rgba(240, 182, 200, 0.45);
    }
  </style>
</head>
<body class="min-h-screen relative">
  <!-- Fondo sutil -->
  <div class="fixed inset-0 bg-pattern pointer-events-none z-0"></div>

  <!-- Canvas para lluvia de confeti y pétalos -->
  <canvas id="confetti-canvas"></canvas>

  <!-- Botón flotante de música (visible después de abrir el sobre) -->
  <button
    id="music-toggle"
    type="button"
    aria-label="Activar o silenciar música"
    class="fixed top-4 right-4 z-50 w-12 h-12 rounded-full bg-cream-50/90 backdrop-blur border border-gold-500/50 shadow-lg flex items-center justify-center text-ballet-500 opacity-0 pointer-events-none transition-all duration-500 active:scale-90"
  >
    <!-- Icono música activa -->
    <svg id="icon-music-on" class="w-6 h-6 music-spinning" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M9 18V5l12-2v13"></path>
      <circle cx="6" cy="18" r="3"></circle>
      <circle cx="18" cy="16" r="3"></circle>
    </svg>
    <!-- Icono música silenciada -->
    <svg id="icon-music-off" class="w-6 h-6 hidden text-capy-main" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M9 18V5l12-2v13"></path>
      <circle cx="6" cy="18" r="3"></circle>
      <circle cx="18" cy="16" r="3"></circle>
      <line x1="2" y1="2" x2="22" y2="22"></line>
    </svg>
  </button>

  <!-- ===================================================
       PANTALLA 1: SOBRE CERRADO INTERACTIVO
       =================================================== -->
  <div id="envelope-overlay" class="fixed inset-0 z-40 flex flex-col items-center justify-center px-6 bg-gradient-to-b from-ballet-50 via-cream-100 to-ballet-100">
    <!-- Detalle decorativo superior -->
    <div class="text-center mb-8 float-slow">
      <p class="font-serif italic text-lg tracking-widest text-gold-600 uppercase">Una invitación especial</p>
      <h2 class="font-script text-5xl text-ballet-500 mt-1">Thelma</h2>
      <div class="flex items-center justify-center gap-2 mt-2 text-sage-400">
        <span class="w-10 h-px bg-gold-500/50"></span>
        <span class="text-xs tracking-[0.25em] uppercase text-capy-dark/70 font-semibold">1 de Enero</span>
        <span class="w-10 h-px bg-gold-500/50"></span>
      </div>
    </div>

    <!-- Sobre animado -->
    <div id="envelope-trigger" class="envelope-wrapper" role="button" tabindex="0" aria-label="Toca para abrir la invitación">
      <div class="envelope-box">
        <!-- Solapa superior -->
        <div class="envelope-flap"></div>

        <!-- Tarjeta interior que asoma -->
        <div class="envelope-letter px-4 text-center">
          <p class="font-serif text-xs tracking-[0.2em] uppercase text-gold-600">Estás invitado</p>
          <p class="font-script text-3xl text-ballet-500 my-1">¡Ven a celebrar!</p>
          <div class="w-12 h-px bg-ballet-300 my-1"></div>
          <p class="text-[11px] text-capy-dark font-medium">Capibaras &amp; Ballet</p>
        </div>

        <!-- Bolsillos del sobre -->
        <div class="envelope-pocket-left"></div>
        <div class="envelope-pocket-right"></div>
        <div class="envelope-pocket-bottom"></div>

        <!-- Sello de cera con corazón y moño -->
        <div class="wax-seal seal-pulse flex flex-col items-center">
          <div class="w-16 h-16 rounded-full bg-gradient-to-br from-gold-400 via-gold-500 to-gold-600 shadow-xl flex items-center justify-center border-2 border-cream-50/70">
            <svg class="w-8 h-8 text-cream-50 drop-shadow" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
            </svg>
          </div>
        </div>
      </div>
    </div>

    <!-- Indicador de toque -->
    <div class="mt-10 text-center">
      <button id="open-btn-text" type="button" class="px-6 py-2.5 rounded-full bg-ballet-200/80 border border-ballet-300 text-capy-dark font-semibold text-sm tracking-wide shadow-sm active:scale-95 transition">
        ✨ Toca el sobre para abrir ✨
      </button>
      <p class="text-[11px] text-capy-dark/60 mt-3 flex items-center justify-center gap-1">
        <span>🎵</span> Sube el volumen para escuchar la melodía
      </p>
    </div>
  </div>

  <!-- ===================================================
       PANTALLA 2: INVITACIÓN PRINCIPAL
       =================================================== -->
  <main id="main-content" class="locked relative z-10 w-full max-w-md mx-auto px-4 py-8 pb-16">
    <!-- Tarjeta principal -->
    <article class="bg-cream-50/95 backdrop-blur-sm rounded-[2rem] gold-border overflow-hidden">
      <!-- Listón superior pastel -->
      <div class="bg-gradient-to-r from-ballet-100 via-ballet-200 to-ballet-100 py-2.5 px-4 text-center border-b border-gold-500/30">
        <p class="text-[11px] font-bold tracking-[0.28em] uppercase text-capy-dark/80">
          ✧ Ballet &amp; Capibaras ✧
        </p>
      </div>

      <div class="px-6 pt-7 pb-8 text-center">
        <!-- Título principal requerido -->
        <h1 class="font-serif font-bold text-3xl sm:text-4xl tracking-wider text-capy-dark leading-tight uppercase">
          Ven a mi<br>
          <span class="text-ballet-500">Cumpleaños</span>
        </h1>

        <!-- Separador ornamental -->
        <div class="flex items-center justify-center gap-3 my-4">
          <span class="w-12 h-px bg-gradient-to-r from-transparent to-gold-500"></span>
          <svg class="w-5 h-5 text-gold-500" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 2l2.4 7.4H22l-6 4.6 2.3 7L12 16.5 5.7 21l2.3-7-6-4.6h7.6z"/>
          </svg>
          <span class="w-12 h-px bg-gradient-to-l from-transparent to-gold-500"></span>
        </div>

        <!-- Nombre de la homenajeada -->
        <p class="text-xs uppercase tracking-[0.25em] text-sage-600 font-semibold">En honor a</p>
        <p class="font-script text-6xl text-ballet-500 mt-1 drop-shadow-sm">Thelma</p>

        <!-- Ilustración SVG Principal: Capibara Bailarina con Tutú y Zapatillas -->
        <div class="my-5 flex justify-center float-slow">
          <svg class="w-56 h-56 drop-shadow-md" viewBox="0 0 240 240" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Ilustración de capibara bailarina con tutú">
            <!-- Sombra en el piso -->
            <ellipse cx="120" cy="212" rx="62" ry="12" fill="#F0B6C8" fill-opacity="0.45"/>

            <!-- Destellos pastel -->
            <path d="M44 68l3 8 8 3-8 3-3 8-3-8-8-3 8-3 3-8z" fill="#D4AF37" fill-opacity="0.8"/>
            <path d="M196 58l2.5 6.5 6.5 2.5-6.5 2.5-2.5 6.5-2.5-6.5-6.5-2.5 6.5-2.5 2.5-6.5z" fill="#E58FA9" fill-opacity="0.85"/>
            <circle cx="188" cy="112" r="4" fill="#8EAE93" fill-opacity="0.6"/>
            <circle cx="52" cy="128" r="3.5" fill="#D4AF37" fill-opacity="0.5"/>

            <!-- Brazos de bailarina en primera/quinta posición -->
            <path d="M84 128 C60 116, 56 88, 72 78" stroke="#B88456" stroke-width="14" stroke-linecap="round"/>
            <path d="M156 128 C180 116, 184 88, 168 78" stroke="#B88456" stroke-width="14" stroke-linecap="round"/>

            <!-- Piernas con zapatillas de ballet -->
            <rect x="98" y="168" width="14" height="36" rx="7" fill="#B88456"/>
            <rect x="128" y="168" width="14" height="36" rx="7" fill="#B88456" transform="rotate(-12 135 170)"/>
            <!-- Zapatillas rosas -->
            <ellipse cx="105" cy="204" rx="10" ry="6" fill="#F0B6C8"/>
            <path d="M99 194 L111 199 M111 194 L99 199" stroke="#D46B8C" stroke-width="1.8" stroke-linecap="round"/>
            <ellipse cx="144" cy="202" rx="10" ry="6" fill="#F0B6C8" transform="rotate(-12 144 202)"/>
            <path d="M135 193 L147 196 M146 191 L136 198" stroke="#D46B8C" stroke-width="1.8" stroke-linecap="round"/>

            <!-- Cuerpo del capibara -->
            <ellipse cx="120" cy="136" rx="40" ry="42" fill="#B88456"/>
            <!-- Corpiño rosa de ballet -->
            <path d="M86 120 Q120 132 154 120 L148 148 Q120 156 92 148 Z" fill="#F7D6E0"/>
            <path d="M98 122 L92 104 M142 122 L148 104" stroke="#E58FA9" stroke-width="3.5" stroke-linecap="round"/>

            <!-- Tutú en capas esponjosas -->
            <ellipse cx="120" cy="156" rx="64" ry="20" fill="#FCEBF0" stroke="#F0B6C8" stroke-width="2"/>
            <path d="M62 155 Q76 176 92 162 Q106 180 120 164 Q134 180 148 162 Q164 176 178 155 Q150 142 120 142 Q90 142 62 155 Z" fill="#F7D6E0"/>
            <path d="M72 150 Q92 165 120 155 Q148 165 168 150 Q145 138 120 138 Q95 138 72 150 Z" fill="#FFF7F9" fill-opacity="0.85"/>
            <!-- Moño en la cintura -->
            <path d="M120 143 C110 134, 102 142, 110 148 C115 151, 120 146, 120 143 Z" fill="#D46B8C"/>
            <path d="M120 143 C130 134, 138 142, 130 148 C125 151, 120 146, 120 143 Z" fill="#D46B8C"/>
            <circle cx="120" cy="144" r="3.5" fill="#F3E5AB"/>

            <!-- Orejas del capibara -->
            <ellipse cx="88" cy="64" rx="10" ry="12" fill="#8C5B34" transform="rotate(-25 88 64)"/>
            <ellipse cx="89" cy="65" rx="5.5" ry="7" fill="#D9B38C" transform="rotate(-25 89 65)"/>
            <ellipse cx="152" cy="64" rx="10" ry="12" fill="#8C5B34" transform="rotate(25 152 64)"/>
            <ellipse cx="151" cy="65" rx="5.5" ry="7" fill="#D9B38C" transform="rotate(25 151 65)"/>

            <!-- Cabeza tierna de capibara -->
            <rect x="78" y="58" width="84" height="64" rx="32" fill="#B88456"/>
            <!-- Hocico característico -->
            <rect x="92" y="84" width="56" height="34" rx="17" fill="#8C5B34"/>
            <!-- Nariz y boquita -->
            <path d="M114 96 Q120 92 126 96" stroke="#4D2D15" stroke-width="2.5" stroke-linecap="round"/>
            <path d="M120 97 V104 M113 106 Q120 112 127 106" stroke="#4D2D15" stroke-width="2.2" stroke-linecap="round" fill="none"/>

            <!-- Ojos tranquilos y felices -->
            <path d="M95 82 Q101 76 107 82" stroke="#4D2D15" stroke-width="2.6" stroke-linecap="round" fill="none"/>
            <path d="M133 82 Q139 76 145 82" stroke="#4D2D15" stroke-width="2.6" stroke-linecap="round" fill="none"/>

            <!-- Mejillas sonrojadas -->
            <ellipse cx="90" cy="94" rx="7" ry="4" fill="#F0B6C8" fill-opacity="0.75"/>
            <ellipse cx="150" cy="94" rx="7" ry="4" fill="#F0B6C8" fill-opacity="0.75"/>

            <!-- Moño de ballet / coronita en la cabeza -->
            <path d="M120 56 C106 42, 92 50, 102 62 C108 66, 118 60, 120 56 Z" fill="#F0B6C8" stroke="#D46B8C" stroke-width="1.5"/>
            <path d="M120 56 C134 42, 148 50, 138 62 C132 66, 122 60, 120 56 Z" fill="#F0B6C8" stroke="#D46B8C" stroke-width="1.5"/>
            <circle cx="120" cy="57" r="5" fill="#D4AF37" stroke="#FFF7F9" stroke-width="1.2"/>
          </svg>
        </div>

        <!-- Mensaje tierno mencionando su amor por el ballet -->
        <p class="text-sm leading-relaxed text-capy-dark/90 px-2">
          Entre <span class="font-semibold text-ballet-500">piruetas, tutús</span> y los capibaras más tiernos, 
          nuestra pequeña bailarina <span class="font-bold text-capy-dark">Thelma</span> te invita a celebrar su día especial. 
          ¡Habrá mucha alegría, música y sorpresas!
        </p>

        <!-- Tarjeta de detalles: Fecha y Lugar -->
        <div class="mt-7 grid grid-cols-1 gap-3 text-left">
          <!-- Fecha -->
          <div class="flex items-center gap-4 bg-ballet-50/90 border border-ballet-200 rounded-2xl p-4 shadow-sm">
            <div class="w-12 h-12 rounded-xl bg-ballet-200/80 flex items-center justify-center shrink-0 text-ballet-500">
              <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
                <line x1="16" y1="2" x2="16" y2="6"></line>
                <line x1="8" y1="2" x2="8" y2="6"></line>
                <line x1="3" y1="10" x2="21" y2="10"></line>
              </svg>
            </div>
            <div>
              <p class="text-[11px] uppercase tracking-wider text-ballet-500 font-bold">Fecha</p>
              <p class="font-serif text-xl font-bold text-capy-dark leading-tight">1 de enero de 2027</p>
              <p class="text-xs text-capy-dark/70">¡Para empezar el año celebrando!</p>
            </div>
          </div>

          <!-- Lugar -->
          <div class="flex items-center gap-4 bg-sage-100/70 border border-sage-200 rounded-2xl p-4 shadow-sm">
            <div class="w-12 h-12 rounded-xl bg-sage-200/80 flex items-center justify-center shrink-0 text-sage-600">
              <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path>
                <circle cx="12" cy="10" r="3"></circle>
              </svg>
            </div>
            <div>
              <p class="text-[11px] uppercase tracking-wider text-sage-600 font-bold">Lugar</p>
              <p class="font-serif text-xl font-bold text-capy-dark leading-tight">Casa de la abuela Mercedes</p>
              <p class="text-xs text-capy-dark/70">Un lugar lleno de cariño y familia</p>
            </div>
          </div>
        </div>

        <!-- =========================================
             CUENTA REGRESIVA EN VIVO
             ========================================= -->
        <div class="mt-8 bg-cream-100/80 border border-gold-500/35 rounded-2xl p-5">
          <p class="text-xs uppercase tracking-[0.22em] text-gold-600 font-bold mb-3">Faltan para la fiesta</p>
          <div class="grid grid-cols-4 gap-2 text-center">
            <div class="bg-cream-50 rounded-xl py-2.5 px-1 border border-ballet-200/70 shadow-sm">
              <span id="cd-days" class="block font-serif text-2xl font-bold text-capy-dark leading-none">00</span>
              <span class="text-[10px] uppercase tracking-wider text-ballet-500 font-semibold mt-1 block">Días</span>
            </div>
            <div class="bg-cream-50 rounded-xl py-2.5 px-1 border border-ballet-200/70 shadow-sm">
              <span id="cd-hours" class="block font-serif text-2xl font-bold text-capy-dark leading-none">00</span>
              <span class="text-[10px] uppercase tracking-wider text-ballet-500 font-semibold mt-1 block">Horas</span>
            </div>
            <div class="bg-cream-50 rounded-xl py-2.5 px-1 border border-ballet-200/70 shadow-sm">
              <span id="cd-mins" class="block font-serif text-2xl font-bold text-capy-dark leading-none">00</span>
              <span class="text-[10px] uppercase tracking-wider text-ballet-500 font-semibold mt-1 block">Min</span>
            </div>
            <div class="bg-cream-50 rounded-xl py-2.5 px-1 border border-ballet-200/70 shadow-sm">
              <span id="cd-secs" class="block font-serif text-2xl font-bold text-capy-dark leading-none">00</span>
              <span class="text-[10px] uppercase tracking-wider text-ballet-500 font-semibold mt-1 block">Seg</span>
            </div>
          </div>
          <p id="cd-message" class="hidden text-sm font-semibold text-ballet-500 mt-3">🎉 ¡Hoy es el gran día de Thelma! 🎉</p>
        </div>

        <!-- =========================================
             SECCIÓN INTERACTIVA: LAS 2 PIÑATAS
             ========================================= -->
        <div class="mt-8 pt-6 border-t border-dashed border-gold-500/40">
          <p class="font-serif text-2xl font-bold text-capy-dark">¡Dos piñatas especiales!</p>
          <p class="text-xs text-capy-dark/75 mt-1">
            Toca a <span class="font-semibold text-ballet-500">la capibara bailarina</span> y al <span class="font-semibold text-sage-600">capibara festivo</span> para hacerlos bailar y soltar dulces 🍬
          </p>

          <div class="grid grid-cols-2 gap-4 mt-4">
            <!-- Piñata 1: Capibara Chica Bailarina -->
            <div class="flex flex-col items-center">
              <button
                type="button"
                class="pinata-rope focus:outline-none w-full flex flex-col items-center"
                data-pinata="chica"
                aria-label="Tocar piñata de capibara chica bailarina"
              >
                <!-- Cuerda -->
                <div class="w-0.5 h-7 bg-gold-500/80"></div>
                <!-- SVG Piñata Chica -->
                <svg class="w-28 h-28 drop-shadow-md" viewBox="0 0 120 120" fill="none">
                  <!-- Flecos de piñata atrás -->
                  <circle cx="60" cy="64" r="34" fill="#FCEBF0" stroke="#F0B6C8" stroke-width="2" stroke-dasharray="4 3"/>
                  <!-- Cuerpo -->
                  <rect x="34" y="42" width="52" height="44" rx="22" fill="#B88456"/>
                  <!-- Tutú de papel crepé -->
                  <path d="M26 78 Q42 94 60 84 Q78 94 94 78 Q76 70 60 70 Q44 70 26 78 Z" fill="#F0B6C8"/>
                  <path d="M30 74 Q45 86 60 78 Q75 86 90 74 Q74 66 60 66 Q46 66 30 74 Z" fill="#FCEBF0"/>
                  <!-- Orejas -->
                  <circle cx="42" cy="42" r="7" fill="#8C5B34"/>
                  <circle cx="78" cy="42" r="7" fill="#8C5B34"/>
                  <!-- Hocico -->
                  <rect x="44" y="56" width="32" height="18" rx="9" fill="#8C5B34"/>
                  <path d="M56 64 Q60 68 64 64" stroke="#4D2D15" stroke-width="2" stroke-linecap="round"/>
                  <!-- Ojos felices -->
                  <path d="M44 54 Q48 50 52 54" stroke="#4D2D15" stroke-width="2" stroke-linecap="round"/>
                  <path d="M68 54 Q72 50 76 54" stroke="#4D2D15" stroke-width="2" stroke-linecap="round"/>
                  <!-- Moño rosa -->
                  <path d="M60 40 C50 30, 42 38, 49 44 Z" fill="#D46B8C"/>
                  <path d="M60 40 C70 30, 78 38, 71 44 Z" fill="#D46B8C"/>
                  <circle cx="60" cy="40" r="3" fill="#F3E5AB"/>
                  <!-- Tiritas de colores abajo -->
                  <path d="M44 88 L42 104 M52 89 L52 108 M60 88 L60 105 M68 89 L68 108 M76 88 L78 104" stroke="#E58FA9" stroke-width="3" stroke-linecap="round"/>
                </svg>
              </button>
              <span class="mt-1 text-xs font-bold text-ballet-500">Piñata Chica</span>
              <span class="text-[10px] text-capy-dark/70">Bailarina con tutú</span>
            </div>

            <!-- Piñata 2: Capibara Chico Festivo -->
            <div class="flex flex-col items-center">
              <button
                type="button"
                class="pinata-rope focus:outline-none w-full flex flex-col items-center"
                style="animation-delay: 0.7s;"
                data-pinata="chico"
                aria-label="Tocar piñata de capibara chico festivo"
              >
                <!-- Cuerda -->
                <div class="w-0.5 h-7 bg-gold-500/80"></div>
                <!-- SVG Piñata Chico -->
                <svg class="w-28 h-28 drop-shadow-md" viewBox="0 0 120 120" fill="none">
                  <!-- Flecos de piñata atrás -->
                  <circle cx="60" cy="64" r="34" fill="#EBF2EC" stroke="#8EAE93" stroke-width="2" stroke-dasharray="4 3"/>
                  <!-- Cuerpo -->
                  <rect x="34" y="42" width="52" height="44" rx="22" fill="#B88456"/>
                  <!-- Corbatín festivo -->
                  <path d="M60 80 L48 74 L48 86 Z" fill="#5C7C62"/>
                  <path d="M60 80 L72 74 L72 86 Z" fill="#5C7C62"/>
                  <circle cx="60" cy="80" r="3" fill="#D4AF37"/>
                  <!-- Orejas -->
                  <circle cx="42" cy="42" r="7" fill="#8C5B34"/>
                  <circle cx="78" cy="42" r="7" fill="#8C5B34"/>
                  <!-- Sombrero de fiesta -->
                  <polygon points="60,14 45,42 75,42" fill="#8EAE93"/>
                  <path d="M52 29 L68 29 M48 36 L72 36" stroke="#F3E5AB" stroke-width="2.5"/>
                  <circle cx="60" cy="14" r="4.5" fill="#D4AF37"/>
                  <!-- Hocico -->
                  <rect x="44" y="56" width="32" height="18" rx="9" fill="#8C5B34"/>
                  <path d="M56 64 Q60 68 64 64" stroke="#4D2D15" stroke-width="2" stroke-linecap="round"/>
                  <!-- Ojos felices -->
                  <circle cx="48" cy="53" r="2.6" fill="#4D2D15"/>
                  <circle cx="72" cy="53" r="2.6" fill="#4D2D15"/>
                  <!-- Tiritas de colores abajo -->
                  <path d="M44 88 L42 104 M52 89 L52 108 M60 88 L60 105 M68 89 L68 108 M76 88 L78 104" stroke="#8EAE93" stroke-width="3" stroke-linecap="round"/>
                </svg>
              </button>
              <span class="mt-1 text-xs font-bold text-sage-600">Piñata Chico</span>
              <span class="text-[10px] text-capy-dark/70">Capibara festivo</span>
            </div>
          </div>
        </div>

        <!-- =========================================
             BOTÓN RSVP (CONFIRMAR ASISTENCIA)
             ========================================= -->
        <div class="mt-9">
          <button
            id="rsvp-open-btn"
            type="button"
            class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-ballet-400 via-ballet-500 to-ballet-400 text-white font-bold tracking-wide shadow-lg shadow-ballet-300/60 active:scale-[0.98] transition flex items-center justify-center gap-2 text-base"
          >
            <span>💌</span> Confirmar Asistencia
          </button>
          <p class="text-[11px] text-capy-dark/60 mt-3">
            ¡Tu presencia es el mejor regalo para Thelma!
          </p>
        </div>
      </div>

      <!-- Pie decorativo de la tarjeta -->
      <div class="bg-gradient-to-r from-cream-100 via-ballet-50 to-cream-100 py-3 text-center border-t border-gold-500/25">
        <p class="font-script text-2xl text-ballet-500">Te esperamos con mucho cariño</p>
      </div>
    </article>
  </main>

  <!-- ===================================================
       MODAL DE CONFIRMACIÓN (RSVP)
       =================================================== -->
  <div id="rsvp-modal" class="fixed inset-0 z-50 hidden items-center justify-center px-5 bg-capy-snout/45 backdrop-blur-sm">
    <div class="bg-cream-50 w-full max-w-sm rounded-3xl p-6 text-center shadow-2xl border-2 border-ballet-200 relative">
      <button id="rsvp-close-btn" type="button" aria-label="Cerrar" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-ballet-100 text-ballet-500 flex items-center justify-center font-bold">
        ✕
      </button>

      <div class="text-4xl mb-2">🎀</div>
      <h3 class="font-serif text-2xl font-bold text-capy-dark">¡Qué alegría que vengas!</h3>
      <p class="text-sm text-capy-dark/80 mt-2">
        Confirma tu asistencia para el cumpleaños de <span class="font-bold text-ballet-500">Thelma</span> el <span class="font-semibold">1 de enero</span> en <span class="font-semibold">casa de la abuela Mercedes</span>.
      </p>

      <div class="mt-5 flex flex-col gap-3">
        <!-- Botón directo a WhatsApp -->
        <a
          id="whatsapp-link"
          href="https://wa.me/?text=%C2%A1Hola!%20Confirmo%20mi%20asistencia%20al%20cumplea%C3%B1os%20de%20Thelma%20el%201%20de%20enero%20en%20casa%20de%20la%20abuela%20Mercedes."
          target="_blank"
          rel="noopener noreferrer"
          class="w-full py-3.5 px-4 rounded-xl bg-sage-600 text-white font-bold text-sm shadow-md flex items-center justify-center gap-2 active:scale-95 transition"
        >
          <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
            <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/>
          </svg>
          Enviar por WhatsApp
        </a>

        <!-- Botón para confirmar aquí con fiesta -->
        <button
          id="confirm-local-btn"
          type="button"
          class="w-full py-3 px-4 rounded-xl bg-ballet-100 border border-ballet-300 text-ballet-500 font-bold text-sm active:scale-95 transition"
        >
          🎉 ¡Sí, ahí estaré!
        </button>
      </div>
      <p id="confirm-feedback" class="hidden text-xs font-bold text-sage-600 mt-3">
        ✨ ¡Confirmado! Nos vemos el 1 de enero ✨
      </p>
    </div>
  </div>

  <!-- ===================================================
       JAVASCRIPT: Audio, Confeti, Sobre, Piñatas, Timer
       =================================================== -->
  <script>
    (function () {
      /* -----------------------------------------
         1. MELODÍA CAJITA DE MÚSICA (Web Audio API)
            Vals suave estilo ballet sin MP3 externo
         ----------------------------------------- */
      let audioCtx = null;
      let isPlaying = false;
      let musicTimer = null;

      // Notas en Hz (escala de Do mayor / La menor dulce)
      const N = {
        C4: 261.63, D4: 293.66, E4: 329.63, F4: 349.23, G4: 392.00, A4: 440.00, B4: 493.88,
        C5: 523.25, D5: 587.33, E5: 659.25, F5: 698.46, G5: 783.99, A5: 880.00
      };

      // Secuencia tipo vals tierno (nota, duración en beats)
      const melody = [
        [N.E5, 1], [N.C5, 1], [N.G4, 1],
        [N.E5, 1], [N.D5, 1], [N.C5, 1],
        [N.F5, 1], [N.D5, 1], [N.A4, 1],
        [N.F5, 1], [N.E5, 1], [N.D5, 1],
        [N.G5, 1], [N.E5, 1], [N.C5, 1],
        [N.A5, 1], [N.G5, 1], [N.F5, 1],
        [N.E5, 1], [N.D5, 1], [N.C5, 1],
        [N.D5, 2], [N.G4, 1]
      ];
      let noteIndex = 0;

      function playMusicBoxNote(freq, durationSec) {
        if (!audioCtx || audioCtx.state !== 'running') return;

        const now = audioCtx.currentTime;
        const osc = audioCtx.createOscillator();
        const overtone = audioCtx.createOscillator();
        const gain = audioCtx.createGain();

        // Tono principal cristalino + armónico suave
        osc.type = 'sine';
        osc.frequency.setValueAtTime(freq, now);

        overtone.type = 'triangle';
        overtone.frequency.setValueAtTime(freq * 2, now);

        const overGain = audioCtx.createGain();
        overGain.gain.setValueAtTime(0.06, now);

        // Envolvente de cajita de música
        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.exponentialRampToValueAtTime(0.14, now + 0.025);
        gain.gain.exponentialRampToValueAtTime(0.0008, now + durationSec * 1.45);

        osc.connect(gain);
        overtone.connect(overGain);
        overGain.connect(gain);
        gain.connect(audioCtx.destination);

        osc.start(now);
        overtone.start(now);
        osc.stop(now + durationSec * 1.5);
        overtone.stop(now + durationSec * 1.5);
      }

      function startMelody() {
        try {
          if (!audioCtx) {
            const AudioContextClass = window.AudioContext || window.webkitAudioContext;
            audioCtx = new AudioContextClass();
          }
          if (audioCtx.state === 'suspended') {
            audioCtx.resume();
          }
          if (isPlaying) return;
          isPlaying = true;
          updateMusicIcons();

          const beatMs = 460;
          function step() {
            if (!isPlaying) return;
            const [freq, beats] = melody[noteIndex];
            playMusicBoxNote(freq, (beats * beatMs) / 1000);
            noteIndex = (noteIndex + 1) % melody.length;
            musicTimer = setTimeout(step, beats * beatMs);
          }
          step();
        } catch (err) {
          console.warn('No se pudo iniciar el audio:', err);
        }
      }

      function stopMelody() {
        isPlaying = false;
        if (musicTimer) {
          clearTimeout(musicTimer);
          musicTimer = null;
        }
        updateMusicIcons();
      }

      function updateMusicIcons() {
        const iconOn = document.getElementById('icon-music-on');
        const iconOff = document.getElementById('icon-music-off');
        if (isPlaying) {
          iconOn.classList.remove('hidden');
          iconOff.classList.add('hidden');
        } else {
          iconOn.classList.add('hidden');
          iconOff.classList.remove('hidden');
        }
      }

      const musicToggleBtn = document.getElementById('music-toggle');
      musicToggleBtn.addEventListener('click', () => {
        if (isPlaying) {
          stopMelody();
        } else {
          startMelody();
        }
      });

      /* -----------------------------------------
         2. CONFETI Y PÉTALOS PASTEL (Canvas)
         ----------------------------------------- */
      const canvas = document.getElementById('confetti-canvas');
      const ctx = canvas.getContext('2d');
      let particles = [];
      let animationId = null;

      function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      }
      window.addEventListener('resize', resizeCanvas);
      resizeCanvas();

      const colors = ['#F0B6C8', '#F7D6E0', '#D4AF37', '#F3E5AB', '#8EAE93', '#D9B38C', '#FFFFFF'];

      function launchConfetti(amount = 85) {
        for (let i = 0; i < amount; i++) {
          particles.push({
            x: Math.random() * canvas.width,
            y: -20 - Math.random() * canvas.height * 0.4,
            w: 6 + Math.random() * 8,
            h: 4 + Math.random() * 6,
            color: colors[Math.floor(Math.random() * colors.length)],
            vy: 2 + Math.random() * 3.5,
            vx: -1.5 + Math.random() * 3,
            rot: Math.random() * 360,
            vRot: -4 + Math.random() * 8,
            shape: Math.random() > 0.5 ? 'petal' : 'rect'
          });
        }
        if (!animationId) animateConfetti();
      }

      function animateConfetti() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        particles.forEach((p, idx) => {
          p.x += p.vx;
          p.y += p.vy;
          p.rot += p.vRot;

          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate((p.rot * Math.PI) / 180);
          ctx.fillStyle = p.color;

          if (p.shape === 'petal') {
            ctx.beginPath();
            ctx.ellipse(0, 0, p.w, p.h, 0, 0, Math.PI * 2);
            ctx.fill();
          } else {
            ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          }
          ctx.restore();

          if (p.y > canvas.height + 30) {
            particles.splice(idx, 1);
          }
        });

        if (particles.length > 0) {
          animationId = requestAnimationFrame(animateConfetti);
        } else {
          animationId = null;
        }
      }

      /* -----------------------------------------
         3. APERTURA DEL SOBRE INTERACTIVO
         ----------------------------------------- */
      const envelopeTrigger = document.getElementById('envelope-trigger');
      const openBtnText = document.getElementById('open-btn-text');
      const envelopeOverlay = document.getElementById('envelope-overlay');
      const mainContent = document.getElementById('main-content');
      let envelopeOpened = false;

      function openInvitation() {
        if (envelopeOpened) return;
        envelopeOpened = true;

        // Inicia la animación de la solapa y la carta
        envelopeTrigger.classList.add('open');

        // Inicia melodía suave
        startMelody();

        // Dispara confeti y pétalos
        setTimeout(() => {
          launchConfetti(110);
        }, 350);

        // Oculta el sobre y muestra la invitación principal
        setTimeout(() => {
          envelopeOverlay.classList.add('hidden-overlay');
          mainContent.classList.remove('locked');
          mainContent.classList.add('unlocked');
          musicToggleBtn.classList.remove('opacity-0', 'pointer-events-none');
        }, 1450);
      }

      envelopeTrigger.addEventListener('click', openInvitation);
      openBtnText.addEventListener('click', openInvitation);

      /* -----------------------------------------
         4. CUENTA REGRESIVA AL 1 DE ENERO DE 2027
         ----------------------------------------- */
      const targetDate = new Date('2027-01-01T00:00:00').getTime();
      const elDays = document.getElementById('cd-days');
      const elHours = document.getElementById('cd-hours');
      const elMins = document.getElementById('cd-mins');
      const elSecs = document.getElementById('cd-secs');
      const elMsg = document.getElementById('cd-message');

      function updateCountdown() {
        const now = Date.now();
        const diff = targetDate - now;

        if (diff <= 0) {
          elDays.textContent = '00';
          elHours.textContent = '00';
          elMins.textContent = '00';
          elSecs.textContent = '00';
          elMsg.classList.remove('hidden');
          return;
        }

        const days = Math.floor(diff / (1000 * 60 * 60 * 24));
        const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
        const mins = Math.floor((diff / (1000 * 60)) % 60);
        const secs = Math.floor((diff / 1000) % 60);

        elDays.textContent = String(days).padStart(2, '0');
        elHours.textContent = String(hours).padStart(2, '0');
        elMins.textContent = String(mins).padStart(2, '0');
        elSecs.textContent = String(secs).padStart(2, '0');
      }
      updateCountdown();
      setInterval(updateCountdown, 1000);

      /* -----------------------------------------
         5. INTERACCIÓN CON LAS 2 PIÑATAS
         ----------------------------------------- */
      const candyEmojis = ['🍬', '🍭', '🎀', '✨', '🌸', '💖', '🧁'];
      const pinataButtons = document.querySelectorAll('.pinata-rope');

      function burstCandies(x, y) {
        for (let i = 0; i < 12; i++) {
          const el = document.createElement('span');
          el.className = 'candy-pop';
          el.textContent = candyEmojis[Math.floor(Math.random() * candyEmojis.length)];
          el.style.left = x + 'px';
          el.style.top = y + 'px';

          const angle = Math.random() * Math.PI * 2;
          const dist = 55 + Math.random() * 75;
          el.style.setProperty('--dx', `${Math.cos(angle) * dist}px`);
          el.style.setProperty('--dy', `${Math.sin(angle) * dist + 20}px`);
          el.style.setProperty('--rot', `${-180 + Math.random() * 360}deg`);

          document.body.appendChild(el);
          setTimeout(() => el.remove(), 1150);
        }
      }

      pinataButtons.forEach((btn) => {
        btn.addEventListener('click', (e) => {
          btn.classList.remove('swinging');
          // Forzar reflow para reiniciar animación
          void btn.offsetWidth;
          btn.classList.add('swinging');

          const rect = btn.getBoundingClientRect();
          const cx = rect.left + rect.width / 2;
          const cy = rect.top + rect.height / 2;
          burstCandies(cx, cy);
          launchConfetti(22);

          // Sonidito alegre si el audio está activo
          if (audioCtx && audioCtx.state === 'running') {
            playMusicBoxNote(N.G5, 0.25);
          }
        });
      });

      /* -----------------------------------------
         6. MODAL RSVP (CONFIRMAR ASISTENCIA)
         ----------------------------------------- */
      const rsvpModal = document.getElementById('rsvp-modal');
      const rsvpOpenBtn = document.getElementById('rsvp-open-btn');
      const rsvpCloseBtn = document.getElementById('rsvp-close-btn');
      const confirmLocalBtn = document.getElementById('confirm-local-btn');
      const confirmFeedback = document.getElementById('confirm-feedback');

      rsvpOpenBtn.addEventListener('click', () => {
        rsvpModal.classList.remove('hidden');
        rsvpModal.classList.add('flex');
      });

      function closeModal() {
        rsvpModal.classList.add('hidden');
        rsvpModal.classList.remove('flex');
      }

      rsvpCloseBtn.addEventListener('click', closeModal);
      rsvpModal.addEventListener('click', (e) => {
        if (e.target === rsvpModal) closeModal();
      });

      confirmLocalBtn.addEventListener('click', () => {
        confirmFeedback.classList.remove('hidden');
        launchConfetti(70);
        confirmLocalBtn.textContent = '✅ ¡Asistencia confirmada!';
      });
    })();
  </script>
</body>
</html>