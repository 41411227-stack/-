<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>深海微光 Abyssal Glow — 互動式深海生物發光圖鑑</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Space+Grotesk:wght@400;500;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="styles.css" />
</head>
<body data-zone="sunlight">
  <!-- 動態深海粒子與生物發光畫布 -->
  <canvas id="abyss-canvas" aria-hidden="true"></canvas>

  <!-- UV / 探照燈游標光暈層 -->
  <div id="cursor-glow" aria-hidden="true"></div>

  <!-- 頂部導覽列 -->
  <header class="topbar">
    <div class="brand">
      <span class="brand-dot"></span>
      <span class="brand-name">ABYSSAL GLOW</span>
      <span class="brand-sub">深海微光探索站</span>
    </div>

    <div class="controls-bar">
      <button id="uv-toggle" class="control-btn" type="button" aria-pressed="false" title="切換紫外線生物螢光模式">
        <span class="btn-indicator"></span>
        <span>UV 螢光模式</span>
      </button>
      <button id="pulse-btn" class="control-btn accent" type="button" title="釋放聲納與生物發光脈衝">
        <span>⚡ 釋放發光脈衝</span>
      </button>
    </div>
  </header>

  <!-- 右側即時深度儀表板 -->
  <aside class="depth-hud" aria-label="深海深度與環境儀表板">
    <div class="hud-header">TELEMETRY</div>
    <div class="hud-metric">
      <span class="hud-label">目前深度</span>
      <span id="hud-depth" class="hud-value">0 m</span>
    </div>
    <div class="hud-metric">
      <span class="hud-label">水壓</span>
      <span id="hud-pressure" class="hud-value">1.0 ATM</span>
    </div>
    <div class="hud-metric">
      <span class="hud-label">水溫</span>
      <span id="hud-temp" class="hud-value">24.0 °C</span>
    </div>
    <div class="hud-metric">
      <span class="hud-label">生態帶</span>
      <span id="hud-zone" class="hud-zone-badge">表層透光帶</span>
    </div>

    <nav class="zone-nav" aria-label="快速潛水至深度分層">
      <button class="zone-pill active" data-target="zone-sunlight">0m 透光帶</button>
      <button class="zone-pill" data-target="zone-twilight">200m 暮光帶</button>
      <button class="zone-pill" data-target="zone-midnight">1000m 午夜帶</button>
      <button class="zone-pill" data-target="zone-abyssal">4000m 深淵帶</button>
    </nav>
  </aside>

  <main>
    <!-- Hero 區塊 -->
    <section id="zone-sunlight" class="hero-section" data-depth-start="0" data-depth-end="200">
      <div class="hero-content">
        <div class="eyebrow">INTERACTIVE DEEP-SEA EXPEDITION</div>
        <h1>潛入無盡深藍，<br />遇見<span class="glow-text">黑暗中的星光</span></h1>
        <p class="hero-desc">
          當陽光在海平面下 200 公尺逐漸消逝，超過 76% 的深海生物選擇自己發光。
          向下捲動潛水艇視角，移動滑鼠擾動發光浮游生物，並開啟 <strong>UV 螢光模式</strong> 探索牠們的秘密訊號。
        </p>
        <div class="hero-actions">
          <a href="#zone-twilight" class="primary-btn">開始下潛 ↓</a>
          <button id="spawn-jelly-btn" class="secondary-btn" type="button">召喚發光水母</button>
        </div>
      </div>

      <div class="scroll-hint">
        <span>SCROLL TO DIVE</span>
        <div class="scroll-line"></div>
      </div>
    </section>

    <!-- 200m 暮光帶 -->
    <section id="zone-twilight" class="depth-section" data-depth-start="200" data-depth-end="1000">
      <div class="section-header">
        <span class="depth-tag">200m — 1,000m · MESOPELAGIC</span>
        <h2>暮光帶：微光與偽裝的戰場</h2>
        <p>陽光僅剩微弱藍光，生物演化出「反照明偽裝」與透明身軀，在明暗交界處隱身。</p>
      </div>

      <div class="creature-grid" data-zone-filter="twilight"></div>
    </section>

    <!-- 1000m 午夜帶 -->
    <section id="zone-midnight" class="depth-section" data-depth-start="1000" data-depth-end="4000">
      <div class="section-header">
        <span class="depth-tag">1,000m — 4,000m · BATHYPELAGIC</span>
        <h2>午夜帶：永夜中的生物燈火</h2>
        <p>完全沒有陽光的領域。每一道藍綠或罕見的紅光，都是誘捕、求偶或驚嚇掠食者的語言。</p>
      </div>

      <div class="creature-grid" data-zone-filter="midnight"></div>
    </section>

    <!-- 4000m 深淵帶 + 互動實驗室 -->
    <section id="zone-abyssal" class="depth-section" data-depth-start="4000" data-depth-end="6000">
      <div class="section-header">
        <span class="depth-tag">4,000m — 6,000m+ · ABYSSOPELAGIC</span>
        <h2>深淵帶：高壓極寒的慢節奏生命</h2>
        <p>水壓高達海平面的 400 倍以上，溫度接近冰點。生命以極低耗能與奇幻光影延續。</p>
      </div>

      <div class="creature-grid" data-zone-filter="abyssal"></div>

      <!-- 互動實驗室：自訂發光訊號 -->
      <div class="lab-panel">
        <div class="lab-info">
          <span class="depth-tag">BIOLUMINESCENCE LAB</span>
          <h3>發光水母生成器</h3>
          <p>調整水母的發光波長、觸手數量與脈動頻率，即時在深海畫布中釋放你設計的生物。</p>
        </div>

        <form id="jelly-lab-form" class="lab-controls">
          <label class="lab-field">
            <span>發光色彩（波長）</span>
            <select id="jelly-color">
              <option value="#38bdf8">470nm 冰川藍 (最常見)</option>
              <option value="#2dd4bf">505nm 翡翠青</option>
              <option value="#a855f7">430nm 幽影紫</option>
              <option value="#fb7185">620nm 深海紅 (極罕見)</option>
              <option value="#facc15">570nm 琥珀金</option>
            </select>
          </label>

          <label class="lab-field">
            <span>傘蓋直徑：<strong id="size-val">34</strong> px</span>
            <input id="jelly-size" type="range" min="18" max="60" value="34" />
          </label>

          <label class="lab-field">
            <span>脈動速度：<strong id="speed-val">1.2</strong>x</span>
            <input id="jelly-speed" type="range" min="0.5" max="2.5" step="0.1" value="1.2" />
          </label>

          <button type="submit" class="primary-btn full-width">釋放至深海畫布 ✨</button>
        </form>
      </div>
    </section>
  </main>

  <!-- 生物詳細資訊彈窗 -->
  <div id="creature-modal" class="modal-backdrop" hidden role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="modal-card">
      <button id="modal-close" class="modal-close" type="button" aria-label="關閉視窗">✕</button>
      <div class="modal-badge" id="modal-zone"></div>
      <div class="modal-visual" id="modal-visual"></div>
      <h3 id="modal-title"></h3>
      <p class="modal-latin" id="modal-latin"></p>
      <p class="modal-desc" id="modal-desc"></p>
      <div class="modal-stats">
        <div><span>棲息深度</span><strong id="modal-depth"></strong></div>
        <div><span>發光機制</span><strong id="modal-mechanism"></strong></div>
        <div><span>光色波長</span><strong id="modal-wavelength"></strong></div>
      </div>
    </div>
  </div>

  <footer class="footer">
    <p>ABYSSAL GLOW · 互動式深海生物發光圖鑑 · 移動滑鼠與捲動頁面即可與深海浮游生物互動</p>
  </footer>

  <script src="app.js"></script>
</body>
</html>
