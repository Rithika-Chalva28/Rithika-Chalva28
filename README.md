<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 400" width="1200" height="400">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#2b0b4d"/>
      <stop offset="0.7" stop-color="#150227"/>
      <stop offset="1" stop-color="#0a0014"/>
    </linearGradient>
    <radialGradient id="aura" cx="0.5" cy="0.5" r="0.5">
      <stop offset="0" stop-color="#ff2e93" stop-opacity="0.55"/>
      <stop offset="0.6" stop-color="#9d4edd" stop-opacity="0.25"/>
      <stop offset="1" stop-color="#9d4edd" stop-opacity="0"/>
    </radialGradient>
    <linearGradient id="title" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#ffffff"/>
      <stop offset="0.5" stop-color="#ffb3e1"/>
      <stop offset="1" stop-color="#c77dff"/>
    </linearGradient>
    <linearGradient id="visor" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#ff2e93"/>
      <stop offset="1" stop-color="#9d4edd"/>
    </linearGradient>
    <filter id="glow" x="-30%" y="-30%" width="160%" height="160%">
      <feGaussianBlur stdDeviation="4" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <clipPath id="floor"><rect x="0" y="320" width="1200" height="80"/></clipPath>
  </defs>

  <!-- Background -->
  <rect width="1200" height="400" fill="url(#bg)"/>
  <circle cx="990" cy="210" r="190" fill="url(#aura)"/>

  <!-- Stars / sparkles -->
  <g fill="#ffb3e1" opacity="0.8">
    <circle cx="80" cy="40" r="2"/><circle cx="300" cy="28" r="1.5"/>
    <circle cx="520" cy="46" r="2"/><circle cx="740" cy="30" r="1.5"/>
    <circle cx="820" cy="90" r="2"/><circle cx="1150" cy="60" r="2"/>
    <circle cx="1120" cy="300" r="1.5"/><circle cx="860" cy="280" r="1.5"/>
  </g>

  <!-- Perspective grid floor -->
  <g clip-path="url(#floor)" stroke="#ff2e93" stroke-width="1.2" fill="none" opacity="0.85">
    <line x1="0" y1="320" x2="1200" y2="320" stroke-width="2"/>
    <line x1="0" y1="332" x2="1200" y2="332"/>
    <line x1="0" y1="348" x2="1200" y2="348"/>
    <line x1="0" y1="368" x2="1200" y2="368"/>
    <line x1="0" y1="394" x2="1200" y2="394"/>
    <line x1="600" y1="320" x2="600" y2="400"/>
    <line x1="600" y1="320" x2="450" y2="400"/>
    <line x1="600" y1="320" x2="300" y2="400"/>
    <line x1="600" y1="320" x2="120" y2="400"/>
    <line x1="600" y1="320" x2="-100" y2="400"/>
    <line x1="600" y1="320" x2="750" y2="400"/>
    <line x1="600" y1="320" x2="900" y2="400"/>
    <line x1="600" y1="320" x2="1080" y2="400"/>
    <line x1="600" y1="320" x2="1300" y2="400"/>
  </g>

  <!-- Circuit traces -->
  <g stroke="#9d4edd" stroke-width="2" fill="none" opacity="0.7">
    <path d="M880 190 H840 L820 170 H780"/>
    <path d="M885 250 H850 L830 270 H790"/>
    <path d="M1100 190 H1140 L1160 170 H1190"/>
    <path d="M1095 250 H1130 L1150 270 H1190"/>
  </g>
  <g fill="#ff2e93">
    <circle cx="780" cy="170" r="4"/><circle cx="790" cy="270" r="4"/>
    <circle cx="1190" cy="170" r="4"/><circle cx="1190" cy="270" r="4"/>
  </g>

  <!-- ===== CYBER PUG ===== -->
  <g filter="url(#glow)">
    <!-- antenna -->
    <line x1="990" y1="112" x2="990" y2="82" stroke="#c77dff" stroke-width="4"/>
    <circle cx="990" cy="76" r="8" fill="#ff2e93"/>
  </g>
  <!-- shoulders -->
  <path d="M900 400 Q910 310 990 305 Q1070 310 1080 400 Z" fill="#3b1566" stroke="#9d4edd" stroke-width="2"/>
  <!-- ears -->
  <path d="M905 150 Q860 140 868 215 Q880 250 925 215 Z" fill="#2a0d44" stroke="#9d4edd" stroke-width="2"/>
