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
    .scrollable-plans {
      max-height: 280px;
      overflow-y: auto;
      padding-right: 4px;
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
    .item-title { font-weight: 700; font-size: 13px; }
    .item-desc { font-size: 11px; color: #b8c7e4; margin-top: 2px; }

    button {
      border: none;
      border-radius: 10px;
      padding: 8px 11px;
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
      <div class="stat"><small>एक्टिव प्लान</small><strong id="planEl">PLAN 01</strong></div>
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

    <!-- 20 Plans -->
    <div class="card">
      <h2>💎 सभी 20 प्लान (20 Plans)</h2>
      <div class="list-grid scrollable-plans" id="plansList"></div>
    </div>

    <div class="actions">
      <button class="gold" onclick="addDemoCoins()">+500 टेस्ट कॉइन्स</button>
      <button onclick="toggleGame()">🚀 मिशन शुरू करें</button>
    </div>

    <canvas id="gameCanvas" width="440" height="300"></canvas>
  </div>

  <script>
    const STORAGE_KEY = "galaxy_strike_pro_save_v2";

    const PLANES = [
      { id: "interceptor", name: "INTERCEPTOR X", desc: "सुपर स्पीड और 3-वे स्प्रेड शॉट", cost: 0, speed: 6.5, bullets: 3 },
      { id: "phantom", name: "SHADOW PHANTOM", desc: "गिफ्ट प्लेन • तेज़ फ़ायर और स्टेल्थ", cost: 0, speed: 7.2, bullets: 3, giftOnly: true },
      { id: "nova", name: "NOVA STRIKER", desc: "डबल प्लाज़्मा कैनन और तेज़ चाल", cost: 350, speed: 6.8, bullets: 4 },
      { id: "titan", name: "SOLAR TITAN", desc: "हैवी आर्मर और 5-वे लेज़र ब्लास्ट", cost: 700, speed: 6.0, bullets: 5 }
    ];

    const PLANS = [
      { id: "plan_01", name: "PLAN 01: STARTER", desc: "बेसिक मिशन एक्सेस (1.0x कॉइन्स)", cost: 0, mult: 1.0 },
      { id: "plan_02", name: "PLAN 02: CADET", desc: "शुरुआती बूस्ट (1.1x कॉइन्स)", cost: 100, mult: 1.1 },
      { id: "plan_03", name: "PLAN 03: SCOUT", desc: "तेज़ रिवॉर्ड मोड (1.2x कॉइन्स)", cost: 180, mult: 1.2 },
      { id: "plan_04", name: "PLAN 04: PILOT", desc: "पायलट बोनस (1.3x कॉइन्स)", cost: 260, mult: 1.3 },
      { id: "plan_05", name: "PLAN 05: WINGMAN", desc: "विंगमैन सपोर्ट (1.4x कॉइन्स)", cost: 340, mult: 1.4 },
      { id: "plan_06", name: "PLAN 06: SQUADRON", desc: "स्क्वाड्रन पैक (1.5x कॉइन्स)", cost: 420, mult: 1.5 },
      { id: "plan_07", name: "PLAN 07: STRIKER", desc: "स्ट्राइकर बूस्ट (1.6x कॉइन्स)", cost: 500, mult: 1.6 },
      { id: "plan_08", name: "PLAN 08: VANGUARD", desc: "फ्रंटलाइन बोनस (1.7x कॉइन्स)", cost: 600, mult: 1.7 },
      { id: "plan_09", name: "PLAN 09: RANGER", desc: "डीप स्पेस रेंजर (1.8x कॉइन्स)", cost: 700, mult: 1.8 },
      { id: "plan_10", name: "PLAN 10: BLITZ", desc: "तेज़ अटैक बोनस (1.9x कॉइन्स)", cost: 800, mult: 1.9 },
      { id: "plan_11", name: "PLAN 11: NOVA", desc: "नोवा एनर्जी पैक (2.0x कॉइन्स)", cost: 950, mult: 2.0 },
      { id: "plan_12", name: "PLAN 12: PULSAR", desc: "पल्सर कॉइन बूस्ट (2.1x कॉइन्स)", cost: 1100, mult: 2.1 },
      { id: "plan_13", name: "PLAN 13: QUASAR", desc: "क्वासर स्पीड पैक (2.2x कॉइन्स)", cost: 1250, mult: 2.2 },
      { id: "plan_14", name: "PLAN 14: NEBULA", desc: "नेबुला रिवॉर्ड पैक (2.3x कॉइन्स)", cost: 1400, mult: 2.3 },
      { id: "plan_15", name: "PLAN 15: ORBITAL", desc: "ऑर्बिटल कमांड (2.4x कॉइन्स)", cost: 1600, mult: 2.4 },
      { id: "plan_16", name: "PLAN 16: SOLAR", desc: "सोलर पावर पैक (2.5x कॉइन्स)", cost: 1800, mult: 2.5 },
      { id: "plan_17", name: "PLAN 17: GALACTIC", desc: "गैलेक्टिक बोनस (2.7x कॉइन्स)", cost: 2000, mult: 2.7 },
      { id: "plan_18", name: "PLAN 18: COSMIC", desc: "कॉस्मिक ओवरड्राइव (2.9x कॉइन्स)", cost: 2300, mult: 2.9 },
      { id: "plan_19", name: "PLAN 19: SUPREME", desc: "सुप्रीम फ्लीट पैक (3.2x कॉइन्स)", cost: 2600, mult: 3.2 },
      { id: "plan_20", name: "PLAN 20: OVERLORD", desc: "अल्टीमेट बॉस प्लान (3.5x कॉइन्स)", cost: 3000, mult: 3.5 }
    ];

    const defaultState = {
      coins: 462,
      bestScore: 1490,
      giftClaimed: false,
      unlockedPlanes: ["interceptor"],
      activePlane: "interceptor",
      unlockedPlans: ["plan_01"],
      activePlan: "plan_01"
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
      showMsg(`${pl.name} अनलॉक और एक्टिव हो गया!`);
    }

    function addDemoCoins() {
      state.coins += 500;
      saveState();
      render();
      showMsg("+500 कॉइन्स जोड़े गए!");
    }

    function render() {
      document.getElementById("coinsEl").textContent = state.coins;
      document.getElementById("scoreEl").textContent = state.bestScore;

      const activePlanObj = PLANS.find(x => x.id === state.activePlan) || PLANS[0];
      const activePlaneObj = PLANES.find(x => x.id === state.activePlane) || PLANES[0];

      document.getElementById("planEl").textContent = activePlanObj.name.split(":")[0];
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

      ctx.fillStyle = "#38bdf8";
      ctx.beginPath();
      ctx.moveTo(playerX, 245);
      ctx.lineTo(playerX - 16, 280);
      ctx.lineTo(playerX + 16, 280);
      ctx.closePath();
      ctx.fill();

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
