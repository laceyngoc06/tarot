<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ánh Trăng Tarot — Khám Phá Biểu Tượng & Trực Giác</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,300;0,400;0,500;0,600;1,400&family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #0e0d15;
      --bg-card: #171522;
      --bg-parchment: #f4ead5;
      --bg-parchment-deep: #e6d5b3;
      --gold: #d4af37;
      --gold-light: #f0d78c;
      --terracotta: #c86d51;
      --sage: #6c8e78;
      --text-main: #ede6d6;
      --text-muted: #aba396;
      --text-dark: #2a231c;
      --border-gold: rgba(212, 175, 55, 0.28);
      --radius: 14px;
      --shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Be Vietnam Pro', sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.7;
      overflow-x: hidden;
      background-image:
        radial-gradient(circle at 15% 15%, rgba(212, 175, 55, 0.07) 0%, transparent 40%),
        radial-gradient(circle at 85% 35%, rgba(200, 109, 81, 0.06) 0%, transparent 45%),
        radial-gradient(circle at 50% 85%, rgba(108, 142, 120, 0.06) 0%, transparent 45%);
    }

    h1, h2, h3, h4, .serif {
      font-family: 'Cormorant Garamond', serif;
      font-weight: 700;
      letter-spacing: 0.02em;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: min(1180px, 92%);
      margin: 0 auto;
    }

    /* Header / Nav */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(14px);
      background: rgba(14, 13, 21, 0.85);
      border-bottom: 1px solid var(--border-gold);
    }

    .nav-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 0;
      gap: 20px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.55rem;
      font-weight: 700;
      color: var(--gold-light);
    }

    .nav-links {
      display: flex;
      gap: 24px;
      list-style: none;
      font-size: 0.92rem;
      color: var(--text-muted);
    }

    .nav-links a {
      transition: color 0.25s;
    }

    .nav-links a:hover {
      color: var(--gold-light);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 24px;
      border-radius: 999px;
      font-weight: 500;
      font-size: 0.94rem;
      cursor: pointer;
      transition: all 0.3s ease;
      border: 1px solid transparent;
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold), #b58c22);
      color: #15120c;
      font-weight: 600;
      box-shadow: 0 8px 25px rgba(212, 175, 55, 0.25);
    }

    .btn-gold:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 30px rgba(212, 175, 55, 0.38);
    }

    .btn-outline {
      border-color: var(--border-gold);
      color: var(--gold-light);
      background: rgba(212, 175, 55, 0.06);
    }

    .btn-outline:hover {
      background: rgba(212, 175, 55, 0.16);
      border-color: var(--gold);
    }

    /* Hero */
    .hero {
      padding: 84px 0 70px;
      position: relative;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 48px;
      align-items: center;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border: 1px solid var(--border-gold);
      border-radius: 999px;
      font-size: 0.82rem;
      color: var(--gold-light);
      background: rgba(212, 175, 55, 0.08);
      margin-bottom: 18px;
    }

    .hero h1 {
      font-size: clamp(2.5rem, 5vw, 4rem);
      line-height: 1.12;
      color: #fff8e7;
      margin-bottom: 18px;
    }

    .hero h1 span {
      color: var(--gold);
      font-style: italic;
    }

    .hero p {
      color: var(--text-muted);
      font-size: 1.05rem;
      max-width: 580px;
      margin-bottom: 28px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
    }

    .hero-fan {
      position: relative;
      height: 390px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .fan-card {
      position: absolute;
      width: 200px;
      height: 330px;
      border-radius: 14px;
      border: 2px solid var(--gold);
      box-shadow: var(--shadow);
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
      overflow: hidden;
      cursor: pointer;
    }

    .fan-card:nth-child(1) {
      transform: rotate(-13deg) translateX(-78px) translateY(14px);
      z-index: 1;
    }

    .fan-card:nth-child(2) {
      transform: translateY(-8px);
      z-index: 3;
    }

    .fan-card:nth-child(3) {
      transform: rotate(13deg) translateX(78px) translateY(14px);
      z-index: 2;
    }

    .hero-fan:hover .fan-card:nth-child(1) {
      transform: rotate(-17deg) translateX(-105px) translateY(8px);
    }

    .hero-fan:hover .fan-card:nth-child(3) {
      transform: rotate(17deg) translateX(105px) translateY(8px);
    }

    .fan-card:hover {
      z-index: 5 !important;
      transform: translateY(-20px) scale(1.04) !important;
    }

    /* Section Header */
    section {
      padding: 76px 0;
    }

    .section-head {
      text-align: center;
      max-width: 680px;
      margin: 0 auto 48px;
    }

    .section-head .eyebrow {
      text-transform: uppercase;
      letter-spacing: 0.16em;
      font-size: 0.78rem;
      color: var(--gold);
      font-weight: 600;
      margin-bottom: 10px;
      display: block;
    }

    .section-head h2 {
      font-size: clamp(2rem, 3.6vw, 2.9rem);
      color: #fff6e0;
      margin-bottom: 12px;
    }

    .section-head p {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    /* 4 Deck Styles Showcase (From the 5 images) */
    .styles-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 22px;
    }

    .style-card {
      background: var(--bg-card);
      border: 1px solid var(--border-gold);
      border-radius: var(--radius);
      padding: 24px;
      transition: transform 0.3s, border-color 0.3s;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .style-card:hover {
      transform: translateY(-5px);
      border-color: var(--gold);
    }

    .style-swatch {
      height: 140px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
      border: 1px solid rgba(255,255,255,0.12);
    }

    .swatch-zen {
      background: linear-gradient(135deg, #8ab7cc 0%, #c6d8b5 50%, #d89b6a 100%);
    }
    .swatch-parchment {
      background: linear-gradient(135deg, #e5d1ac 0%, #c9a774 100%);
    }
    .swatch-classic {
      background: linear-gradient(135deg, #f3ce4a 0%, #2a6592 55%, #b23b3b 100%);
    }
    .swatch-cups {
      background: linear-gradient(135deg, #e8dcc4 0%, #b78d4a 100%);
    }

    .style-tag {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--gold);
    }

    .style-card h3 {
      font-size: 1.45rem;
      color: #fff6e0;
    }

    .style-card p {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    /* Interactive 3-Card Reading */
    .reading-box {
      background: linear-gradient(180deg, rgba(28, 25, 42, 0.9), rgba(17, 15, 27, 0.96));
      border: 1px solid var(--border-gold);
      border-radius: 20px;
      padding: 40px 28px;
      box-shadow: var(--shadow);
    }

    .reading-controls {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin-bottom: 26px;
    }

    .spread-select {
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--border-gold);
      color: var(--text-main);
      padding: 10px 18px;
      border-radius: 999px;
      font-family: inherit;
      font-size: 0.92rem;
      outline: none;
    }

    .spread-select option {
      background: #171522;
      color: var(--text-main);
    }

    .deck-picker {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 30px;
      min-height: 110px;
    }

    .mini-back {
      width: 56px;
      height: 92px;
      border-radius: 8px;
      background: linear-gradient(145deg, #241f38, #141120);
      border: 1.5px solid var(--gold);
      cursor: pointer;
      position: relative;
      transition: transform 0.25s, box-shadow 0.25s, opacity 0.25s;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .mini-back::after {
      content: "✦";
      color: var(--gold);
      font-size: 1.2rem;
      opacity: 0.85;
    }

    .mini-back:hover:not(.picked) {
      transform: translateY(-10px);
      box-shadow: 0 10px 20px rgba(212, 175, 55, 0.28);
    }

    .mini-back.picked {
      opacity: 0.22;
      pointer-events: none;
      transform: scale(0.9);
    }

    .slots-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      margin-top: 12px;
    }

    .slot {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .slot-label {
      font-size: 0.82rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--gold-light);
      margin-bottom: 12px;
    }

    .flip-card {
      width: 210px;
      height: 340px;
      perspective: 1100px;
      cursor: pointer;
    }

    .flip-inner {
      position: relative;
      width: 100%;
      height: 100%;
      transition: transform 0.75s cubic-bezier(0.22, 1, 0.36, 1);
      transform-style: preserve-3d;
    }

    .flip-card.flipped .flip-inner {
      transform: rotateY(180deg);
    }

    .flip-front, .flip-back {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      border-radius: 14px;
      border: 2px solid var(--gold);
      overflow: hidden;
    }

    .flip-front {
      background: radial-gradient(circle at center, #292242 0%, #120f1c 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 18px;
      color: var(--gold-light);
    }

    .flip-front-frame {
      width: 100%;
      height: 100%;
      border: 1px dashed rgba(212, 175, 55, 0.45);
      border-radius: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 10px;
      font-size: 0.86rem;
      color: var(--text-muted);
    }

    .flip-back {
      transform: rotateY(180deg);
      background: var(--bg-parchment);
      color: var(--text-dark);
      display: flex;
      flex-direction: column;
    }

    .flip-back.reversed svg {
      transform: rotate(180deg);
    }

    .slot-meaning {
      margin-top: 16px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(212, 175, 55, 0.18);
      border-radius: 12px;
      padding: 16px;
      min-height: 130px;
      width: 100%;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    .slot-meaning h4 {
      color: var(--gold-light);
      font-size: 1.25rem;
      margin-bottom: 6px;
    }

    .orientation-pill {
      display: inline-block;
      font-size: 0.72rem;
      padding: 2px 9px;
      border-radius: 999px;
      background: rgba(212, 175, 55, 0.14);
      color: var(--gold-light);
      margin-bottom: 6px;
    }

    /* Card Encyclopedia Gallery */
    .filter-bar {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 34px;
    }

    .filter-btn {
      padding: 9px 18px;
      border-radius: 999px;
      border: 1px solid var(--border-gold);
      background: transparent;
      color: var(--text-muted);
      cursor: pointer;
      font-family: inherit;
      font-size: 0.88rem;
      transition: all 0.25s;
    }

    .filter-btn.active, .filter-btn:hover {
      background: var(--gold);
      color: #16130b;
      font-weight: 600;
      border-color: var(--gold);
    }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
      gap: 22px;
    }

    .tarot-item {
      background: var(--bg-card);
      border: 1px solid var(--border-gold);
      border-radius: 14px;
      padding: 12px;
      cursor: pointer;
      transition: transform 0.3s, border-color 0.3s, box-shadow 0.3s;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .tarot-item:hover {
      transform: translateY(-6px);
      border-color: var(--gold);
      box-shadow: 0 15px 35px rgba(0, 0, 0, 0.45);
    }

    .card-art-frame {
      width: 100%;
      aspect-ratio: 3 / 4.8;
      border-radius: 9px;
      overflow: hidden;
      border: 1.5px solid #9b7d3b;
      background: var(--bg-parchment);
      display: flex;
      flex-direction: column;
    }

    .tarot-item-meta h3 {
      font-size: 1.2rem;
      color: #fff6e0;
      margin-bottom: 2px;
    }

    .tarot-item-meta span {
      font-size: 0.78rem;
      color: var(--gold);
    }

    /* Workshop & FAQ Section */
    .workshop-grid {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 34px;
      align-items: start;
    }

    .workshop-panel {
      background: var(--bg-card);
      border: 1px solid var(--border-gold);
      border-radius: 18px;
      padding: 32px;
    }

    .workshop-list {
      list-style: none;
      display: grid;
      gap: 12px;
      margin: 20px 0 26px;
    }

    .workshop-list li {
      display: flex;
      gap: 12px;
      align-items: flex-start;
      color: var(--text-muted);
      font-size: 0.94rem;
    }

    .workshop-list li::before {
      content: "✦";
      color: var(--gold);
      flex-shrink: 0;
    }

    .faq-item {
      border-bottom: 1px solid rgba(212, 175, 55, 0.2);
      padding: 16px 0;
    }

    .faq-item:last-child {
      border-bottom: none;
    }

    .faq-q {
      width: 100%;
      background: none;
      border: none;
      color: #fff6e0;
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.3rem;
      font-weight: 700;
      text-align: left;
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
    }

    .faq-a {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.35s ease, margin-top 0.35s ease;
      color: var(--text-muted);
      font-size: 0.92rem;
    }

    .faq-item.open .faq-a {
      max-height: 220px;
      margin-top: 10px;
    }

    .booking-form {
      margin-top: 22px;
      display: grid;
      gap: 12px;
    }

    .booking-form input, .booking-form select {
      width: 100%;
      padding: 12px 15px;
      border-radius: 10px;
      border: 1px solid var(--border-gold);
      background: rgba(255, 255, 255, 0.04);
      color: var(--text-main);
      font-family: inherit;
      font-size: 0.92rem;
    }

    .booking-msg {
      display: none;
      margin-top: 10px;
      padding: 12px;
      border-radius: 10px;
      background: rgba(108, 142, 120, 0.22);
      border: 1px solid var(--sage);
      color: #dff5e6;
      font-size: 0.9rem;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(7, 6, 12, 0.82);
      backdrop-filter: blur(8px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 999;
      padding: 20px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      background: #1a1728;
      border: 1px solid var(--gold);
      border-radius: 18px;
      max-width: 760px;
      width: 100%;
      display: grid;
      grid-template-columns: 240px 1fr;
      gap: 26px;
      padding: 28px;
      position: relative;
      box-shadow: var(--shadow);
      max-height: 90vh;
      overflow-y: auto;
    }

    .modal-close {
      position: absolute;
      top: 14px;
      right: 16px;
      background: none;
      border: none;
      color: var(--text-muted);
      font-size: 1.6rem;
      cursor: pointer;
    }

    .modal-close:hover {
      color: var(--gold);
    }

    .modal-info h3 {
      font-size: 2rem;
      color: var(--gold-light);
      margin-bottom: 4px;
    }

    .modal-sub {
      font-size: 0.88rem;
      color: var(--terracotta);
      margin-bottom: 14px;
      display: block;
    }

    .modal-block {
      margin-bottom: 14px;
      font-size: 0.93rem;
      color: var(--text-muted);
    }

    .modal-block strong {
      color: var(--text-main);
    }

    footer {
      border-top: 1px solid var(--border-gold);
      padding: 36px 0;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.88rem;
    }

    @media (max-width: 900px) {
      .hero-grid, .workshop-grid, .slots-grid {
        grid-template-columns: 1fr;
      }
      .hero-fan {
        height: 350px;
      }
      .nav-links {
        display: none;
      }
      .modal-card {
        grid-template-columns: 1fr;
      }
      .modal-card .card-art-frame {
        max-width: 210px;
        margin: 0 auto;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container nav-wrap">
      <a href="#" class="brand">
        <span>☾</span> Ánh Trăng Tarot
      </a>
      <ul class="nav-links">
        <li><a href="#phong-cach">Phong Cách Bài</a></li>
        <li><a href="#trai-bai">Trải Bài 3 Lá</a></li>
        <li><a href="#thu-vien">Thư Viện Lá Bài</a></li>
        <li><a href="#workshop">Workshop & FAQ</a></li>
      </ul>
      <a href="#trai-bai" class="btn btn-gold">Rút Bài Ngay</a>
    </div>
  </header>

  <main>
    <!-- HERO -->
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <span class="badge">✦ Ngôn Ngữ Biểu Tượng &amp; Trực Giác</span>
          <h1>Khám Phá Thế Giới <span>Tarot</span> Qua Hình Ảnh &amp; Câu Chuyện</h1>
          <p>
            Thay vì học thuộc lòng hàng trăm ý nghĩa khô khan, Tarot là tấm gương phản chiếu nội tâm thông qua biểu tượng cổ điển, sắc màu giấy da hoài niệm và triết lý thiền định. Hãy dùng Tarot như một công cụ chiêm nghiệm, sáng tạo và lắng nghe trực giác của chính bạn.
          </p>
          <div class="hero-actions">
            <a href="#trai-bai" class="btn btn-gold">Trải Bài 3 Lá Miễn Phí</a>
            <a href="#thu-vien" class="btn btn-outline">Khám Phá Các Lá Bài</a>
          </div>
        </div>

        <div class="hero-fan" aria-label="Ba lá bài Tarot tiêu biểu">
          <div class="fan-card" onclick="openModalById('moon')"></div>
          <div class="fan-card" onclick="openModalById('magician')"></div>
          <div class="fan-card" onclick="openModalById('ace-pentacles')"></div>
        </div>
      </div>
    </section>

    <!-- 4 DECK STYLES FROM UPLOADED IMAGES -->
    <section id="phong-cach">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Cảm Hứng Thị Giác</span>
          <h2>Bốn Sắc Thái Nghệ Thuật Tarot</h2>
          <p>Tổng hợp từ bộ sưu tập bài Rider-Waite-Smith cổ điển, bản in giấy da Vintage và bộ bài Tiền Thiền định Phương Đông.</p>
        </div>

        <div class="styles-grid">
          <article class="style-card">
            <div class="style-swatch swatch-classic">
              <span style="font-family:'Cormorant Garamond';font-size:2rem;color:#fff;text-shadow:0 2px 10px rgba(0,0,0,0.6);">☀ XVIII · XIX</span>
            </div>
            <span class="style-tag">Ảnh 4 · Rider-Waite Sắc Màu</span>
            <h3>Ẩn Chính Rực Rỡ (Major Arcana)</h3>
            <p>Gam màu vàng nắng, xanh dương và đỏ tươi nguyên bản từ The Magician, Wheel of Fortune đến The Star, The Moon và The Sun — rõ nét từng biểu tượng.</p>
          </article>

          <article class="style-card">
            <div class="style-swatch swatch-parchment">
              <span style="font-family:'Cormorant Garamond';font-size:2rem;color:#2b2115;">✦ 0 · I · II · III</span>
            </div>
            <span class="style-tag">Ảnh 2 &amp; 3 · Giấy Da Cổ Điển</span>
            <h3>Ấn Bản Vintage Hoài Cổ</h3>
            <p>Nền giấy da ngả vàng với nét khắc mực đen và sắc cam đất ấm áp từ The Fool, The Empress, Strength cho đến The Lovers và The World.</p>
          </article>

          <article class="style-card">
            <div class="style-swatch swatch-cups">
              <span style="font-family:'Cormorant Garamond';font-size:2rem;color:#2b2115;">🏆 Bộ Cốc (Cups)</span>
            </div>
            <span class="style-tag">Ảnh 5 · 14 Lá Bộ Cốc</span>
            <h3>Dòng Chảy Cảm Xúc &amp; Tình Cảm</h3>
            <p>Trọn bộ từ Ace of Cups đến King of Cups trên nền viền cổ điển, khắc họa hành trình của trái tim, sự kết nối, mơ mộng và chữa lành.</p>
          </article>

          <article class="style-card">
            <div class="style-swatch swatch-zen">
              <span style="font-family:'Cormorant Garamond';font-size:2rem;color:#1b2824;">☸ Bộ Tiền (Pentacles)</span>
            </div>
            <span class="style-tag">Ảnh 1 · Phong Cách Thiền Định</span>
            <h3>Bộ Tiền Á Đông &amp; Chánh Niệm</h3>
            <p>Lấy cảm hứng từ hình tượng tu sĩ, đài sen và bánh xe pháp luân (Ace đến King of Pentacles), kết nối giá trị vật chất với sự bình an nội tại.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- INTERACTIVE 3-CARD READING -->
    <section id="trai-bai">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Thực Hành Trực Giác</span>
          <h2>Trải Bài 3 Lá (3-Card Spread)</h2>
          <p>Hít thở sâu, nghĩ về một câu hỏi hoặc chủ đề bạn muốn soi chiếu, sau đó chọn 3 lá bài từ xấp bài bên dưới.</p>
        </div>

        <div class="reading-box">
          <div class="reading-controls">
            <select id="spreadType" class="spread-select" aria-label="Chọn kiểu trải bài">
              <option value="time">Quá Khứ — Hiện Tại — Tương Lai</option>
              <option value="mind">Tâm Trí — Cảm Xúc — Hành Động</option>
              <option value="situation">Tình Huống — Thử Thách — Lời Khuyên</option>
            </select>
            <button class="btn btn-gold" id="shuffleBtn">↻ Xào Lại Bộ Bài</button>
            <button class="btn btn-outline" id="autoPickBtn">✦ Chọn Ngẫu Nhiên 3 Lá</button>
          </div>

          <div class="deck-picker" id="deckPicker" aria-label="Chọn 3 lá bài"></div>

          <div class="slots-grid">
            <div class="slot" data-slot="0">
              <div class="slot-label" id="label-0">1. Quá Khứ</div>
              <div class="flip-card" id="flip-0">
                <div class="flip-inner">
                  <div class="flip-front"><div class="flip-front-frame"><span>Lá thứ 1</span><small>Chọn từ xấp bài</small></div></div>
                  <div class="flip-back" id="back-0"></div>
                </div>
              </div>
              <div class="slot-meaning" id="meaning-0">Hãy chọn lá bài đầu tiên để mở ra góc nhìn.</div>
            </div>

            <div class="slot" data-slot="1">
              <div class="slot-label" id="label-1">2. Hiện Tại</div>
              <div class="flip-card" id="flip-1">
                <div class="flip-inner">
                  <div class="flip-front"><div class="flip-front-frame"><span>Lá thứ 2</span><small>Chọn từ xấp bài</small></div></div>
                  <div class="flip-back" id="back-1"></div>
                </div>
              </div>
              <div class="slot-meaning" id="meaning-1">Lá thứ hai phản ánh năng lượng trung tâm lúc này.</div>
            </div>

            <div class="slot" data-slot="2">
              <div class="slot-label" id="label-2">3. Tương Lai</div>
              <div class="flip-card" id="flip-2">
                <div class="flip-inner">
                  <div class="flip-front"><div class="flip-front-frame"><span>Lá thứ 3</span><small>Chọn từ xấp bài</small></div></div>
                  <div class="flip-back" id="back-2"></div>
                </div>
              </div>
              <div class="slot-meaning" id="meaning-2">Lá thứ ba gợi mở hướng đi và thông điệp tổng kết.</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CARD LIBRARY -->
    <section id="thu-vien">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Cấu Trúc Bộ Bài Tarot</span>
          <h2>Thư Viện Các Lá Bài Tiêu Biểu</h2>
          <p>Nhấn vào bất kỳ lá bài nào để quan sát biểu tượng, thông điệp xuôi/ngược và câu hỏi tự vấn.</p>
        </div>

        <div class="filter-bar">
          <button class="filter-btn active" data-filter="all">Tất Cả</button>
          <button class="filter-btn" data-filter="major-classic">Ẩn Chính (Cổ Điển)</button>
          <button class="filter-btn" data-filter="major-vintage">Ẩn Chính (Giấy Da Vintage)</button>
          <button class="filter-btn" data-filter="cups">Bộ Cốc (Cups)</button>
          <button class="filter-btn" data-filter="pentacles">Bộ Tiền Thiền (Pentacles)</button>
        </div>

        <div class="cards-grid" id="cardsGrid"></div>
      </div>
    </section>

    <!-- WORKSHOP & FAQ (Inspired by the HTML file) -->
    <section id="workshop">
      <div class="container">
        <div class="section-head">
          <span class="eyebrow">Học Tarot Cho Người Mới</span>
          <h2>Workshop Thực Hành &amp; Giải Đáp</h2>
          <p>Trải nghiệm học Tarot thực tế, gần gũi và không áp lực — tập trung vào trực giác, biểu tượng và đạo đức đọc bài.</p>
        </div>

        <div class="workshop-grid">
          <div class="workshop-panel">
            <span class="style-tag">Lộ trình Workshop 3 Giờ</span>
            <h3 style="font-size:2rem;color:#fff6e0;margin:6px 0 10px;">Đọc Bài Tarot Bằng Trực Giác</h3>
            <p style="color:var(--text-muted);font-size:0.94rem;">
              Phù hợp cho người mới hoàn toàn, người yêu nghệ thuật biểu tượng và những ai muốn sử dụng Tarot như công cụ viết nhật ký (journaling) và tự thấu hiểu bản thân.
            </p>
            <ul class="workshop-list">
              <li>Lịch sử hình thành Tarot và sự phát triển qua các thời kỳ.</li>
              <li>Cấu trúc 78 lá: Bộ Ẩn Chính (Major Arcana) &amp; Bộ Ẩn Phụ (Minor Arcana).</li>
              <li>Phương pháp giải mã hình ảnh, màu sắc và kể chuyện mà không cần học vẹt.</li>
              <li>Kỹ thuật xây dựng trực giác, thực hành trải bài 3 lá cho bản thân &amp; bạn đồng hành.</li>
              <li>Nguyên tắc đạo đức và trách nhiệm khi đọc bài Tarot.</li>
            </ul>

            <h4 style="font-size:1.35rem;color:var(--gold-light);margin-bottom:8px;">Đăng ký giữ chỗ Workshop</h4>
            <form class="booking-form" id="workshopForm">
              <input type="text" placeholder="Họ và tên của bạn" required />
              <input type="email" placeholder="Email liên hệ" required />
              <select required>
                <option value="">Chọn buổi học (3 giờ)</option>
                <option>Thứ Bảy · 14:30 – 17:30 (Cơ bản cho người mới)</option>
                <option>Chủ Nhật · 09:30 – 12:30 (Thực hành Bộ Cốc &amp; Bộ Tiền)</option>
              </select>
              <button type="submit" class="btn btn-gold">Đăng Ký Tham Gia</button>
              <div class="booking-msg" id="bookingMsg">
                ✦ Cảm ơn bạn! Thông tin giữ chỗ workshop đã được ghi nhận. Bạn không cần mang bài riêng vì lớp đã chuẩn bị sẵn bộ bài thực hành.
              </div>
            </form>
          </div>

          <div class="workshop-panel">
            <span class="style-tag">Câu hỏi thường gặp (FAQ)</span>
            <h3 style="font-size:2rem;color:#fff6e0;margin:6px 0 14px;">Giải Đáp Cho Người Mới</h3>

            <div class="faq-item open">
              <button class="faq-q">Tarot có liên quan đến tôn giáo không? <span>+</span></button>
              <div class="faq-a">
                Không. Tarot không gắn liền với bất kỳ tôn giáo hay hệ thống tín ngưỡng nào. Đây là một hệ thống biểu tượng nghệ thuật thường được dùng để suy ngẫm, khơi nguồn sáng tạo, kết nối trực giác và thấu hiểu bản thân.
              </div>
            </div>

            <div class="faq-item">
              <button class="faq-q">Có nên dùng Tarot để quyết định các vấn đề hệ trọng? <span>+</span></button>
              <div class="faq-a">
                Tarot giúp bạn có thêm góc nhìn và sự phản chiếu nội tâm, nhưng không bao giờ nên thay thế tư duy thực tế, lời khuyên từ chuyên gia (y tế, pháp lý, tài chính) hay trách nhiệm cá nhân của bạn.
              </div>
            </div>

            <div class="faq-item">
              <button class="faq-q">Tôi có cần mua sẵn bộ bài Tarot riêng không? <span>+</span></button>
              <div class="faq-a">
                Không bắt buộc. Bạn có thể trải nghiệm trước ngay trên trang web này hoặc mượn bài tại buổi học để cảm nhận phong cách hình ảnh nào phù hợp nhất với mình (Cổ điển RWS, Vintage hay phong cách Thiền định).
              </div>
            </div>

            <div class="faq-item">
              <button class="faq-q">Làm sao nhớ hết ý nghĩa 78 lá bài? <span>+</span></button>
              <div class="faq-a">
                Bí quyết là học theo hệ thống: nắm 4 nguyên tố của Bộ Ẩn Phụ (Cốc = Nước/Cảm xúc, Tiền = Đất/Vật chất, Gậy = Lửa/Hành động, Kiếm = Khí/Tư duy), kết hợp quan sát biểu cảm nhân vật và bối cảnh trên lá bài.
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>✦ Ánh Trăng Tarot · Không gian chiêm nghiệm biểu tượng &amp; trực giác ✦</p>
      <p style="margin-top:6px;font-size:0.8rem;opacity:0.75;">Tarot dành cho sự tự nhận thức, sáng tạo và chiêm nghiệm cá nhân.</p>
    </div>
  </footer>

  <!-- MODAL -->
  <div class="modal-backdrop" id="cardModal" role="dialog" aria-modal="true">
    <div class="modal-card">
      <button class="modal-close" id="modalClose" aria-label="Đóng">&times;</button>
      <div class="card-art-frame" id="modalArt"></div>
      <div class="modal-info">
        <h3 id="modalTitle"></h3>
        <span class="modal-sub" id="modalSub"></span>
        <div class="modal-block"><strong>Biểu tượng nổi bật:</strong> <span id="modalSymbols"></span></div>
        <div class="modal-block"><strong>Ý nghĩa xuôi:</strong> <span id="modalUpright"></span></div>
        <div class="modal-block"><strong>Ý nghĩa ngược / Góc khuất:</strong> <span id="modalReversed"></span></div>
        <div class="modal-block"><strong>Câu hỏi trực giác:</strong> <em id="modalPrompt"></em></div>
      </div>
    </div>
  </div>

  <script>
    // Dữ liệu lá bài tổng hợp trực tiếp từ 5 hình ảnh của người dùng
    const TAROT_CARDS = [
      {
        id: 'fool',
        num: '0',
        name: 'The Fool',
        viName: 'Kẻ Khờ',
        category: 'major-vintage',
        styleLabel: 'Ấn Bản Giấy Da Vintage (Ảnh 3)',
        palette: { bg: '#e8d7b7', accent: '#c96f4b', sub: '#6b856b', ink: '#261e16' },
        motif: 'fool',
        symbols: 'Vách đá, mặt trời mọc, bông hồng trắng, chú chó nhỏ, tay nải hành lý.',
        upright: 'Khởi đầu mới đầy tự do, niềm tin vào hành trình phía trước, tinh thần cởi mở và sẵn sàng bước ra khỏi vùng an toàn.',
        reversed: 'Sự liều lĩnh thiếu chuẩn bị, do dự trước ngã rẽ mới hoặc nỗi sợ bị đánh giá.',
        prompt: 'Nếu không sợ thất bại, bước chân đầu tiên bạn muốn thực hiện hôm nay là gì?'
      },
      {
        id: 'magician',
        num: 'I',
        name: 'The Magician',
        viName: 'Nhà Ảo Thuật',
        category: 'major-classic',
        styleLabel: 'Rider-Waite Cổ Điển (Ảnh 3 & 4)',
        palette: { bg: '#f6d658', accent: '#c43b33', sub: '#3e7a47', ink: '#1f1b18' },
        motif: 'magician',
        symbols: 'Biểu tượng vô cực (∞), bàn thờ có đủ 4 bảo bối (Gậy, Cốc, Kiếm, Tiền), một tay chỉ trời, một tay chỉ đất.',
        upright: 'Bạn đã có đủ nguồn lực và kỹ năng trong tay. Đây là lúc biến ý tưởng thành hành động thực tế.',
        reversed: 'Năng lượng bị phân tán, nghi ngờ năng lực bản thân hoặc thiếu trung thực trong giao tiếp.',
        prompt: 'Bạn đang sở hữu công cụ hay tài năng nào mà mình chưa tận dụng hết?'
      },
      {
        id: 'high-priestess',
        num: 'II',
        name: 'The High Priestess',
        viName: 'Nữ Tư Tế',
        category: 'major-vintage',
        styleLabel: 'Ấn Bản Giấy Da Vintage (Ảnh 2 & 3)',
        palette: { bg: '#e6d3b1', accent: '#4e8a8e', sub: '#2b2520', ink: '#211c17' },
        motif: 'priestess',
        symbols: 'Hai cột B (Boaz) và J (Jachin), vầng trăng khuyết dưới chân, bức màn quả lựu, cuộn kinh TORA.',
        upright: 'Trực giác sắc bén, sự tĩnh lặng nội tâm, tri thức ẩn giấu. Hãy lắng nghe tiếng nói bên trong trước khi vội vàng hành động.',
        reversed: 'Bỏ qua linh cảm của bản thân, giữ bí mật gây áp lực hoặc quá phụ thuộc vào ồn ào bên ngoài.',
        prompt: 'Câu trả lời nào mà trực giác của bạn đã biết từ lâu nhưng lý trí vẫn còn phân vân?'
      },
      {
        id: 'empress',
        num: 'III',
        name: 'The Empress',
        viName: 'Nữ Hoàng',
        category: 'major-classic',
        styleLabel: 'Rider-Waite Cổ Điển (Ảnh 3 & 4)',
        palette: { bg: '#f5d45c', accent: '#c95c48', sub: '#497e4a', ink: '#211c17' },
        motif: 'empress',
        symbols: 'Vương miện 12 ngôi sao, biểu tượng sao Kim (♀), cánh đồng lúa mì, dòng suối và rừng cây.',
        upright: 'Sự trù phú, sáng tạo, nuôi dưỡng bản thân và các mối quan hệ. Thời điểm tốt để chăm sóc cơ thể và ươm mầm dự án.',
        reversed: 'Cạn kiệt năng lượng vì chăm lo cho người khác quá mức, tắc nghẽn cảm hứng sáng tạo.',
        prompt: 'Điều gì đang nuôi dưỡng tâm hồn bạn cảm thấy đủ đầy và bình yên nhất?'
      },
      {
        id: 'lovers',
        num: 'VI',
        name: 'The Lovers',
        viName: 'Tình Nhân',
        category: 'major-vintage',
        styleLabel: 'Ấn Bản Giấy Da Vintage (Ảnh 2 & 3)',
        palette: { bg: '#e8d4b2', accent: '#c66847', sub: '#5b7a53', ink: '#231b15' },
        motif: 'lovers',
        symbols: 'Thiên thần Raphael tỏa sáng trên mây, hai người đứng trước cây tri thức và cây lửa, ngọn núi phía sau.',
        upright: 'Sự hòa hợp sâu sắc, lựa chọn xuất phát từ trái tim và giá trị sống chân thật, kết nối lứa đôi hoặc hợp tác ăn ý.',
        reversed: 'Mâu thuẫn nội tâm, chần chừ trước một quyết định quan trọng hoặc mất cân bằng trong mối quan hệ.',
        prompt: 'Lựa chọn nào phản ánh đúng con người thật và giá trị cốt lõi của bạn?'
      },
      {
        id: 'strength',
        num: 'VIII',
        name: 'Strength',
        viName: 'Sức Mạnh',
        category: 'major-vintage',
        styleLabel: 'Ấn Bản Giấy Da Vintage (Ảnh 3 & 4)',
        palette: { bg: '#edd9b8', accent: '#c76145', sub: '#597b5d', ink: '#231c17' },
        motif: 'strength',
        symbols: 'Người phụ nữ mặc áo trắng dịu dàng khép miệng sư tử đỏ, dấu vô cực trên đầu, vòng hoa.',
        upright: 'Sức mạnh đích thực đến từ sự dịu dàng, lòng trắc ẩn và khả năng làm chủ cảm xúc thay vì dùng vũ lực.',
        reversed: 'Mất kiên nhẫn, tự ti hoặc để nỗi sợ và cơn giận dẫn dắt phản ứng.',
        prompt: 'Bạn có thể đối xử dịu dàng hơn với phần yếu đuối nào trong chính mình hôm nay?'
      },
      {
        id: 'wheel',
        num: 'X',
        name: 'Wheel of Fortune',
        viName: 'Bánh Xe Số Phận',
        category: 'major-classic',
        styleLabel: 'Rider-Waite Cổ Điển (Ảnh 2 & 4)',
        palette: { bg: '#84b7d9', accent: '#d1782c', sub: '#e8c448', ink: '#1e1915' },
        motif: 'wheel',
        symbols: 'Bánh xe khắc chữ TARO/ROTA và ký hiệu giả kim, bốn sinh vật có cánh ở bốn góc đang đọc sách.',
        upright: 'Bước ngoặt vận mệnh, chu kỳ mới đang xoay chuyển. Hãy linh hoạt đón nhận thay đổi vì dòng chảy đang ủng hộ bạn.',
        reversed: 'Cảm giác trì trệ hoặc cố gắng kiểm soát những yếu tố nằm ngoài tầm tay.',
        prompt: 'Thay đổi nào đang gõ cửa cuộc sống bạn và bạn muốn đón nhận nó với tâm thế nào?'
      },
      {
        id: 'star',
        num: 'XVII',
        name: 'The Star',
        viName: 'Ngôi Sao',
        category: 'major-classic',
        styleLabel: 'Rider-Waite Cổ Điển (Ảnh 2 & 4)',
        palette: { bg: '#85c4b8', accent: '#f1cc3e', sub: '#3d748f', ink: '#1a2024' },
        motif: 'star',
        symbols: 'Ngôi sao lớn 8 cánh cùng 7 ngôi sao nhỏ, cô gái rót nước xuống mặt hồ và đất liền.',
        upright: 'Hy vọng, sự chữa lành sau giông bão, cảm hứng thanh khiết và niềm tin vào tương lai tươi sáng.',
        reversed: 'Mất phương hướng tạm thời, hoài nghi ước mơ hoặc quên chăm sóc tinh thần.',
        prompt: 'Ánh sáng hy vọng nhỏ bé nào vẫn luôn lấp lánh bên trong bạn ngay cả lúc khó khăn?'
      },
      {
        id: 'moon',
        num: 'XVIII',
        name: 'The Moon',
        viName: 'Mặt Trăng',
        category: 'major-classic',
        styleLabel: 'Rider-Waite Cổ Điển (Ảnh 2 & 4)',
        palette: { bg: '#73b3a5', accent: '#f0ca43', sub: '#995342', ink: '#1c1d22' },
        motif: 'moon',
        symbols: 'Mặt trăng mang gương mặt suy tư, hai tòa tháp, con đường quanh co, chó nhà, chó sói và tôm hùm bước lên từ mặt nước.',
        upright: 'Thế giới tiềm thức, giấc mơ, những điều chưa rõ ràng. Đừng vội kết luận theo nỗi sợ; hãy đi chậm và quan sát trực giác.',
        reversed: 'Màn sương ảo giác dần tan, sự thật được phơi bày hoặc giải phóng nỗi bất an thầm kín.',
        prompt: 'Điều gì đang khiến bạn lo âu nhưng thực chất chỉ là bóng mờ của trí tưởng tượng?'
      },
      {
        id: 'sun',
        num: 'XIX',
        name: 'The Sun',
        viName: 'Mặt Trời',
        category: 'major-classic',
        styleLabel: 'Rider-Waite Cổ Điển (Ảnh 2 & 4)',
        palette: { bg: '#f4dc51', accent: '#d65336', sub: '#7db458', ink: '#211a14' },
        motif: 'sun',
        symbols: 'Mặt trời rạng rỡ với 21 tia sáng, đứa trẻ cưỡi ngựa trắng tung bay lá cờ đỏ, hoa hướng dương.',
        upright: 'Niềm vui thuần khiết, thành công rực rỡ, sự minh bạch và nguồn sinh lực dồi dào.',
        reversed: 'Thành công đến chậm hơn dự kiến hoặc cái tôi che lấp niềm vui giản dị.',
        prompt: 'Khoảnh khắc nào gần đây khiến bạn cảm thấy hồn nhiên và rạng rỡ nhất?'
      },
      {
        id: 'world',
        num: 'XXI',
        name: 'The World',
        viName: 'Thế Giới',
        category: 'major-vintage',
        styleLabel: 'Ấn Bản Giấy Da Vintage (Ảnh 2)',
        palette: { bg: '#e3cfa9', accent: '#4f7a5a', sub: '#a64d3b', ink: '#211b15' },
        motif: 'world',
        symbols: 'Vòng nguyệt quế khép kín, vũ công cầm hai cây đũa, bốn biểu tượng cố định ở bốn góc.',
        upright: 'Sự trọn vẹn, hoàn thành một chu kỳ lớn, thành tựu viên mãn và sẵn sàng bước lên tầm cao mới.',
        reversed: 'Còn một mảnh ghép nhỏ chưa khép lại, cần hoàn tất việc dang dở trước khi chuyển sang chương mới.',
        prompt: 'Hành trình nào trong cuộc sống bạn xứng đáng ăn mừng vì đã đi tới đích?'
      },
      {
        id: 'ace-cups',
        num: 'Ace',
        name: 'Ace of Cups',
        viName: 'Át Cốc',
        category: 'cups',
        styleLabel: 'Bộ Cốc Cổ Điển (Ảnh 5)',
        palette: { bg: '#e9dcc2', accent: '#c99335', sub: '#5b828e', ink: '#262018' },
        motif: 'cup',
        symbols: 'Bàn tay nâng chiếc cốc vàng tràn 5 dòng nước, chim bồ câu trắng, mặt hồ nở hoa sen.',
        upright: 'Khởi đầu mới của tình yêu, cảm xúc thuần khiết, trực giác tuôn trào và sự mở lòng đón nhận hạnh phúc.',
        reversed: 'Cảm xúc bị kìm nén, khép lòng vì tổn thương cũ.',
        prompt: 'Bạn đang sẵn sàng mở trái tim mình để đón nhận nguồn cảm hứng hay tình cảm nào?'
      },
      {
        id: 'two-cups',
        num: 'II',
        name: 'Two of Cups',
        viName: 'Hai Cốc',
        category: 'cups',
        styleLabel: 'Bộ Cốc Cổ Điển (Ảnh 5)',
        palette: { bg: '#e8dabf', accent: '#b76c3f', sub: '#697c6b', ink: '#251e18' },
        motif: 'twocups',
        symbols: 'Hai người nâng cốc trao nhau lời hẹn ước, phía trên là biểu tượng trượng Hermes có cánh và đầu sư tử.',
        upright: 'Sự đồng điệu tâm hồn, đối tác bình đẳng, tình cảm đôi lứa hoặc tình bạn chân thành dựa trên sự tôn trọng.',
        reversed: 'Hiểu lầm trong giao tiếp, mất cân bằng giữa cho và nhận.',
        prompt: 'Mối quan hệ nào hiện tại xứng đáng được bạn lắng nghe và trân trọng hơn?'
      },
      {
        id: 'ten-cups',
        num: 'X',
        name: 'Ten of Cups',
        viName: 'Mười Cốc',
        category: 'cups',
        styleLabel: 'Bộ Cốc Cổ Điển (Ảnh 5)',
        palette: { bg: '#ebdcb9', accent: '#c88836', sub: '#54826e', ink: '#251f18' },
        motif: 'rainbowcups',
        symbols: 'Cầu vồng 10 chiếc cốc vắt ngang bầu trời, gia đình ôm nhau hướng về mái ấm bình yên.',
        upright: 'Hạnh phúc viên mãn, sự hòa thuận trong gia đình và cảm giác thuộc về nơi bình yên nhất.',
        reversed: 'Kỳ vọng quá cao về sự hoàn hảo làm lu mờ niềm vui hiện có.',
        prompt: 'Hình ảnh "mái ấm bình yên" đối với bạn ở thời điểm này trông như thế nào?'
      },
      {
        id: 'ace-pentacles',
        num: 'Ace',
        name: 'Ace of Pentacles',
        viName: 'Át Tiền Thiền Định',
        category: 'pentacles',
        styleLabel: 'Bộ Tiền Phong Cách Thiền (Ảnh 1)',
        palette: { bg: '#8db4c9', accent: '#e0bc4a', sub: '#d1783c', ink: '#1d2426' },
        motif: 'zen-ace',
        symbols: 'Đồng xu vàng rạng rỡ ánh hào quang, hình tượng giác ngộ thanh tịnh, nền trời xanh an lạc.',
        upright: 'Cơ hội mới về tài chính, công việc hoặc sức khỏe. Hạt giống thịnh vượng cần được gieo bằng tâm thế vững chãi.',
        reversed: 'Cơ hội bị trì hoãn hoặc thiếu kế hoạch thực tế để hiện thực hóa ý tưởng.',
        prompt: 'Hạt giống thực tế nào (công việc, kỹ năng, thói quen) bạn muốn gieo trồng ngay bây giờ?'
      },
      {
        id: 'nine-pentacles',
        num: 'IX',
        name: 'Nine of Pentacles',
        viName: 'Chín Tiền Thiền Định',
        category: 'pentacles',
        styleLabel: 'Bộ Tiền Phong Cách Thiền (Ảnh 1)',
        palette: { bg: '#95bdcf', accent: '#e2bd4c', sub: '#c95c48', ink: '#1d2324' },
        motif: 'zen-nine',
        symbols: 'Vị tu sĩ an nhiên ngồi thiền dưới vòm hào quang hoa sen, xung quanh là 9 đồng xu vàng cân đối.',
        upright: 'Sự tự chủ tài chính, tận hưởng thành quả lao động trong thanh thản, biết đủ và trân trọng giá trị bản thân.',
        reversed: 'Làm việc quá sức quên tận hưởng, hoặc phụ thuộc vào sự công nhận từ bên ngoài.',
        prompt: 'Bạn đã dành đủ thời gian để ghi nhận và tự thưởng cho những nỗ lực của chính mình chưa?'
      },
      {
        id: 'king-pentacles',
        num: 'King',
        name: 'King of Pentacles',
        viName: 'Vua Tiền Thiền Định',
        category: 'pentacles',
        styleLabel: 'Bộ Tiền Phong Cách Thiền (Ảnh 1)',
        palette: { bg: '#a399c7', accent: '#e2bd48', sub: '#c45b3e', ink: '#1f1c26' },
        motif: 'zen-king',
        symbols: 'Bậc thầy an tọa trên đài sen, vòng tròn hào quang rực rỡ, đồng xu bảo hộ phía trên.',
        upright: 'Sự vững vàng, đáng tin cậy, thịnh vượng bền vững và khả năng dẫn dắt người khác bằng sự điềm tĩnh.',
        reversed: 'Quá cố chấp với lối mòn cũ hoặc đặt nặng vật chất hơn sự bình an.',
        prompt: 'Làm thế nào bạn có thể xây dựng sự ổn định mà vẫn giữ được trái tim rộng mở?'
      }
    ];

    // Hàm dựng SVG minh họa riêng cho từng lá bài theo phong cách từ 5 hình ảnh
    function renderCardSVG(card) {
      const p = card.palette;
      const motifs = {
        fool: `<circle cx="150" cy="48" r="22" fill="#e59d3c" opacity="0.9"/>
               <path d="M25 220 L85 180 L105 220 Z" fill="${p.sub}" opacity="0.6"/>
               <circle cx="95" cy="110" r="14" fill="${p.accent}"/>
               <path d="M95 124 L95 185 M95 140 L62 125 M95 140 L128 128 M95 185 L78 220 M95 185 L112 215" stroke="${p.ink}" stroke-width="4" stroke-linecap="round"/>
               <line x1="55" y1="120" x2="135" y2="105" stroke="${p.ink}" stroke-width="2.5"/>
               <circle cx="52" cy="122" r="8" fill="${p.accent}"/>`,
        magician: `<path d="M72 52 C80 42, 95 42, 100 52 C105 62, 120 62, 128 52 C120 42, 105 42, 100 52 C95 62, 80 62, 72 52 Z" fill="none" stroke="${p.ink}" stroke-width="2.5"/>
                   <circle cx="100" cy="88" r="13" fill="#fff5d6" stroke="${p.ink}" stroke-width="2"/>
                   <path d="M76 185 L100 105 L124 185 Z" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>
                   <line x1="100" y1="118" x2="128" y2="75" stroke="${p.ink}" stroke-width="3" stroke-linecap="round"/>
                   <line x1="100" y1="125" x2="72" y2="165" stroke="${p.ink}" stroke-width="3" stroke-linecap="round"/>
                   <rect x="45" y="188" width="110" height="10" fill="#8b5a2b" stroke="${p.ink}" stroke-width="1.5"/>
                   <circle cx="70" cy="180" r="6" fill="#d4af37"/><polygon points="100,172 106,186 94,186" fill="#3a7ca5"/>`,
        priestess: `<rect x="26" y="42" width="22" height="175" fill="#1f1b18"/>
                    <rect x="152" y="42" width="22" height="175" fill="#d8ccb4" stroke="${p.ink}" stroke-width="1.5"/>
                    <text x="37" y="135" fill="#e6d3b1" font-size="14" text-anchor="middle" font-family="serif">B</text>
                    <text x="163" y="135" fill="#211c17" font-size="14" text-anchor="middle" font-family="serif">J</text>
                    <circle cx="100" cy="86" r="14" fill="#fff6df" stroke="${p.ink}" stroke-width="2"/>
                    <path d="M74 202 L100 104 L126 202 Z" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>
                    <path d="M78 212 Q100 226 122 212 Q100 218 78 212 Z" fill="#f3c94c" stroke="${p.ink}" stroke-width="1.5"/>`,
        empress: `<path d="M35 215 Q100 175 165 215 L165 235 L35 235 Z" fill="${p.sub}" opacity="0.8"/>
                  <circle cx="100" cy="82" r="15" fill="#ffe6bf" stroke="${p.ink}" stroke-width="2"/>
                  <path d="M68 195 Q100 105 132 195 Z" fill="${p.accent}" opacity="0.85" stroke="${p.ink}" stroke-width="2"/>
                  <circle cx="65" cy="185" r="15" fill="#f5ead4" stroke="${p.ink}" stroke-width="1.5"/>
                  <circle cx="65" cy="182" r="5" fill="none" stroke="${p.ink}" stroke-width="1.5"/>
                  <line x1="65" y1="187" x2="65" y2="196" stroke="${p.ink}" stroke-width="1.5"/>`,
        lovers: `<circle cx="100" cy="58" r="24" fill="#e89c3b" opacity="0.85"/>
                 <path d="M55 82 Q100 50 145 82 Q100 96 55 82 Z" fill="${p.accent}" opacity="0.75"/>
                 <circle cx="68" cy="138" r="10" fill="#f7dec0" stroke="${p.ink}" stroke-width="1.5"/>
                 <path d="M68 148 L68 205" stroke="${p.ink}" stroke-width="8" stroke-linecap="round"/>
                 <circle cx="132" cy="138" r="10" fill="#f7dec0" stroke="${p.ink}" stroke-width="1.5"/>
                 <path d="M132 148 L132 205" stroke="${p.ink}" stroke-width="8" stroke-linecap="round"/>
                 <polygon points="75,215 100,175 125,215" fill="${p.accent}" opacity="0.65"/>`,
        strength: `<path d="M72 48 C80 38, 95 38, 100 48 C105 58, 120 58, 128 48 C120 38, 105 38, 100 48 C95 58, 80 58, 72 48 Z" fill="none" stroke="${p.ink}" stroke-width="2"/>
                   <circle cx="88" cy="92" r="13" fill="#fff3dc" stroke="${p.ink}" stroke-width="1.8"/>
                   <path d="M70 205 L88 108 L106 205 Z" fill="#fffaf0" stroke="${p.ink}" stroke-width="1.8"/>
                   <ellipse cx="122" cy="176" rx="34" ry="24" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>
                   <circle cx="102" cy="158" r="17" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>`,
        wheel: `<circle cx="100" cy="130" r="56" fill="${p.accent}" stroke="${p.ink}" stroke-width="3"/>
                <circle cx="100" cy="130" r="36" fill="${p.sub}" stroke="${p.ink}" stroke-width="2"/>
                <line x1="100" y1="74" x2="100" y2="186" stroke="${p.ink}" stroke-width="2"/>
                <line x1="44" y1="130" x2="156" y2="130" stroke="${p.ink}" stroke-width="2"/>
                <line x1="60" y1="90" x2="140" y2="170" stroke="${p.ink}" stroke-width="1.5"/>
                <line x1="140" y1="90" x2="60" y2="170" stroke="${p.ink}" stroke-width="1.5"/>
                <circle cx="38" cy="54" r="10" fill="#f3d46b"/><circle cx="162" cy="54" r="10" fill="#f3d46b"/>
                <circle cx="38" cy="206" r="10" fill="#f3d46b"/><circle cx="162" cy="206" r="10" fill="#f3d46b"/>`,
        star: `<polygon points="100,45 108,74 136,74 113,90 122,118 100,101 78,118 87,90 64,74 92,74" fill="${p.accent}" stroke="${p.ink}" stroke-width="1.5"/>
               <circle cx="46" cy="55" r="4" fill="#fff"/><circle cx="154" cy="58" r="4" fill="#fff"/>
               <circle cx="52" cy="98" r="3.5" fill="#fff"/><circle cx="148" cy="100" r="3.5" fill="#fff"/>
               <path d="M25 205 Q100 185 175 205 L175 235 L25 235 Z" fill="${p.sub}" opacity="0.8"/>
               <circle cx="100" cy="150" r="11" fill="#f4d5b6" stroke="${p.ink}" stroke-width="1.5"/>
               <path d="M100 162 L85 190 M100 168 L124 185" stroke="${p.ink}" stroke-width="4" stroke-linecap="round"/>`,
        moon: `<circle cx="100" cy="76" r="30" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>
               <path d="M108 50 A26 26 0 1 0 108 102 A19 22 0 1 1 108 50 Z" fill="#fff5cc"/>
               <rect x="28" y="118" width="22" height="58" fill="#d8cdb8" stroke="${p.ink}" stroke-width="1.5"/>
               <rect x="150" y="118" width="22" height="58" fill="#d8cdb8" stroke="${p.ink}" stroke-width="1.5"/>
               <path d="M92 225 Q108 180 100 140" fill="none" stroke="#e4cfa3" stroke-width="12"/>
               <circle cx="66" cy="186" r="9" fill="${p.sub}"/><circle cx="134" cy="186" r="9" fill="#d9a54c"/>`,
        sun: `<circle cx="100" cy="82" r="32" fill="#f7b731" stroke="${p.ink}" stroke-width="2"/>
              <g stroke="${p.accent}" stroke-width="2.5">
                <line x1="100" y1="34" x2="100" y2="46"/><line x1="100" y1="118" x2="100" y2="130"/>
                <line x1="52" y1="82" x2="64" y2="82"/><line x1="136" y1="82" x2="148" y2="82"/>
                <line x1="66" y1="48" x2="75" y2="57"/><line x1="125" y1="107" x2="134" y2="116"/>
                <line x1="134" y1="48" x2="125" y2="57"/><line x1="75" y1="107" x2="66" y2="116"/>
              </g>
              <ellipse cx="100" cy="188" rx="40" ry="24" fill="#fff" stroke="${p.ink}" stroke-width="2"/>
              <circle cx="96" cy="148" r="10" fill="#f7dec0" stroke="${p.ink}" stroke-width="1.5"/>
              <path d="M115 142 Q155 120 162 175 Q138 175 115 142 Z" fill="${p.accent}"/>`,
        world: `<ellipse cx="100" cy="130" rx="50" ry="72" fill="none" stroke="${p.accent}" stroke-width="10" stroke-dasharray="6 3"/>
                <circle cx="100" cy="96" r="11" fill="#f7dec0" stroke="${p.ink}" stroke-width="1.5"/>
                <path d="M100 108 L100 156 L86 178 M100 156 L114 176 M80 124 L120 124" stroke="${p.ink}" stroke-width="4" stroke-linecap="round"/>
                <circle cx="38" cy="52" r="10" fill="${p.sub}" opacity="0.8"/><circle cx="162" cy="52" r="10" fill="${p.sub}" opacity="0.8"/>
                <circle cx="38" cy="208" r="10" fill="${p.sub}" opacity="0.8"/><circle cx="162" cy="208" r="10" fill="${p.sub}" opacity="0.8"/>`,
        cup: `<path d="M72 86 L128 86 L116 140 Q100 155 84 140 Z" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>
              <rect x="94" y="144" width="12" height="32" fill="${p.accent}" stroke="${p.ink}" stroke-width="1.5"/>
              <ellipse cx="100" cy="180" rx="26" ry="7" fill="${p.accent}" stroke="${p.ink}" stroke-width="1.5"/>
              <path d="M85 86 Q72 135 64 195 M100 86 L100 198 M115 86 Q128 135 136 195" fill="none" stroke="${p.sub}" stroke-width="3"/>
              <circle cx="100" cy="60" r="10" fill="#fff" stroke="${p.ink}" stroke-width="1.5"/>`,
        twocups: `<path d="M52 124 L74 124 L69 144 L57 144 Z" fill="${p.accent}" stroke="${p.ink}" stroke-width="1.5"/>
                  <path d="M126 124 L148 124 L143 144 L131 144 Z" fill="${p.accent}" stroke="${p.ink}" stroke-width="1.5"/>
                  <circle cx="52" cy="96" r="10" fill="#f2d6b3" stroke="${p.ink}" stroke-width="1.5"/>
                  <path d="M40 196 L52 108 L64 196 Z" fill="${p.sub}" stroke="${p.ink}" stroke-width="1.5"/>
                  <circle cx="148" cy="96" r="10" fill="#f2d6b3" stroke="${p.ink}" stroke-width="1.5"/>
                  <path d="M136 196 L148 108 L160 196 Z" fill="${p.accent}" stroke="${p.ink}" stroke-width="1.5"/>
                  <circle cx="100" cy="64" r="12" fill="${p.accent}" opacity="0.8"/>`,
        rainbowcups: `<path d="M34 125 A66 56 0 0 1 166 125" fill="none" stroke="${p.accent}" stroke-width="12" opacity="0.7"/>
                      <path d="M46 125 A54 44 0 0 1 154 125" fill="none" stroke="${p.sub}" stroke-width="6" opacity="0.7"/>
                      <circle cx="62" cy="90" r="5" fill="${p.accent}"/><circle cx="100" cy="72" r="5" fill="${p.accent}"/><circle cx="138" cy="90" r="5" fill="${p.accent}"/>
                      <circle cx="88" cy="162" r="9" fill="#f2d6b3"/><circle cx="112" cy="162" r="9" fill="#f2d6b3"/>
                      <path d="M76 205 L88 172 L100 205 Z" fill="${p.sub}"/><path d="M100 205 L112 172 L124 205 Z" fill="${p.accent}"/>`,
        'zen-ace': `<circle cx="100" cy="116" r="48" fill="${p.accent}" opacity="0.35"/>
                    <circle cx="100" cy="116" r="32" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>
                    <circle cx="100" cy="116" r="12" fill="none" stroke="${p.ink}" stroke-width="2"/>
                    <ellipse cx="100" cy="196" rx="44" ry="12" fill="#e89cb0" stroke="${p.ink}" stroke-width="1.5"/>
                    <circle cx="100" cy="196" r="10" fill="${p.accent}" stroke="${p.ink}" stroke-width="1.5"/>`,
        'zen-nine': `<circle cx="100" cy="148" r="36" fill="#f2d7e3" opacity="0.7"/>
                     <circle cx="100" cy="130" r="12" fill="#f4d5b6" stroke="${p.ink}" stroke-width="1.5"/>
                     <path d="M72 195 Q100 140 128 195 Z" fill="${p.sub}" stroke="${p.ink}" stroke-width="1.8"/>
                     <g fill="${p.accent}" stroke="${p.ink}" stroke-width="1.2">
                       <circle cx="48" cy="54" r="10"/><circle cx="76" cy="54" r="10"/><circle cx="48" cy="82" r="10"/>
                       <circle cx="76" cy="82" r="10"/><circle cx="48" cy="110" r="10"/><circle cx="76" cy="110" r="10"/>
                       <circle cx="148" cy="60" r="10"/><circle cx="148" cy="90" r="10"/><circle cx="148" cy="120" r="10"/>
                     </g>`,
        'zen-king': `<circle cx="100" cy="136" r="46" fill="${p.sub}" opacity="0.8" stroke="${p.accent}" stroke-width="3"/>
                     <circle cx="100" cy="62" r="15" fill="${p.accent}" stroke="${p.ink}" stroke-width="2"/>
                     <circle cx="100" cy="116" r="12" fill="#f4d5b6" stroke="${p.ink}" stroke-width="1.5"/>
                     <path d="M70 182 Q100 128 130 182 Z" fill="${p.sub}" stroke="${p.ink}" stroke-width="1.8"/>
                     <ellipse cx="100" cy="192" rx="48" ry="13" fill="#e78aa8" stroke="${p.ink}" stroke-width="1.5"/>`
      };

      return `
        <svg viewBox="0 0 200 310" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <rect width="200" height="310" fill="${p.bg}"/>
          <rect x="10" y="10" width="180" height="290" rx="6" fill="none" stroke="${p.ink}" stroke-width="1.8"/>
          <rect x="15" y="15" width="170" height="280" rx="4" fill="none" stroke="${p.ink}" stroke-width="0.8" opacity="0.6"/>
          <text x="100" y="34" text-anchor="middle" font-family="Cormorant Garamond, serif" font-size="14" font-weight="700" fill="${p.ink}">${card.num}</text>
          ${motifs[card.motif] || ''}
          <rect x="16" y="254" width="168" height="36" fill="rgba(255,250,240,0.85)" stroke="${p.ink}" stroke-width="1"/>
          <text x="100" y="271" text-anchor="middle" font-family="Cormorant Garamond, serif" font-size="13.5" font-weight="700" fill="${p.ink}">${card.name.toUpperCase()}</text>
          <text x="100" y="284" text-anchor="middle" font-family="Be Vietnam Pro, sans-serif" font-size="8.5" fill="${p.ink}" opacity="0.78">${card.viName}</text>
        </svg>
      `;
    }

    // Populate Hero Fan Cards
    const heroIds = ['moon', 'magician', 'ace-pentacles'];
    document.querySelectorAll('.fan-card').forEach((el, idx) => {
      const card = TAROT_CARDS.find(c => c.id === heroIds[idx]);
      if (card) el.innerHTML = renderCardSVG(card);
    });

    // Populate Card Library
    const cardsGrid = document.getElementById('cardsGrid');
    function renderLibrary(filter = 'all') {
      const list = filter === 'all' ? TAROT_CARDS : TAROT_CARDS.filter(c => c.category === filter);
      cardsGrid.innerHTML = list.map(card => `
        <article class="tarot-item" onclick="openModalById('${card.id}')">
          <div class="card-art-frame">${renderCardSVG(card)}</div>
          <div class="tarot-item-meta">
            <span>${card.styleLabel}</span>
            <h3>${card.viName}</h3>
          </div>
        </article>
      `).join('');
    }
    renderLibrary();

    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        renderLibrary(btn.dataset.filter);
      });
    });

    // Modal Logic
    const modal = document.getElementById('cardModal');
    function openModalById(id) {
      const card = TAROT_CARDS.find(c => c.id === id);
      if (!card) return;
      document.getElementById('modalArt').innerHTML = renderCardSVG(card);
      document.getElementById('modalTitle').textContent = `${card.name} (${card.viName})`;
      document.getElementById('modalSub').textContent = card.styleLabel;
      document.getElementById('modalSymbols').textContent = card.symbols;
      document.getElementById('modalUpright').textContent = card.upright;
      document.getElementById('modalReversed').textContent = card.reversed;
      document.getElementById('modalPrompt').textContent = `"${card.prompt}"`;
      modal.classList.add('open');
    }

    document.getElementById('modalClose').onclick = () => modal.classList.remove('open');
    modal.onclick = (e) => { if (e.target === modal) modal.classList.remove('open'); };

    // Interactive 3-Card Reading Logic
    const SPREAD_LABELS = {
      time: ['1. Quá Khứ', '2. Hiện Tại', '3. Tương Lai'],
      mind: ['1. Tâm Trí', '2. Cảm Xúc', '3. Hành Động'],
      situation: ['1. Tình Huống', '2. Thử Thách', '3. Lời Khuyên']
    };

    const spreadSelect = document.getElementById('spreadType');
    spreadSelect.addEventListener('change', () => {
      const labels = SPREAD_LABELS[spreadSelect.value];
      labels.forEach((txt, i) => document.getElementById(`label-${i}`).textContent = txt);
    });

    let shuffledDeck = [];
    let pickedCount = 0;

    function initDeck() {
      shuffledDeck = [...TAROT_CARDS].sort(() => Math.random() - 0.5).slice(0, 12);
      pickedCount = 0;

      for (let i = 0; i < 3; i++) {
        const flip = document.getElementById(`flip-${i}`);
        flip.classList.remove('flipped');
        const back = document.getElementById(`back-${i}`);
        back.classList.remove('reversed');
        back.innerHTML = '';
        document.getElementById(`meaning-${i}`).innerHTML =
          i === 0 ? 'Hãy chọn lá bài đầu tiên để mở ra góc nhìn.' :
          i === 1 ? 'Lá thứ hai phản ánh năng lượng trung tâm lúc này.' :
                    'Lá thứ ba gợi mở hướng đi và thông điệp tổng kết.';
      }

      const picker = document.getElementById('deckPicker');
      picker.innerHTML = shuffledDeck.map((_, idx) =>
        `<div class="mini-back" data-idx="${idx}" title="Nhấn để chọn lá bài"></div>`
      ).join('');

      picker.querySelectorAll('.mini-back').forEach(el => {
        el.addEventListener('click', () => pickCard(parseInt(el.dataset.idx), el));
      });
    }

    function pickCard(idx, el) {
      if (pickedCount >= 3 || el.classList.contains('picked')) return;
      el.classList.add('picked');

      const slot = pickedCount;
      pickedCount++;

      const card = shuffledDeck[idx];
      const isReversed = Math.random() < 0.28;

      const back = document.getElementById(`back-${slot}`);
      back.innerHTML = renderCardSVG(card);
      if (isReversed) back.classList.add('reversed');

      setTimeout(() => {
        document.getElementById(`flip-${slot}`).classList.add('flipped');
      }, 120);

      document.getElementById(`meaning-${slot}`).innerHTML = `
        <span class="orientation-pill">${isReversed ? 'Lá Ngược ↻' : 'Lá Xuôi ↑'}</span>
        <h4>${card.viName} (${card.name})</h4>
        <p>${isReversed ? card.reversed : card.upright}</p>
        <p style="margin-top:8px;color:var(--gold-light);font-style:italic;">“${card.prompt}”</p>
      `;
    }

    document.getElementById('shuffleBtn').addEventListener('click', initDeck);
    document.getElementById('autoPickBtn').addEventListener('click', () => {
      initDeck();
      const backs = Array.from(document.querySelectorAll('.mini-back'));
      const picks = [0, 4, 9];
      picks.forEach((pIdx, step) => {
        setTimeout(() => pickCard(pIdx, backs[pIdx]), step * 260);
      });
    });

    initDeck();

    // FAQ Accordion
    document.querySelectorAll('.faq-q').forEach(btn => {
      btn.addEventListener('click', () => {
        const item = btn.parentElement;
        item.classList.toggle('open');
      });
    });

    // Mock Workshop Form
    document.getElementById('workshopForm').addEventListener('submit', (e) => {
      e.preventDefault();
      document.getElementById('bookingMsg').style.display = 'block';
      e.target.reset();
    });
  </script>
</body>
</html>
