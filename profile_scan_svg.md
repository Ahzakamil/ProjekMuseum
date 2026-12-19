<svg xmlns="http://www.w3.org/2000/svg" width="800" height="320" viewBox="0 0 800 320">
  <defs>
    <style>
      .bg { fill: #0d1117; stroke: #00ff9c; stroke-width: 2; }
      .header-bar { fill: #161b22; }
      .title { font-family: 'Courier New', Courier, monospace; font-size: 14px; fill: #8b949e; font-weight: bold; }
      .label { font-family: 'Courier New', Courier, monospace; font-size: 16px; fill: #00ff9c; font-weight: bold; }
      .value { font-family: 'Courier New', Courier, monospace; font-size: 16px; fill: #e6edf3; }
      .dim { font-family: 'Courier New', Courier, monospace; font-size: 14px; fill: #6e7681; }
      .cursor { fill: #00ff9c; animation: blink 1s step-end infinite; }
      @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }
    </style>
  </defs>

  <!-- Main Terminal Window -->
  <rect x="10" y="10" width="780" height="300" rx="12" class="bg" />
  
  <!-- Header Bar -->
  <path d="M 10 22 Q 10 10 22 10 L 778 10 Q 790 10 790 22 L 790 46 L 10 46 Z" class="header-bar" />
  <line x1="10" y1="46" x2="790" y2="46" stroke="#30363d" stroke-width="1" />
  
  <!-- Window Controls -->
  <circle cx="32" cy="28" r="6" fill="#ff5f56" />
  <circle cx="52" cy="28" r="6" fill="#ffbd2e" />
  <circle cx="72" cy="28" r="6" fill="#27c93f" />
  <text x="400" y="33" text-anchor="middle" class="title">user@github: ~/profile-scan</text>

  <!-- Terminal Content -->
  <text x="35" y="82" class="dim">$ ./scan-profile.sh --user=USERNAME_KAMU</text>
  
  <text x="35" y="118" class="label">USER        :</text>
  <text x="190" y="118" class="value">Nama Kamu (@USERNAME_KAMU)</text>

  <text x="35" y="150" class="label">ROLE        :</text>
  <text x="190" y="150" class="value">Developer / Student / Tech Enthusiast</text>

  <text x="35" y="182" class="label">LOCATION    :</text>
  <text x="190" y="182" class="value">Indonesia</text>

  <text x="35" y="214" class="label">STATUS      :</text>
  <text x="190" y="214" class="value">Building, Learning &amp; Shipping</text>

  <text x="35" y="246" class="label">FOCUS       :</text>
  <text x="190" y="246" class="value">Web Dev, Python, Open Source</text>

  <!-- Prompt & Blinking Cursor -->
  <text x="35" y="286" class="label">$ _</text>
  <rect x="65" y="272" width="10" height="17" class="cursor" />
</svg>