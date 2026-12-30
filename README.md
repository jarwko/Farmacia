<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Cierre de Farmacia por Voz</title>
  <style>
    :root {
      --bg: #f4f7f9;
      --card: #ffffff;
      --primary: #0b6e99;
      --primary-dark: #085170;
      --accent: #0d9488;
      --danger: #dc2626;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --frascos: #0284c7;
      --inyectables: #7c3aed;
      --tabletas: #059669;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 90px;
      line-height: 1.4;
    }

    header {
      background: linear-gradient(135deg, var(--primary), var(--accent));
      color: #fff;
      padding: 16px 16px 14px;
      text-align: center;
      box-shadow: 0 2px 8px rgba(0,0,0,0.12);
      position: sticky;
      top: 0;
      z-index: 20;
    }

    header h1 { font-size: 1.2rem; font-weight: 700; letter-spacing: 0.2px; }
    header p { font-size: 0.8rem; opacity: 0.9; margin-top: 2px; }

    .container { max-width: 560px; margin: 0 auto; padding: 14px; }

    /* Tabs de 3 categorías */
    .tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }

    .tab-btn {
      background: var(--card);
      border: 2px solid var(--border);
      border-radius: 14px;
      padding: 12px 6px;
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--muted);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      transition: all 0.15s ease;
    }

    .tab-btn .badge {
      font-size: 0.72rem;
      background: #e2e8f0;
      color: var(--text);
      padding: 1px 8px;
      border-radius: 999px;
      font-weight: 600;
    }

    .tab-btn.active[data-cat="Frascos"] {
      border-color: var(--frascos);
      color: var(--frascos);
      background: #e0f2fe;
    }
    .tab-btn.active[data-cat="Inyectables"] {
      border-color: var(--inyectables);
      color: var(--inyectables);
      background: #ede9fe;
    }
    .tab-btn.active[data-cat="Tabletas"] {
      border-color: var(--tabletas);
      color: var(--tabletas);
      background: #d1fae5;
    }
    .tab-btn.active .badge {
      background: rgba(0,0,0,0.1);
      color: inherit;
    }

    /* Tarjeta de dictado */
    .mic-card {
      background: var(--card);
      border-radius: 18px;
      padding: 18px 16px;
      text-align: center;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.06);
      margin-bottom: 14px;
    }

    .mic-label {
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 12px;
      font-weight: 600;
    }

    .mic-btn {
      width: 112px;
      height: 112px;
      border-radius: 50%;
      border: none;
      background: var(--primary);
      color: #fff;
      font-size: 2.6rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 18px rgba(11, 110, 153, 0.35);
      transition: transform 0.12s, background 0.15s;
    }

    .mic-btn:active { transform: scale(0.95); }
    .mic-btn.listening {
      background: var(--danger);
      animation: pulse 1.3s infinite;
      box-shadow: 0 6px 22px rgba(220, 38, 38, 0.45);
    }

    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.06); }
      100% { transform: scale(1); }
    }

    .status-text {
      margin-top: 10px;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text);
      min-height: 22px;
    }

    .hint-text {
      font-size: 0.78rem;
      color: var(--muted);
      margin-top: 4px;
    }

    .manual-row {
      display: flex;
      gap: 8px;
      margin-top: 14px;
    }

    .manual-row input {
      flex: 1;
      padding: 11px 12px;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      font-size: 0.95rem;
      outline: none;
    }
    .manual-row input:focus { border-color: var(--primary); }

    .btn-add {
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 10px;
      padding: 0 16px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
    }

    /* Lista de registros */
    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 12px 2px 8px;
    }
    .section-header h2 { font-size: 0.98rem; font-weight: 700; }
    .filter-toggle {
      font-size: 0.8rem;
      color: var(--primary);
      background: none;
      border: none;
      font-weight: 700;
      cursor: pointer;
      text-decoration: underline;
    }

    .record-list { display: flex; flex-direction: column; gap: 8px; }

    .record-item {
      background: var(--card);
      border-radius: 12px;
      padding: 10px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      border-left: 5px solid var(--border);
      box-shadow: 0 1px 4px rgba(0,0,0,0.05);
    }
    .record-item[data-cat="Frascos"] { border-left-color: var(--frascos); }
    .record-item[data-cat="Inyectables"] { border-left-color: var(--inyectables); }
    .record-item[data-cat="Tabletas"] { border-left-color: var(--tabletas); }

    .rec-info { flex: 1; min-width: 0; }
    .rec-name { font-weight: 700; font-size: 0.95rem; word-break: break-word; }
    .rec-meta { font-size: 0.75rem; color: var(--muted); display: flex; gap: 8px; align-items: center; margin-top: 2px; }
    .cat-select {
      font-size: 0.74rem;
      padding: 2px 4px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: #f8fafc;
      color: var(--text);
    }

    .qty-controls { display: flex; align-items: center; gap: 6px; }
    .qty-btn {
      width: 30px;
      height: 30px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #f1f5f9;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
    }
    .qty-val { min-width: 24px; text-align: center; font-weight: 800; font-size: 1rem; }
    .del-btn {
      background: none;
      border: none;
      color: var(--danger);
      font-size: 1.15rem;
      cursor: pointer;
      padding: 4px;
    }

    .empty-msg {
      text-align: center;
      color: var(--muted);
      font-size: 0.88rem;
      padding: 24px 12px;
      background: var(--card);
      border-radius: 12px;
    }

    /* Barra inferior fija */
    .bottom-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: #fff;
      border-top: 1px solid var(--border);
      padding: 10px 14px;
      display: flex;
      justify-content: center;
      box-shadow: 0 -2px 10px rgba(0,0,0,0.06);
      z-index: 30;
    }

    .btn-cierre {
      width: 100%;
      max-width: 532px;
      background: var(--primary-dark);
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 14px;
      font-size: 1.02rem;
      font-weight: 800;
      cursor: pointer;
      letter-spacing: 0.3px;
    }

    /* Vista de Cierre */
    #cierreView { display: none; }
    .report-card {
      background: var(--card);
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.06);
      margin-bottom: 14px;
    }
    .report-title { font-size: 1.15rem; font-weight: 800; color: var(--primary-dark); margin-bottom: 2px; }
    .report-date { font-size: 0.82rem; color: var(--muted); margin-bottom: 14px; }

    .report-block { margin-bottom: 16px; }
    .report-block h3 {
      font-size: 0.96rem;
      font-weight: 800;
      padding: 6px 10px;
      border-radius: 8px;
      margin-bottom: 6px;
      display: flex;
      justify-content: space-between;
    }
    .report-block.Frascos h3 { background: #e0f2fe; color: #0369a1; }
    .report-block.Inyectables h3 { background: #ede9fe; color: #6d28d9; }
    .report-block.Tabletas h3 { background: #d1fae5; color: #047857; }

    .report-table { width: 100%; border-collapse: collapse; font-size: 0.92rem; }
    .report-table td { padding: 6px 8px; border-bottom: 1px solid #f1f5f9; }
    .report-table td:last-child { text-align: right; font-weight: 800; width: 70px; }

    .report-total {
      border-top: 2px solid var(--border);
      padding-top: 10px;
      display: flex;
      justify-content: space-between;
      font-size: 1rem;
      font-weight: 800;
    }

    .action-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 10px;
    }
    .btn-sec {
      padding: 12px 10px;
      border-radius: 10px;
      border: 1.5px solid var(--border);
      background: #fff;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
      color: var(--text);
    }
    .btn-sec.primary { background: var(--accent); color: #fff; border-color: var(--accent); }
    .btn-sec.danger { background: #fee2e2; color: var(--danger); border-color: #fecaca; grid-column: span 2; }

    .toast {
      position: fixed;
      top: 72px;
      left: 50%;
      transform: translateX(-50%);
      background: #1e293b;
      color: #fff;
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s;
      z-index: 50;
      max-width: 90%;
      text-align: center;
    }
    .toast.show { opacity: 1; }

    @media print {
      header, .bottom-bar, .action-grid, #registroView { display: none !important; }
      body { background: #fff; padding: 0; }
      #cierreView { display: block !important; }
      .report-card { box-shadow: none; padding: 0; }
    }
  </style>
</head>
<body>

<header>
  <h1>Cierre de Farmacia por Voz</h1>
  <p>Frascos · Inyectables · Tabletas</p>
</header>

<div id="toast" class="toast"></div>

<main class="container">
  <!-- VISTA DE REGISTRO -->
  <section id="registroView">
    <div class="tabs">
      <button class="tab-btn active" data-cat="Frascos" onclick="selectCat('Frascos')">
        <span>🧴 Frascos</span>
        <span class="badge" id="badge-Frascos">0</span>
      </button>
      <button class="tab-btn" data-cat="Inyectables" onclick="selectCat('Inyectables')">
        <span>💉 Inyectables</span>
        <span class="badge" id="badge-Inyectables">0</span>
      </button>
      <button class="tab-btn" data-cat="Tabletas" onclick="selectCat('Tabletas')">
        <span>💊 Tabletas</span>
        <span class="badge" id="badge-Tabletas">0</span>
      </button>
    </div>

    <div class="mic-card">
      <div class="mic-label" id="micLabel">Dictar para: <strong>Frascos</strong></div>
      <button class="mic-btn" id="micBtn" onclick="toggleListening()" aria-label="Dictar por voz">🎤</button>
      <div class="status-text" id="statusText">Tocá el micrófono y hablá</div>
      <div class="hint-text">Ejemplo: "Amoxicilina suspensión 2" o "Ibuprofeno 400 quince"</div>

      <div class="manual-row">
        <input type="text" id="manualInput" placeholder="O escribí aquí (ej. Paracetamol 10)" onkeydown="if(event.key==='Enter') addManual()" />
        <button class="btn-add" onclick="addManual()">+</button>
      </div>
    </div>

    <div class="section-header">
      <h2 id="listTitle">Registros en Frascos</h2>
      <button class="filter-toggle" id="filterToggle" onclick="toggleShowAll()">Ver todos</button>
    </div>

    <div class="record-list" id="recordList"></div>
  </section>

  <!-- VISTA DE CIERRE -->
  <section id="cierreView">
    <div class="report-card" id="reportCard">
      <div class="report-title">Reporte de Cierre de Turno</div>
      <div class="report-date" id="reportDate"></div>
      <div id="reportBody"></div>
    </div>

    <div class="action-grid">
      <button class="btn-sec primary" onclick="copyReport()">📋 Copiar listado</button>
      <button class="btn-sec" onclick="window.print()">🖨️ Imprimir / PDF</button>
      <button class="btn-sec" style="grid-column: span 2;" onclick="closeReport()">← Volver a dictar</button>
      <button class="btn-sec danger" onclick="clearAll()">🗑️ Nuevo turno (Limpiar todo)</button>
    </div>
  </section>
</main>

<div class="bottom-bar" id="bottomBar">
  <button class="btn-cierre" onclick="openReport()">📋 Hacer Cierre (<span id="totalUnitsBar">0</span> unid.)</button>
</div>

<script>
  const STORAGE_KEY = 'farmacia_cierre_voz_v1';
  const CATS = ['Frascos', 'Inyectables', 'Tabletas'];

  let state = {
    currentCat: 'Frascos',
    showAll: false,
    records: []
  };

  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) state.records = JSON.parse(saved);
  } catch (e) {}

  function saveState() {
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state.records)); } catch (e) {}
  }

  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(t._timer);
    t._timer = setTimeout(() => t.classList.remove('show'), 2200);
  }

  function selectCat(cat) {
    state.currentCat = cat;
    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.cat === cat);
    });
    document.getElementById('micLabel').innerHTML = `Dictar para: <strong>${cat}</strong>`;
    if (!state.showAll) {
      document.getElementById('listTitle').textContent = `Registros en ${cat}`;
    }
    renderList();
  }

  function toggleShowAll() {
    state.showAll = !state.showAll;
    document.getElementById('filterToggle').textContent = state.showAll ? `Solo ${state.currentCat}` : 'Ver todos';
    document.getElementById('listTitle').textContent = state.showAll ? 'Todos los registros' : `Registros en ${state.currentCat}`;
    renderList();
  }

  // Números en palabras en español
  const WORD_NUMS = {
    'uno':1,'una':1,'un':1,'dos':2,'tres':3,'cuatro':4,'cinco':5,'seis':6,'siete':7,'ocho':8,'nueve':9,'diez':10,
    'once':11,'doce':12,'trece':13,'catorce':14,'quince':15,'dieciseis':16,'dieciséis':16,'diecisiete':17,
    'dieciocho':18,'diecinueve':19,'veinte':20,'veintiuno':21,'veintidos':22,'veintidós':22,'veintitres':23,
    'veintitrés':23,'veinticuatro':24,'veinticinco':25,'veintiseis':26,'veintiséis':26,'veintisiete':27,
    'veintiocho':28,'veintinueve':29,'treinta':30,'cuarenta':40,'cincuenta':50,'sesenta':60,'setenta':70,
    'ochenta':80,'noventa':90,'cien':100,'ciento':100
  };

  function detectCategory(text) {
    const low = text.toLowerCase();
    if (/(frasco|jarabe|suspensi[oó]n|gotas|el[ií]xir|soluci[oó]n oral)/.test(low)) return 'Frascos';
    if (/(inyectable|ampolla|vial|suero|iv|im|intramuscular|intravenos)/.test(low)) return 'Inyectables';
    if (/(tableta|pastilla|c[aá]psula|comprimido|v[ií]a oral|gragea)/.test(low)) return 'Tabletas';
    return null;
  }

  function parseSpeech(raw) {
    let text = raw.trim().replace(/[.,;:]+$/g, '');
    if (!text) return null;

    // Detectar categoría automática si la mencionó
    const autoCat = detectCategory(text);
    const cat = autoCat || state.currentCat;

    // Buscar número al final (en dígitos)
    let qty = 1;
    let name = text;

    const endNum = text.match(/^(.*?)\s+(?:cantidad\s+|fueron\s+|se dieron\s+|son\s+)?(\d+)\s*(?:unidades?|unid|tab|tabletas?|amp|ampollas?|frascos?|caps?|c[aá]psulas?)?$/i);
    if (endNum && endNum[1].trim().length > 0) {
      name = endNum[1].trim();
      qty = parseInt(endNum[2], 10) || 1;
    } else {
      // Buscar número en palabras al final (ej. "treinta y cinco" o "quince")
      const tokens = text.toLowerCase().split(/\s+/);
      const last = tokens[tokens.length - 1];
      const prev = tokens[tokens.length - 2];
      const prev2 = tokens[tokens.length - 3];

      if (tokens.length >= 4 && prev === 'y' && WORD_NUMS[prev2] >= 30 && WORD_NUMS[last] < 10) {
        qty = WORD_NUMS[prev2] + WORD_NUMS[last];
        name = text.split(/\s+/).slice(0, -3).join(' ');
      } else if (tokens.length >= 2 && WORD_NUMS[last] !== undefined) {
        qty = WORD_NUMS[last];
        name = text.split(/\s+/).slice(0, -1).join(' ');
      }
    }

    name = name.replace(/\s+(?:cantidad|se dieron|fueron|son)$/i, '').trim();
    if (!name) name = text;
    // Capitalizar primera letra
    name = name.charAt(0).toUpperCase() + name.slice(1);

    return { name, qty: Math.max(1, qty), cat };
  }

  function addRecord(rawText) {
    const parsed = parseSpeech(rawText);
    if (!parsed) return;
    const now = new Date();
    const time = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    state.records.unshift({
      id: Date.now() + Math.random(),
      name: parsed.name,
      qty: parsed.qty,
      cat: parsed.cat,
      time
    });
    saveState();
    renderList();
    showToast(`+${parsed.qty} ${parsed.name} (${parsed.cat})`);
  }

  function addManual() {
    const input = document.getElementById('manualInput');
    if (!input.value.trim()) return;
    addRecord(input.value);
    input.value = '';
  }

  function changeQty(id, delta) {
    const rec = state.records.find(r => r.id === id);
    if (!rec) return;
    rec.qty = Math.max(1, rec.qty + delta);
    saveState();
    renderList();
  }

  function changeCat(id, newCat) {
    const rec = state.records.find(r => r.id === id);
    if (!rec) return;
    rec.cat = newCat;
    saveState();
    renderList();
  }

  function deleteRec(id) {
    state.records = state.records.filter(r => r.id !== id);
    saveState();
    renderList();
  }

  function renderList() {
    // Actualizar contadores
    let totalUnits = 0;
    CATS.forEach(c => {
      const units = state.records.filter(r => r.cat === c).reduce((s, r) => s + r.qty, 0);
      totalUnits += units;
      document.getElementById(`badge-${c}`).textContent = units;
    });
    document.getElementById('totalUnitsBar').textContent = totalUnits;

    const listEl = document.getElementById('recordList');
    const items = state.showAll ? state.records : state.records.filter(r => r.cat === state.currentCat);

    if (items.length === 0) {
      listEl.innerHTML = `<div class="empty-msg">No hay registros en <strong>${state.showAll ? 'ninguna categoría' : state.currentCat}</strong> todavía.</div>`;
      return;
    }

    listEl.innerHTML = items.map(r => `
      <div class="record-item" data-cat="${r.cat}">
        <div class="rec-info">
          <div class="rec-name">${escapeHtml(r.name)}</div>
          <div class="rec-meta">
            <span>${r.time}</span>
            <select class="cat-select" onchange="changeCat(${r.id}, this.value)">
              ${CATS.map(c => `<option value="${c}" ${c === r.cat ? 'selected' : ''}>${c}</option>`).join('')}
            </select>
          </div>
        </div>
        <div class="qty-controls">
          <button class="qty-btn" onclick="changeQty(${r.id}, -1)">−</button>
          <span class="qty-val">${r.qty}</span>
          <button class="qty-btn" onclick="changeQty(${r.id}, 1)">+</button>
          <button class="del-btn" onclick="deleteRec(${r.id})" aria-label="Eliminar">✕</button>
        </div>
      </div>
    `).join('');
  }

  function escapeHtml(str) {
    return str.replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]));
  }

  // Reconocimiento de voz
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
  let recognition = null;
  let isListening = false;

  if (SpeechRecognition) {
    recognition = new SpeechRecognition();
    recognition.lang = 'es-HN';
    recognition.interimResults = false;
    recognition.maxAlternatives = 1;

    recognition.onstart = () => {
      isListening = true;
      document.getElementById('micBtn').classList.add('listening');
      document.getElementById('statusText').textContent = 'Escuchando... hablá claro';
    };

    recognition.onresult = (event) => {
      const transcript = event.results[0][0].transcript;
      document.getElementById('statusText').textContent = `Escuché: "${transcript}"`;
      addRecord(transcript);
    };

    recognition.onerror = (event) => {
      document.getElementById('statusText').textContent =
        event.error === 'not-allowed' ? 'Permití el micrófono en el navegador' : 'No se escuchó bien, intentá de nuevo';
    };

    recognition.onend = () => {
      isListening = false;
      document.getElementById('micBtn').classList.remove('listening');
    };
  }

  function toggleListening() {
    if (!recognition) {
      showToast('Este navegador no soporta voz; usá el cuadro de texto.');
      return;
    }
    if (isListening) {
      recognition.stop();
    } else {
      try { recognition.start(); } catch (e) {}
    }
  }

  // Cierre consolidado
  function buildSummary() {
    const summary = {};
    CATS.forEach(c => { summary[c] = new Map(); });

    state.records.forEach(r => {
      const key = r.name.trim().toLowerCase().replace(/\s+/g, ' ');
      const map = summary[r.cat] || summary['Tabletas'];
      if (map.has(key)) {
        map.get(key).qty += r.qty;
      } else {
        map.set(key, { name: r.name.trim(), qty: r.qty });
      }
    });
    return summary;
  }

  function openReport() {
    document.getElementById('registroView').style.display = 'none';
    document.getElementById('bottomBar').style.display = 'none';
    document.getElementById('cierreView').style.display = 'block';

    const now = new Date();
    document.getElementById('reportDate').textContent =
      `Fecha: ${now.toLocaleDateString()} · ${now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}`;

    const summary = buildSummary();
    let html = '';
    let grandItems = 0;
    let grandUnits = 0;

    CATS.forEach(cat => {
      const rows = Array.from(summary[cat].values()).sort((a, b) => a.name.localeCompare(b.name, 'es'));
      const subUnits = rows.reduce((s, x) => s + x.qty, 0);
      grandItems += rows.length;
      grandUnits += subUnits;

      html += `<div class="report-block ${cat}">
        <h3><span>${cat.toUpperCase()}</span><span>${subUnits} unid.</span></h3>`;
      if (rows.length === 0) {
        html += `<p style="font-size:0.85rem;color:#64748b;padding:4px 8px;">Sin salidas registradas.</p>`;
      } else {
        html += `<table class="report-table">`;
        rows.forEach(row => {
          html += `<tr><td>${escapeHtml(row.name)}</td><td>${row.qty}</td></tr>`;
        });
        html += `</table>`;
      }
      html += `</div>`;
    });

    html += `<div class="report-total"><span>Total general (${grandItems} ítems)</span><span>${grandUnits} unid.</span></div>`;
    document.getElementById('reportBody').innerHTML = html;
  }

  function closeReport() {
    document.getElementById('cierreView').style.display = 'none';
    document.getElementById('registroView').style.display = 'block';
    document.getElementById('bottomBar').style.display = 'flex';
  }

  function copyReport() {
    const summary = buildSummary();
    const now = new Date();
    let text = `CIERRE DE FARMACIA - ${now.toLocaleDateString()} ${now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}
`;
    let grandUnits = 0;

    CATS.forEach(cat => {
      const rows = Array.from(summary[cat].values()).sort((a, b) => a.name.localeCompare(b.name, 'es'));
      const subUnits = rows.reduce((s, x) => s + x.qty, 0);
      grandUnits += subUnits;
      text += `
--- ${cat.toUpperCase()} (${subUnits}) ---
`;
      if (rows.length === 0) {
        text += `(Sin salidas)
`;
      } else {
        rows.forEach(r => { text += `• ${r.name}: ${r.qty}
`; });
      }
    });
    text += `
TOTAL GENERAL: ${grandUnits} unidades`;

    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(() => showToast('Listado copiado para pegar'));
    } else {
      const ta = document.createElement('textarea');
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      document.body.removeChild(ta);
      showToast('Listado copiado para pegar');
    }
  }

  function clearAll() {
    if (!confirm('¿Seguro que querés borrar todo para iniciar un nuevo turno?')) return;
    state.records = [];
    saveState();
    renderList();
    closeReport();
    showToast('Listo para nuevo turno');
  }

  renderList();
</script>
</body>
</html>
