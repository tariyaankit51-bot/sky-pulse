<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>GALAXY STRIKE PRO</title>

  <!-- Custom Shortcut / Browser Logo -->
  <link rel="icon" type="image/png" sizes="192x192" href="icon.png" />
  <link rel="apple-touch-icon" href="icon.png" />

  <style>
    * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at top, #13224a, #060913 70%);
      color: #eef4ff;
      min-height: 100vh;
      display: flex;
      justify-content: center;
    }
    .app {
      width: 100%;
      max-width: 480px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .top-bar {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }
    .stat {
      background: rgba(20, 31, 62, 0.9);
      border: 1px solid rgba(110, 168, 255, 0.25);
      border-radius: 12px;
      padding: 8px 10px;
      text-align: center;
    }
    .stat small { display: block; color: #9ab0d9; font-size: 11px; }
    .stat strong { font-size: 15px; color: #ffd166; }

    .hero {
      background: rgba(16, 26, 54, 0.92);
      border: 1px solid rgba(99, 179, 237, 0.3);
      border-radius: 16px;
      padding: 14px;
      text-align: center;
    }
    .badge {
      display: inline-block;
      font-size: 10px;
      letter-spacing: 1px;
      padding: 3px 10px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.16);
      color: #7dd3fc;
      margin-bottom: 6px;
    }
    h1 { margin: 0; font-size: 22px; letter-spacing: 0.5px; color: #7dd3fc; }
    .sub { font-size: 12px; color: #b7c7e6; margin-top: 4px; }

    .card {
      background: rgba(15, 24, 48, 0.92);
      border: 1px solid rgba(148, 163, 184, 0.2);
      border-radius: 14px;
      padding: 12px;
    }
    .card h2 { margin: 0 0 8px; font-size: 15px; color: #93c5fd; }

    .list-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 8px;
    }
    .item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 12px;
      padding: 10px;
    }
    .item.active {
      border-color: #38bdf8;
      background: rgba(56, 189, 248, 0.12);
    }
    .item-title { font-weight: 700; font-size: 14px; }
    .item-desc { font-size: 12px; color: #b8c7e4; margin-top: 2px; }

    button {
      border: none;
      border-radius: 10px;
      padding: 9px 12px;
      font-weight: 700;
      font-size: 12px;
      cursor: pointer;
      color: #061021;
      background: linear-gradient(135deg, #38bdf8, #818cf8);
      flex-shrink: 0;
    }
    button.gold { background: linear-gradient(135deg, #fbbf24, #f59e0b); }
    button.green { background: linear-gradient(135deg, #34d399, #10b981); }
    button:disabled { opacity: 0.45; cursor: not-allowed; }

    .actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }
    .msg {
      min-height: 20px;
      font-size: 12px;
      color: #6ee7b7;
      text-align: center;
    }
    canvas {
      width: 100%;
      height: 300px;
      background: #050814;
      border-radius: 14px;
      border: 1px solid rgba(125, 211, 252, 0.3);
      display: none;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="top-bar">
      <div class="stat"><small>कुल कॉइन्स</small><strong id="coinsEl">462</strong></div>
      <div class="stat"><small>बेस्ट स्कोर</small><strong id="scoreEl">1490</strong></div>
      <div class="stat"><small>एक्टिव प्लान</small><strong id="planEl">STARTER</strong></div>
    </div>

    <div class="hero">
      <div class="badge">CUSTOM ARCADE EDITION</div>
      <h1>GALAXY STRIKE PRO</h1>
      <div class="sub" id="activePlaneInfo">चुना गया विमान: INTERCEPTOR X</div>
    </div>

    <div class="msg" id="msgEl"></div>

    <!-- Free Gift Plane Box -->
    <div class="card">
      <h2>🎁 मुफ़्त गिफ्ट प्लेन (Gift Reward)</h2>
      <div class="item">
        <div>
          <div class="item-title">SHADOW PHANTOM (Gift Plane)</div>
          <div class="item-desc">मुफ़्त गिफ्ट क्लेम करें + 250 बोनस कॉइन्स पाएं</div>
        </div>
        <button class="green" id="giftBtn" onclick="claimGift()">गिफ्ट लें</button>
      </div>
    </div>

    <!-- Different Planes -->
    <div class="card">
      <h2>🚀 अलग-अलग प्लेन (Planes)</h2>
      <div class="list-grid" id="planesList"></div>
    </div>

    <!-- Different Plans / Passes -->
    <div class="card">
      <h2>💎 अलग-अलग प्लान (Plans)</h2>
      <div class="list-grid" id="plansList"></div>
    </div>

    <div class="actions">
      <button class="gold" onclick="addDemoCoins()">+100 टेस्ट कॉइन्स</button>
      <button onclick="toggleGame()">🚀 मिशन शुरू करें</button>
    </div>

    <canvas id="gameCanvas" width="440" height="300"></canvas>
  </div>

  <script>
    const STORAGE_KEY = "galaxy_strike_pro_save_v1";

    const PLANES = [
      { id: "interceptor", name: "INTERCEPTOR X", desc: "सुपर स्पीड और 3-वे स्प्रेड शॉट", cost: 0, speed: 6.5, bullets: 3 },
      { id: "phantom", name: "SHADOW PHANTOM", desc: "गिफ्ट प्लेन • तेज़ फ़ायर और स्टेल्थ", cost: 0, speed: 7.2, bullets: 3, giftOnly: true },
      { id: "nova", name: "NOVA STRIKER", desc: "डबल प्लाज़्मा कैनन और तेज़ चाल", cost: 350, speed: 6.8, bullets: 4 },
      { id: "titan", name: "SOLAR TITAN", desc: "हैवी आर्मर और 5-वे लेज़र ब्लास्ट", cost: 700, speed: 6.0, bullets: 5 }
    ];

    const PLANS = [
      { id: "starter", name: "STARTER PLAN", desc: "बेसिक मिशन एक्सेस (1x कॉइन्स)", cost: 0, mult: 1 },
      { id: "squadron", name: "PRO SQUADRON PLAN", desc: "1.5x कॉइन्स बोनस + तेज़ शॉट", cost: 250, mult: 1.5 },
      { id: "blitz", name: "BLITZ COMMANDER PLAN", desc: "2x कॉइन्स बोनस + एक्स्ट्रा पावर", cost: 500, mult: 2 }
    ];

    const defaultState = {
      coins: 462,
      bestScore: 1490,
      giftClaimed: false,
      unlockedPlanes: ["interceptor"],
      activePlane: "interceptor",
      unlockedPlans: ["starter"],
      activePlan: "starter"
    };

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? { ...defaultState, ...JSON.parse(raw) } : { ...defaultState };
      } catch {
        return { ...defaultState };
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function showMsg(text) {
      document.getElementById("msgEl").textContent = text;
    }

    function claimGift() {
      if (state.giftClaimed) {
        showMsg("यह गिफ्ट पहले ही लिया जा चुका है!");
        return;
      }
      state.giftClaimed = true;
      state.coins += 250;
      if (!state.unlockedPlanes.includes("phantom")) {
        state.unlockedPlanes.push("phantom");
      }
      state.activePlane = "phantom";
      saveState();
      render();
      showMsg("बधाई हो! SHADOW PHANTOM प्लेन और 250 कॉइन्स मिल गए!");
    }

    function selectOrBuyPlane(id) {
      const p = PLANES.find(x => x.id === id);
      if (!p) return;

      if (state.unlockedPlanes.includes(id)) {
        state.activePlane = id;
        saveState();
        render();
        showMsg(`${p.name} चुन लिया गया है!`);
        return;
      }

      if (p.giftOnly) {
        showMsg("यह प्लेन ऊपर दिए गए मुफ़्त गिफ्ट से अनलॉक होगा!");
        return;
      }

      if (state.coins < p.cost) {
        showMsg(`इस प्लेन के लिए ${p.cost} कॉइन्स चाहिए।`);
        return;
      }

      state.coins -= p.cost;
      state.unlockedPlanes.push(id);
      state.activePlane = id;
      saveState();
      render();
      showMsg(`${p.name} अनलॉक और एक्टिव हो गया!`);
    }

    function selectOrBuyPlan(id) {
      const pl = PLANS.find(x => x.id === id);
      if (!pl) return;

      if (state.unlockedPlans.includes(id)) {
        state.activePlan = id;
        saveState();
        render();
        showMsg(`${pl.name} एक्टिव है!`);
        return;
      }

      if (state.coins < pl.cost) {
        showMsg(`इस प्लान के लिए ${pl.cost} कॉइन्स चाहिए।`);
        return;
      }

      state.coins -= pl.cost;
      state.unlockedPlans.push(id);
      state.activePlan = id;
      saveState();
      render();
      showMsg(`${pl.name} एक्टिव हो गया!`);
    }

    function addDemoCoins() {
      state.coins += 100;
      saveState();
      render();
      showMsg("+100 कॉइन्स जोड़े गए!");
    }

    function render() {
      document.getElementById("coinsEl").textContent = state.coins;
      document.getElementById("scoreEl").textContent = state.bestScore;

      const activePlanObj = PLANS.find(x => x.id === state.activePlan) || PLANS[0];
      const activePlaneObj = PLANES.find(x => x.id === state.activePlane) || PLANES[0];

      document.getElementById("planEl").textContent = activePlanObj.name.split(" ")[0];
      document.getElementById("activePlaneInfo").textContent =
        `चुना गया विमान: ${activePlaneObj.name} • ${activePlaneObj.desc}`;

      const giftBtn = document.getElementById("giftBtn");
      giftBtn.disabled = state.giftClaimed;
      giftBtn.textContent = state.giftClaimed ? "मिल चुका है" : "गिफ्ट लें";

      const planesBox = document.getElementById("planesList");
      planesBox.innerHTML = "";
      PLANES.forEach(p => {
        const unlocked = state.unlockedPlanes.includes(p.id);
        const active = state.activePlane === p.id;
        const div = document.createElement("div");
        div.className = "item" + (active ? " active" : "");

        let btnLabel = unlocked ? (active ? "एक्टिव" : "चुनें") : (p.giftOnly ? "गिफ्ट में" : `${p.cost} कॉइन्स`);
        const disabled = active || (!unlocked && p.giftOnly);

        div.innerHTML = `
          <div>
            <div class="item-title">${p.name}</div>
            <div class="item-desc">${p.desc}</div>
          </div>
          <button ${disabled ? "disabled" : ""}>${btnLabel}</button>
        `;
        div.querySelector("button").onclick = () => selectOrBuyPlane(p.id);
        planesBox.appendChild(div);
      });

      const plansBox = document.getElementById("plansList");
      plansBox.innerHTML = "";
      PLANS.forEach(pl => {
        const unlocked = state.unlockedPlans.includes(pl.id);
        const active = state.activePlan === pl.id;
        const div = document.createElement("div");
        div.className = "item" + (active ? " active" : "");

        const btnLabel = unlocked ? (active ? "एक्टिव" : "चुनें") : `${pl.cost} कॉइन्स`;
        div.innerHTML = `
          <div>
            <div class="item-title">${pl.name}</div>
            <div class="item-desc">${pl.desc}</div>
          </div>
          <button ${active ? "disabled" : ""}>${btnLabel}</button>
        `;
        div.querySelector("button").onclick = () => selectOrBuyPlan(pl.id);
        plansBox.appendChild(div);
      });
    }

    // Simple touch/pointer mini shooter preview
    let running = false;
    let animId = null;
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");
    let playerX = 220;
    let enemies = [];
    let sessionScore = 0;

    function toggleGame() {
      running = !running;
      canvas.style.display = running ? "block" : "none";
      if (running) {
        enemies = [];
        sessionScore = 0;
        loop();
      } else if (animId) {
        cancelAnimationFrame(animId);
      }
    }

    canvas.addEventListener("pointermove", (e) => {
      const rect = canvas.getBoundingClientRect();
      playerX = ((e.clientX - rect.left) / rect.width) * canvas.width;
    });

    function loop() {
      if (!running) return;
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Player ship
      ctx.fillStyle = "#38bdf8";
      ctx.beginPath();
      ctx.moveTo(playerX, 245);
      ctx.lineTo(playerX - 16, 280);
      ctx.lineTo(playerX + 16, 280);
      ctx.closePath();
      ctx.fill();

      // Spawn enemies
      if (Math.random() < 0.04) {
        enemies.push({ x: 24 + Math.random() * (canvas.width - 48), y: -15, r: 14 });
      }

      const activePlanObj = PLANS.find(x => x.id === state.activePlan) || PLANS[0];

      for (let i = enemies.length - 1; i >= 0; i--) {
        const en = enemies[i];
        en.y += 2.6;
        ctx.fillStyle = "#fb7185";
        ctx.beginPath();
        ctx.arc(en.x, en.y, en.r, 0, Math.PI * 2);
        ctx.fill();

        if (Math.abs(en.x - playerX) < 24 && Math.abs(en.y - 262) < 22) {
          enemies.splice(i, 1);
          const earned = Math.max(10, Math.round(15 * activePlanObj.mult));
          state.coins += earned;
          sessionScore += 50;
          if (sessionScore > state.bestScore) state.bestScore = sessionScore;
          saveState();
          render();
          showMsg(`टारगेट हिट! +${earned} कॉइन्स मिले`);
        } else if (en.y > canvas.height + 20) {
          enemies.splice(i, 1);
        }
      }

      animId = requestAnimationFrame(loop);
    }

    render();
  </script>
</body>
</html>
