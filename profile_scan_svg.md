<svg xmlns="http://www.w3.org/2000/svg" width="820" height="420" viewBox="0 0 820 420">
  <defs>
    <!-- Gradien Khas Instagram -->
    <linearGradient id="ig-gradient" x1="0%" y1="100%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#f09433" />
      <stop offset="25%" stop-color="#e6683c" />
      <stop offset="50%" stop-color="#dc2743" />
      <stop offset="75%" stop-color="#cc2366" />
      <stop offset="100%" stop-color="#bc1888" />
    </linearGradient>

    <linearGradient id="card-bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#1a111d" />
      <stop offset="50%" stop-color="#120c14" />
      <stop offset="100%" stop-color="#1f1122" />
    </linearGradient>

    <linearGradient id="ascii-grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#f09433" />
      <stop offset="50%" stop-color="#dc2743" />
      <stop offset="100%" stop-color="#bc1888" />
    </linearGradient>

    <clipPath id="avatar-clip">
      <circle cx="110" cy="260" r="56" />
    </clipPath>

    <style>
      .ascii {
        font-family: 'Courier New', Courier, monospace;
        font-size: 13.5px;
        font-weight: bold;
        fill: url(#ascii-grad);
        white-space: pre;
      }
      .handle {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        font-size: 15px;
        font-weight: 600;
        fill: #f09433;
      }
      .name {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        font-size: 38px;
        font-weight: 800;
        fill: #ffffff;
      }
      .bio {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        font-size: 15px;
        fill: #d0cbd3;
      }
      .stat-num {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        font-size: 34px;
        font-weight: 800;
        fill: url(#ig-gradient);
      }
      .stat-label {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        font-size: 11px;
        font-weight: 700;
        fill: #a099a4;
        letter-spacing: 1px;
      }
      .pill-text {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        font-size: 12px;
        font-weight: 600;
        fill: #ffffff;
      }
      .footer-text {
        font-family: 'Courier New', Courier, monospace;
        font-size: 11px;
        fill: #7d7482;
      }
    </style>
  </defs>

  <!-- Background Utama -->
  <rect width="820" height="420" rx="16" fill="#0d090f" />

  <!-- Panel Header ASCII Art: AHZAAAA -->
  <rect x="20" y="18" width="780" height="122" rx="12" fill="#140d16" stroke="#2f2134" stroke-width="1.5" />
  <text x="410" y="42" text-anchor="middle" class="ascii">   _____   .__                                                      </text>
  <text x="410" y="58" text-anchor="middle" class="ascii">  /  _  \  |  |__   _____________  _____   _____   _____   _____    </text>
  <text x="410" y="74" text-anchor="middle" class="ascii"> /  /_\  \ |  |  \  \___   /\__  \ \__  \  \__  \  \__  \  \__  \   </text>
  <text x="410" y="90" text-anchor="middle" class="ascii">/    |    \|   Y  \  /    /  / __ \_/ __ \_ / __ \_ / __ \_ / __ \_ </text>
  <text x="410" y="106" text-anchor="middle" class="ascii">\____|__  /|___|  / /_____ \(____  (____  /(____  /(____  /(____  / </text>
  <text x="410" y="122" text-anchor="middle" class="ascii">        \/      \/        \/     \/     \/      \/      \/      \/  </text>

  <!-- Kartu Profil Utama (Tema IG) -->
  <rect x="20" y="158" width="780" height="242" rx="22" fill="url(#card-bg)" stroke="url(#ig-gradient)" stroke-width="3.5" />

  <!-- Avatar dengan Ring Gradien Instagram -->
  <circle cx="110" cy="260" r="64" fill="none" stroke="url(#ig-gradient)" stroke-width="4.5" />
  <circle cx="110" cy="260" r="57" fill="#231827" />
  <!-- Ilustrasi Avatar Sederhana -->
  <g clip-path="url(#avatar-clip)">
    <circle cx="110" cy="245" r="22" fill="#ffd2b3" />
    <path d="M 88 242 C 88 218, 132 218, 132 242 C 132 232, 120 226, 110 226 C 100 226, 88 232, 88 242 Z" fill="#1e1e24" />
    <ellipse cx="110" cy="306" rx="34" ry="28" fill="url(#ig-gradient)" />
  </g>

  <!-- Info Profil -->
  <text x="200" y="216" class="handle">@ahhzza</text>
  <text x="200" y="260" class="name">ahhzza</text>
  <text x="200" y="292" class="bio">Developer | Creator • Building cool stuff on GitHub &amp; IG ✨</text>

  <!-- Statistik Kanan Atas -->
  <text x="765" y="232" text-anchor="end" class="stat-num">IG</text>
  <text x="765" y="250" text-anchor="end" class="stat-label">THEME</text>

  <!-- Garis Pemisah Halus -->
  <line x1="200" y1="318" x2="765" y2="318" stroke="#35253a" stroke-width="1.5" />

  <!-- Badges / Tech Stack Pills -->
  <g transform="translate(200, 336)">
    <rect x="0" y="0" width="96" height="30" rx="15" fill="#231827" stroke="url(#ig-gradient)" stroke-width="1.5" />
    <text x="48" y="19" text-anchor="middle" class="pill-text">JavaScript</text>

    <rect x="108" y="0" width="96" height="30" rx="15" fill="#231827" stroke="url(#ig-gradient)" stroke-width="1.5" />
    <text x="156" y="19" text-anchor="middle" class="pill-text">TypeScript</text>

    <rect x="216" y="0" width="84" height="30" rx="15" fill="#231827" stroke="url(#ig-gradient)" stroke-width="1.5" />
    <text x="258" y="19" text-anchor="middle" class="pill-text">Python</text>

    <rect x="312" y="0" width="92" height="30" rx="15" fill="#231827" stroke="url(#ig-gradient)" stroke-width="1.5" />
    <text x="358" y="19" text-anchor="middle" class="pill-text">HTML/CSS</text>
  </g>

  <!-- Footer Kecil -->
  <text x="765" y="382" text-anchor="end" class="footer-text">github.com/ahhzza</text>
</svg>