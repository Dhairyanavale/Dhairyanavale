<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dhairya Navale // Neon Retro Developer Profile</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;800;900&family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --neon-cyan: #22d3ee;
      --neon-pink: #f472b6;
      --neon-purple: #a855f7;
      --bg-void: #060412;
      --panel-bg: rgba(11, 8, 28, 0.78);
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--bg-void);
      color: #f1f5f9;
      font-family: 'Space Grotesk', sans-serif;
      overflow-x: hidden;
      scroll-behavior: smooth;
    }

    .font-display {
      font-family: 'Orbitron', sans-serif;
    }

    .font-mono-code {
      font-family: 'JetBrains Mono', monospace;
    }

    /* Full-viewport animated HTML5 canvas backdrop */
    #synth-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      display: block;
    }

    /* Subtle CRT scanline & vignette overlay */
    .crt-overlay {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
      background:
        repeating-linear-gradient(
          to bottom,
          rgba(255, 255, 255, 0) 0px,
          rgba(255, 255, 255, 0) 2px,
          rgba(6, 4, 18, 0.22) 3px,
          rgba(6, 4, 18, 0.22) 4px
        ),
        radial-gradient(circle at center, transparent 52%, rgba(3, 2, 10, 0.76) 100%);
    }

    /* Keep text/card wrappers transparent so clicking empty space reaches the canvas */
    .content-layer {
      position: relative;
      z-index: 2;
      pointer-events: none;
    }

    .interactive-surface {
      pointer-events: auto;
    }

    /* Neon Cyberpunk Panels & Borders */
    .neon-panel {
      background: var(--panel-bg);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-radius: 16px;
      border: 1px solid rgba(34, 211, 238, 0.35);
      box-shadow:
        0 0 18px rgba(34, 211, 238, 0.14),
        0 0 38px rgba(168, 85, 247, 0.12),
        inset 0 0 20px rgba(34, 211, 238, 0.04);
      transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
    }

    .neon-panel-pink {
      background: var(--panel-bg);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-radius: 16px;
      border: 1px solid rgba(244, 114, 182, 0.42);
      box-shadow:
        0 0 20px rgba(244, 114, 182, 0.16),
        0 0 42px rgba(168, 85, 247, 0.14),
        inset 0 0 20px rgba(244, 114, 182, 0.05);
    }

    .project-card {
      background: rgba(12, 8, 30, 0.82);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border-radius: 14px;
      border: 1px solid rgba(168, 85, 247, 0.36);
      box-shadow: 0 0 16px rgba(168, 85, 247, 0.12);
      transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
    }

    .project-card:hover {
      transform: translateY(-4px);
      border-color: #22d3ee;
      box-shadow:
        0 0 22px rgba(34, 211, 238, 0.34),
        0 0 36px rgba(244, 114, 182, 0.2);
    }

    .neon-title-gradient {
      background: linear-gradient(90deg, #22d3ee 0%, #f472b6 52%, #a855f7 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      filter: drop-shadow(0 0 14px rgba(244, 114, 182, 0.35));
    }

    .cyber-btn {
      border-radius: 10px;
      font-family: 'Orbitron', sans-serif;
      transition: all 0.2s ease;
      cursor: pointer;
    }

    .cyber-btn:active {
      transform: scale(0.97);
    }

    .neon-pill {
      border-radius: 9999px;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .neon-pill:hover {
      transform: translateY(-1px);
      box-shadow: 0 0 14px rgba(34, 211, 238, 0.3);
    }

    /* Custom subtle scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #060412;
    }
    ::-webkit-scrollbar-thumb {
      background: linear-gradient(180deg, #22d3ee, #a855f7);
      border-radius: 9999px;
    }
  </style>
</head>
<body>
  <!-- Live HTML5 Canvas: Point-to-Point Dot-to-Dot Constellation + Retro Synthwave Grid -->
  <canvas id="synth-canvas" aria-label="Animated neon dot-to-dot constellation and retro grid background"></canvas>
  <div class="crt-overlay" aria-hidden="true"></div>

  <!-- Toast / Status Banner (replaces alert()) -->
  <div id="status-toast" class="interactive-surface fixed bottom-5 right-5 z-50 hidden max-w-sm rounded-xl border border-cyan-400/70 bg-slate-950/95 px-4 py-3 text-sm text-cyan-200 shadow-lg shadow-cyan-500/20">
    <span id="status-toast-text"></span>
  </div>

  <!-- Main Foreground Content -->
  <div class="content-layer mx-auto w-full max-w-6xl px-4 py-7 sm:px-6 lg:px-8">

    <!-- 1. HERO HEADER -->
    <header class="neon-panel interactive-surface mb-8 p-6 sm:p-8">
      <div class="flex flex-col gap-6 lg:flex-row lg:items-center lg:justify-between">
        <div class="space-y-3">
          <div class="inline-flex flex-wrap items-center gap-2 rounded-full border border-purple-400/35 bg-purple-950/40 px-3.5 py-1 text-xs font-mono-code text-purple-200">
            <span class="text-cyan-300">PUNE, MAHARASHTRA</span>
            <span class="text-pink-400">•</span>
            <span>PYTHON &amp; DATA BUILDER</span>
          </div>

          <h1 class="font-display text-3xl font-black tracking-wide sm:text-5xl neon-title-gradient">
            DHAIRYA NAVALE
          </h1>

          <p class="text-base font-semibold text-cyan-200 sm:text-lg">
            First-Year B.Sc. Blockchain Technology Student <span class="text-pink-400">(Class of 2030)</span>
          </p>

          <p class="max-w-3xl text-sm leading-relaxed text-slate-300 sm:text-base">
            Building practical Python scripts, API integrations, data pipelines, and analytical tools while pursuing data analysis training and preparing for entry-level Machine Learning &amp; Python engineering roles.
          </p>
        </div>

        <!-- Quick Contact & Profile Links -->
        <div class="flex flex-col gap-2.5 sm:flex-row lg:flex-col lg:min-w-[240px]">
          <a
            href="https://www.linkedin.com/in/dhairya-navale"
            target="_blank"
            rel="noopener noreferrer"
            class="cyber-btn flex items-center justify-between border border-cyan-400/70 bg-cyan-500/10 px-4 py-3 text-xs font-bold tracking-wider text-cyan-200 hover:border-cyan-300 hover:bg-cyan-400/20 hover:shadow-[0_0_18px_rgba(34,211,238,0.4)]"
          >
            <span>LINKEDIN</span>
            <span>↗</span>
          </a>

          <a
            href="https://github.com/Dhairyanavale"
            target="_blank"
            rel="noopener noreferrer"
            class="cyber-btn flex items-center justify-between border border-pink-400/70 bg-pink-500/10 px-4 py-3 text-xs font-bold tracking-wider text-pink-200 hover:border-pink-300 hover:bg-pink-400/20 hover:shadow-[0_0_18px_rgba(244,114,182,0.4)]"
          >
            <span>GITHUB</span>
            <span>↗</span>
          </a>

          <button
            id="btn-copy-email"
            type="button"
            data-email="dhairyanavale27@gmail.com"
            class="cyber-btn flex items-center justify-between border border-purple-400/70 bg-purple-500/10 px-4 py-3 text-xs font-bold tracking-wider text-purple-200 hover:border-purple-300 hover:bg-purple-400/20 hover:shadow-[0_0_18px_rgba(168,85,247,0.4)]"
          >
            <span class="truncate">dhairyanavale27@gmail.com</span>
            <span class="ml-2 shrink-0">COPY</span>
          </button>
        </div>
      </div>
    </header>

    <!-- 2. ABOUT ME & BUILD HIGHLIGHTS -->
    <section id="about" class="neon-panel-pink interactive-surface mb-8 p-6 sm:p-8">
      <div class="mb-5 flex flex-col justify-between gap-3 border-b border-pink-400/25 pb-4 md:flex-row md:items-center">
        <div>
          <span class="font-mono-code text-xs uppercase tracking-widest text-pink-400">// ABOUT ME</span>
          <h2 class="font-display mt-1 text-xl font-extrabold text-white sm:text-2xl">
            Python Programming &amp; <span class="text-cyan-300">Analytical Builds</span>
          </h2>
        </div>
        <span class="rounded-lg border border-cyan-400/40 bg-cyan-950/50 px-3 py-1.5 font-mono-code text-xs text-cyan-200">
          NOV 13, 2026 – DEC 13, 2026 • 5 BUILDS SHIPPED
        </span>
      </div>

      <div class="grid gap-6 lg:grid-cols-2">
        <div class="space-y-3">
          <h3 class="font-display text-sm font-bold uppercase tracking-wider text-cyan-300">
            What I’ve Been Working On
          </h3>
          <ul class="space-y-2.5 text-sm leading-relaxed text-slate-200">
            <li class="flex items-start gap-2.5">
              <span class="mt-1.5 h-2 w-2 shrink-0 rounded-full bg-cyan-400 shadow-[0_0_8px_#22d3ee]"></span>
              <span><strong>Python Internship Builds:</strong> Completed a 1-month Python Programming internship with InternCircle (Nov 13 – Dec 13, 2026), shipping 5 hands-on projects across APIs, CSV/JSON persistence, scraping, and CLI utilities.</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="mt-1.5 h-2 w-2 shrink-0 rounded-full bg-pink-400 shadow-[0_0_8px_#f472b6]"></span>
              <span><strong>API Keys &amp; <code class="font-mono-code text-cyan-300">.gitignore</code> Setup:</strong> Worked through placing OpenWeatherMap API keys properly, protecting secrets with <code class="font-mono-code text-cyan-300">.gitignore</code>, and parsing live JSON responses.</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="mt-1.5 h-2 w-2 shrink-0 rounded-full bg-purple-400 shadow-[0_0_8px_#a855f7]"></span>
              <span><strong>Debugging &amp; Data Workflows:</strong> Learned to test small pieces, troubleshoot tough CSV path and file-format bugs without giving up, and pair Python scripting with data cleaning, analysis, and visualization.</span>
            </li>
          </ul>
        </div>

        <div class="flex flex-col justify-between rounded-xl border border-cyan-400/25 bg-slate-950/60 p-4 sm:p-5">
          <div>
            <h3 class="font-display mb-2 text-sm font-bold uppercase tracking-wider text-pink-300">
              How I Approach Code
            </h3>
            <p class="text-sm leading-relaxed text-slate-300">
              Getting stuck on broken setups, file formats, or unfamiliar tools is a normal part of building real software. Breaking problems into small pieces, checking tutorials or AI when needed, and sticking with tricky bugs until the logic clicks has made me much more patient and consistent.
            </p>
          </div>
          <div class="mt-4 flex flex-wrap gap-2 pt-3 border-t border-slate-800 font-mono-code text-xs">
            <span class="rounded-md bg-cyan-500/15 px-2.5 py-1 text-cyan-300 border border-cyan-400/30">#Python</span>
            <span class="rounded-md bg-pink-500/15 px-2.5 py-1 text-pink-300 border border-pink-400/30">#APIs &amp; Data</span>
            <span class="rounded-md bg-purple-500/15 px-2.5 py-1 text-purple-300 border border-purple-400/30">#1–2 Mo Internships</span>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. ALL 5 PROJECTS (INTERACTIVE NEON CARDS) -->
    <section id="projects" class="interactive-surface mb-8">
      <div class="mb-5 flex flex-col gap-2 sm:flex-row sm:items-end sm:justify-between">
        <div>
          <span class="font-mono-code text-xs uppercase tracking-widest text-cyan-400">// PROJECTS</span>
          <h2 class="font-display mt-1 text-2xl font-extrabold text-white sm:text-3xl">
            Python <span class="neon-title-gradient">Builds</span>
          </h2>
        </div>
        <p class="font-mono-code text-xs text-slate-400">
          Select [Inspect Notes] to view build details or open GitHub
        </p>
      </div>

      <div id="projects-grid" class="grid gap-5 md:grid-cols-2 lg:grid-cols-3">
        <!-- Project 1 -->
        <article class="project-card flex flex-col justify-between p-5" data-project="weather">
          <div>
            <div class="mb-3 flex items-center justify-between gap-2">
              <span class="rounded-md border border-cyan-400/40 bg-cyan-950/60 px-2.5 py-1 font-mono-code text-[11px] font-bold text-cyan-300">
                01 // LIVE API
              </span>
              <span class="font-mono-code text-xs text-pink-300">REST API</span>
            </div>
            <h3 class="font-display text-lg font-bold text-white">Live Weather App</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-300">
              Fetches live weather data via the OpenWeatherMap API, parses JSON payloads, protects API keys with <code class="font-mono-code text-cyan-300">.gitignore</code>, and formats forecast output cleanly.
            </p>
          </div>
          <div class="mt-5 space-y-3 border-t border-purple-500/20 pt-4">
            <div class="flex flex-wrap gap-1.5 font-mono-code text-[11px]">
              <span class="rounded bg-slate-900 px-2 py-0.5 text-cyan-300 border border-cyan-500/30">OpenWeatherMap API</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-pink-300 border border-pink-500/30">.gitignore</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-purple-300 border border-purple-500/30">JSON</span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <button type="button" class="inspect-btn font-mono-code text-xs text-cyan-300 hover:text-white underline underline-offset-4">
                [Inspect Notes]
              </button>
              <a href="https://github.com/Dhairyanavale/Weather-app-with-live-OpenWeather-API" target="_blank" rel="noopener noreferrer" class="cyber-btn border border-cyan-400/60 bg-cyan-500/15 px-3 py-1.5 text-[11px] font-bold text-cyan-200 hover:bg-cyan-400/25">
                GITHUB ↗
              </a>
            </div>
          </div>
        </article>

        <!-- Project 2 -->
        <article class="project-card flex flex-col justify-between p-5" data-project="expense">
          <div>
            <div class="mb-3 flex items-center justify-between gap-2">
              <span class="rounded-md border border-pink-400/40 bg-pink-950/60 px-2.5 py-1 font-mono-code text-[11px] font-bold text-pink-300">
                02 // PERSISTENCE
              </span>
              <span class="font-mono-code text-xs text-cyan-300">CSV I/O</span>
            </div>
            <h3 class="font-display text-lg font-bold text-white">Personal Expense Tracker with CSV</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-300">
              Tracks daily expenses with persistent CSV logging, retrieval, and summary checks—built after working through tricky CSV file path connections and formatting bugs.
            </p>
          </div>
          <div class="mt-5 space-y-3 border-t border-purple-500/20 pt-4">
            <div class="flex flex-wrap gap-1.5 font-mono-code text-[11px]">
              <span class="rounded bg-slate-900 px-2 py-0.5 text-pink-300 border border-pink-500/30">Persistent CSV</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-cyan-300 border border-cyan-500/30">Expense Tracking</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-purple-300 border border-purple-500/30">File I/O</span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <button type="button" class="inspect-btn font-mono-code text-xs text-pink-300 hover:text-white underline underline-offset-4">
                [Inspect Notes]
              </button>
              <a href="https://github.com/Dhairyanavale/Personal-Expenses-Tracker-with-CSV" target="_blank" rel="noopener noreferrer" class="cyber-btn border border-pink-400/60 bg-pink-500/15 px-3 py-1.5 text-[11px] font-bold text-pink-200 hover:bg-pink-400/25">
                GITHUB ↗
              </a>
            </div>
          </div>
        </article>

        <!-- Project 3 -->
        <article class="project-card flex flex-col justify-between p-5" data-project="scraper">
          <div>
            <div class="mb-3 flex items-center justify-between gap-2">
              <span class="rounded-md border border-purple-400/40 bg-purple-950/60 px-2.5 py-1 font-mono-code text-[11px] font-bold text-purple-300">
                03 // EXTRACTION
              </span>
              <span class="font-mono-code text-xs text-pink-300">SCRAPER</span>
            </div>
            <h3 class="font-display text-lg font-bold text-white">Headlines &amp; Quotes Scraper</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-300">
              Collects headlines and quote data, exporting structured results into <code class="font-mono-code text-cyan-300">quotes.json</code> and <code class="font-mono-code text-pink-300">quotes.txt</code> after refining sample data handling.
            </p>
          </div>
          <div class="mt-5 space-y-3 border-t border-purple-500/20 pt-4">
            <div class="flex flex-wrap gap-1.5 font-mono-code text-[11px]">
              <span class="rounded bg-slate-900 px-2 py-0.5 text-purple-300 border border-purple-500/30">quotes.json</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-cyan-300 border border-cyan-500/30">quotes.txt</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-pink-300 border border-pink-500/30">Web Scraping</span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <button type="button" class="inspect-btn font-mono-code text-xs text-purple-300 hover:text-white underline underline-offset-4">
                [Inspect Notes]
              </button>
              <a href="https://github.com/Dhairyanavale/quotes-scraper" target="_blank" rel="noopener noreferrer" class="cyber-btn border border-purple-400/60 bg-purple-500/15 px-3 py-1.5 text-[11px] font-bold text-purple-200 hover:bg-purple-400/25">
                GITHUB ↗
              </a>
            </div>
          </div>
        </article>

        <!-- Project 4 -->
        <article class="project-card flex flex-col justify-between p-5" data-project="game">
          <div>
            <div class="mb-3 flex items-center justify-between gap-2">
              <span class="rounded-md border border-cyan-400/40 bg-cyan-950/60 px-2.5 py-1 font-mono-code text-[11px] font-bold text-cyan-300">
                04 // LOGIC &amp; TEXT
              </span>
              <span class="font-mono-code text-xs text-purple-300">CLI TOOL</span>
            </div>
            <h3 class="font-display text-lg font-bold text-white">Number Guessing Game &amp; Word Counter</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-300">
              Combines an interactive number-guessing game with word and text counting logic, shaped through iterative debugging, walkthroughs, and input validation.
            </p>
          </div>
          <div class="mt-5 space-y-3 border-t border-purple-500/20 pt-4">
            <div class="flex flex-wrap gap-1.5 font-mono-code text-[11px]">
              <span class="rounded bg-slate-900 px-2 py-0.5 text-cyan-300 border border-cyan-500/30">Input Validation</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-pink-300 border border-pink-500/30">Word Counter</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-purple-300 border border-purple-500/30">Loop Logic</span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <button type="button" class="inspect-btn font-mono-code text-xs text-cyan-300 hover:text-white underline underline-offset-4">
                [Inspect Notes]
              </button>
              <a href="https://github.com/Dhairyanavale/Number-Guessing-Game-Word-Counter" target="_blank" rel="noopener noreferrer" class="cyber-btn border border-cyan-400/60 bg-cyan-500/15 px-3 py-1.5 text-[11px] font-bold text-cyan-200 hover:bg-cyan-400/25">
                GITHUB ↗
              </a>
            </div>
          </div>
        </article>

        <!-- Project 5 -->
        <article class="project-card flex flex-col justify-between p-5 md:col-span-2 lg:col-span-2" data-project="calc">
          <div class="flex flex-col justify-between gap-4 sm:flex-row sm:items-start">
            <div>
              <div class="mb-3 flex flex-wrap items-center gap-2">
                <span class="rounded-md border border-pink-400/40 bg-pink-950/60 px-2.5 py-1 font-mono-code text-[11px] font-bold text-pink-300">
                  05 // MODULAR UTILITIES
                </span>
                <span class="font-mono-code text-xs text-cyan-300">FUNCTIONS &amp; CONVERSIONS</span>
              </div>
              <h3 class="font-display text-lg font-bold text-white">Calculator &amp; Unit Converter</h3>
              <p class="mt-2 max-w-2xl text-sm leading-relaxed text-slate-300">
                Modular calculator and unit conversion utility built around reusable Python functions—solving unit conversion formulas and edge-case inputs cleanly.
              </p>
            </div>
            <div class="flex shrink-0 flex-wrap gap-1.5 font-mono-code text-[11px]">
              <span class="rounded bg-slate-900 px-2.5 py-1 text-pink-300 border border-pink-500/30">Modular Python</span>
              <span class="rounded bg-slate-900 px-2 py-0.5 text-cyan-300 border border-cyan-500/30">Unit Conversion</span>
            </div>
          </div>
          <div class="mt-5 flex items-center justify-between gap-2 border-t border-purple-500/20 pt-4">
            <button type="button" class="inspect-btn font-mono-code text-xs text-pink-300 hover:text-white underline underline-offset-4">
              [Inspect Notes]
            </button>
            <a href="https://github.com/Dhairyanavale/Basic-Calculator" target="_blank" rel="noopener noreferrer" class="cyber-btn border border-pink-400/60 bg-pink-500/15 px-3.5 py-1.5 text-[11px] font-bold text-pink-200 hover:bg-pink-400/25">
              GITHUB ↗
            </a>
          </div>
        </article>
      </div>

      <!-- Live Inspector Readout for Selected Project -->
      <div id="project-inspector" class="neon-panel mt-5 p-4 sm:p-5">
        <div class="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
          <div class="font-mono-code text-xs text-cyan-300">
            // BUILD NOTES
          </div>
          <span id="inspector-tag" class="rounded-full border border-pink-400/40 bg-pink-950/50 px-3 py-0.5 font-mono-code text-[11px] text-pink-200">
            SELECTED: LIVE WEATHER APP
          </span>
        </div>
        <p id="inspector-detail" class="mt-2 text-sm leading-relaxed text-slate-200">
          Built with live OpenWeatherMap API requests, JSON response parsing, API key protection via <code class="font-mono-code text-cyan-300">.gitignore</code>, and clear console formatting. Click “[Inspect Notes]” on any card above to view notes for another build.
        </p>
      </div>
    </section>

    <!-- 4. SKILLS, ARSENAL & TRAINING -->
    <section id="skills-training" class="interactive-surface grid gap-6 lg:grid-cols-2">
      <!-- Expanded Technical & Analytical Arsenal -->
      <div class="neon-panel p-6 sm:p-7">
        <span class="font-mono-code text-xs uppercase tracking-widest text-cyan-400">// ARSENAL</span>
        <h2 class="font-display mt-1 mb-5 text-xl font-extrabold text-white sm:text-2xl">
          Skills &amp; <span class="text-pink-400">Arsenal</span>
        </h2>

        <div class="space-y-4">
          <div>
            <h3 class="font-mono-code mb-2 text-xs font-bold uppercase tracking-wider text-cyan-300">
              Languages &amp; Web / Web3 Stack
            </h3>
            <div class="flex flex-wrap gap-2 text-xs font-medium">
              <span class="neon-pill border border-cyan-400/45 bg-cyan-950/50 px-3 py-1.5 text-cyan-200">Python</span>
              <span class="neon-pill border border-cyan-400/45 bg-cyan-950/50 px-3 py-1.5 text-cyan-200">JavaScript</span>
              <span class="neon-pill border border-cyan-400/45 bg-cyan-950/50 px-3 py-1.5 text-cyan-200">TypeScript</span>
              <span class="neon-pill border border-cyan-400/45 bg-cyan-950/50 px-3 py-1.5 text-cyan-200">FastAPI</span>
              <span class="neon-pill border border-cyan-400/45 bg-cyan-950/50 px-3 py-1.5 text-cyan-200">Flask</span>
              <span class="neon-pill border border-cyan-400/45 bg-cyan-950/50 px-3 py-1.5 text-cyan-200">Web3.js</span>
            </div>
          </div>

          <div>
            <h3 class="font-mono-code mb-2 text-xs font-bold uppercase tracking-wider text-pink-300">
              Data Science, ML &amp; Visualization
            </h3>
            <div class="flex flex-wrap gap-2 text-xs font-medium">
              <span class="neon-pill border border-pink-400/45 bg-pink-950/50 px-3 py-1.5 text-pink-200">NumPy</span>
              <span class="neon-pill border border-pink-400/45 bg-pink-950/50 px-3 py-1.5 text-pink-200">Pandas</span>
              <span class="neon-pill border border-pink-400/45 bg-pink-950/50 px-3 py-1.5 text-pink-200">PyTorch</span>
              <span class="neon-pill border border-pink-400/45 bg-pink-950/50 px-3 py-1.5 text-pink-200">Matplotlib</span>
              <span class="neon-pill border border-pink-400/45 bg-pink-950/50 px-3 py-1.5 text-pink-200">Power BI</span>
            </div>
          </div>

          <div>
            <h3 class="font-mono-code mb-2 text-xs font-bold uppercase tracking-wider text-purple-300">
              Version Control &amp; Shell Environment
            </h3>
            <div class="flex flex-wrap gap-2 text-xs font-medium">
              <span class="neon-pill border border-purple-400/45 bg-purple-950/50 px-3 py-1.5 text-purple-200">Git</span>
              <span class="neon-pill border border-purple-400/45 bg-purple-950/50 px-3 py-1.5 text-purple-200">GitHub</span>
              <span class="neon-pill border border-purple-400/45 bg-purple-950/50 px-3 py-1.5 text-purple-200">Windows Terminal</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Training & Certifications -->
      <div class="neon-panel p-6 sm:p-7">
        <span class="font-mono-code text-xs uppercase tracking-widest text-pink-400">// LEARNING &amp; SIMULATIONS</span>
        <h2 class="font-display mt-1 mb-5 text-xl font-extrabold text-white sm:text-2xl">
          Training &amp; <span class="text-cyan-300">Certifications</span>
        </h2>

        <div class="space-y-3.5 text-sm">
          <div class="rounded-xl border border-cyan-400/30 bg-slate-950/60 p-3.5">
            <div class="flex flex-wrap items-center justify-between gap-1">
              <span class="font-bold text-cyan-200">Technoglobe Data Analysis Certification</span>
              <span class="rounded bg-cyan-500/20 px-2 py-0.5 font-mono-code text-[11px] text-cyan-300">IN PROGRESS</span>
            </div>
            <p class="mt-1 text-xs text-slate-300">
              Data cleaning, auditing, multi-variable visual data models, and statistical interpretation.
            </p>
          </div>

          <div class="rounded-xl border border-purple-400/30 bg-slate-950/60 p-3.5">
            <span class="font-bold text-purple-200">IBM SkillsBuild — AI &amp; Machine Learning</span>
            <p class="mt-1 text-xs text-slate-300">
              Machine Learning for Data Science Projects, Getting Started with Generative AI, and AI Fundamentals.
            </p>
          </div>

          <div class="rounded-xl border border-pink-400/30 bg-slate-950/60 p-3.5">
            <span class="font-bold text-pink-200">Forage Industry Data Simulations</span>
            <p class="mt-1 text-xs text-slate-300">
              <strong>Commonwealth Bank</strong> (data aggregation, anonymisation, database design), <strong>Tata</strong> (EDA, risk profiling, delinquency prediction), and <strong>Deloitte</strong> (data analysis &amp; forensic technology).
            </p>
          </div>

          <div class="rounded-xl border border-slate-700/80 bg-slate-950/60 p-3.5">
            <span class="font-bold text-slate-100">HP LIFE &amp; Coursera Credentials</span>
            <p class="mt-1 text-xs text-slate-300">
              Data Science &amp; Analytics (HP LIFE), Create Your First Python Program (UST / Coursera), and Charts &amp; Dashboards using Google Sheets (Coursera).
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="interactive-surface mt-8 pb-4 text-center font-mono-code text-xs text-slate-400">
      <p>
        DHAIRYA NAVALE // PUNE, MAHARASHTRA • OPEN TO 1–2 MONTH INTERNSHIPS &amp; CONTRACT WORK
      </p>
    </footer>
  </div>

  <script>
    (function () {
      "use strict";

      // =========================================================================
      // 1. LIVE HTML5 CANVAS: POINT-TO-POINT DOT-TO-DOT CONSTELLATION + RETRO GRID
      // =========================================================================
      const canvas = document.getElementById("synth-canvas");
      const ctx = canvas.getContext("2d");

      let width = 0;
      let height = 0;
      let dpr = Math.min(window.devicePixelRatio || 1, 2);

      // Grid & wave animation state
      let gridOffset = 0;
      let speedMultiplier = 1.0;
      let fastMode = false;
      let waveStartTime = performance.now();
      let waveActive = true;

      // Constellation nodes for point-to-point dot-to-dot animation
      const nodes = [];
      const pointer = { x: null, y: null, active: false };

      const PALETTE = [
        { stroke: "34, 211, 238", hex: "#22d3ee" },   // Neon Cyan
        { stroke: "244, 114, 182", hex: "#f472b6" },  // Neon Magenta/Pink
        { stroke: "168, 85, 247", hex: "#a855f7" }    // Electric Violet
      ];

      function createNode(x, y, isBurst = false) {
        const colorObj = PALETTE[Math.floor(Math.random() * PALETTE.length)];
        const angle = Math.random() * Math.PI * 2;
        const speed = (isBurst ? 0.9 : 0.25) + Math.random() * 0.45;
        return {
          x: x ?? Math.random() * width,
          y: y ?? Math.random() * (height * 0.72),
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          radius: isBurst ? 3.4 : 2.1 + Math.random() * 1.8,
          phase: Math.random() * Math.PI * 2,
          color: colorObj,
          pulseBoost: isBurst ? 1.0 : 0.0
        };
      }

      function initConstellation() {
        nodes.length = 0;
        const area = width * height;
        const targetCount = Math.max(36, Math.min(82, Math.floor(area / 19500)));
        for (let i = 0; i < targetCount; i++) {
          nodes.push(createNode());
        }
      }

      function resizeCanvas() {
        width = window.innerWidth;
        height = window.innerHeight;
        dpr = Math.min(window.devicePixelRatio || 1, 2);

        canvas.width = Math.floor(width * dpr);
        canvas.height = Math.floor(height * dpr);
        canvas.style.width = width + "px";
        canvas.style.height = height + "px";
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        if (nodes.length === 0) {
          initConstellation();
        } else {
          for (const n of nodes) {
            n.x = Math.min(Math.max(n.x, 12), Math.max(12, width - 12));
            n.y = Math.min(Math.max(n.y, 12), Math.max(12, height - 12));
          }
        }
      }

      function triggerDotWave() {
        waveStartTime = performance.now();
        waveActive = true;
        for (const n of nodes) {
          n.pulseBoost = 0.85;
        }
      }

      function toggleGridSpeed() {
        fastMode = !fastMode;
        speedMultiplier = fastMode ? 2.4 : 1.0;
        showToast(fastMode ? "Retro grid speed: 2.4x" : "Retro grid speed: 1.0x");
      }

      function spawnBurstAt(x, y) {
        for (let i = 0; i < 4; i++) {
          nodes.push(createNode(x, y, true));
        }
        if (nodes.length > 105) {
          nodes.splice(0, 4);
        }
      }

      // Retro synthwave perspective grid in lower horizon
      function drawSynthGrid(now) {
        const horizonY = height * 0.62;

        // Sky-to-horizon synthwave gradient
        const skyGrad = ctx.createLinearGradient(0, 0, 0, horizonY);
        skyGrad.addColorStop(0, "#050310");
        skyGrad.addColorStop(0.55, "#12072b");
        skyGrad.addColorStop(1, "#260b3d");
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, width, horizonY);

        // Retro synthwave sun on horizon
        const sunX = width * 0.5;
        const sunY = horizonY - Math.min(width, height) * 0.04;
        const sunRadius = Math.max(46, Math.min(width, height) * 0.11);

        const sunGrad = ctx.createLinearGradient(sunX, sunY - sunRadius, sunX, sunY + sunRadius);
        sunGrad.addColorStop(0, "#fde047");
        sunGrad.addColorStop(0.45, "#f472b6");
        sunGrad.addColorStop(1, "#9333ea");

        ctx.save();
        ctx.beginPath();
        ctx.arc(sunX, sunY, sunRadius, 0, Math.PI * 2);
        ctx.fillStyle = sunGrad;
        ctx.shadowColor = "rgba(244, 114, 182, 0.55)";
        ctx.shadowBlur = 28;
        ctx.fill();

        // Horizontal scan cutouts through lower half of retro sun
        ctx.shadowBlur = 0;
        ctx.fillStyle = "#1a0833";
        for (let i = 1; i <= 5; i++) {
          const sliceY = sunY + sunRadius * (0.12 + i * 0.14);
          const sliceH = 1.5 + i * 1.1;
          ctx.fillRect(sunX - sunRadius - 4, sliceY, (sunRadius + 4) * 2, sliceH);
        }
        ctx.restore();

        // Lower grid floor
        const floorGrad = ctx.createLinearGradient(0, horizonY, 0, height);
        floorGrad.addColorStop(0, "#190733");
        floorGrad.addColorStop(0.35, "#0b0520");
        floorGrad.addColorStop(1, "#050310");
        ctx.fillStyle = floorGrad;
        ctx.fillRect(0, horizonY, width, height - horizonY);

        // Glowing horizon line
        ctx.save();
        ctx.strokeStyle = "#f472b6";
        ctx.lineWidth = 2;
        ctx.shadowColor = "#f472b6";
        ctx.shadowBlur = 14;
        ctx.beginPath();
        ctx.moveTo(0, horizonY);
        ctx.lineTo(width, horizonY);
        ctx.stroke();
        ctx.restore();

        // Perspective vertical lines radiating from vanishing point
        const vpX = width * 0.5;
        const numVerticals = width < 640 ? 11 : 19;
        ctx.save();
        ctx.lineWidth = 1;
        for (let i = -numVerticals; i <= numVerticals; i++) {
          const spread = (i / numVerticals) * (width * 1.15);
          const bottomX = vpX + spread;
          const topX = vpX + spread * 0.14;
          const alpha = Math.max(0.08, 0.36 - Math.abs(i / numVerticals) * 0.24);
          ctx.strokeStyle = i % 2 === 0
            ? `rgba(34, 211, 238, ${alpha})`
            : `rgba(168, 85, 247, ${alpha * 0.85})`;
          ctx.beginPath();
          ctx.moveTo(topX, horizonY);
          ctx.lineTo(bottomX, height);
          ctx.stroke();
        }

        // Animated scrolling horizontal grid lines with perspective spacing
        const rows = 14;
        gridOffset = (gridOffset + 0.014 * speedMultiplier) % 1;
        for (let r = 0; r < rows; r++) {
          const t = ((r + gridOffset) / rows);
          const perspectiveT = Math.pow(t, 1.85);
          const y = horizonY + perspectiveT * (height - horizonY);
          const lineAlpha = 0.08 + perspectiveT * 0.36;

          ctx.strokeStyle = r % 3 === 0
            ? `rgba(244, 114, 182, ${lineAlpha})`
            : `rgba(34, 211, 238, ${lineAlpha})`;
          ctx.lineWidth = 1 + perspectiveT * 1.2;
          ctx.beginPath();
          ctx.moveTo(0, y);
          ctx.lineTo(width, y);
          ctx.stroke();
        }
        ctx.restore();
      }

      // Point-to-point dot-to-dot constellation + animated pulse wave
      function drawConstellation(now) {
        const elapsedWave = (now - waveStartTime) / 1000;
        const waveRadius = elapsedWave * 460;
        if (elapsedWave > 3.2) {
          waveActive = false;
        }

        const maxConnectDist = width < 640 ? 115 : 155;
        const originX = width * 0.5;
        const originY = height * 0.34;

        for (const n of nodes) {
          n.x += n.vx * (0.65 + speedMultiplier * 0.35);
          n.y += n.vy * (0.65 + speedMultiplier * 0.35);
          n.phase += 0.035;
          n.pulseBoost = Math.max(0, n.pulseBoost - 0.012);

          if (n.x < 10) { n.x = 10; n.vx *= -1; }
          if (n.x > width - 10) { n.x = width - 10; n.vx *= -1; }
          if (n.y < 10) { n.y = 10; n.vy *= -1; }
          if (n.y > height * 0.88) { n.y = height * 0.88; n.vy *= -1; }

          if (pointer.active && pointer.x !== null && pointer.y !== null) {
            const dx = pointer.x - n.x;
            const dy = pointer.y - n.y;
            const dist = Math.hypot(dx, dy);
            if (dist > 1 && dist < 170) {
              n.vx += (dx / dist) * 0.014;
              n.vy += (dy / dist) * 0.014;
              const maxVel = 1.65;
              const vel = Math.hypot(n.vx, n.vy);
              if (vel > maxVel) {
                n.vx = (n.vx / vel) * maxVel;
                n.vy = (n.vy / vel) * maxVel;
              }
            }
          }

          if (waveActive) {
            const distFromWaveCenter = Math.hypot(n.x - originX, n.y - originY);
            if (Math.abs(distFromWaveCenter - waveRadius) < 42) {
              n.pulseBoost = Math.max(n.pulseBoost, 0.9);
            }
          }
        }

        if (waveActive) {
          const ringAlpha = Math.max(0, 1 - elapsedWave / 3.0) * 0.45;
          ctx.save();
          ctx.strokeStyle = `rgba(34, 211, 238, ${ringAlpha})`;
          ctx.lineWidth = 2;
          ctx.shadowColor = "#22d3ee";
          ctx.shadowBlur = 16;
          ctx.beginPath();
          ctx.arc(originX, originY, waveRadius, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();
        }

        ctx.save();
        for (let i = 0; i < nodes.length; i++) {
          const a = nodes[i];
          for (let j = i + 1; j < nodes.length; j++) {
            const b = nodes[j];
            const dist = Math.hypot(a.x - b.x, a.y - b.y);
            if (dist < maxConnectDist) {
              const proximity = 1 - dist / maxConnectDist;
              const boost = Math.max(a.pulseBoost, b.pulseBoost);
              const alpha = Math.min(0.85, proximity * 0.42 + boost * 0.45);

              ctx.strokeStyle = boost > 0.25
                ? `rgba(244, 114, 182, ${alpha})`
                : `rgba(${a.color.stroke}, ${alpha})`;
              ctx.lineWidth = 0.8 + proximity * 1.1 + boost * 1.2;

              ctx.beginPath();
              ctx.moveTo(a.x, a.y);
              ctx.lineTo(b.x, b.y);
              ctx.stroke();

              if (proximity > 0.58 || boost > 0.35) {
                const packetT = ((now * 0.0012 * speedMultiplier + i * 0.17 + j * 0.11) % 1);
                const px = a.x + (b.x - a.x) * packetT;
                const py = a.y + (b.y - a.y) * packetT;
                ctx.fillStyle = "#ffffff";
                ctx.beginPath();
                ctx.arc(px, py, 1.5 + boost * 1.2, 0, Math.PI * 2);
                ctx.fill();
              }
            }
          }
        }
        ctx.restore();

        ctx.save();
        for (const n of nodes) {
          const twinkle = 0.7 + 0.3 * Math.sin(n.phase);
          const r = n.radius * (twinkle + n.pulseBoost * 0.65);

          ctx.beginPath();
          ctx.arc(n.x, n.y, r, 0, Math.PI * 2);
          ctx.fillStyle = n.pulseBoost > 0.35 ? "#ffffff" : n.color.hex;
          ctx.shadowColor = n.color.hex;
          ctx.shadowBlur = 10 + n.pulseBoost * 16;
          ctx.fill();
        }
        ctx.restore();
      }

      function animate(now) {
        ctx.clearRect(0, 0, width, height);
        drawSynthGrid(now);
        drawConstellation(now);
        requestAnimationFrame(animate);
      }

      // =========================================================================
      // 2. PRIVATE KEYBOARD SHORTCUTS, CANVAS BURST, TOAST & PROJECT INSPECTOR
      // =========================================================================
      const btnCopyEmail = document.getElementById("btn-copy-email");
      const statusToast = document.getElementById("status-toast");
      const statusToastText = document.getElementById("status-toast-text");

      let toastTimer = null;
      function showToast(msg) {
        statusToastText.textContent = msg;
        statusToast.classList.remove("hidden");
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          statusToast.classList.add("hidden");
        }, 2400);
      }

      // Hidden keyboard shortcuts for owner (Space = pulse wave, G = toggle grid speed)
      window.addEventListener("keydown", (e) => {
        const tag = e.target && e.target.tagName ? e.target.tagName.toLowerCase() : "";
        if (tag === "input" || tag === "textarea" || e.target.isContentEditable) return;

        if (e.code === "Space") {
          e.preventDefault();
          triggerDotWave();
          showToast("Dot wave pulsed");
        } else if (e.key === "g" || e.key === "G") {
          toggleGridSpeed();
        }
      });

      // Clicking on canvas / open background spawns pulse nodes
      window.addEventListener("click", (e) => {
        if (e.target === canvas || e.target.classList.contains("content-layer")) {
          spawnBurstAt(e.clientX, e.clientY);
        }
      });

      window.addEventListener("pointermove", (e) => {
        pointer.x = e.clientX;
        pointer.y = e.clientY;
        pointer.active = true;
      }, { passive: true });

      window.addEventListener("pointerleave", () => {
        pointer.active = false;
      });

      // Copy email safely without alert()
      btnCopyEmail.addEventListener("click", () => {
        const email = btnCopyEmail.getAttribute("data-email") || "dhairyanavale27@gmail.com";
        let copied = false;
        try {
          const tempInput = document.createElement("textarea");
          tempInput.value = email;
          tempInput.setAttribute("readonly", "");
          tempInput.style.position = "fixed";
          tempInput.style.left = "-9999px";
          document.body.appendChild(tempInput);
          tempInput.select();
          copied = document.execCommand("copy");
          document.body.removeChild(tempInput);
        } catch (err) {
          copied = false;
        }
        showToast(copied ? `Copied ${email}` : email);
      });

      // Interactive Project Notes Inspector
      const projectNotes = {
        weather: {
          tag: "SELECTED: LIVE WEATHER APP",
          text: "Built with live OpenWeatherMap API requests, JSON response parsing, API key protection via .gitignore, and readable forecast output."
        },
        expense: {
          tag: "SELECTED: PERSONAL EXPENSE TRACKER WITH CSV",
          text: "Focused on persistent CSV storage, reading/writing records, and expense summaries after solving tricky CSV path and file-connection issues."
        },
        scraper: {
          tag: "SELECTED: HEADLINES & QUOTES SCRAPER",
          text: "Scrapes headlines and quotes and writes structured outputs into quotes.json and quotes.txt after working through sample quote formats."
        },
        game: {
          tag: "SELECTED: NUMBER GUESSING GAME & WORD COUNTER",
          text: "Combines interactive number-guessing logic and text/word counting, refined through iterative testing, walkthroughs, and input checks."
        },
        calc: {
          tag: "SELECTED: CALCULATOR & UNIT CONVERTER",
          text: "Organized into clean Python functions for arithmetic and unit conversions, solving formula logic and edge cases step by step."
        }
      };

      const inspectorTag = document.getElementById("inspector-tag");
      const inspectorDetail = document.getElementById("inspector-detail");

      document.querySelectorAll(".inspect-btn").forEach((btn) => {
        btn.addEventListener("click", (e) => {
          const card = e.currentTarget.closest("[data-project]");
          const key = card?.getAttribute("data-project");
          const info = key && projectNotes[key];
          if (info) {
            inspectorTag.textContent = info.tag;
            inspectorDetail.textContent = info.text;
          }
        });
      });

      // Start animation loop on window load
      window.addEventListener("resize", resizeCanvas);
      window.onload = function () {
        resizeCanvas();
        requestAnimationFrame(animate);
      };
    })();
  </script>
</body>
</html>
