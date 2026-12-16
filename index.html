<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Frase del Día — NFC</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;1,9..144,400&family=Inter:wght@400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            serif: ['"Fraunces"', 'Georgia', 'serif'],
            sans: ['"Inter"', 'system-ui', 'sans-serif'],
          },
          colors: {
            warm: {
              bg: '#FAF7F2',
              card: '#FFFDF9',
              border: '#EAE3D7',
              ink: '#292524',
              muted: '#78716C',
              accent: '#B45309',
              accentSoft: '#FEF3C7',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Transiciones suaves para cambios de frase y efecto de pulso NFC */
    @keyframes gentleFade {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes pulseRing {
      0% {
        transform: scale(0.95);
        opacity: 0.75;
      }
      70% {
        transform: scale(1.22);
        opacity: 0;
      }
      100% {
        transform: scale(1.22);
        opacity: 0;
      }
    }

    .quote-animate {
      animation: gentleFade 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .nfc-pulse::before {
      content: '';
      position: absolute;
      inset: -4px;
      border-radius: 9999px;
      border: 1.5px solid rgba(180, 83, 9, 0.45);
      animation: pulseRing 2.4s cubic-bezier(0.24, 0, 0.38, 1) infinite;
      pointer-events: none;
    }
  </style>
</head>
<body class="bg-warm-bg text-warm-ink font-sans antialiased min-h-screen flex flex-col justify-between selection:bg-warm-accentSoft selection:text-warm-ink">

  <!-- Contenedor principal centrado y cómodo en móvil -->
  <main class="w-full max-w-xl mx-auto px-4 sm:px-6 pt-6 sm:pt-10 pb-8 flex-1 flex flex-col justify-center">

    <!-- Encabezado superior con estado NFC y fecha -->
    <header class="flex flex-wrap items-center justify-between gap-3 mb-6">
      <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-warm-card border border-warm-border shadow-2xs">
        <span class="relative flex items-center justify-center w-2.5 h-2.5 nfc-pulse">
          <span class="w-2 h-2 rounded-full bg-amber-600"></span>
        </span>
        <span id="nfc-status-text" class="text-xs font-medium tracking-wide text-warm-muted">
          Listo para toque NFC
        </span>
      </div>

      <div class="text-right">
        <p id="current-date" class="text-xs sm:text-sm font-medium text-warm-muted capitalize"></p>
      </div>
    </header>

    <!-- Tarjeta principal de la frase -->
    <section
      aria-label="Frase del día"
      class="bg-warm-card border border-warm-border rounded-3xl p-6 sm:p-10 shadow-sm relative overflow-hidden"
    >
      <!-- Adorno sutil de comillas -->
      <div aria-hidden="true" class="text-warm-accent/20 font-serif text-6xl sm:text-7xl leading-none select-none mb-2">
        “
      </div>

      <!-- Contenido dinámico de la frase -->
      <div id="quote-container" class="quote-animate">
        <blockquote
          id="quote-text"
          class="font-serif text-2xl sm:text-3xl md:text-[2rem] leading-snug sm:leading-[1.35] text-warm-ink font-normal mb-6"
        ></blockquote>

        <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-warm-border/70">
          <div>
            <p id="quote-author" class="text-sm sm:text-base font-medium text-warm-ink"></p>
            <p id="quote-mode-label" class="text-xs text-warm-muted mt-0.5"></p>
          </div>

          <span
            id="quote-category"
            class="text-xs font-medium px-3 py-1 rounded-full bg-warm-bg text-warm-muted border border-warm-border/80"
          ></span>
        </div>
      </div>

      <!-- Barra de acciones: Simular toque NFC, Nueva frase, Volver a la de hoy -->
      <div class="mt-8 pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5">
        <button
          id="btn-simulate-nfc"
          type="button"
          class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-2xl bg-warm-ink text-warm-card text-sm font-medium hover:bg-stone-800 active:scale-[0.99] transition cursor-pointer"
        >
          <!-- Ícono de ondas NFC -->
          <svg class="w-4 h-4 text-amber-300 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M6 8.32a7.43 7.43 0 0 1 0 7.36" />
            <path d="M9.46 6.21a11.76 11.76 0 0 1 0 11.58" />
            <path d="M12.91 4.1a15.91 15.91 0 0 1 .01 15.8" />
            <path d="M16.37 2a20.16 20.16 0 0 1 0 20" />
          </svg>
          <span>Simular toque NFC</span>
        </button>

        <button
          id="btn-next-quote"
          type="button"
          class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-2xl bg-warm-bg hover:bg-warm-accentSoft/60 text-warm-ink border border-warm-border text-sm font-medium active:scale-[0.99] transition cursor-pointer"
        >
          <!-- Ícono de refrescar -->
          <svg class="w-4 h-4 text-warm-accent shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8" />
            <path d="M3 3v5h5" />
            <path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16" />
            <path d="M16 16h5v5" />
          </svg>
          <span>Nueva frase</span>
        </button>

        <button
          id="btn-today-quote"
          type="button"
          class="hidden inline-flex items-center justify-center px-3.5 py-3 rounded-2xl text-xs font-medium text-warm-accent hover:bg-warm-accentSoft/70 transition cursor-pointer"
          title="Volver a la frase asignada para hoy"
        >
          Hoy
        </button>
      </div>
    </section>

    <!-- Sección / Acordeón limpio: Cómo vincular a tu NFC -->
    <section aria-label="Cómo vincular a tu NFC" class="mt-5">
      <div class="bg-warm-card/80 border border-warm-border rounded-2xl overflow-hidden">
        <button
          id="btn-toggle-guide"
          type="button"
          aria-expanded="false"
          aria-controls="nfc-guide-panel"
          class="w-full px-5 py-4 flex items-center justify-between gap-3 text-left hover:bg-warm-bg/60 transition cursor-pointer"
        >
          <div class="flex items-center gap-3">
            <span class="w-8 h-8 rounded-xl bg-warm-accentSoft text-warm-accent flex items-center justify-center shrink-0">
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <circle cx="12" cy="12" r="10" />
                <path d="M12 16v-4" />
                <path d="M12 8h.01" />
              </svg>
            </span>
            <div>
              <p class="text-sm font-medium text-warm-ink">Cómo vincular a tu NFC</p>
              <p class="text-xs text-warm-muted">Guía rápida para Android e iPhone</p>
            </div>
          </div>

          <svg
            id="guide-chevron"
            class="w-5 h-5 text-warm-muted transition-transform duration-200 shrink-0"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path d="m6 9 6 6 6-6" />
          </svg>
        </button>

        <div id="nfc-guide-panel" class="hidden px-5 pb-5 pt-1 border-t border-warm-border/70 text-sm text-warm-muted space-y-4">
          <!-- Nota clave sobre URL permanente -->
          <div class="p-3.5 rounded-xl bg-warm-bg border border-warm-border/80 text-xs sm:text-sm text-warm-ink leading-relaxed">
            <span class="font-semibold text-warm-accent">Tip importante:</span> Para que el tag NFC funcione desde cualquier lugar y momento, sube esta página a un alojamiento web (como GitHub Pages, Netlify o Vercel) y usa su <span class="font-medium">URL pública permanente</span>. Si abres un archivo local desde tu computadora, otros dispositivos no podrán cargarlo.
          </div>

          <!-- Copiar enlace actual -->
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 p-3 rounded-xl bg-warm-bg/70 border border-warm-border/70">
            <div class="min-w-0">
              <p class="text-[11px] uppercase tracking-wider font-medium text-warm-muted">Enlace actual de esta página</p>
              <p id="current-url-display" class="text-xs font-mono text-warm-ink truncate mt-0.5"></p>
            </div>
            <button
              id="btn-copy-url"
              type="button"
              class="shrink-0 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-warm-card hover:bg-warm-accentSoft/60 border border-warm-border text-xs font-medium text-warm-ink transition cursor-pointer"
            >
              <span id="copy-url-label">Copiar enlace</span>
            </button>
          </div>

          <!-- Instrucciones Android -->
          <div class="space-y-1.5">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-warm-ink">En Android (NFC Tools)</h3>
            <ol class="list-decimal list-inside space-y-1 text-xs sm:text-sm leading-relaxed">
              <li>Abre <span class="font-medium text-warm-ink">NFC Tools</span> y asegúrate de tener el NFC encendido.</li>
              <li>Toca <span class="font-medium text-warm-ink">Escribir → Añadir un registro → URL / URI</span>.</li>
              <li>Pega la dirección web de tu página y pulsa <span class="font-medium text-warm-ink">Aceptar</span>.</li>
              <li>Toca <span class="font-medium text-warm-ink">Escribir / Escribir etiqueta</span> y acerca tu teléfono al tag NFC.</li>
            </ol>
          </div>

          <!-- Instrucciones iPhone -->
          <div class="space-y-1.5">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-warm-ink">En iPhone (Atajos o NFC Tools)</h3>
            <ol class="list-decimal list-inside space-y-1 text-xs sm:text-sm leading-relaxed">
              <li>Con <span class="font-medium text-warm-ink">NFC Tools</span>: sigue los mismos pasos de <em>Escribir → URL</em> y acerca la parte superior del iPhone al tag.</li>
              <li>Con <span class="font-medium text-warm-ink">Atajos (Automatización)</span>: crea una automatización de <span class="font-medium text-warm-ink">NFC</span>, escanea tu etiqueta y añade la acción <span class="font-medium text-warm-ink">Abrir URL</span> con el enlace de esta página.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Pie discreto -->
  <footer class="w-full max-w-xl mx-auto px-4 sm:px-6 pb-6 text-center">
    <p class="text-xs text-warm-muted">
      Un instante de calma al tocar tu etiqueta NFC.
    </p>
  </footer>

  <script>
    // Colección curada de frases breves y cálidas en español
    const QUOTES = [
      {
        text: "No tienes que resolver toda la vida hoy; basta con dar el siguiente paso con amabilidad.",
        author: "Nota de hoy",
        category: "Calma"
      },
      {
        text: "La constancia tranquila supera a los impulsos ruidosos que se apagan rápido.",
        author: "Proverbio contemporáneo",
        category: "Constancia"
      },
      {
        text: "A veces descansar no es quedarte atrás, es preparar el terreno para avanzar mejor.",
        author: "Reflexión diaria",
        category: "Descanso"
      },
      {
        text: "Haz espacio para lo simple: una buena conversación, un respiro profundo, una cosa bien hecha.",
        author: "Cuaderno de notas",
        category: "Simplicidad"
      },
      {
        text: "Lo que hoy parece pequeño, repetido con paciencia, se convierte en tu base más firme.",
        author: "Sabiduría cotidiana",
        category: "Paciencia"
      },
      {
        text: "No midas tu día solo por lo que tachaste de una lista, sino por cómo te trataste mientras lo hacías.",
        author: "Nota de hoy",
        category: "Compasión"
      },
      {
        text: "Claridad no es tener todas las respuestas, sino aceptar lo que hoy sí está en tus manos.",
        author: "Reflexión diaria",
        category: "Claridad"
      },
      {
        text: "Empieza donde estás, con lo que tienes y con la curiosidad abierta.",
        author: "Arthur Ashe",
        category: "Inicio"
      },
      {
        text: "La atención plena comienza cuando dejas de correr hacia el siguiente minuto.",
        author: "Cuaderno de notas",
        category: "Presente"
      },
      {
        text: "Cuidar tu energía también es una forma de honrar lo que te importa.",
        author: "Nota de hoy",
        category: "Equilibrio"
      },
      {
        text: "Cada día ofrece una página limpia sin necesidad de borrar con culpa la anterior.",
        author: "Reflexión diaria",
        category: "Renovación"
      },
      {
        text: "La verdadera serenidad no exige que todo esté en silencio afuera, sino que encuentres un centro dentro.",
        author: "Proverbio contemporáneo",
        category: "Serenidad"
      },
      {
        text: "Haz hoy algo que tu yo de la noche agradezca.",
        author: "Cuaderno de notas",
        category: "Propósito"
      },
      {
        text: "Menos prisa, más presencia: el día se siente más largo cuando lo habitas de verdad.",
        author: "Nota de hoy",
        category: "Ritmo"
      }
    ];

    // Referencias del DOM
    const currentDateEl = document.getElementById("current-date");
    const nfcStatusTextEl = document.getElementById("nfc-status-text");
    const quoteContainerEl = document.getElementById("quote-container");
    const quoteTextEl = document.getElementById("quote-text");
    const quoteAuthorEl = document.getElementById("quote-author");
    const quoteCategoryEl = document.getElementById("quote-category");
    const quoteModeLabelEl = document.getElementById("quote-mode-label");

    const btnSimulateNfc = document.getElementById("btn-simulate-nfc");
    const btnNextQuote = document.getElementById("btn-next-quote");
    const btnTodayQuote = document.getElementById("btn-today-quote");

    const btnToggleGuide = document.getElementById("btn-toggle-guide");
    const nfcGuidePanel = document.getElementById("nfc-guide-panel");
    const guideChevron = document.getElementById("guide-chevron");
    const currentUrlDisplay = document.getElementById("current-url-display");
    const btnCopyUrl = document.getElementById("btn-copy-url");
    const copyUrlLabel = document.getElementById("copy-url-label");

    let activeIndex = 0;
    let statusTimeoutId = null;

    /**
     * Calcula un índice consistente según la fecha local (YYYY-MM-DD)
     * para que la "Frase del día" sea estable durante toda la jornada.
     */
    function getDailyQuoteIndex(date = new Date()) {
      const year = date.getFullYear();
      const month = date.getMonth();
      const day = date.getDate();

      // Semilla numérica simple basada en año, mes y día
      const seed = year * 10000 + (month + 1) * 100 + day;
      let hash = seed;
      hash = ((hash >> 16) ^ hash) * 0x45d9f3b;
      hash = ((hash >> 16) ^ hash) * 0x45d9f3b;
      hash = (hash >> 16) ^ hash;

      return Math.abs(hash) % QUOTES.length;
    }

    /**
     * Formatea la fecha actual en español amigable.
     */
    function formatSpanishDate(date = new Date()) {
      return new Intl.DateTimeFormat("es-MX", {
        weekday: "long",
        day: "numeric",
        month: "long"
      }).format(date);
    }

    /**
     * Renderiza una frase en la tarjeta con animación suave.
     */
    function renderQuote(index, { isDaily = false, customBadgeNote = null } = {}) {
      const safeIndex = ((index % QUOTES.length) + QUOTES.length) % QUOTES.length;
      activeIndex = safeIndex;
      const quote = QUOTES[safeIndex];
      const dailyIndex = getDailyQuoteIndex();

      // Reiniciar animación suave
      quoteContainerEl.classList.remove("quote-animate");
      void quoteContainerEl.offsetWidth;
      quoteContainerEl.classList.add("quote-animate");

      quoteTextEl.textContent = quote.text;
      quoteAuthorEl.textContent = quote.author;
      quoteCategoryEl.textContent = quote.category;

      if (customBadgeNote) {
        quoteModeLabelEl.textContent = customBadgeNote;
      } else if (isDaily || safeIndex === dailyIndex) {
        quoteModeLabelEl.textContent = "Frase asignada para hoy";
      } else {
        quoteModeLabelEl.textContent = "Explorando otra frase";
      }

      // Mostrar botón "Hoy" solo si estamos viendo una frase distinta a la del día
      if (safeIndex !== dailyIndex) {
        btnTodayQuote.classList.remove("hidden");
      } else {
        btnTodayQuote.classList.add("hidden");
      }
    }

    /**
     * Actualiza temporalmente el indicador superior para simular un toque NFC.
     */
    function triggerNfcSimulation() {
      if (statusTimeoutId) {
        clearTimeout(statusTimeoutId);
      }

      nfcStatusTextEl.textContent = "Tag NFC detectado · Frase actualizada";
      nfcStatusTextEl.classList.remove("text-warm-muted");
      nfcStatusTextEl.classList.add("text-amber-700", "font-semibold");

      // Selecciona una frase distinta a la actual para que se note el toque
      let nextIdx = (activeIndex + 1) % QUOTES.length;
      if (QUOTES.length > 1) {
        const candidates = QUOTES.map((_, idx) => idx).filter((idx) => idx !== activeIndex);
        nextIdx = candidates[Math.floor(Math.random() * candidates.length)];
      }

      renderQuote(nextIdx, { customBadgeNote: "Abierta mediante toque NFC" });

      statusTimeoutId = setTimeout(() => {
        nfcStatusTextEl.textContent = "Listo para toque NFC";
        nfcStatusTextEl.classList.remove("text-amber-700", "font-semibold");
        nfcStatusTextEl.classList.add("text-warm-muted");
      }, 2800);
    }

    /**
     * Alterna la visibilidad de la guía para vincular el NFC.
     */
    function toggleGuide() {
      const isExpanded = btnToggleGuide.getAttribute("aria-expanded") === "true";
      const nextState = !isExpanded;

      btnToggleGuide.setAttribute("aria-expanded", String(nextState));
      nfcGuidePanel.classList.toggle("hidden", !nextState);
      guideChevron.style.transform = nextState ? "rotate(180deg)" : "rotate(0deg)";

      if (nextState) {
        currentUrlDisplay.textContent = window.location.href || "Sube este archivo a una URL pública";
      }
    }

    /**
     * Copia el enlace actual al portapapeles de forma compatible.
     */
    function copyCurrentUrl() {
      const urlToCopy = window.location.href;
      if (!urlToCopy) return;

      const tempInput = document.createElement("input");
      tempInput.value = urlToCopy;
      document.body.appendChild(tempInput);
      tempInput.select();
      tempInput.setSelectionRange(0, urlToCopy.length);

      try {
        document.execCommand("copy");
        copyUrlLabel.textContent = "¡Copiado!";
        setTimeout(() => {
          copyUrlLabel.textContent = "Copiar enlace";
        }, 2000);
      } catch (err) {
        copyUrlLabel.textContent = "Copia desde la barra";
        setTimeout(() => {
          copyUrlLabel.textContent = "Copiar enlace";
        }, 2000);
      } finally {
        document.body.removeChild(tempInput);
      }
    }

    // Eventos de interacción
    btnSimulateNfc.addEventListener("click", triggerNfcSimulation);

    btnNextQuote.addEventListener("click", () => {
      const nextIndex = (activeIndex + 1) % QUOTES.length;
      renderQuote(nextIndex, { isDaily: false });
    });

    btnTodayQuote.addEventListener("click", () => {
      renderQuote(getDailyQuoteIndex(), { isDaily: true });
    });

    btnToggleGuide.addEventListener("click", toggleGuide);
    btnCopyUrl.addEventListener("click", copyCurrentUrl);

    // Inicialización al cargar
    currentDateEl.textContent = formatSpanishDate(new Date());
    currentUrlDisplay.textContent = window.location.href || "URL pública pendiente de publicar";
    renderQuote(getDailyQuoteIndex(), { isDaily: true });
  </script>
</body>
</html>
