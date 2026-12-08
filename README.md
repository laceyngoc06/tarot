<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tàng Kinh Các Tarot — Nghệ Thuật Cổ Điển, Giấy Da & Thiền Định</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&family=Cinzel:wght@600;700;800&family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-void: #0b0911;
      --bg-deep: #14111e;
      --bg-card: #1b1728;
      --gold: #d5ae44;
      --gold-light: #f4da8a;
      --gold-border: rgba(213, 174, 68, 0.28);
      --rust: #c56244;
      --sage: #698d77;
      --text: #efe8d8;
      --muted: #aca397;
      --radius: 16px;
      --shadow: 0 24px 55px rgba(0, 0, 0, 0.65);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }

    body {
      font-family: 'Be Vietnam Pro', sans-serif;
      background: var(--bg-void);
      color: var(--text);
      line-height: 1.7;
      overflow-x: hidden;
      background-image:
        radial-gradient(circle at 18% 12%, rgba(213, 174, 68, 0.08), transparent 42%),
        radial-gradient(circle at 82% 28%, rgba(197, 98, 68, 0.08), transparent 42%),
        radial-gradient(circle at 50% 88%, rgba(105, 141, 119, 0.08), transparent 45%);
    }

    h1, h2, h3, h4, .serif {
      font-family: 'Cormorant Garamond', serif;
      font-weight: 700;
    }

    .container { width: min(1240px, 92%); margin: 0 auto; }
    a { color: inherit; text-decoration: none; }
    button, input, select, textarea { font-family: inherit; }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 300;
      background: rgba(11, 9, 17, 0.86);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--gold-border);
    }

    .nav-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 13px 0;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-family: 'Cinzel', serif;
      font-size: 1.25rem;
      letter-spacing: 0.06em;
      color: var(--gold-light);
    }

    .brand-orb {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      border: 1.5px solid var(--gold);
      display: grid;
      place-items: center;
      background: radial-gradient(circle, rgba(213, 174, 68, 0.25), transparent);
      font-size: 0.95rem;
    }

    .nav-links {
      display: flex;
      list-style: none;
      gap: 24px;
      font-size: 0.9rem;
      color: var(--muted);
    }

    .nav-links a:hover { color: var(--gold-light); }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 11px 22px;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 600;
      border: 1px solid transparent;
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold-light), var(--gold) 55%, #b18621);
      color: #17120a;
      box-shadow: 0 8px 24px rgba(213, 174, 68, 0.26);
    }

    .btn-gold:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 28px rgba(213, 174, 68, 0.4);
    }

    .btn-outline {
      border-color: var(--gold-border);
      color: var(--gold-light);
      background: rgba(213, 174, 68, 0.07);
    }

    .btn-outline:hover {
      border-color: var(--gold);
      background: rgba(213, 174, 68, 0.16);
    }

    .btn-sm { padding: 7px 14px; font-size: 0.82rem; }

    /* Hero */
    .hero { padding: 70px 0 82px; }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.05fr 0.95fr;
      gap: 44px;
      align-items: center;
    }

    .eyebrow {
      display: inline-block;
      font-size: 0.76rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--gold);
      font-weight: 600;
      margin-bottom: 10px;
    }

    .hero h1 {
      font-size: clamp(2.5rem, 5vw, 4.1rem);
      line-height: 1.08;
      color: #fff8e7;
      margin-bottom: 18px;
    }

    .hero h1 em { color: var(--gold); font-style: italic; }

    .hero-desc {
      color: var(--muted);
      font-size: 1.02rem;
      max-width: 560px;
      margin-bottom: 26px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 24px;
    }

    /* Realistic Card Showcase in Hero */
    .hero-deck-stage {
      position: relative;
      height: 410px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .hero-card {
      position: absolute;
      width: 205px;
      aspect-ratio: 200 / 320;
      border-radius: 12px;
      box-shadow: 0 22px 45px rgba(0, 0, 0, 0.72);
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), z-index 0s;
      cursor: pointer;
      overflow: hidden;
      border: 1.5px solid rgba(213, 174, 68, 0.6);
    }

    .hero-card:nth-child(1) { transform: rotate(-16deg) translateX(-115px) translateY(20px); z-index: 1; }
    .hero-card:nth-child(2) { transform: rotate(-5deg) translateX(-35px) translateY(2px); z-index: 2; }
    .hero-card:nth-child(3) { transform: rotate(6deg) translateX(45px) translateY(-6px); z-index: 3; }
    .hero-card:nth-child(4) { transform: rotate(17deg) translateX(125px) translateY(18px); z-index: 2; }

    .hero-card:hover {
      z-index: 10 !important;
      transform: translateY(-22px) scale(1.06) rotate(0deg) !important;
    }

    /* Section Head */
    section { padding: 78px 0; }

    .section-head {
      text-align: center;
      max-width: 740px;
      margin: 0 auto 46px;
    }

    .section-head h2 {
      font-size: clamp(2.1rem, 3.8vw, 3rem);
      color: #fff8e7;
      margin-bottom: 12px;
      line-height: 1.15;
    }

    .section-head p { color: var(--muted); font-size: 0.97rem; }

    /* 4 Deck Styles Matching the 4 Photos */
    .styles-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
    }

    .style-box {
      background: var(--bg-card);
      border: 1px solid var(--gold-border);
      border-radius: var(--radius);
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      transition: transform 0.3s, border-color 0.3s;
    }

    .style-box:hover { transform: translateY(-5px); border-color: var(--gold); }

    .style-samples {
      display: flex;
      justify-content: center;
      gap: 10px;
      padding: 14px 10px;
      border-radius: 12px;
      background: rgba(0, 0, 0, 0.28);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .sample-mini {
      width: 82px;
      aspect-ratio: 200 / 320;
      border-radius: 7px;
      overflow: hidden;
      box-shadow: 0 8px 18px rgba(0, 0, 0, 0.55);
      cursor: pointer;
      transition: transform 0.25s;
    }

    .sample-mini:hover { transform: scale(1.06); }

    .style-box h3 { font-size: 1.4rem; color: #fff6e0; }
    .style-box p { font-size: 0.87rem; color: var(--muted); flex: 1; }

    /* Real Photo Slicer Uploader */
    .uploader-banner {
      margin-top: 26px;
      background: linear-gradient(135deg, rgba(213, 174, 68, 0.09), rgba(27, 23, 40, 0.9));
      border: 1px dashed var(--gold-border);
      border-radius: 16px;
      padding: 22px 26px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
    }

    .upload-btns {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .upload-label {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 9px 16px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid var(--gold-border);
      color: var(--gold-light);
      font-size: 0.83rem;
      cursor: pointer;
      transition: all 0.2s;
    }

    .upload-label:hover { background: rgba(213, 174, 68, 0.18); border-color: var(--gold); }
    .upload-label input { display: none; }

    /* Reading Studio */
    .studio-panel {
      background: linear-gradient(180deg, rgba(27, 23, 40, 0.96), rgba(14, 12, 22, 0.98));
      border: 1px solid var(--gold-border);
      border-radius: 22px;
      padding: 34px 28px;
      box-shadow: var(--shadow);
    }

    .studio-top {
      display: grid;
      grid-template-columns: 1.4fr 1fr auto auto;
      gap: 12px;
      margin-bottom: 18px;
    }

    .pill-input, .pill-select {
      width: 100%;
      padding: 11px 16px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--gold-border);
      color: var(--text);
      font-size: 0.9rem;
      outline: none;
    }

    .pill-select option { background: #181424; color: var(--text); }

    .studio-options {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding-bottom: 18px;
      margin-bottom: 20px;
      border-bottom: 1px solid rgba(213, 174, 68, 0.14);
    }

    .theme-switch {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .theme-btn {
      padding: 6px 13px;
      border-radius: 999px;
      background: transparent;
      border: 1px solid var(--gold-border);
      color: var(--muted);
      font-size: 0.8rem;
      cursor: pointer;
      transition: all 0.2s;
    }

    .theme-btn.active, .theme-btn:hover {
      background: var(--gold);
      color: #161108;
      border-color: var(--gold);
      font-weight: 600;
    }

    .deck-tray {
      display: flex;
      justify-content: center;
      align-items: flex-end;
      padding: 14px 8px 24px;
      overflow-x: auto;
      min-height: 126px;
    }

    .deck-back {
      width: 54px;
      height: 90px;
      margin-left: -18px;
      border-radius: 8px;
      border: 1.5px solid var(--gold);
      background: radial-gradient(circle at center, #2d2345 0%, #141020 100%);
      cursor: pointer;
      flex-shrink: 0;
      display: grid;
      place-items: center;
      color: var(--gold);
      transition: transform 0.22s, opacity 0.22s, box-shadow 0.22s;
    }

    .deck-back:first-child { margin-left: 0; }
    .deck-back:hover:not(.picked) {
      transform: translateY(-14px) scale(1.06);
      z-index: 15;
      box-shadow: 0 12px 24px rgba(213, 174, 68, 0.32);
    }
    .deck-back.picked { opacity: 0.16; pointer-events: none; transform: translateY(8px) scale(0.9); }

    .spread-grid {
      display: grid;
      gap: 20px;
      margin-top: 8px;
    }
    .spread-grid.cols-1 { grid-template-columns: minmax(220px, 270px); justify-content: center; }
    .spread-grid.cols-3 { grid-template-columns: repeat(3, 1fr); }
    .spread-grid.cols-5 { grid-template-columns: repeat(5, 1fr); }

    .slot-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .slot-heading {
      font-size: 0.78rem;
      letter-spacing: 0.11em;
      text-transform: uppercase;
      color: var(--gold-light);
      margin-bottom: 10px;
      font-weight: 600;
    }

    .flip-card {
      width: 100%;
      max-width: 196px;
      aspect-ratio: 200 / 320;
      perspective: 1100px;
    }

    .flip-inner {
      position: relative;
      width: 100%;
      height: 100%;
      transition: transform 0.75s cubic-bezier(0.22, 1, 0.36, 1);
      transform-style: preserve-3d;
    }

    .flip-card.flipped .flip-inner { transform: rotateY(180deg); }

    .flip-front, .flip-back {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      border-radius: 12px;
      overflow: hidden;
      border: 1.5px solid var(--gold);
    }

    .flip-front {
      background: radial-gradient(circle, #2a2242, #120f1c);
      padding: 10px;
      display: flex;
    }

    .flip-front-box {
      width: 100%;
      height: 100%;
      border: 1px dashed rgba(213, 174, 68, 0.45);
      border-radius: 7px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: var(--muted);
      font-size: 0.82rem;
    }

    .flip-back { transform: rotateY(180deg); background: #ebd9b8; }
    .flip-back.reversed img, .flip-back.reversed svg { transform: rotate(180deg); }

    .slot-meaning {
      margin-top: 12px;
      width: 100%;
      background: rgba(255, 255, 255, 0.035);
      border: 1px solid rgba(213, 174, 68, 0.16);
      border-radius: 12px;
      padding: 13px;
      font-size: 0.84rem;
      color: var(--muted);
      min-height: 132px;
    }

    .slot-meaning h4 { font-size: 1.18rem; color: var(--gold-light); margin-bottom: 4px; }

    .ori-pill {
      display: inline-block;
      font-size: 0.7rem;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(213, 174, 68, 0.16);
      color: var(--gold-light);
      margin-bottom: 5px;
    }

    .ori-pill.rev { background: rgba(197, 98, 68, 0.25); color: #f6b39d; }

    .synthesis-box {
      display: none;
      margin-top: 24px;
      padding: 22px;
      border-radius: 14px;
      background: rgba(213, 174, 68, 0.07);
      border: 1px solid var(--gold-border);
    }

    .synthesis-box.open { display: block; }

    .journal-bar {
      margin-top: 14px;
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 12px;
    }

    .journal-input {
      padding: 10px 14px;
      border-radius: 12px;
      border: 1px solid var(--gold-border);
      background: rgba(11, 9, 17, 0.7);
      color: var(--text);
      font-size: 0.9rem;
      min-height: 68px;
      resize: vertical;
    }

    .history-list {
      margin-top: 14px;
      display: grid;
      gap: 10px;
    }

    .history-item {
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(213, 174, 68, 0.16);
      border-radius: 12px;
      padding: 11px 15px;
      font-size: 0.84rem;
    }

    /* Card Library */
    .lib-toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
      margin-bottom: 28px;
    }

    .filter-group { display: flex; flex-wrap: wrap; gap: 8px; }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(175px, 1fr));
      gap: 18px;
    }

    .card-tile {
      background: var(--bg-card);
      border: 1px solid var(--gold-border);
      border-radius: 13px;
      padding: 9px;
      cursor: pointer;
      transition: transform 0.25s, border-color 0.25s, box-shadow 0.25s;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .card-tile:hover {
      transform: translateY(-6px);
      border-color: var(--gold);
      box-shadow: 0 15px 34px rgba(0, 0, 0, 0.52);
    }

    .card-canvas-wrap {
      width: 100%;
      aspect-ratio: 200 / 320;
      border-radius: 8px;
      overflow: hidden;
      background: #e9d7b5;
    }

    .card-canvas-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .card-tile-info span { display: block; font-size: 0.72rem; color: var(--gold); }
    .card-tile-info h3 { font-size: 1.12rem; color: #fff6e2; line-height: 1.2; }

    /* Workshop & Ethics */
    .workshop-grid {
      display: grid;
      grid-template-columns: 1.05fr 0.95fr;
      gap: 28px;
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--gold-border);
      border-radius: 18px;
      padding: 28px;
    }

    .faq-item {
      border-bottom: 1px solid rgba(213, 174, 68, 0.18);
      padding: 13px 0;
    }
    .faq-item:last-child { border-bottom: none; }

    .faq-q {
      width: 100%;
      background: none;
      border: none;
      color: #fff6e0;
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.25rem;
      font-weight: 700;
      display: flex;
      justify-content: space-between;
      text-align: left;
      cursor: pointer;
    }

    .faq-a {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.35s, margin-top 0.35s;
      color: var(--muted);
      font-size: 0.89rem;
    }
    .faq-item.open .faq-a { max-height: 220px; margin-top: 8px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(6, 5, 10, 0.86);
      backdrop-filter: blur(10px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 999;
      padding: 20px;
    }
    .modal-backdrop.open { display: flex; }

    .modal-card {
      background: #1a1627;
      border: 1px solid var(--gold);
      border-radius: 20px;
      max-width: 820px;
      width: 100%;
      padding: 28px;
      display: grid;
      grid-template-columns: 255px 1fr;
      gap: 28px;
      position: relative;
      max-height: 90vh;
      overflow-y: auto;
      box-shadow: var(--shadow);
    }

    .modal-close {
      position: absolute;
      top: 12px;
      right: 16px;
      background: none;
      border: none;
      color: var(--muted);
      font-size: 1.7rem;
      cursor: pointer;
    }

    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: #201c31;
      border: 1px solid var(--gold);
      color: var(--gold-light);
      padding: 12px 18px;
      border-radius: 12px;
      z-index: 1200;
      opacity: 0;
      transform: translateY(12px);
      transition: all 0.25s;
      pointer-events: none;
      font-size: 0.87rem;
    }
    .toast.show { opacity: 1; transform: translateY(0); }

    footer {
      border-top: 1px solid var(--gold-border);
      padding: 36px 0;
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
    }

    @media (max-width: 1024px) {
      .styles-grid { grid-template-columns: repeat(2, 1fr); }
      .studio-top { grid-template-columns: 1fr 1fr; }
      .spread-grid.cols-5 { grid-template-columns: repeat(2, 1fr); }
    }

    @media (max-width: 860px) {
      .nav-links { display: none; }
      .hero-grid, .workshop-grid, .spread-grid.cols-3, .modal-card, .styles-grid, .studio-top, .journal-bar {
        grid-template-columns: 1fr;
      }
      .hero-deck-stage { height: 360px; }
      .hero-card { width: 155px; }
      .modal-card .card-canvas-wrap { max-width: 220px; margin: 0 auto; }
    }
  </style>
</head>
<body>

  <!-- Shared SVG Filters (Parchment Paper Grain & Woodcut Cross-Hatching) -->
  <svg width="0" height="0" style="position:absolute;">
    <defs>
      <filter id="agedPaper" x="0%" y="0%" width="100%" height="100%">
        <feTurbulence type="fractalNoise" baseFrequency="0.045" numOctaves="5" seed="8" result="noise"/>
        <feDiffuseLighting in="noise" lighting-color="#f7ebd2" surfaceScale="1.35" result="light">
          <feDistantLight azimuth="45" elevation="62"/>
        </feDiffuseLighting>
        <feBlend in="SourceGraphic" in2="light" mode="multiply"/>
      </filter>
      <pattern id="woodcutHatch" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(35)">
        <line x1="0" y1="0" x2="0" y2="6" stroke="#241a12" stroke-width="0.9" opacity="0.22"/>
      </pattern>
    </defs>
  </svg>

  <header>
    <div class="container nav-wrap">
      <a href="#" class="brand">
        <span class="brand-orb">☉</span> Tàng Kinh Các Tarot
      </a>
      <ul class="nav-links">
        <li><a href="#bo-bai">4 Bộ Bài Gốc</a></li>
        <li><a href="#trai-bai">Trải Bài Trực Giác</a></li>
        <li><a href="#thu-vien">Thư Viện 34 Lá</a></li>
        <li><a href="#workshop">Workshop &amp; FAQ</a></li>
      </ul>
      <a href="#trai-bai" class="btn btn-gold btn-sm">Rút Bài Ngay</a>
    </div>
  </header>

  <main>
    <!-- HERO -->
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <span class="eyebrow">✦ Nghệ Thuật Tarot Truyền Thống &amp; Thiền Định</span>
          <h1>Khám Phá <em>Tarot</em> Đúng Chất Cổ Điển &amp; Tâm Linh</h1>
          <p class="hero-desc">
            Tái hiện trọn vẹn 4 phong cách từ bộ bài bạn gửi: <strong>Ẩn Chính Giấy Da Vintage</strong> (0–VIII), <strong>Rider-Waite Cổ Điển Rực Rỡ</strong> (The Magician → The Sun), <strong>Ấn Bản Cổ Thời Gian</strong> (Wheel of Fortune, The World...) và <strong>Bộ Tiền Thiền Định Á Đông</strong> (Ace → King of Pentacles).
          </p>
          <div class="hero-actions">
            <a href="#trai-bai" class="btn btn-gold">✦ Trải Bài 3 Lá Ngay</a>
            <button class="btn btn-outline" id="dailyBtn">☀ Rút 1 Lá Hôm Nay</button>
          </div>
        </div>

        <div class="hero-deck-stage">
          <div class="hero-card" id="hero-c1" onclick="openModal('fool')"></div>
          <div class="hero-card" id="hero-c2" onclick="openModal('high-priestess')"></div>
          <div class="hero-card" id="hero-c3" onclick="openModal('sun')"></div>
          <div class="hero-card" id="hero-c4" onclick="openModal('pent-king')"></div>
        </div>
      </div>
    </section>

    <!-- 4 STYLES SHOWCASE + REAL IMAGE SLICER -->
    <section id="bo-bai">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Tái Hiện Từ 4 Bức Ảnh Của Bạn</span>
          <h2>Bốn Sắc Thái Nghệ Thuật Trong Bộ Sưu Tập</h2>
          <p>Nhấn vào lá bài mẫu để xem chi tiết hoặc chọn áp dụng sắc thái bộ bài cho toàn bộ trang web.</p>
        </div>

        <div class="styles-grid">
          <article class="style-box">
            <div class="style-samples">
              <div class="sample-mini" id="samp-vin-1" onclick="openModal('fool')"></div>
              <div class="sample-mini" id="samp-vin-2" onclick="openModal('lovers')"></div>
            </div>
            <h3>Giấy Da Vintage (Ảnh 3)</h3>
            <p>Nét khắc gỗ đen trên nền giấy da ngả vàng, sắc cam đất &amp; xanh cổ vịt: 0 The Fool → VIII Strength.</p>
            <button class="btn btn-outline btn-sm" onclick="applyDeckStyle('vintage')">Chọn Tông Vintage</button>
          </article>

          <article class="style-box">
            <div class="style-samples">
              <div class="sample-mini" id="samp-cls-1" onclick="openModal('magician')"></div>
              <div class="sample-mini" id="samp-cls-2" onclick="openModal('star')"></div>
            </div>
            <h3>RWS Sắc Màu (Ảnh 4)</h3>
            <p>Màu vàng nắng, đỏ thẫm và xanh thiên thanh nguyên bản từ The Magician, The Tower đến The Star, Moon, Sun.</p>
            <button class="btn btn-outline btn-sm" onclick="applyDeckStyle('classic')">Chọn Tông Cổ Điển</button>
          </article>

          <article class="style-box">
            <div class="style-samples">
              <div class="sample-mini" id="samp-ant-1" onclick="openModal('wheel')"></div>
              <div class="sample-mini" id="samp-ant-2" onclick="openModal('world')"></div>
            </div>
            <h3>Cổ Điển Sepia (Ảnh 2)</h3>
            <p>Hiệu ứng sờn cạnh cổ xưa với Wheel of Fortune, The Devil, Justice, Temperance và The World ở trung tâm.</p>
            <button class="btn btn-outline btn-sm" onclick="applyDeckStyle('antique')">Chọn Tông Sepia Cổ</button>
          </article>

          <article class="style-box">
            <div class="style-samples">
              <div class="sample-mini" id="samp-zen-1" onclick="openModal('pent-ace')"></div>
              <div class="sample-mini" id="samp-zen-2" onclick="openModal('pent-queen')"></div>
            </div>
            <h3>Tiền Thiền Định (Ảnh 1)</h3>
            <p>Trọn bộ 14 lá Ace → King of Pentacles với hình tượng hành giả, đài sen và bánh xe pháp luân an lạc.</p>
            <button class="btn btn-outline btn-sm" onclick="applyDeckStyle('zen')">Chọn Tông Thiền Định</button>
          </article>
        </div>

        <!-- Optional Real Image Grid Loader -->
        <div class="uploader-banner">
          <div style="max-width:640px;">
            <strong style="color:var(--gold-light);font-size:1rem;">✦ Tùy Chọn: Hiển Thị Ảnh Thật Từ 4 Bức Ảnh Của Bạn</strong>
            <p style="font-size:0.84rem;color:var(--muted);margin-top:3px;">
              Nếu bạn lưu 2 ảnh lưới (Ảnh 1: 14 lá Tiền &amp; Ảnh 4: 15 lá Ẩn Chính) trong máy, hãy chọn tải lên — website sẽ tự động cắt từng lá bài thật để dùng khi rút bài!
            </p>
          </div>
          <div class="upload-btns">
            <label class="upload-label">
              📷 Nạp Ảnh 4 (Lưới 5×3 Ẩn Chính)
              <input type="file" accept="image/*" id="uploadMajorGrid" />
            </label>
            <label class="upload-label">
              🪷 Nạp Ảnh 1 (Lưới 14 Lá Tiền)
              <input type="file" accept="image/*" id="uploadPentGrid" />
            </label>
          </div>
        </div>
      </div>
    </section>

    <!-- INTERACTIVE READING STUDIO -->
    <section id="trai-bai">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Thực Hành Đọc Bài Trực Giác</span>
          <h2>Phòng Trải Bài &amp; Nhật Ký Chiêm Nghiệm</h2>
          <p>Không cần nhớ thuộc lòng — hãy quan sát từng chi tiết trên lá bài và kết nối thành câu chuyện cho câu hỏi của bạn.</p>
        </div>

        <div class="studio-panel">
          <div class="studio-top">
            <input type="text" id="questionInput" class="pill-input" placeholder="Nhập câu hỏi bạn muốn soi chiếu (tùy chọn)..." />
            <select id="spreadSelect" class="pill-select" aria-label="Kiểu trải bài">
              <option value="1">1 Lá · Thông Điệp Hôm Nay</option>
              <option value="3-time" selected>3 Lá · Quá Khứ – Hiện Tại – Tương Lai</option>
              <option value="3-mind">3 Lá · Tình Huống – Thử Thách – Lời Khuyên</option>
              <option value="5-cross">5 Lá · Ngã Tư Sáng Suốt</option>
            </select>
            <button class="btn btn-gold" id="shuffleBtn">↻ Xào Bài</button>
            <button class="btn btn-outline" id="quickDrawBtn">✦ Rút Nhanh</button>
          </div>

          <div class="studio-options">
            <label style="display:inline-flex;align-items:center;gap:8px;font-size:0.86rem;color:var(--muted);cursor:pointer;">
              <input type="checkbox" id="allowRev" checked style="accent-color:var(--gold);width:16px;height:16px;" />
              Cho phép Lá Ngược (Reversed)
            </label>

            <div class="theme-switch">
              <span style="font-size:0.8rem;color:var(--muted);">Sắc thái lá bài:</span>
              <button class="theme-btn active" data-style="auto">Theo Từng Bộ</button>
              <button class="theme-btn" data-style="vintage">Giấy Da Vintage</button>
              <button class="theme-btn" data-style="classic">RWS Sắc Màu</button>
              <button class="theme-btn" data-style="antique">Cổ Sepia</button>
              <button class="theme-btn" data-style="zen">Thiền Định</button>
            </div>
          </div>

          <div class="deck-tray" id="deckTray"></div>
          <div class="spread-grid cols-3" id="spreadGrid"></div>

          <div class="synthesis-box" id="synthesisBox">
            <h3 style="font-size:1.55rem;color:var(--gold-light);margin-bottom:6px;">✦ Câu Chuyện Kết Nối Các Lá Bài</h3>
            <p id="synthesisText" style="color:var(--muted);font-size:0.93rem;"></p>
            <div class="journal-bar">
              <textarea id="journalNote" class="journal-input" placeholder="Ghi lại điều đầu tiên đập vào mắt bạn khi nhìn các lá bài này..."></textarea>
              <button class="btn btn-gold" id="saveJournalBtn">Lưu Nhật Ký</button>
            </div>
          </div>

          <div id="historySection" style="display:none;margin-top:22px;">
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <h4 style="font-size:1.25rem;color:var(--gold-light);">Nhật Ký Rút Bài Của Bạn</h4>
              <button class="btn btn-outline btn-sm" id="clearHistoryBtn">Xóa Lịch Sử</button>
            </div>
            <div class="history-list" id="historyList"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- LIBRARY -->
    <section id="thu-vien">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Toàn Bộ Các Lá Trong Hình Ảnh</span>
          <h2>Thư Viện 34 Lá Bài Tiêu Biểu</h2>
          <p>Gồm đủ 20 lá Ẩn Chính từ Ảnh 2, 3, 4 và trọn vẹn 14 lá Bộ Tiền Thiền Định từ Ảnh 1.</p>
        </div>

        <div class="lib-toolbar">
          <div class="filter-group">
            <button class="theme-btn active" data-filter="all">Tất Cả (34)</button>
            <button class="theme-btn" data-filter="major">Bộ Ẩn Chính (20)</button>
            <button class="theme-btn" data-filter="pentacles">Bộ Tiền Thiền Định (14)</button>
          </div>
          <input type="search" id="searchInput" class="pill-input" style="max-width:290px;" placeholder="Tìm kiếm lá bài (vd: Fool, Moon, Tiền)..." />
        </div>

        <div class="cards-grid" id="libraryGrid"></div>
      </div>
    </section>

    <!-- WORKSHOP & FAQ -->
    <section id="workshop">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Học Tarot Thực Hành</span>
          <h2>Workshop Nhập Môn &amp; Giải Đáp</h2>
          <p>Khám phá Tarot trong không gian ấm cúng — tập trung vào đọc hình ảnh, trực giác và đạo đức thực hành.</p>
        </div>

        <div class="workshop-grid">
          <div class="panel">
            <span class="eyebrow">Nội Dung Buổi Học 3 Giờ</span>
            <h3 style="font-size:2rem;color:#fff8e7;margin-bottom:10px;">Đọc Tarot Qua Hình Ảnh &amp; Trực Giác</h3>
            <p style="color:var(--muted);font-size:0.92rem;margin-bottom:16px;">
              Dành cho người mới hoàn toàn muốn sử dụng Tarot như công cụ tự phản chiếu, sáng tạo và tìm sự rõ ràng trong cuộc sống mà không bị áp lực học thuộc lòng.
            </p>
            <ul style="list-style:none;display:grid;gap:10px;color:var(--muted);font-size:0.9rem;margin-bottom:22px;">
              <li>✦ Lịch sử Tarot &amp; cấu trúc Bộ Ẩn Chính (22 lá) – Bộ Ẩn Phụ (56 lá).</li>
              <li>✦ Giải mã biểu tượng, màu sắc, hướng nhìn nhân vật không cần học vẹt.</li>
              <li>✦ Thực hành trải bài 3 lá cho bản thân và bạn đồng hành.</li>
              <li>✦ Đạo đức và trách nhiệm khi thực hành Tarot.</li>
            </ul>
            <form id="workshopForm" style="display:grid;gap:10px;">
              <input type="text" class="pill-input" placeholder="Họ và tên của bạn *" required />
              <input type="email" class="pill-input" placeholder="Email liên hệ *" required />
              <button type="submit" class="btn btn-gold">Đăng Ký Giữ Chỗ Workshop</button>
            </form>
          </div>

          <div class="panel">
            <span class="eyebrow">Câu Hỏi Thường Gặp</span>
            <h3 style="font-size:2rem;color:#fff8e7;margin-bottom:10px;">Giải Đáp Cho Người Mới</h3>

            <div class="faq-item open">
              <button class="faq-q">Tarot có liên quan đến tôn giáo không? <span>+</span></button>
              <div class="faq-a">Không. Tarot không gắn với bất kỳ tôn giáo hay đức tin nào. Đây là một hệ thống biểu tượng được dùng để chiêm nghiệm, sáng tạo và lắng nghe trực giác.</div>
            </div>
            <div class="faq-item">
              <button class="faq-q">Có thể dựa vào Tarot cho quyết định quan trọng? <span>+</span></button>
              <div class="faq-a">Tarot giúp bạn nhìn thấy góc khuất cảm xúc và đa chiều vấn đề, nhưng không bao giờ thay thế tư duy thực tế, lời khuyên chuyên môn hay trách nhiệm cá nhân.</div>
            </div>
            <div class="faq-item">
              <button class="faq-q">Tôi có cần tự mua bộ bài trước khi học? <span>+</span></button>
              <div class="faq-a">Không bắt buộc. Bạn có thể thực hành ngay trên trang web này hoặc mượn bài tại buổi học để tìm ra phong cách phù hợp nhất với mình.</div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p style="font-family:'Cinzel',serif;color:var(--gold-light);font-size:1.1rem;">✦ TÀNG KINH CÁC TAROT ✦</p>
      <p style="margin-top:6px;">Dùng cho sự tự thấu hiểu, sáng tạo và chiêm nghiệm biểu tượng.</p>
    </div>
  </footer>

  <!-- MODAL -->
  <div class="modal-backdrop" id="cardModal">
    <div class="modal-card">
      <button class="modal-close" id="modalClose">&times;</button>
      <div class="card-canvas-wrap" id="modalArt"></div>
      <div>
        <h3 id="modalTitle" style="font-size:2rem;color:var(--gold-light);line-height:1.15;"></h3>
        <p id="modalSub" style="color:var(--rust);font-size:0.86rem;margin:4px 0 14px;"></p>
        <p style="font-size:0.92rem;color:var(--muted);margin-bottom:10px;"><strong style="color:var(--text);">Biểu tượng nổi bật:</strong> <span id="modalSym"></span></p>
        <p style="font-size:0.92rem;color:var(--muted);margin-bottom:10px;"><strong style="color:var(--text);">Ý nghĩa xuôi:</strong> <span id="modalUp"></span></p>
        <p style="font-size:0.92rem;color:var(--muted);margin-bottom:10px;"><strong style="color:var(--text);">Ý nghĩa ngược:</strong> <span id="modalRev"></span></p>
        <p style="font-size:0.92rem;color:var(--gold-light);font-style:italic;" id="modalPrompt"></p>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    // ---------- 1. CARD DATABASE MATCHING THE 4 IMAGES ----------
    const CARDS = [
      // 8 Vintage Major Arcana (Image 3) + 12 Classic/Antique Major Arcana (Images 2 & 4)
      { id:'fool', num:'0', name:'The Fool', vi:'Kẻ Khờ', suit:'major', defStyle:'vintage', el:'Khí', grid4:null,
        sym:'Chàng trai trẻ bên vách đá, tay cầm hoa hồng trắng, túi hành lý trên vai, chó trắng nhỏ dưới chân, mặt trời góc phải.',
        up:'Khởi đầu thuần khiết, niềm tin dấn bước vào hành trình mới mẻ và tự do.', rev:'Hấp tấp thiếu quan sát hoặc chần chừ vì sợ hãi.',
        prompt:'Nếu gạt bỏ nỗi sợ sang một bên, bước chân đầu tiên bạn muốn đi là gì?' },
      { id:'magician', num:'I', name:'The Magician', vi:'Nhà Ảo Thuật', suit:'major', defStyle:'classic', el:'Khí', grid4:[0,0],
        sym:'Giấu vô cực ∞ trên đầu, tay phải cầm gậy chỉ trời, tay trái chỉ đất, trên bàn có đủ Cốc – Kiếm – Tiền – Gậy và hoa hồng.',
        up:'Đủ đầy nguồn lực và ý chí để biến ý tưởng thành hiện thực rõ ràng.', rev:'Phân tán năng lượng, nghi ngờ bản thân hoặc thiếu chân thật.',
        prompt:'Bạn đang có sẵn công cụ và tài năng nào chưa được sử dụng hết?' },
      { id:'high-priestess', num:'II', name:'The High Priestess', vi:'Nữ Tư Tế', suit:'major', defStyle:'vintage', el:'Nước', grid4:[0,1],
        sym:'Ngồi giữa hai cột đen B và trắng J, đội vương miện trăng tròn, tấm màn quả lựu phía sau, trăng khuyết dưới chân.',
        up:'Trực giác sâu sắc, trí tuệ tĩnh lặng, hãy lắng nghe tiếng nói bên trong.', rev:'Phớt lờ linh cảm hoặc kìm nén cảm xúc thật.',
        prompt:'Điều gì bạn cảm nhận rất rõ trong im lặng nhưng lý trí vẫn còn do dự?' },
      { id:'empress', num:'III', name:'The Empress', vi:'Nữ Hoàng', suit:'major', defStyle:'classic', el:'Đất', grid4:[0,2],
        sym:'Vương miện 12 ngôi sao, váy hoa trù phú, khiên trái tim sao Kim ♀, cánh đồng lúa mì vàng và rừng cây xanh.',
        up:'Sự đủ đầy, sáng tạo nảy nở, nuôi dưỡng bản thân và vẻ đẹp ấm áp.', rev:'Cạn kiệt vì chăm lo người khác quá mức, thiếu kết nối với cơ thể.',
        prompt:'Điều gì giúp tâm hồn bạn cảm thấy được nuôi dưỡng và bình yên nhất?' },
      { id:'emperor', num:'IV', name:'The Emperor', vi:'Hoàng Đế', suit:'major', defStyle:'classic', el:'Lửa', grid4:[0,3],
        sym:'Ngai đá chạm đầu cừu, chòm râu bạc uy nghiêm, tay cầm quyền trượng Ankh và quả cầu vàng, nền núi đỏ rực.',
        up:'Kỷ luật, cấu trúc vững chắc, sự bảo vệ và năng lực lãnh đạo điềm tĩnh.', rev:'Cứng nhắc, kiểm soát quá đà hoặc thiếu lập trường.',
        prompt:'Nguyên tắc hoặc ranh giới nào giúp bạn giữ vững sự ổn định lúc này?' },
      { id:'hierophant', num:'V', name:'The Hierophant', vi:'Giáo Hoàng', suit:'major', defStyle:'vintage', el:'Đất', grid4:[0,4],
        sym:'Mũ ba tầng, áo choàng đỏ, hai chiếc chìa khóa bắt chéo dưới chân và hai tu sĩ quỳ trước hai cột đền.',
        up:'Tri thức truyền thống, học hỏi từ người dẫn dắt và giá trị đạo đức bền vững.', rev:'Phá vỡ khuôn mẫu cũ để tự trải nghiệm chân lý riêng.',
        prompt:'Giá trị truyền thống hay bài học nào vẫn còn nguyên ý nghĩa với bạn hôm nay?' },
      { id:'lovers', num:'VI', name:'The Lovers', vi:'Tình Nhân', suit:'major', defStyle:'vintage', el:'Khí', grid4:null,
        sym:'Thiên thần Raphael giang cánh trên mây vàng, đôi nam nữ đứng dưới cây tri thức và cây lửa, ngọn núi đỏ ở giữa.',
        up:'Sự hòa hợp tâm hồn, lựa chọn chân thành xuất phát từ trái tim và giá trị sống.', rev:'Mâu thuẫn nội tâm, chần chừ trước một quyết định gắn bó.',
        prompt:'Lựa chọn nào phản ánh đúng trái tim và giá trị cốt lõi của bạn?' },
      { id:'strength', num:'VIII', name:'Strength', vi:'Sức Mạnh', suit:'major', defStyle:'vintage', el:'Lửa', grid4:[1,0],
        sym:'Thiếu nữ áo trắng dịu dàng đội vòng hoa và dấu vô cực, nhẹ nhàng khép hàm sư tử đỏ trên thảm cỏ xanh.',
        up:'Sức mạnh đích thực đến từ sự mềm mại, lòng trắc ẩn và làm chủ bản năng.', rev:'Mất kiên nhẫn, tự ti hoặc để cơn giận chi phối.',
        prompt:'Sự dịu dàng và kiên nhẫn có thể hóa giải căng thẳng nào của bạn?' },
      { id:'hermit', num:'IX', name:'The Hermit', vi:'Ẩn Sĩ', suit:'major', defStyle:'classic', el:'Đất', grid4:[1,1],
        sym:'Lão ẩn sĩ mặc áo choàng xám đứng trên đỉnh núi tuyết, tay chống gậy, tay nâng đèn lồng có ngôi sao 6 cánh.',
        up:'Thời gian tĩnh tâm, tự soi chiếu nội tâm và tìm thấy ánh sáng trí tuệ.', rev:'Thu mình cô độc quá mức hoặc né tránh lời khuyên tốt.',
        prompt:'Nếu dành 15 phút hoàn toàn tĩnh lặng hôm nay, bạn muốn hỏi bản thân điều gì?' },
      { id:'wheel', num:'X', name:'Wheel of Fortune', vi:'Bánh Xe Số Phận', suit:'major', defStyle:'antique', el:'Lửa', grid4:[1,2],
        sym:'Bánh xe lớn khắc chữ TARO ở trung tâm, 4 sinh vật có cánh ở bốn góc đọc sách giữa tầng mây.',
        up:'Vận mệnh xoay chuyển, bước ngoặt bất ngờ và cơ hội từ dòng chảy mới.', rev:'Cảm giác trì trệ hoặc cố kiểm soát điều ngoài tầm tay.',
        prompt:'Sự thay đổi nào đang mở ra chương mới trong cuộc sống của bạn?' },
      { id:'justice', num:'XI', name:'Justice', vi:'Công Lý', suit:'major', defStyle:'antique', el:'Khí', grid4:[1,3],
        sym:'Ngồi trên ngai trước bức màn đỏ, tay phải giơ thẳng thanh kiếm, tay trái giữ cán cân thăng bằng.',
        up:'Công bằng, minh bạch, nhân quả rõ ràng và quyết định sáng suốt.', rev:'Thiên vị hoặc né tránh đối diện sự thật.',
        prompt:'Đâu là giải pháp công bằng và trung thực nhất trong tình huống hiện tại?' },
      { id:'hanged-man', num:'XII', name:'The Hanged Man', vi:'Người Treo Ngược', suit:'major', defStyle:'classic', el:'Nước', grid4:[1,4],
        sym:'Chàng trai treo ngược một chân trên cây chữ T mọc lá xanh, đầu tỏa vầng hào quang vàng rực.',
        up:'Tạm dừng để nhìn thế giới theo góc độ mới, buông bỏ kiểm soát và giác ngộ.', rev:'Trì hoãn vô ích hoặc bám víu vào lối nghĩ cũ.',
        prompt:'Nếu lật ngược vấn đề lại, bạn nhìn thấy cơ hội gì ẩn bên trong?' },
      { id:'temperance', num:'XIV', name:'Temperance', vi:'Chừng Mực', suit:'major', defStyle:'antique', el:'Lửa', grid4:null,
        sym:'Thiên thần áo trắng rót dòng nước ánh sáng qua lại giữa hai chiếc cốc, một chân trên bờ, một chân dưới nước.',
        up:'Sự điều độ, kiên nhẫn hòa hợp hai thái cực và chữa lành êm dịu.', rev:'Mất cân bằng nhịp sống, vội vã thiếu kiên nhẫn.',
        prompt:'Bạn cần cân bằng lại hai yếu tố nào để tìm thấy sự thư thái?' },
      { id:'devil', num:'XV', name:'The Devil', vi:'Ác Quỷ', suit:'major', defStyle:'antique', el:'Đất', grid4:[2,0],
        sym:'Hình tượng có sừng trên bệ đá đen, hai người bị buộc sợi xích lỏng quanh cổ nhưng hoàn toàn có thể tự tháo.',
        up:'Nhận ra những thói quen ràng buộc, nỗi sợ hoặc sự phụ thuộc tâm lý.', rev:'Giải phóng bản thân khỏi xiềng xích vô hình.',
        prompt:'Điều gì đang trói buộc bạn dù thực chất bạn hoàn toàn có quyền tự do bước ra?' },
      { id:'tower', num:'XVI', name:'The Tower', vi:'Tòa Tháp', suit:'major', defStyle:'classic', el:'Lửa', grid4:[2,1],
        sym:'Tia sét vàng đánh trúng đỉnh tháp đá giữa đêm đen, hất văng chiếc vương miện và hai người rơi xuống.',
        up:'Bước ngoặt thức tỉnh đột ngột, phá bỏ ảo tưởng để xây dựng trên nền tảng thật.', rev:'Níu kéo cấu trúc đã mục nát khiến căng thẳng kéo dài.',
        prompt:'Niềm tin cũ kỹ nào đang cần được sụp đổ để bạn được tự do hơn?' },
      { id:'star', num:'XVII', name:'The Star', vi:'Ngôi Sao', suit:'major', defStyle:'classic', el:'Khí', grid4:[2,2],
        sym:'Ngôi sao vàng 8 cánh rực sáng cùng 7 ngôi sao nhỏ, người phụ nữ quỳ bên hồ rót nước xuống mặt nước và đất.',
        up:'Hy vọng thanh khiết, sự chữa lành sau giông bão và niềm tin vào tương lai.', rev:'Nản lòng tạm thời, quên nuôi dưỡng ước mơ.',
        prompt:'Nguồn hy vọng nào vẫn âm thầm tỏa sáng dẫn đường cho bạn?' },
      { id:'moon', num:'XVIII', name:'The Moon', vi:'Mặt Trăng', suit:'major', defStyle:'classic', el:'Nước', grid4:[2,3],
        sym:'Mặt trăng vàng có khuôn mặt suy tư, hai tòa tháp xám, chó và sói tru dọc con đường quanh co, tôm hùm bò lên từ hồ.',
        up:'Tiềm thức, giấc mơ và màn sương chưa rõ — hãy bước chậm và lắng nghe linh cảm.', rev:'Nỗi sợ dần tan biến, sự thật bắt đầu hé lộ.',
        prompt:'Nỗi băn khoăn nào của bạn đến từ tưởng tượng nhiều hơn là thực tế?' },
      { id:'sun', num:'XIX', name:'The Sun', vi:'Mặt Trời', suit:'major', defStyle:'classic', el:'Lửa', grid4:[2,4],
        sym:'Mặt trời lớn rực rỡ tia sáng, em bé hồn nhiên cầm cờ đỏ cưỡi ngựa trắng trước bức tường hoa hướng dương.',
        up:'Niềm vui rạng ngời, thành công minh bạch, sinh lực và sự ấm áp lan tỏa.', rev:'Niềm vui bị che phủ bởi tâm lý cầu toàn.',
        prompt:'Khoảnh khắc nào khiến bạn cảm thấy hồn nhiên và tràn đầy sức sống nhất?' },
      { id:'judgement', num:'XX', name:'Judgement', vi:'Phán Xét', suit:'major', defStyle:'antique', el:'Lửa', grid4:null,
        sym:'Thiên thần thổi kèn đồng từ tầng mây, những con người thức tỉnh giang tay đón nhận luồng sinh khí mới.',
        up:'Tiếng gọi thức tỉnh, tha thứ cho quá khứ và tái sinh sang chương mới.', rev:'Tự trách khắt khe và ngần ngại thay đổi.',
        prompt:'Bạn đã sẵn sàng khép lại điều gì để bước sang một phiên bản mới?' },
      { id:'world', num:'XXI', name:'The World', vi:'Thế Giới', suit:'major', defStyle:'antique', el:'Đất', grid4:null,
        sym:'Vòng nguyệt quế xanh kết hoa đỏ bao quanh vũ công tự do cầm hai cây đũa, bốn góc có sư tử, bò, đại bàng, thiên thần.',
        up:'Hoàn thành viên mãn một chặng đường lớn, sự trọn vẹn và hòa hợp với thế giới.', rev:'Còn một bước cuối cần hoàn tất trước khi sang hành trình mới.',
        prompt:'Hành trình nào bạn xứng đáng tự hào vì đã đi đến đích trọn vẹn?' }
    ];

    // 14 Buddhist/Eastern Pentacles from Image 1 (Grid: Row 0 = 5 cards, Row 1 = 5 cards, Row 2 = 4 cards)
    const PENT_RANKS = [
      { key:'ace', num:'Ace', name:'Ace of Pentacles', vi:'Át Tiền', row:0, col:0, cols:5, up:'Cơ hội thịnh vượng mới về công việc, tài lộc và sức khỏe an lạc.', rev:'Cơ hội bị trì hoãn vì thiếu bước chuẩn bị thực tế.' },
      { key:'two', num:'II', name:'Two of Pentacles', vi:'Hai Tiền', row:0, col:1, cols:5, up:'Cân bằng nhịp nhàng giữa các trách nhiệm với tâm thế thiền định linh hoạt.', rev:'Quá tải khi ôm đồm nhiều việc cùng lúc.' },
      { key:'three', num:'III', name:'Three of Pentacles', vi:'Ba Tiền', row:0, col:2, cols:5, up:'Hợp tác thiện lành, cùng học hỏi và xây dựng nền móng vững chắc.', rev:'Thiếu đồng thuận trong làm việc nhóm.' },
      { key:'four', num:'IV', name:'Four of Pentacles', vi:'Bốn Tiền', row:0, col:3, cols:5, up:'Gìn giữ thành quả ổn định, nhưng tránh chấp trước hay giữ quá chặt.', rev:'Học cách buông bớt nỗi lo mất mát để dòng chảy lưu thông.' },
      { key:'five', num:'V', name:'Five of Pentacles', vi:'Năm Tiền', row:0, col:4, cols:5, up:'Thử thách tạm thời về vật chất hay tinh thần — ánh sáng nâng đỡ luôn ở gần.', rev:'Thoát khỏi cảm giác cô đơn, tìm lại điểm tựa ấm áp.' },
      { key:'six', num:'VI', name:'Six of Pentacles', vi:'Sáu Tiền', row:1, col:0, cols:5, up:'Sự hào phóng, chia sẻ nguồn lực hài hòa giữa cho đi và đón nhận.', rev:'Cho đi mong cầu đền đáp hoặc mất cân bằng trong quan hệ.' },
      { key:'seven', num:'VII', name:'Seven of Pentacles', vi:'Bảy Tiền', row:1, col:1, cols:5, up:'Kiên nhẫn chăm bón vườn cây công sức, quan sát mùa gặt đang tới gần.', rev:'Nóng vội muốn thấy kết quả ngay lập tức.' },
      { key:'eight', num:'VIII', name:'Eight of Pentacles', vi:'Tám Tiền', row:1, col:2, cols:5, up:'Chuyên tâm rèn giũa tay nghề trong chánh niệm từng bước nhỏ.', rev:'Làm việc máy móc thiếu cảm hứng sáng tạo.' },
      { key:'nine', num:'IX', name:'Nine of Pentacles', vi:'Chín Tiền', row:1, col:3, cols:5, up:'Tự chủ vững vàng, tận hưởng thành quả lao động trong sự an nhiên.', rev:'Quên tận hưởng niềm vui sau những nỗ lực dài lâu.' },
      { key:'ten', num:'X', name:'Ten of Pentacles', vi:'Mười Tiền', row:1, col:4, cols:5, up:'Thịnh vượng bền vững, di sản tinh thần và sự sum vầy sung túc.', rev:'Áp lực kỳ vọng truyền thống đè nặng.' },
      { key:'page', num:'Page', name:'Page of Pentacles', vi:'Tiểu Đồng Tiền', row:2, col:0, cols:4, up:'Tinh thần học hỏi chân thành, hạt giống dự án thực tế mới chớm.', rev:'Thiếu tập trung vào kế hoạch cụ thể.' },
      { key:'knight', num:'Knight', name:'Knight of Pentacles', vi:'Hiệp Sĩ Tiền', row:2, col:1, cols:4, up:'Kiên trì, đáng tin cậy, bước tiến chắc chắn hướng tới mục tiêu.', rev:'Trì trệ trong thói quen an toàn quá lâu.' },
      { key:'queen', num:'Queen', name:'Queen of Pentacles', vi:'Hoàng Hậu Tiền', row:2, col:2, cols:4, up:'Nuôi dưỡng đời sống ấm áp, trù phú trên đài sen thanh tịnh.', rev:'Quên chăm sóc bản thân vì lo toan quá nhiều.' },
      { key:'king', num:'King', name:'King of Pentacles', vi:'Vua Tiền', row:2, col:3, cols:4, up:'Bậc thầy ổn định, thành tựu vật chất song hành cùng tâm từ bi vững chãi.', rev:'Quá bảo thủ hoặc đặt nặng vật chất.' }
    ].map(p => ({
      ...p,
      id: `pent-${p.key}`,
      suit: 'pentacles',
      defStyle: 'zen',
      el: 'Đất',
      sym: 'Đồng xu pháp luân vàng, chư vị hành giả an tọa đài sen & vầng hào quang (Ảnh 1).',
      prompt: 'Bước đi thực tế và điềm tĩnh nào hôm nay sẽ nuôi dưỡng sự vững vàng của bạn?'
    }));

    const ALL_CARDS = [...CARDS, ...PENT_RANKS];

    // ---------- 2. REAL PHOTO GRID SLICER (OPTIONAL USER UPLOAD) ----------
    const slicedRealImages = {}; // card.id -> dataURL

    function sliceGridImage(file, type) {
      const reader = new FileReader();
      reader.onload = ev => {
        const img = new Image();
        img.onload = () => {
          const c = document.createElement('canvas');
          const ctx = c.getContext('2d');
          if (type === 'major') {
            // Image 4 is 5 cols x 3 rows
            const cw = img.width / 5;
            const ch = img.height / 3;
            c.width = cw; c.height = ch;
            CARDS.filter(x => x.grid4).forEach(card => {
              const [r, col] = card.grid4;
              ctx.clearRect(0, 0, cw, ch);
              ctx.drawImage(img, col * cw, r * ch, cw, ch, 0, 0, cw, ch);
              slicedRealImages[card.id] = c.toDataURL('image/jpeg', 0.9);
            });
            showToast('✦ Đã cắt & nạp thành công 15 lá Ẩn Chính từ Ảnh 4!');
          } else if (type === 'pent') {
            // Image 1: 3 rows (5, 5, 4 cards centered)
            const rowH = img.height / 3;
            const cardW5 = (img.width * 0.92) / 5;
            c.width = cardW5; c.height = rowH;
            PENT_RANKS.forEach(card => {
              const startX = card.cols === 5 ? img.width * 0.04 : img.width * 0.12;
              const stepW = card.cols === 5 ? (img.width * 0.92) / 5 : (img.width * 0.76) / 4;
              ctx.clearRect(0, 0, c.width, c.height);
              ctx.drawImage(img, startX + card.col * stepW, card.row * rowH, stepW, rowH, 0, 0, c.width, c.height);
              slicedRealImages[card.id] = c.toDataURL('image/jpeg', 0.9);
            });
            showToast('🪷 Đã cắt & nạp thành công 14 lá Bộ Tiền từ Ảnh 1!');
          }
          refreshAllCardViews();
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    document.getElementById('uploadMajorGrid').addEventListener('change', e => {
      if (e.target.files[0]) sliceGridImage(e.target.files[0], 'major');
    });
    document.getElementById('uploadPentGrid').addEventListener('change', e => {
      if (e.target.files[0]) sliceGridImage(e.target.files[0], 'pent');
    });

    // ---------- 3. RICH ILLUSTRATIVE SVG GENERATOR (WOODCUT / CLASSIC / ZEN) ----------
    let activeDeckStyle = 'auto';

    function getPalette(card) {
      const s = activeDeckStyle === 'auto' ? card.defStyle : activeDeckStyle;
      if (s === 'classic') return { paper:'#f6d754', sky:'#84c5bd', grass:'#77a855', robe:'#c73b30', blue:'#2e648c', gold:'#f3ca42', ink:'#191512', hatch:false, antique:false };
      if (s === 'antique') return { paper:'#d7bd92', sky:'#c5a779', grass:'#5d6e4c', robe:'#8e382b', blue:'#3d676b', gold:'#d9a944', ink:'#1e1610', hatch:true, antique:true };
      if (s === 'zen')     return { paper:'#8fbcd4', sky:'#a3cde0', grass:'#9ec07b', robe:'#c45a3c', blue:'#5c8a9e', gold:'#e7c24e', ink:'#21201d', hatch:false, antique:false };
      // vintage parchment (Image 3)
      return { paper:'#ebd7b6', sky:'#e5cca3', grass:'#7b8f66', robe:'#c8694a', blue:'#518886', gold:'#d89e3c', ink:'#221912', hatch:true, antique:false };
    }

    function drawDetailedScene(card, p) {
      if (card.suit === 'pentacles') {
        const count = ['ace','two','three','four','five','six','seven','eight','nine','ten'].indexOf(card.id.replace('pent-','')) + 1;
        let coins = '';
        if (count > 0) {
          for (let i = 0; i < count; i++) {
            const angle = (i / Math.max(count, 1)) * Math.PI * 1.4 - Math.PI * 0.7;
            const cx = count === 1 ? 100 : (i % 2 === 0 ? 44 : 156);
            const cy = count === 1 ? 72 : 66 + Math.floor(i / 2) * 34;
            const r = count === 1 ? 22 : 11;
            coins += `
              <circle cx="${cx}" cy="${cy}" r="${r}" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.3"/>
              <circle cx="${cx}" cy="${cy}" r="${r*0.48}" fill="none" stroke="${p.ink}" stroke-width="0.9"/>
              <line x1="${cx-r*0.5}" y1="${cy}" x2="${cx+r*0.5}" y2="${cy}" stroke="${p.ink}" stroke-width="0.7"/>
              <line x1="${cx}" y1="${cy-r*0.5}" x2="${cx}" y2="${cy+r*0.5}" stroke="${p.ink}" stroke-width="0.7"/>
            `;
          }
        } else {
          coins = `<circle cx="100" cy="64" r="18" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.5"/><circle cx="100" cy="64" r="9" fill="none" stroke="${p.ink}" stroke-width="1"/>`;
        }
        return `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <path d="M14 198 Q100 182 186 198 L186 256 L14 256 Z" fill="${p.grass}"/>
          <circle cx="100" cy="146" r="56" fill="#fff6da" opacity="0.45"/>
          <circle cx="100" cy="146" r="42" fill="${p.robe}" opacity="0.22" stroke="${p.gold}" stroke-width="2" stroke-dasharray="4 3"/>
          <!-- Lotus pedestal -->
          <path d="M54 218 Q77 204 100 218 Q123 204 146 218 Q128 232 100 232 Q72 232 54 218 Z" fill="#e689a7" stroke="${p.ink}" stroke-width="1.3"/>
          <path d="M68 214 Q84 202 100 214 Q116 202 132 214" fill="none" stroke="${p.ink}" stroke-width="1.1"/>
          <!-- Meditating figure -->
          <circle cx="100" cy="126" r="13" fill="#fff2d1" opacity="0.7"/>
          <circle cx="100" cy="126" r="10" fill="#f2d2ad" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M92 122 Q100 112 108 122" fill="${p.ink}"/>
          <path d="M72 208 Q80 144 100 142 Q120 144 128 208 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.5"/>
          <path d="M84 145 L112 185" stroke="${p.gold}" stroke-width="5" stroke-linecap="round"/>
          ${coins}
        `;
      }

      const scenes = {
        fool: `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <circle cx="158" cy="60" r="24" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.2"/>
          <g stroke="${p.ink}" stroke-width="1.1"><line x1="158" y1="30" x2="158" y2="35"/><line x1="128" y1="60" x2="133" y2="60"/><line x1="136" y1="42" x2="141" y2="46"/><line x1="138" y1="80" x2="143" y2="76"/></g>
          <path d="M14 210 L96 196 L112 256 L14 256 Z" fill="#b49263" stroke="${p.ink}" stroke-width="1.5"/>
          <path d="M114 232 L186 218 L186 256 L114 256 Z" fill="${p.grass}" opacity="0.65"/>
          <!-- Fool figure -->
          <line x1="36" y1="142" x2="128" y2="96" stroke="${p.ink}" stroke-width="2.8" stroke-linecap="round"/>
          <circle cx="122" cy="106" r="9" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.4"/>
          <circle cx="88" cy="108" r="9" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M84 100 Q92 92 98 100" fill="${p.robe}" stroke="${p.ink}" stroke-width="1"/>
          <path d="M74 168 L88 118 L104 168 Z" fill="${p.grass}" stroke="${p.ink}" stroke-width="1.5"/>
          <path d="M88 128 L54 134 M96 128 L128 134" stroke="${p.robe}" stroke-width="6" stroke-linecap="round"/>
          <path d="M84 168 L74 202 M96 168 L104 196" stroke="${p.ink}" stroke-width="4" stroke-linecap="round"/>
          <!-- Little white dog -->
          <ellipse cx="122" cy="212" rx="9" ry="5" fill="#fffaf0" stroke="${p.ink}" stroke-width="1.2"/>
          <circle cx="115" cy="206" r="4" fill="#fffaf0" stroke="${p.ink}" stroke-width="1.1"/>
        `,
        magician: `
          <rect x="14" y="38" width="172" height="218" fill="${p.paper}"/>
          <!-- Floral vine arch -->
          <path d="M16 74 Q32 42 74 42 M184 74 Q168 42 126 42" fill="none" stroke="${p.grass}" stroke-width="5"/>
          <circle cx="28" cy="54" r="5" fill="${p.robe}"/><circle cx="172" cy="54" r="5" fill="${p.robe}"/>
          <!-- Infinity -->
          <path d="M76 62 C82 54,95 54,100 62 C105 70,118 70,124 62 C118 54,105 54,100 62 C95 70,82 70,76 62 Z" fill="none" stroke="${p.ink}" stroke-width="2"/>
          <!-- Magician -->
          <circle cx="100" cy="92" r="10" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <rect x="86" y="102" width="28" height="82" fill="#fff8eb" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M84 102 L72 184 L88 184 L96 106 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.3"/>
          <path d="M116 102 L128 184 L112 184 L104 106 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.3"/>
          <line x1="78" y1="112" x2="54" y2="62" stroke="${p.ink}" stroke-width="3" stroke-linecap="round"/>
          <line x1="122" y1="112" x2="146" y2="158" stroke="${p.ink}" stroke-width="3" stroke-linecap="round"/>
          <!-- Altar table -->
          <rect x="34" y="184" width="132" height="12" fill="#9c6c3b" stroke="${p.ink}" stroke-width="1.5"/>
          <rect x="44" y="196" width="8" height="44" fill="#7d5229" stroke="${p.ink}" stroke-width="1.2"/>
          <rect x="148" y="196" width="8" height="44" fill="#7d5229" stroke="${p.ink}" stroke-width="1.2"/>
          <circle cx="64" cy="176" r="6" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.1"/>
          <path d="M92 170 L104 170 L100 182 L96 182 Z" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.1"/>
          <line x1="118" y1="178" x2="146" y2="178" stroke="${p.ink}" stroke-width="2"/>
        `,
        'high-priestess': `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <!-- Tapestry with pomegranates -->
          <rect x="48" y="48" width="104" height="175" fill="#e6cfa4" stroke="${p.ink}" stroke-width="1.2"/>
          <circle cx="72" cy="72" r="6" fill="${p.robe}"/><circle cx="128" cy="72" r="6" fill="${p.robe}"/><circle cx="100" cy="60" r="7" fill="${p.robe}"/>
          <!-- Pillars B & J -->
          <rect x="18" y="42" width="28" height="202" fill="#1e1814" stroke="${p.ink}" stroke-width="1.4"/>
          <rect x="154" y="42" width="28" height="202" fill="#e4d8c1" stroke="${p.ink}" stroke-width="1.4"/>
          <text x="32" y="148" fill="#efe2c6" font-family="Cinzel,serif" font-size="16" font-weight="700" text-anchor="middle">B</text>
          <text x="168" y="148" fill="#1e1814" font-family="Cinzel,serif" font-size="16" font-weight="700" text-anchor="middle">J</text>
          <!-- Priestess -->
          <circle cx="100" cy="96" r="10" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <circle cx="100" cy="80" r="8" fill="#fff" stroke="${p.ink}" stroke-width="1.2"/>
          <path d="M74 222 L90 108 L110 108 L126 222 Z" fill="${p.blue}" stroke="${p.ink}" stroke-width="1.5"/>
          <line x1="100" y1="116" x2="100" y2="136" stroke="#fff" stroke-width="2.5"/><line x1="92" y1="124" x2="108" y2="124" stroke="#fff" stroke-width="2.5"/>
          <path d="M84 228 Q106 244 128 220 Q108 230 84 228 Z" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.3"/>
        `,
        empress: `
          <rect x="14" y="38" width="172" height="218" fill="${p.paper}"/>
          <path d="M14 188 L186 188 L186 256 L14 256 Z" fill="${p.gold}" opacity="0.5"/>
          <path d="M126 60 Q155 48 184 68 L184 178 L126 178 Z" fill="${p.grass}"/>
          <!-- Cushioned throne -->
          <path d="M40 112 Q100 94 146 112 L140 218 L44 218 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.4"/>
          <circle cx="96" cy="84" r="11" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M68 214 Q96 100 132 214 Z" fill="#fff6e3" stroke="${p.ink}" stroke-width="1.5"/>
          <!-- Venus heart shield -->
          <path d="M48 176 Q48 164 60 164 Q66 164 68 170 Q70 164 76 164 Q88 164 88 176 Q88 192 68 206 Q48 192 48 176 Z" fill="#f5ead4" stroke="${p.ink}" stroke-width="1.4"/>
          <circle cx="68" cy="180" r="5" fill="none" stroke="${p.ink}" stroke-width="1.4"/>
          <line x1="68" y1="185" x2="68" y2="195" stroke="${p.ink}" stroke-width="1.4"/>
        `,
        emperor: `
          <rect x="14" y="38" width="172" height="218" fill="${p.robe}" opacity="0.72"/>
          <path d="M14 178 L52 138 L92 178 L142 132 L186 178 L186 256 L14 256 Z" fill="#9c553b" stroke="${p.ink}" stroke-width="1.2"/>
          <!-- Stone throne -->
          <rect x="48" y="64" width="104" height="164" fill="#c7b89c" stroke="${p.ink}" stroke-width="1.6"/>
          <circle cx="100" cy="94" r="11" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M90 98 L100 124 L110 98 Z" fill="#fff" stroke="${p.ink}" stroke-width="1"/>
          <path d="M68 216 L84 114 L116 114 L132 216 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.5"/>
          <line x1="56" y1="158" x2="56" y2="96" stroke="${p.gold}" stroke-width="3"/><circle cx="56" cy="90" r="6" fill="none" stroke="${p.gold}" stroke-width="2.5"/>
          <circle cx="140" cy="154" r="8" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.2"/>
        `,
        lovers: `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <circle cx="100" cy="54" r="24" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.2"/>
          <!-- Angel wings & torso -->
          <path d="M22 76 Q62 56 96 86 Q60 110 26 98 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.3"/>
          <path d="M178 76 Q138 56 104 86 Q140 110 174 98 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.3"/>
          <circle cx="100" cy="78" r="9" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.3"/>
          <ellipse cx="100" cy="126" rx="46" ry="14" fill="#fff7e2" stroke="${p.ink}" stroke-width="1.2"/>
          <!-- Mountain & two figures -->
          <polygon points="62,232 100,176 138,232" fill="${p.robe}" opacity="0.85" stroke="${p.ink}" stroke-width="1.3"/>
          <circle cx="54" cy="154" r="8" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.3"/>
          <path d="M54 162 L54 226 M44 176 L68 186" stroke="${p.ink}" stroke-width="5" stroke-linecap="round"/>
          <circle cx="146" cy="154" r="8" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.3"/>
          <path d="M146 162 L146 226 M136 176 L156 186" stroke="${p.ink}" stroke-width="5" stroke-linecap="round"/>
        `,
        strength: `
          <rect x="14" y="38" width="172" height="218" fill="${p.paper}"/>
          <path d="M14 198 Q100 182 186 198 L186 256 L14 256 Z" fill="${p.grass}"/>
          <path d="M62 62 C68 54,80 54,84 62 C88 70,100 70,104 62 C100 54,88 54,84 62 C80 70,68 70,62 62 Z" fill="none" stroke="${p.ink}" stroke-width="1.8"/>
          <circle cx="80" cy="92" r="10" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M60 218 L74 106 L94 106 L104 218 Z" fill="#fffaf0" stroke="${p.ink}" stroke-width="1.5"/>
          <!-- Red Lion -->
          <ellipse cx="128" cy="186" rx="34" ry="22" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.5"/>
          <circle cx="104" cy="164" r="18" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.5"/>
          <path d="M80 120 Q92 146 102 154" stroke="${p.ink}" stroke-width="4" stroke-linecap="round"/>
        `,
        wheel: `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <circle cx="100" cy="146" r="56" fill="${p.gold}" stroke="${p.ink}" stroke-width="2.4"/>
          <circle cx="100" cy="146" r="36" fill="${p.paper}" stroke="${p.ink}" stroke-width="1.6"/>
          <line x1="100" y1="90" x2="100" y2="202" stroke="${p.ink}" stroke-width="1.8"/>
          <line x1="44" y1="146" x2="156" y2="146" stroke="${p.ink}" stroke-width="1.8"/>
          <line x1="60" y1="106" x2="140" y2="186" stroke="${p.ink}" stroke-width="1.4"/>
          <line x1="140" y1="106" x2="60" y2="186" stroke="${p.ink}" stroke-width="1.4"/>
          <circle cx="38" cy="64" r="12" fill="#f3d888" stroke="${p.ink}" stroke-width="1.2"/>
          <circle cx="162" cy="64" r="12" fill="#f3d888" stroke="${p.ink}" stroke-width="1.2"/>
          <circle cx="38" cy="224" r="12" fill="#f3d888" stroke="${p.ink}" stroke-width="1.2"/>
          <circle cx="162" cy="224" r="12" fill="#f3d888" stroke="${p.ink}" stroke-width="1.2"/>
        `,
        tower: `
          <rect x="14" y="38" width="172" height="218" fill="#17141f"/>
          <polygon points="186,42 128,88 148,92 104,132 134,84 114,80" fill="${p.gold}"/>
          <rect x="72" y="96" width="56" height="156" fill="#a89882" stroke="${p.ink}" stroke-width="1.8"/>
          <path d="M64 82 L88 62 L114 78 L128 58 L92 94 Z" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M52 146 L40 176 M148 136 L164 166" stroke="${p.robe}" stroke-width="6" stroke-linecap="round"/>
        `,
        star: `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <polygon points="100,48 108,76 136,76 113,92 122,120 100,102 78,120 87,92 64,76 92,76" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.4"/>
          <circle cx="44" cy="62" r="4" fill="#fff"/><circle cx="156" cy="62" r="4" fill="#fff"/>
          <circle cx="52" cy="108" r="3.5" fill="#fff"/><circle cx="148" cy="108" r="3.5" fill="#fff"/>
          <path d="M14 202 Q100 184 186 202 L186 256 L14 256 Z" fill="${p.grass}" opacity="0.85"/>
          <ellipse cx="66" cy="228" rx="42" ry="14" fill="${p.blue}" stroke="${p.ink}" stroke-width="1.2"/>
          <circle cx="106" cy="156" r="10" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M104 166 L94 204 M102 174 L74 196 M106 174 L132 198" stroke="#f3d2ae" stroke-width="5" stroke-linecap="round"/>
        `,
        moon: `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <circle cx="100" cy="84" r="30" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.6"/>
          <path d="M108 58 A25 25 0 1 0 108 110 A18 22 0 1 1 108 58 Z" fill="#fff7d4"/>
          <rect x="24" y="130" width="20" height="58" fill="#cfc3ad" stroke="${p.ink}" stroke-width="1.4"/>
          <rect x="156" y="130" width="20" height="58" fill="#cfc3ad" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M14 186 L186 186 L186 256 L14 256 Z" fill="${p.grass}" opacity="0.7"/>
          <path d="M94 246 Q114 205 100 170" fill="none" stroke="#e4cfa5" stroke-width="16"/>
          <ellipse cx="62" cy="204" rx="14" ry="8" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.2"/>
          <ellipse cx="138" cy="204" rx="14" ry="8" fill="#c79e54" stroke="${p.ink}" stroke-width="1.2"/>
        `,
        sun: `
          <rect x="14" y="38" width="172" height="218" fill="${p.paper}"/>
          <circle cx="100" cy="86" r="34" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.6"/>
          <g stroke="${p.robe}" stroke-width="2.2">
            <line x1="100" y1="38" x2="100" y2="48"/><line x1="100" y1="124" x2="100" y2="134"/>
            <line x1="52" y1="86" x2="62" y2="86"/><line x1="138" y1="86" x2="148" y2="86"/>
            <line x1="66" y1="52" x2="74" y2="60"/><line x1="126" y1="112" x2="134" y2="120"/>
            <line x1="134" y1="52" x2="126" y2="60"/><line x1="74" y1="112" x2="66" y2="120"/>
          </g>
          <rect x="14" y="182" width="172" height="32" fill="#b49574" stroke="${p.ink}" stroke-width="1.3"/>
          <ellipse cx="100" cy="212" rx="44" ry="24" fill="#fffaf0" stroke="${p.ink}" stroke-width="1.6"/>
          <circle cx="92" cy="166" r="9" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
          <path d="M114 148 Q164 114 176 196 Q142 182 114 148 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.3"/>
        `,
        world: `
          <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
          <ellipse cx="100" cy="146" rx="48" ry="72" fill="none" stroke="${p.grass}" stroke-width="12" stroke-dasharray="6 2"/>
          <ellipse cx="100" cy="146" rx="48" ry="72" fill="none" stroke="${p.ink}" stroke-width="1.3"/>
          <circle cx="100" cy="112" r="9" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.3"/>
          <path d="M100 122 L100 172 L86 198 M100 172 L114 192 M78 138 L122 138" stroke="${p.ink}" stroke-width="4" stroke-linecap="round"/>
          <path d="M84 132 Q116 146 92 178" fill="none" stroke="#6f4673" stroke-width="7" stroke-linecap="round"/>
          <circle cx="36" cy="58" r="10" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.1"/>
          <circle cx="164" cy="58" r="10" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.1"/>
          <circle cx="36" cy="232" r="10" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.1"/>
          <circle cx="164" cy="232" r="10" fill="${p.gold}" stroke="${p.ink}" stroke-width="1.1"/>
        `
      };

      return scenes[card.id] || `
        <rect x="14" y="38" width="172" height="218" fill="${p.sky}"/>
        <path d="M14 202 Q100 186 186 202 L186 256 L14 256 Z" fill="${p.grass}" opacity="0.65"/>
        <circle cx="100" cy="138" r="46" fill="${p.gold}" opacity="0.25" stroke="${p.ink}" stroke-width="1.4"/>
        <circle cx="100" cy="108" r="11" fill="#f3d2ae" stroke="${p.ink}" stroke-width="1.4"/>
        <path d="M72 208 L100 122 L128 208 Z" fill="${p.robe}" stroke="${p.ink}" stroke-width="1.5"/>
        <text x="100" y="182" text-anchor="middle" font-family="Cinzel,serif" font-size="22" font-weight="700" fill="#fff">${card.num}</text>
      `;
    }

    function renderCardHTML(card) {
      if (slicedRealImages[card.id]) {
        return `<img src="${slicedRealImages[card.id]}" alt="${card.name}" style="width:100%;height:100%;object-fit:cover;display:block;"/>`;
      }
      const p = getPalette(card);
      const filterAttr = p.hatch ? 'filter="url(#agedPaper)"' : '';
      return `
        <svg viewBox="0 0 200 320" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <g ${filterAttr}>
            <rect width="200" height="320" fill="${p.paper}"/>
            ${drawDetailedScene(card, p)}
            ${p.hatch ? '<rect x="14" y="38" width="172" height="218" fill="url(#woodcutHatch)"/>' : ''}
            ${p.antique ? '<rect width="200" height="320" fill="none" stroke="#362413" stroke-width="10" opacity="0.35"/>' : ''}
          </g>
          <rect x="10" y="10" width="180" height="300" rx="5" fill="none" stroke="${p.ink}" stroke-width="1.8"/>
          <rect x="14" y="38" width="172" height="218" fill="none" stroke="${p.ink}" stroke-width="1.3"/>
          <text x="100" y="29" text-anchor="middle" font-family="Cinzel,serif" font-size="13.5" font-weight="700" fill="${p.ink}">${card.num}</text>
          <rect x="14" y="260" width="172" height="44" fill="rgba(247,238,218,0.9)" stroke="${p.ink}" stroke-width="1.2"/>
          <text x="100" y="279" text-anchor="middle" font-family="Cinzel,serif" font-size="12" font-weight="700" fill="${p.ink}">${card.name.toUpperCase()}</text>
          <text x="100" y="295" text-anchor="middle" font-family="Be Vietnam Pro,sans-serif" font-size="8.8" fill="${p.ink}" opacity="0.82">${card.vi}</text>
        </svg>
      `;
    }

    // ---------- 4. RENDER SHOWCASES & LIBRARY ----------
    function renderAllStaticCards() {
      const heroMap = { 'hero-c1':'fool', 'hero-c2':'high-priestess', 'hero-c3':'sun', 'hero-c4':'pent-king',
        'samp-vin-1':'fool', 'samp-vin-2':'lovers', 'samp-cls-1':'magician', 'samp-cls-2':'star',
        'samp-ant-1':'wheel', 'samp-ant-2':'world', 'samp-zen-1':'pent-ace', 'samp-zen-2':'pent-queen' };
      for (const [elId, cId] of Object.entries(heroMap)) {
        const el = document.getElementById(elId);
        const card = ALL_CARDS.find(c => c.id === cId);
        if (el && card) el.innerHTML = renderCardHTML(card);
      }
    }

    let currentFilter = 'all';
    let currentSearch = '';

    function renderLibrary() {
      const grid = document.getElementById('libraryGrid');
      const list = ALL_CARDS.filter(c => {
        const okFilter = currentFilter === 'all' || c.suit === currentFilter;
        const q = currentSearch.trim().toLowerCase();
        const okSearch = !q || c.name.toLowerCase().includes(q) || c.vi.toLowerCase().includes(q) || c.up.toLowerCase().includes(q);
        return okFilter && okSearch;
      });
      grid.innerHTML = list.map(c => `
        <article class="card-tile" onclick="openModal('${c.id}')">
          <div class="card-canvas-wrap">${renderCardHTML(c)}</div>
          <div class="card-tile-info">
            <span>${c.suit === 'major' ? 'Ẩn Chính · ' + c.num : 'Bộ Tiền Thiền · ' + c.num}</span>
            <h3>${c.vi}</h3>
          </div>
        </article>
      `).join('');
    }

    function refreshAllCardViews() {
      renderAllStaticCards();
      renderLibrary();
      drawnCards.forEach((d, idx) => {
        const back = document.getElementById(`sback-${idx}`);
        if (back) back.innerHTML = renderCardHTML(d.card);
      });
    }

    function applyDeckStyle(style) {
      activeDeckStyle = style;
      document.querySelectorAll('.theme-switch .theme-btn').forEach(b => {
        b.classList.toggle('active', b.dataset.style === style);
      });
      refreshAllCardViews();
      showToast('✦ Đã đổi sắc thái hiển thị bộ bài!');
    }

    document.querySelectorAll('.theme-switch .theme-btn').forEach(btn => {
      btn.addEventListener('click', () => applyDeckStyle(btn.dataset.style));
    });

    document.querySelectorAll('[data-filter]').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('[data-filter]').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentFilter = btn.dataset.filter;
        renderLibrary();
      });
    });

    document.getElementById('searchInput').addEventListener('input', e => {
      currentSearch = e.target.value;
      renderLibrary();
    });

    // ---------- 5. MODAL ----------
    const modal = document.getElementById('cardModal');
    function openModal(id) {
      const c = ALL_CARDS.find(x => x.id === id);
      if (!c) return;
      document.getElementById('modalArt').innerHTML = renderCardHTML(c);
      document.getElementById('modalTitle').textContent = `${c.name} (${c.vi})`;
      document.getElementById('modalSub').textContent = `${c.suit === 'major' ? 'Bộ Ẩn Chính' : 'Bộ Tiền Thiền Định'} · Nguyên tố ${c.el}`;
      document.getElementById('modalSym').textContent = c.sym;
      document.getElementById('modalUp').textContent = c.up;
      document.getElementById('modalRev').textContent = c.rev;
      document.getElementById('modalPrompt').textContent = `“${c.prompt}”`;
      modal.classList.add('open');
    }
    document.getElementById('modalClose').onclick = () => modal.classList.remove('open');
    modal.onclick = e => { if (e.target === modal) modal.classList.remove('open'); };
    document.addEventListener('keydown', e => { if (e.key === 'Escape') modal.classList.remove('open'); });

    // ---------- 6. READING STUDIO & JOURNAL ----------
    const SPREADS = {
      '1': ['1. Thông Điệp Dành Cho Bạn'],
      '3-time': ['1. Quá Khứ', '2. Hiện Tại', '3. Tương Lai'],
      '3-mind': ['1. Tình Huống', '2. Thử Thách', '3. Lời Khuyên'],
      '5-cross': ['1. Trọng Tâm', '2. Ảnh Hưởng Ẩn', '3. Thử Thách', '4. Nguồn Lực', '5. Lời Khuyên']
    };

    let studioDeck = [];
    let drawnCards = [];
    let slotCount = 3;

    function initStudio() {
      const type = document.getElementById('spreadSelect').value;
      const labels = SPREADS[type];
      slotCount = labels.length;
      drawnCards = [];
      studioDeck = [...ALL_CARDS].sort(() => Math.random() - 0.5).slice(0, 20);

      const grid = document.getElementById('spreadGrid');
      grid.className = `spread-grid cols-${slotCount}`;
      grid.innerHTML = labels.map((lbl, i) => `
        <div class="slot-item">
          <div class="slot-heading">${lbl}</div>
          <div class="flip-card" id="sflip-${i}">
            <div class="flip-inner">
              <div class="flip-front"><div class="flip-front-box"><span>Vị trí ${i+1}</span><small>Chọn lá bài</small></div></div>
              <div class="flip-back" id="sback-${i}"></div>
            </div>
          </div>
          <div class="slot-meaning" id="smean-${i}">Chọn một lá bài từ xấp bài phía trên.</div>
        </div>
      `).join('');

      document.getElementById('synthesisBox').classList.remove('open');

      const tray = document.getElementById('deckTray');
      tray.innerHTML = studioDeck.map((_, idx) => `<div class="deck-back" data-idx="${idx}">✦</div>`).join('');
      tray.querySelectorAll('.deck-back').forEach(el => {
        el.addEventListener('click', () => pickCard(parseInt(el.dataset.idx, 10), el));
      });
    }

    function pickCard(idx, el) {
      if (drawnCards.length >= slotCount || el.classList.contains('picked')) return;
      el.classList.add('picked');
      const slot = drawnCards.length;
      const card = studioDeck[idx];
      const isRev = document.getElementById('allowRev').checked && Math.random() < 0.28;
      drawnCards.push({ card, isRev });

      const back = document.getElementById(`sback-${slot}`);
      back.innerHTML = renderCardHTML(card);
      if (isRev) back.classList.add('reversed');
      setTimeout(() => document.getElementById(`sflip-${slot}`).classList.add('flipped'), 100);

      document.getElementById(`smean-${slot}`).innerHTML = `
        <span class="ori-pill ${isRev ? 'rev' : ''}">${isRev ? 'Lá Ngược ↻' : 'Lá Xuôi ↑'}</span>
        <h4>${card.vi} (${card.name})</h4>
        <p>${isRev ? card.rev : card.up}</p>
        <p style="margin-top:6px;color:var(--gold-light);font-style:italic;">“${card.prompt}”</p>
      `;

      if (drawnCards.length === slotCount) {
        const q = document.getElementById('questionInput').value.trim();
        const trail = drawnCards.map(d => `${d.card.vi}${d.isRev ? ' (Ngược)' : ''}`).join(' → ');
        const last = drawnCards[drawnCards.length - 1];
        document.getElementById('synthesisText').innerHTML = `
          ${q ? `<strong>Chủ đề:</strong> “${q}”<br>` : ''}
          <strong>Dòng chảy trải bài:</strong> ${trail}.<br>
          Từ năng lượng khởi đầu của <em>${drawnCards[0].card.vi}</em> đến lời nhắn nhủ từ <em>${last.card.vi}</em>: “${last.card.prompt}”
        `;
        document.getElementById('synthesisBox').classList.add('open');
      }
    }

    function quickDraw() {
      initStudio();
      const backs = Array.from(document.querySelectorAll('.deck-back'));
      const chosen = [];
      while (chosen.length < slotCount) {
        const r = Math.floor(Math.random() * backs.length);
        if (!chosen.includes(r)) chosen.push(r);
      }
      chosen.forEach((idx, step) => setTimeout(() => pickCard(idx, backs[idx]), step * 210));
    }

    document.getElementById('spreadSelect').addEventListener('change', initStudio);
    document.getElementById('shuffleBtn').addEventListener('click', initStudio);
    document.getElementById('quickDrawBtn').addEventListener('click', quickDraw);
    document.getElementById('dailyBtn').addEventListener('click', () => {
      document.getElementById('spreadSelect').value = '1';
      document.getElementById('trai-bai').scrollIntoView({ behavior: 'smooth' });
      setTimeout(quickDraw, 320);
    });

    // Journal localStorage
    const J_KEY = 'tang_kinh_cac_tarot_v2';
    function getJournal() { try { return JSON.parse(localStorage.getItem(J_KEY) || '[]'); } catch { return []; } }
    function renderJournal() {
      const items = getJournal();
      const sec = document.getElementById('historySection');
      const list = document.getElementById('historyList');
      if (!items.length) { sec.style.display = 'none'; return; }
      sec.style.display = 'block';
      list.innerHTML = items.map(it => `
        <div class="history-item">
          <strong style="color:var(--gold-light);">${it.cards}</strong>
          <div style="font-size:0.78rem;color:var(--muted);">${it.date}${it.q ? ' · ' + it.q : ''}</div>
          ${it.note ? `<div style="margin-top:4px;font-style:italic;">“${it.note}”</div>` : ''}
        </div>
      `).join('');
    }
    document.getElementById('saveJournalBtn').addEventListener('click', () => {
      if (!drawnCards.length) return;
      const items = getJournal();
      items.unshift({
        date: new Date().toLocaleString('vi-VN'),
        q: document.getElementById('questionInput').value.trim(),
        cards: drawnCards.map(d => `${d.card.vi}${d.isRev ? ' (Ngược)' : ''}`).join(' · '),
        note: document.getElementById('journalNote').value.trim()
      });
      try { localStorage.setItem(J_KEY, JSON.stringify(items.slice(0, 12))); } catch {}
      document.getElementById('journalNote').value = '';
      renderJournal();
      showToast('✦ Đã lưu trải bài vào Nhật Ký!');
    });
    document.getElementById('clearHistoryBtn').addEventListener('click', () => {
      try { localStorage.removeItem(J_KEY); } catch {}
      renderJournal();
    });

    // FAQ & Workshop Form
    document.querySelectorAll('.faq-q').forEach(btn => btn.addEventListener('click', () => btn.parentElement.classList.toggle('open')));
    document.getElementById('workshopForm').addEventListener('submit', e => {
      e.preventDefault();
      e.target.reset();
      showToast('✦ Đã ghi nhận đăng ký Workshop của bạn!');
    });

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.add('show');
      setTimeout(() => t.classList.remove('show'), 3200);
    }

    // Init
    renderAllStaticCards();
    renderLibrary();
    initStudio();
    renderJournal();
  </script>
</body>
</html>
