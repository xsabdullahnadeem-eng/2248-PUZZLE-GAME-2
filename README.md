<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>2248 · merge puzzle</title>
  <!-- light styling, no external deps (no React, no Tailwind) -->
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }
    body {
      margin: 0;
      min-height: 100vh;
      background: #0b1120;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: pan-y; /* allow minimal vertical pull, but game area blocks */
    }
    .game-container {
      width: 100%;
      max-width: 420px;
      margin: 0 auto;
      padding: 12px 10px 16px;
      background: #0f172a;
      border-radius: 42px 42px 36px 36px;
      box-shadow: 0 20px 30px #00000080, inset 0 1px 2px #4f6f8f66;
    }

    /* header stats */
    .stats {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #1e293b;
      border-radius: 40px;
      padding: 8px 16px;
      margin-bottom: 16px;
      border: 1px solid #334155;
    }
    .gems {
      background: #0f172a;
      border-radius: 30px;
      padding: 8px 18px;
      font-weight: 800;
      font-size: 1.2rem;
      color: #f9a8d4;
      box-shadow: inset 0 -2px 0 #334155;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .highscore {
      text-align: right;
    }
    .highscore-label {
      font-size: 0.65rem;
      color: #64748b;
      font-weight: 700;
      letter-spacing: 1px;
    }
    .highscore-value {
      font-size: 1.4rem;
      font-weight: 800;
      color: #fbbf24;
      line-height: 1.2;
    }
    .score-main {
      font-size: 3rem;
      font-weight: 800;
      text-align: center;
      color: white;
      letter-spacing: -1px;
      text-shadow: 0 4px 0 #020617;
      margin: 6px 0 10px;
    }

    /* grid */
    .board {
      background: #1e293b;
      border-radius: 36px;
      padding: 14px;
      box-shadow: inset 0 -5px 0 #0f172a;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 8px;
      aspect-ratio: 5 / 7;
    }
    .tile {
      background: #334155;
      border-radius: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 1.2rem;
      color: white;
      box-shadow: 0 5px 0 #1e293b, 0 6px 10px black;
      transition: 0.06s linear;
      position: relative;
      aspect-ratio: 1/1;
      transform: translateY(0);
      cursor: pointer;
      -webkit-touch-callout: none;
    }
    .tile:active {
      transform: translateY(3px);
      box-shadow: 0 2px 0 #1e293b;
    }
    /* tile colors */
    .tile[data-value="2"] { background: #10b981; }
    .tile[data-value="4"] { background: #f97316; }
    .tile[data-value="8"] { background: #f43f5e; }
    .tile[data-value="16"] { background: #8b5cf6; }
    .tile[data-value="32"] { background: #ec4899; }
    .tile[data-value="64"] { background: #06b6d4; }
    .tile[data-value="128"] { background: #14b8a6; }
    .tile[data-value="256"] { background: #d97706; }
    .tile[data-value="512"] { background: #7c3aed; }
    .tile[data-value="1024"] { background: #65a30d; box-shadow: 0 0 16px #fde047; border: 2px solid #facc15; }
    .tile[data-value="2048"] { background: #b91c1c; box-shadow: 0 0 20px #fbbf24; border: 2px solid #fcd34d; }
    .tile[data-value="4096"] { background: #1e40af; }
    .tile[data-value="8192"] { background: #6b21a8; }
    .tile[data-value="16384"] { background: #065f46; }
    .tile .crown {
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 1.1rem;
      filter: drop-shadow(0 4px 2px #00000080);
    }
    .selected {
      scale: 1.08;
      z-index: 10;
      ring: 3px solid white;
      box-shadow: 0 0 0 3px white, 0 5px 0 #1e293b;
    }
    .last-selected::after {
      content: '';
      position: absolute;
      width: 10px;
      height: 10px;
      background: #fbbf24;
      border-radius: 10px;
      top: -3px;
      right: -3px;
      box-shadow: 0 0 8px #fbbf24;
    }

    /* power bar */
    .power-bar {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 16px;
      margin: 18px 0 8px;
    }
    .power-btn {
      display: flex;
      flex-direction: column;
      align-items: center;
      background: transparent;
      border: none;
      color: white;
      font-weight: 600;
      gap: 6px;
      transition: 0.1s;
    }
    .power-btn:active { transform: scale(0.9); }
    .power-icon {
      background: #1e293b;
      border-radius: 28px;
      width: 60px;
      height: 60px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
      border: 1px solid #475569;
      box-shadow: 0 6px 0 #0f172a;
    }
    .power-cost {
      background: #1e1e3f;
      padding: 4px 12px;
      border-radius: 40px;
      font-size: 0.7rem;
      font-weight: 700;
      color: #f472b6;
    }
    .active-power {
      background: #be123c !important;
      box-shadow: 0 0 0 3px white;
    }

    /* game over overlay */
    .overlay {
      position: absolute;
      inset: 0;
      background: #0f172ad9;
      backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 36px;
    }
    .gameover-card {
      background: #1e293b;
      padding: 24px;
      border-radius: 48px;
      text-align: center;
      width: 80%;
      border: 1px solid #475569;
    }
    .gameover-card h2 { color: white; font-size: 2rem; margin: 0; }
    .gameover-card .final-score { font-size: 2.5rem; font-weight: 800; color: #fbbf24; }
    .gameover-card button {
      background: white;
      border: none;
      border-radius: 60px;
      padding: 16px 32px;
      font-weight: 700;
      font-size: 1.2rem;
      margin-top: 20px;
      width: 100%;
    }

    /* menu modal */
    .menu-modal {
      position: fixed;
      inset: 0;
      background: #000000cc;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      z-index: 200;
    }
    .menu-sheet {
      background: #0f172a;
      width: 100%;
      max-width: 400px;
      border-radius: 48px 48px 0 0;
      padding: 32px 24px 40px;
      border-top: 1px solid #334155;
    }
    .handle {
      width: 60px;
      height: 5px;
      background: #334155;
      border-radius: 20px;
      margin: 0 auto 32px;
    }
    .menu-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #1e293b;
      border-radius: 40px;
      padding: 16px 24px;
      margin-bottom: 16px;
    }
    .toggle {
      width: 48px;
      height: 28px;
      background: #334155;
      border-radius: 30px;
      position: relative;
    }
    .toggle.active { background: #2563eb; }
    .toggle-knob {
      width: 22px;
      height: 22px;
      background: white;
      border-radius: 22px;
      position: absolute;
      top: 3px;
      left: 3px;
      transition: 0.1s;
    }
    .toggle.active .toggle-knob { left: 23px; }

    /* animations */
    @keyframes pop { 0% { transform: scale(0.8); } 100% { transform: scale(1); } }
    .pop { animation: pop 0.15s; }
    @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
    .slide-up { animation: slideUp 0.2s; }
    .alert-banner {
      position: fixed;
      top: 90px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(145deg, #fbbf24, #f59e0b);
      padding: 12px 28px;
      border-radius: 60px;
      color: black;
      font-weight: 800;
      z-index: 150;
      border: 3px solid white;
      box-shadow: 0 10px 20px black;
    }

    /* helpers */
    .hidden { display: none; }
    .relative { position: relative; }
    .w-full { width: 100%; }
    .mt-2 { margin-top: 8px; }
    .text-white { color: white; }
  </style>
</head>
<body>
<div class="game-container" id="gameContainer">
  <!-- stats -->
  <div class="stats">
    <div class="gems"><span>💎</span><span id="gemDisplay">120</span></div>
    <div class="highscore">
      <div class="highscore-label">HIGH SCORE</div>
      <div class="highscore-value" id="highScoreDisplay">0</div>
    </div>
  </div>
  <div class="score-main" id="scoreDisplay">0</div>

  <!-- board wrapper -->
  <div class="board relative" id="boardWrapper">
    <div class="grid" id="grid"></div>
    <!-- game overlay (hidden by default) -->
    <div id="gameOverlay" class="overlay hidden" style="pointer-events: none;"></div>
  </div>

  <!-- power-up row -->
  <div class="power-bar">
    <button class="power-btn" id="hammerBtn">
      <div class="power-icon" id="hammerIcon">🔨</div>
      <span class="power-cost">💎25</span>
    </button>
    <button class="power-btn" id="refreshBtn">
      <div class="power-icon">🔄</div>
      <span class="power-cost">💎20</span>
    </button>
    <button class="power-btn" id="menuBtn">
      <div class="power-icon">⚙️</div>
      <span class="power-cost" style="color:#94a3b8;">MENU</span>
    </button>
  </div>

  <!-- menu modal (hidden) -->
  <div id="menuModal" class="menu-modal hidden">
    <div class="menu-sheet slide-up">
      <div class="handle"></div>
      <div class="menu-item">
        <span style="display: flex; gap:12px; align-items: center;"><span>🔊</span> Sounds</span>
        <div class="toggle" id="soundToggle">
          <div class="toggle-knob"></div>
        </div>
      </div>
      <div class="menu-item" id="restartGameBtn">
        <span style="display: flex; gap:12px;"><span>🔄</span> Restart game</span>
        <span style="color:#f87171;">↩️</span>
      </div>
      <button id="closeMenuBtn" style="background:#2563eb; border:none; color:white; width:100%; padding:18px; border-radius:40px; font-weight:700; margin-top:24px;">BACK TO GAME</button>
    </div>
  </div>

  <!-- dynamic alert -->
  <div id="peakAlert" class="alert-banner hidden">✨ NEW PEAK ✨</div>
</div>

<script>
  (function() {
    // ---------- CONSTANTS ----------
    const GRID_ROWS = 7;
    const GRID_COLS = 5;
    const INIT_GEMS = 120;
    const COST_HAMMER = 25;
    const COST_REFRESH = 20;

    // base numbers
    const BASE = [2, 4, 8, 16];

    // ---------- STATE ----------
    let grid = [];
    let score = 0;
    let highScore = parseInt(localStorage.getItem('high2248') || '0');
    let gems = INIT_GEMS;
    let selectedPositions = [];        // array of {r,c}
    let isDragging = false;
    let isGameOver = false;
    let activePowerUp = null;           // 'HAMMER' or null
    let soundEnabled = localStorage.getItem('sound2248') !== 'false';
    let lastHighValue = 16;

    // ui flags
    let isMenuOpen = false;
    let showHighAlert = false;           // simple alert banner

    // dom elements
    const gridEl = document.getElementById('grid');
    const gemDisplay = document.getElementById('gemDisplay');
    const scoreDisplay = document.getElementById('scoreDisplay');
    const highScoreDisplay = document.getElementById('highScoreDisplay');
    const gameOverlay = document.getElementById('gameOverlay');
    const menuModal = document.getElementById('menuModal');
    const hammerBtn = document.getElementById('hammerBtn');
    const refreshBtn = document.getElementById('refreshBtn');
    const menuBtn = document.getElementById('menuBtn');
    const soundToggle = document.getElementById('soundToggle');
    const closeMenuBtn = document.getElementById('closeMenuBtn');
    const restartGameBtn = document.getElementById('restartGameBtn');
    const peakAlert = document.getElementById('peakAlert');
    const hammerIcon = document.getElementById('hammerIcon');

    // ---------- helper functions ----------
    function generateGrid() {
      const g = [];
      for (let r = 0; r < GRID_ROWS; r++) {
        const row = [];
        for (let c = 0; c < GRID_COLS; c++) {
          row.push(BASE[Math.floor(Math.random() * BASE.length)]);
        }
        g.push(row);
      }
      return g;
    }

    // get next power of two (largest power ≤ sum) — similar to 2248
    function getMergeResult(sum) {
      if (sum <= 2) return 2;
      let p = 2;
      while (p * 2 <= sum) p *= 2;
      return p;
    }

    function isAdjacent(p1, p2) {
      return Math.abs(p1.r - p2.r) <= 1 && Math.abs(p1.c - p2.c) <= 1 && !(p1.r === p2.r && p1.c === p2.c);
    }

    function isValidSequence(current, last) {
      return current === last || current === last * 2;
    }

    function refillGridCols(g) {
      const newGrid = g.map(row => [...row]);
      for (let c = 0; c < GRID_COLS; c++) {
        const colVals = [];
        for (let r = 0; r < GRID_ROWS; r++) {
          if (newGrid[r][c] !== 0) colVals.push(newGrid[r][c]);
        }
        while (colVals.length < GRID_ROWS) {
          colVals.unshift(BASE[Math.floor(Math.random() * BASE.length)]);
        }
        for (let r = 0; r < GRID_ROWS; r++) {
          newGrid[r][c] = colVals[r];
        }
      }
      return newGrid;
    }

    function canAnyMove(g) {
      for (let r = 0; r < GRID_ROWS; r++) {
        for (let c = 0; c < GRID_COLS; c++) {
          const v = g[r][c];
          for (let dr = -1; dr <= 1; dr++) {
            for (let dc = -1; dc <= 1; dc++) {
              if (dr === 0 && dc === 0) continue;
              const nr = r+dr, nc = c+dc;
              if (nr>=0 && nr<GRID_ROWS && nc>=0 && nc<GRID_COLS && g[nr][nc] === v) return true;
            }
          }
        }
      }
      return false;
    }

    // sound (web audio)
    function playSound(type) {
      if (!soundEnabled) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain); gain.connect(ctx.destination);
        const now = ctx.currentTime;
        if (type === 'click') {
          osc.frequency.value = 700; gain.gain.value = 0.08;
          gain.gain.exponentialRampToValueAtTime(0.001, now+0.1);
          osc.start(now); osc.stop(now+0.1);
        } else if (type === 'merge') {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(200, now); osc.frequency.exponentialRampToValueAtTime(400, now+0.2);
          gain.gain.setValueAtTime(0.1, now); gain.gain.exponentialRampToValueAtTime(0.01, now+0.2);
          osc.start(now); osc.stop(now+0.2);
        } else if (type === 'high') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(523.25, now); osc.frequency.setValueAtTime(659.25, now+0.12);
          gain.gain.setValueAtTime(0.12, now); gain.gain.exponentialRampToValueAtTime(0.01, now+0.3);
          osc.start(now); osc.stop(now+0.3);
        } else if (type === 'error') {
          osc.type = 'sawtooth';
          osc.frequency.value = 120; gain.gain.value = 0.1;
          gain.gain.linearRampToValueAtTime(0, now+0.15);
          osc.start(now); osc.stop(now+0.15);
        }
      } catch (e) { /* silent */ }
    }

    // render grid
    function renderGrid() {
      let html = '';
      for (let r = 0; r < GRID_ROWS; r++) {
        for (let c = 0; c < GRID_COLS; c++) {
          const val = grid[r][c];
          const isSelected = selectedPositions.some(p => p.r === r && p.c === c);
          const isLast = selectedPositions.length > 0 && selectedPositions[selectedPositions.length-1].r === r && selectedPositions[selectedPositions.length-1].c === c;
          let classes = 'tile';
          if (isSelected) classes += ' selected';
          if (isLast && selectedPositions.length>1) classes += ' last-selected';
          const crown = val >= 1024 ? '<span class="crown">👑</span>' : '';
          html += `<div class="${classes}" data-pos="${r},${c}" data-value="${val}" style="${val === 0 ? 'opacity:0;pointer-events:none;' : ''}">${val > 0 ? val : ''}${crown}</div>`;
        }
      }
      gridEl.innerHTML = html;

      // update stats
      gemDisplay.innerText = gems;
      scoreDisplay.innerText = score.toLocaleString();
      if (score > highScore) { highScore = score; localStorage.setItem('high2248', highScore); }
      highScoreDisplay.innerText = highScore.toLocaleString();

      // game overlay
      if (isGameOver) {
        gameOverlay.classList.remove('hidden');
        gameOverlay.innerHTML = `<div class="gameover-card"><h2>FULL BOARD</h2><div class="final-score">${score}</div><button id="restartFromOverlay">TRY AGAIN</button></div>`;
        document.getElementById('restartFromOverlay')?.addEventListener('click', resetGame);
      } else {
        gameOverlay.classList.add('hidden');
      }
    }

    // reset
    function resetGame() {
      grid = generateGrid();
      score = 0;
      gems = INIT_GEMS;
      selectedPositions = [];
      isGameOver = false;
      activePowerUp = null;
      lastHighValue = 16;
      hammerIcon.classList.remove('active-power');
      isMenuOpen = false; menuModal.classList.add('hidden');
      renderGrid();
      playSound('click');
    }

    // hammer usage
    function useHammer(pos) {
      if (gems < COST_HAMMER) { playSound('error'); return; }
      gems -= COST_HAMMER;
      grid[pos.r][pos.c] = 0;
      grid = refillGridCols(grid);
      activePowerUp = null;
      hammerIcon.classList.remove('active-power');
      playSound('merge');
      renderGrid();
    }

    // refresh power
    function refreshBoard() {
      if (gems < COST_REFRESH) { playSound('error'); return; }
      gems -= COST_REFRESH;
      grid = generateGrid();
      selectedPositions = [];
      playSound('merge');
      renderGrid();
    }

    // handle global pointer up (merge)
    function finishDrag() {
      if (!isDragging) return;
      isDragging = false;
      if (selectedPositions.length < 2) {
        selectedPositions = [];
        renderGrid();
        return;
      }

      // compute sum
      let sum = 0;
      selectedPositions.forEach(p => sum += grid[p.r][p.c]);
      const resultVal = getMergeResult(sum);
      const last = selectedPositions[selectedPositions.length-1];

      // clear selected tiles
      const newGrid = grid.map(row => [...row]);
      selectedPositions.forEach(p => newGrid[p.r][p.c] = 0);
      newGrid[last.r][last.c] = resultVal;

      // refill
      const refined = refillGridCols(newGrid);
      grid = refined;

      // score & gems
      score += sum;
      if (resultVal >= 1024) gems += Math.floor(Math.log2(resultVal));

      // new high value?
      if (resultVal > lastHighValue) {
        lastHighValue = resultVal;
        showHighAlert = true; peakAlert.classList.remove('hidden');
        playSound('high');
        setTimeout(() => { peakAlert.classList.add('hidden'); showHighAlert = false; }, 2000);
      } else {
        playSound('merge');
      }

      // game over?
      isGameOver = !canAnyMove(grid);

      selectedPositions = [];
      renderGrid();
    }

    // pointer handlers
    function handleTilePointerDown(e) {
      if (isGameOver || isMenuOpen) return;
      const posStr = e.currentTarget.dataset.pos;
      if (!posStr) return;
      const [r, c] = posStr.split(',').map(Number);
      if (grid[r][c] === 0) return;

      if (activePowerUp === 'HAMMER') {
        useHammer({r,c});
        return;
      }

      isDragging = true;
      playSound('click');
      selectedPositions = [{r, c}];
      renderGrid();
    }

    function handleTilePointerEnter(e) {
      if (!isDragging || isGameOver || isMenuOpen) return;
      const posStr = e.currentTarget.dataset.pos;
      if (!posStr) return;
      const [r, c] = posStr.split(',').map(Number);
      if (grid[r][c] === 0) return;
      const newPos = {r, c};

      setSelectedChain(newPos);
    }

    function setSelectedChain(newPos) {
      setSelectedChainImpl(newPos, selectedPositions, grid, (newSelected) => {
        selectedPositions = newSelected;
        renderGrid();
      }, soundEnabled);
    }

    // separate logic to keep code lean (copy of core)
    function setSelectedChainImpl(newPos, currentChain, grid, callback, soundOn) {
      if (!currentChain.length) return;
      const last = currentChain[currentChain.length-1];
      if (currentChain.some(p => p.r === newPos.r && p.c === newPos.c)) {
        // going back?
        if (currentChain.length > 1) {
          const secondLast = currentChain[currentChain.length-2];
          if (secondLast.r === newPos.r && secondLast.c === newPos.c) {
            const popped = currentChain.slice(0, -1);
            if (soundOn) playSound('click');
            callback(popped);
          }
        }
        return;
      }
      if (isAdjacent(last, newPos)) {
        const currentVal = grid[newPos.r][newPos.c];
        const lastVal = grid[last.r][last.c];
        if (currentChain.length === 1) {
          if (currentVal === lastVal) {
            if (soundOn) playSound('click');
            callback([...currentChain, newPos]);
          }
        } else {
          if (isValidSequence(currentVal, lastVal)) {
            if (soundOn) playSound('click');
            callback([...currentChain, newPos]);
          }
        }
      }
    }

    // touch move: find tile under finger
    function onTouchMove(e) {
      if (!isDragging) return;
      e.preventDefault();
      const touch = e.touches[0];
      const el = document.elementFromPoint(touch.clientX, touch.clientY);
      const tile = el?.closest('.tile');
      if (tile) {
        const pos = tile.dataset.pos;
        if (pos) {
          const [r, c] = pos.split(',').map(Number);
          setSelectedChain({r, c});
        }
      }
    }

    // ----- init & event listeners -----
    function initGame() {
      grid = generateGrid();
      score = 0;
      gems = INIT_GEMS;
      highScore = parseInt(localStorage.getItem('high2248') || '0');
      soundEnabled = localStorage.getItem('sound2248') !== 'false';
      updateSoundToggle();
      selectedPositions = [];
      isGameOver = false;
      activePowerUp = null;
      renderGrid();

      // global events
      window.addEventListener('pointerup', () => finishDrag());
      window.addEventListener('touchmove', onTouchMove, { passive: false });
      window.addEventListener('touchend', () => finishDrag());
    }

    // attach tile listeners after each render (delegation can be used, but simple reattach)
    function attachTileEvents() {
      document.querySelectorAll('.tile').forEach(tile => {
        tile.removeEventListener('pointerdown', handleTilePointerDown);
        tile.removeEventListener('pointerenter', handleTilePointerEnter);
        tile.addEventListener('pointerdown', handleTilePointerDown);
        tile.addEventListener('pointerenter', handleTilePointerEnter);
      });
    }

    // override render to also attach events
    const origRender = renderGrid;
    renderGrid = function() {
      origRender();
      attachTileEvents();
    };

    // powerups
    hammerBtn.addEventListener('click', () => {
      playSound('click');
      if (activePowerUp === 'HAMMER') {
        activePowerUp = null;
        hammerIcon.classList.remove('active-power');
      } else {
        activePowerUp = 'HAMMER';
        hammerIcon.classList.add('active-power');
      }
    });

    refreshBtn.addEventListener('click', () => {
      refreshBoard();
    });

    menuBtn.addEventListener('click', () => {
      playSound('click');
      isMenuOpen = true;
      menuModal.classList.remove('hidden');
    });

    closeMenuBtn.addEventListener('click', () => {
      isMenuOpen = false;
      menuModal.classList.add('hidden');
    });

    soundToggle.addEventListener('click', () => {
      soundEnabled = !soundEnabled;
      localStorage.setItem('sound2248', soundEnabled);
      updateSoundToggle();
      playSound('click');
    });

    function updateSoundToggle() {
      if (soundEnabled) soundToggle.classList.add('active');
      else soundToggle.classList.remove('active');
    }

    restartGameBtn.addEventListener('click', () => {
      if (confirm('Restart game?')) {
        resetGame();
        isMenuOpen = false;
        menuModal.classList.add('hidden');
      }
    });

    // close menu by clicking backdrop simple
    menuModal.addEventListener('click', (e) => {
      if (e.target === menuModal) {
        isMenuOpen = false;
        menuModal.classList.add('hidden');
      }
    });

    // start
    initGame();
  })();
</script>
</body>
</html>
