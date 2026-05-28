# Dompet-harian
Pemasukan-pengeluaran
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Dompet Harian</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&family=DM+Mono:wght@400;500&display=swap');

:root {
  --bg: #f0f4f0;
  --white: #ffffff;
  --card: #ffffff;
  --green: #2d6a4f;
  --green-light: #52b788;
  --green-pale: #d8f3dc;
  --red: #e63946;
  --red-pale: #ffe8e9;
  --yellow: #f4a261;
  --text: #1b2d24;
  --muted: #6b8f71;
  --border: #c8e6c9;
  --shadow: 0 2px 16px rgba(45,106,79,0.10);
  --font: 'Outfit', sans-serif;
  --mono: 'DM Mono', monospace;
  --radius: 16px;
}

* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

body {
  font-family: var(--font);
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  padding-bottom: 80px;
}

/* Header */
.header {
  background: var(--green);
  padding: 20px 16px 28px;
  position: relative;
  overflow: hidden;
}

.header::after {
  content: '';
  position: absolute;
  bottom: -20px; left: 0; right: 0;
  height: 40px;
  background: var(--bg);
  border-radius: 50% 50% 0 0 / 100% 100% 0 0;
}

.header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
}

.app-name {
  font-size: 1rem;
  font-weight: 700;
  color: var(--green-pale);
  letter-spacing: 0.5px;
}

.date-badge {
  font-size: 0.72rem;
  background: rgba(255,255,255,0.15);
  color: #fff;
  padding: 4px 10px;
  border-radius: 20px;
  font-family: var(--mono);
}

.balance-section { text-align: center; }

.balance-label {
  font-size: 0.75rem;
  color: rgba(255,255,255,0.65);
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-bottom: 4px;
}

.balance-amount {
  font-size: 2.2rem;
  font-weight: 800;
  color: #fff;
  letter-spacing: -1px;
  line-height: 1;
}

.balance-amount.negative { color: #ff8fa3; }

.balance-sub {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 12px;
}

.bal-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.78rem;
  color: rgba(255,255,255,0.8);
}

.bal-dot {
  width: 8px; height: 8px;
  border-radius: 50%;
}

.bal-dot.in { background: #b7e4c7; }
.bal-dot.out { background: #ff8fa3; }

/* Main content */
.content { padding: 8px 14px 0; }

/* Tabs */
.tabs {
  display: flex;
  background: var(--white);
  border-radius: 12px;
  padding: 4px;
  margin-bottom: 14px;
  box-shadow: var(--shadow);
}

.tab {
  flex: 1;
  padding: 9px;
  text-align: center;
  font-size: 0.8rem;
  font-weight: 600;
  border-radius: 9px;
  cursor: pointer;
  transition: all 0.2s;
  color: var(--muted);
  border: none;
  background: none;
  font-family: var(--font);
}

.tab.active {
  background: var(--green);
  color: #fff;
  box-shadow: 0 2px 8px rgba(45,106,79,0.3);
}

/* Page */
.page { display: none; }
.page.active { display: block; }

/* Add transaction form */
.form-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 16px;
  margin-bottom: 14px;
  box-shadow: var(--shadow);
}

.form-title {
  font-size: 0.7rem;
  font-weight: 600;
  color: var(--muted);
  letter-spacing: 1.5px;
  text-transform: uppercase;
  margin-bottom: 12px;
}

.type-toggle {
  display: flex;
  gap: 8px;
  margin-bottom: 14px;
}

.type-btn {
  flex: 1;
  padding: 10px;
  border-radius: 10px;
  border: 2px solid var(--border);
  background: none;
  font-family: var(--font);
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  color: var(--muted);
}

.type-btn.active-in {
  border-color: var(--green-light);
  background: var(--green-pale);
  color: var(--green);
}

.type-btn.active-out {
  border-color: var(--red);
  background: var(--red-pale);
  color: var(--red);
}

.field { margin-bottom: 12px; }

.field label {
  display: block;
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--muted);
  margin-bottom: 5px;
  letter-spacing: 0.5px;
}

.field input, .field select {
  width: 100%;
  padding: 11px 14px;
  border-radius: 10px;
  border: 1.5px solid var(--border);
  font-family: var(--font);
  font-size: 0.9rem;
  color: var(--text);
  background: var(--bg);
  outline: none;
  transition: border-color 0.2s;
  -webkit-appearance: none;
}

.field input:focus, .field select:focus {
  border-color: var(--green-light);
  background: #fff;
}

.amount-wrap { position: relative; }
.amount-wrap span {
  position: absolute;
  left: 14px; top: 50%;
  transform: translateY(-50%);
  font-weight: 700;
  color: var(--muted);
  font-size: 0.9rem;
}
.amount-wrap input { padding-left: 30px; }

.cats {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 14px;
}

.cat-chip {
  padding: 5px 12px;
  border-radius: 20px;
  border: 1.5px solid var(--border);
  font-size: 0.75rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s;
  color: var(--muted);
  background: none;
  font-family: var(--font);
}

.cat-chip.selected {
  background: var(--green);
  border-color: var(--green);
  color: #fff;
}

.submit-btn {
  width: 100%;
  padding: 13px;
  background: var(--green);
  color: #fff;
  border: none;
  border-radius: 12px;
  font-family: var(--font);
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s;
  letter-spacing: 0.3px;
}

.submit-btn:active { transform: scale(0.98); }

/* Transaction list */
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.section-title {
  font-size: 0.72rem;
  font-weight: 700;
  color: var(--muted);
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

.clear-btn {
  font-size: 0.7rem;
  color: var(--red);
  background: none;
  border: none;
  font-family: var(--font);
  cursor: pointer;
  font-weight: 600;
}

.tx-list { display: flex; flex-direction: column; gap: 8px; }

.tx-item {
  background: var(--white);
  border-radius: 12px;
  padding: 12px 14px;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: var(--shadow);
  animation: slideIn 0.2s ease;
}

@keyframes slideIn {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

.tx-icon {
  width: 40px; height: 40px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.tx-icon.in { background: var(--green-pale); }
.tx-icon.out { background: var(--red-pale); }

.tx-info { flex: 1; min-width: 0; }

.tx-desc {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 2px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.tx-meta {
  font-size: 0.68rem;
  color: var(--muted);
  display: flex;
  gap: 6px;
}

.tx-cat {
  background: var(--green-pale);
  color: var(--green);
  padding: 1px 7px;
  border-radius: 10px;
  font-weight: 600;
}

.tx-amount {
  font-family: var(--mono);
  font-size: 0.9rem;
  font-weight: 500;
  flex-shrink: 0;
}

.tx-amount.in { color: var(--green); }
.tx-amount.out { color: var(--red); }

.tx-del {
  width: 24px; height: 24px;
  border-radius: 6px;
  background: var(--bg);
  border: none;
  color: var(--muted);
  font-size: 0.8rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.empty-state {
  text-align: center;
  padding: 32px 0;
  color: var(--muted);
  font-size: 0.85rem;
}

.empty-state .emoji { font-size: 2.5rem; margin-bottom: 8px; }

/* Chart page */
.chart-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 16px;
  margin-bottom: 14px;
  box-shadow: var(--shadow);
}

.chart-card canvas { max-height: 220px; }

.summary-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 14px;
}

.sum-box {
  background: var(--white);
  border-radius: var(--radius);
  padding: 14px;
  box-shadow: var(--shadow);
}

.sum-box .lbl {
  font-size: 0.68rem;
  font-weight: 600;
  color: var(--muted);
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-bottom: 4px;
}

.sum-box .val {
  font-family: var(--mono);
  font-size: 1.05rem;
  font-weight: 500;
}

.sum-box.green .val { color: var(--green); }
.sum-box.red .val { color: var(--red); }
.sum-box.blue .val { color: #2196f3; }

/* Export page */
.export-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 16px;
  margin-bottom: 14px;
  box-shadow: var(--shadow);
}

.export-title {
  font-size: 0.72rem;
  font-weight: 700;
  color: var(--muted);
  letter-spacing: 1.5px;
  text-transform: uppercase;
  margin-bottom: 14px;
}

.export-btn {
  width: 100%;
  padding: 13px;
  border-radius: 12px;
  border: none;
  font-family: var(--font);
  font-size: 0.88rem;
  font-weight: 600;
  cursor: pointer;
  margin-bottom: 10px;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.export-btn.csv { background: var(--green-pale); color: var(--green); }
.export-btn.copy { background: #e3f2fd; color: #1565c0; }
.export-btn.reset { background: var(--red-pale); color: var(--red); }
.export-btn:active { transform: scale(0.98); }

.ringkasan-text {
  background: var(--bg);
  border-radius: 10px;
  padding: 14px;
  font-family: var(--mono);
  font-size: 0.75rem;
  line-height: 1.8;
  color: var(--text);
  white-space: pre-wrap;
  word-break: break-word;
}

/* Bottom nav */
.bottom-nav {
  position: fixed;
  bottom: 0; left: 0; right: 0;
  background: var(--white);
  border-top: 1px solid var(--border);
  display: flex;
  padding: 8px 0 12px;
  z-index: 100;
}

.nav-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  cursor: pointer;
  border: none;
  background: none;
  font-family: var(--font);
  font-size: 0.62rem;
  color: var(--muted);
  font-weight: 600;
  transition: color 0.2s;
}

.nav-item.active { color: var(--green); }

.nav-item .icon { font-size: 1.3rem; }

/* Toast */
.toast {
  position: fixed;
  bottom: 90px; left: 50%;
  transform: translateX(-50%) translateY(20px);
  background: var(--text);
  color: #fff;
  padding: 8px 18px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 500;
  opacity: 0;
  transition: all 0.3s;
  z-index: 200;
  white-space: nowrap;
}

.toast.show {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}
</style>
</head>
<body>

<!-- Header -->
<div class="header">
  <div class="header-top">
    <div class="app-name">💰 DOMPET HARIAN</div>
    <div class="date-badge" id="todayDate"></div>
  </div>
  <div class="balance-section">
    <div class="balance-label">Saldo Hari Ini</div>
    <div class="balance-amount" id="balanceDisplay">Rp 0</div>
    <div class="balance-sub">
      <div class="bal-item"><div class="bal-dot in"></div><span id="totalInDisplay">Rp 0</span></div>
      <div class="bal-item"><div class="bal-dot out"></div><span id="totalOutDisplay">Rp 0</span></div>
    </div>
  </div>
</div>

<!-- Content -->
<div class="content">

  <!-- CATAT -->
  <div class="page active" id="page-catat">
    <div class="form-card">
      <div class="form-title">Tambah Transaksi</div>

      <div class="type-toggle">
        <button class="type-btn active-in" id="btnIn" onclick="setType('in')">⬆️ Pemasukan</button>
        <button class="type-btn" id="btnOut" onclick="setType('out')">⬇️ Pengeluaran</button>
      </div>

      <div class="field">
        <label>Jumlah (Rp)</label>
        <div class="amount-wrap">
          <span>Rp</span>
          <input type="number" id="inputAmount" placeholder="0" inputmode="numeric">
        </div>
      </div>

      <div class="field">
        <label>Keterangan</label>
        <input type="text" id="inputDesc" placeholder="contoh: Gaji, Makan siang...">
      </div>

      <div class="field">
        <label>Kategori</label>
        <div class="cats" id="catContainer"></div>
      </div>

      <button class="submit-btn" onclick="addTransaction()">+ Simpan</button>
    </div>

    <div class="section-header">
      <div class="section-title">Hari Ini</div>
      <button class="clear-btn" onclick="clearToday()">Hapus semua</button>
    </div>
    <div class="tx-list" id="txList"></div>
  </div>

  <!-- GRAFIK -->
  <div class="page" id="page-grafik">
    <div class="summary-grid">
      <div class="sum-box green">
        <div class="lbl">Total Masuk</div>
        <div class="val" id="sumIn">Rp 0</div>
      </div>
      <div class="sum-box red">
        <div class="lbl">Total Keluar</div>
        <div class="val" id="sumOut">Rp 0</div>
      </div>
      <div class="sum-box blue">
        <div class="lbl">Transaksi</div>
        <div class="val" id="sumCount">0</div>
      </div>
      <div class="sum-box" id="sumBalBox">
        <div class="lbl">Saldo Bersih</div>
        <div class="val" id="sumBal">Rp 0</div>
      </div>
    </div>

    <div class="chart-card">
      <div class="section-title" style="margin-bottom:12px">Pemasukan vs Pengeluaran</div>
      <canvas id="barChart"></canvas>
    </div>

    <div class="chart-card">
      <div class="section-title" style="margin-bottom:12px">Komposisi Pengeluaran</div>
      <canvas id="pieChart"></canvas>
    </div>
  </div>

  <!-- RINGKASAN -->
  <div class="page" id="page-ringkasan">
    <div class="export-card">
      <div class="export-title">Export & Ringkasan</div>
      <div class="ringkasan-text" id="ringkasanText"></div>
    </div>

    <div class="export-card">
      <div class="export-title">Aksi</div>
      <button class="export-btn csv" onclick="exportCSV()">📄 Export ke CSV</button>
      <button class="export-btn copy" onclick="copyRingkasan()">📋 Salin Ringkasan</button>
      <button class="export-btn reset" onclick="resetAll()">🗑️ Reset Semua Data</button>
    </div>
  </div>

</div>

<!-- Bottom Nav -->
<div class="bottom-nav">
  <button class="nav-item active" id="nav-catat" onclick="showPage('catat')">
    <span class="icon">✏️</span>Catat
  </button>
  <button class="nav-item" id="nav-grafik" onclick="showPage('grafik')">
    <span class="icon">📊</span>Grafik
  </button>
  <button class="nav-item" id="nav-ringkasan" onclick="showPage('ringkasan')">
    <span class="icon">📤</span>Export
  </button>
</div>

<div class="toast" id="toast"></div>

<script>
// Telegram WebApp init
if (window.Telegram?.WebApp) {
  window.Telegram.WebApp.ready();
  window.Telegram.WebApp.expand();
}

// State
const CATS_IN = ['💼 Gaji', '💰 Bonus', '🎁 Hadiah', '📈 Investasi', '🏠 Sewa', '🔄 Transfer', '📦 Lainnya'];
const CATS_OUT = ['🍜 Makan', '🚗 Transport', '🏠 Rumah', '💊 Kesehatan', '🎮 Hiburan', '🛍️ Belanja', '📱 Tagihan', '📦 Lainnya'];

let currentType = 'in';
let selectedCat = '';
let transactions = JSON.parse(localStorage.getItem('dompet_tx') || '[]');
let barChartInst = null, pieChartInst = null;

// Init
function init() {
  const now = new Date();
  document.getElementById('todayDate').textContent =
    now.toLocaleDateString('id-ID', { weekday: 'short', day: 'numeric', month: 'short' });
  renderCats();
  renderTx();
  updateBalance();
}

function setType(type) {
  currentType = type;
  selectedCat = '';
  document.getElementById('btnIn').className = 'type-btn' + (type === 'in' ? ' active-in' : '');
  document.getElementById('btnOut').className = 'type-btn' + (type === 'out' ? ' active-out' : '');
  renderCats();
}

function renderCats() {
  const cats = currentType === 'in' ? CATS_IN : CATS_OUT;
  const container = document.getElementById('catContainer');
  container.innerHTML = '';
  cats.forEach(c => {
    const btn = document.createElement('button');
    btn.className = 'cat-chip' + (selectedCat === c ? ' selected' : '');
    btn.textContent = c;
    btn.onclick = () => { selectedCat = c; renderCats(); };
    container.appendChild(btn);
  });
}

function addTransaction() {
  const amount = parseFloat(document.getElementById('inputAmount').value);
  const desc = document.getElementById('inputDesc').value.trim();

  if (!amount || amount <= 0) { showToast('Masukkan jumlah yang valid!'); return; }
  if (!desc) { showToast('Isi keterangan dulu!'); return; }

  const tx = {
    id: Date.now(),
    type: currentType,
    amount,
    desc,
    cat: selectedCat || (currentType === 'in' ? '📦 Lainnya' : '📦 Lainnya'),
    time: new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' }),
    date: new Date().toLocaleDateString('id-ID')
  };

  transactions.unshift(tx);
  save();
  renderTx();
  updateBalance();

  document.getElementById('inputAmount').value = '';
  document.getElementById('inputDesc').value = '';
  selectedCat = '';
  renderCats();
  showToast(currentType === 'in' ? '✅ Pemasukan dicatat!' : '✅ Pengeluaran dicatat!');
}

function deleteTransaction(id) {
  transactions = transactions.filter(t => t.id !== id);
  save();
  renderTx();
  updateBalance();
}

function renderTx() {
  const list = document.getElementById('txList');
  const today = new Date().toLocaleDateString('id-ID');
  const todayTx = transactions.filter(t => t.date === today);

  if (todayTx.length === 0) {
    list.innerHTML = `<div class="empty-state"><div class="emoji">📭</div><div>Belum ada transaksi hari ini</div></div>`;
    return;
  }

  list.innerHTML = todayTx.map(tx => `
    <div class="tx-item">
      <div class="tx-icon ${tx.type}">${tx.type === 'in' ? '⬆️' : '⬇️'}</div>
      <div class="tx-info">
        <div class="tx-desc">${tx.desc}</div>
        <div class="tx-meta">
          <span class="tx-cat">${tx.cat}</span>
          <span>${tx.time}</span>
        </div>
      </div>
      <div class="tx-amount ${tx.type}">${tx.type === 'in' ? '+' : '-'}${fmt(tx.amount)}</div>
      <button class="tx-del" onclick="deleteTransaction(${tx.id})">✕</button>
    </div>
  `).join('');
}

function updateBalance() {
  const today = new Date().toLocaleDateString('id-ID');
  const todayTx = transactions.filter(t => t.date === today);
  const totalIn = todayTx.filter(t => t.type === 'in').reduce((s, t) => s + t.amount, 0);
  const totalOut = todayTx.filter(t => t.type === 'out').reduce((s, t) => s + t.amount, 0);
  const balance = totalIn - totalOut;

  const balEl = document.getElementById('balanceDisplay');
  balEl.textContent = (balance < 0 ? '-' : '') + fmt(Math.abs(balance));
  balEl.className = 'balance-amount' + (balance < 0 ? ' negative' : '');

  document.getElementById('totalInDisplay').textContent = fmt(totalIn);
  document.getElementById('totalOutDisplay').textContent = fmt(totalOut);
}

function renderGrafik() {
  const today = new Date().toLocaleDateString('id-ID');
  const todayTx = transactions.filter(t => t.date === today);
  const totalIn = todayTx.filter(t => t.type === 'in').reduce((s, t) => s + t.amount, 0);
  const totalOut = todayTx.filter(t => t.type === 'out').reduce((s, t) => s + t.amount, 0);
  const balance = totalIn - totalOut;

  document.getElementById('sumIn').textContent = fmt(totalIn);
  document.getElementById('sumOut').textContent = fmt(totalOut);
  document.getElementById('sumCount').textContent = todayTx.length;
  const sumBalEl = document.getElementById('sumBal');
  sumBalEl.textContent = (balance < 0 ? '-' : '') + fmt(Math.abs(balance));
  sumBalEl.style.color = balance >= 0 ? 'var(--green)' : 'var(--red)';

  // Bar chart
  if (barChartInst) barChartInst.destroy();
  const bCtx = document.getElementById('barChart').getContext('2d');
  barChartInst = new Chart(bCtx, {
    type: 'bar',
    data: {
      labels: ['Pemasukan', 'Pengeluaran'],
      datasets: [{
        data: [totalIn, totalOut],
        backgroundColor: ['#b7e4c7', '#ffb3c1'],
        borderColor: ['#52b788', '#e63946'],
        borderWidth: 2,
        borderRadius: 8,
      }]
    },
    options: {
      responsive: true,
      plugins: { legend: { display: false } },
      scales: {
        y: {
          beginAtZero: true,
          ticks: {
            callback: v => 'Rp ' + (v >= 1000000 ? (v/1000000).toFixed(1)+'jt' : v >= 1000 ? (v/1000).toFixed(0)+'rb' : v),
            font: { size: 10 }
          }
        }
      }
    }
  });

  // Pie chart (pengeluaran per kategori)
  const outTx = todayTx.filter(t => t.type === 'out');
  const catMap = {};
  outTx.forEach(t => { catMap[t.cat] = (catMap[t.cat] || 0) + t.amount; });
  const catLabels = Object.keys(catMap);
  const catVals = Object.values(catMap);
  const colors = ['#52b788','#f4a261','#e63946','#2196f3','#9c27b0','#ff9800','#009688','#795548'];

  if (pieChartInst) pieChartInst.destroy();
  const pCtx = document.getElementById('pieChart').getContext('2d');

  if (catLabels.length === 0) {
    pCtx.clearRect(0, 0, 300, 220);
    pCtx.fillStyle = '#6b8f71';
    pCtx.font = '14px Outfit';
    pCtx.textAlign = 'center';
    pCtx.fillText('Belum ada pengeluaran', 150, 110);
    return;
  }

  pieChartInst = new Chart(pCtx, {
    type: 'doughnut',
    data: {
      labels: catLabels,
      datasets: [{
        data: catVals,
        backgroundColor: colors.slice(0, catLabels.length),
        borderWidth: 2,
        borderColor: '#fff'
      }]
    },
    options: {
      responsive: true,
      plugins: {
        legend: { position: 'bottom', labels: { font: { size: 11 }, padding: 12 } }
      }
    }
  });
}

function renderRingkasan() {
  const today = new Date().toLocaleDateString('id-ID');
  const todayTx = transactions.filter(t => t.date === today);
  const totalIn = todayTx.filter(t => t.type === 'in').reduce((s, t) => s + t.amount, 0);
  const totalOut = todayTx.filter(t => t.type === 'out').reduce((s, t) => s + t.amount, 0);
  const balance = totalIn - totalOut;

  let text = `📅 RINGKASAN HARIAN\n`;
  text += `Tanggal: ${today}\n`;
  text += `${'─'.repeat(28)}\n`;
  text += `💚 Pemasukan  : ${fmt(totalIn)}\n`;
  text += `❤️  Pengeluaran: ${fmt(totalOut)}\n`;
  text += `${'─'.repeat(28)}\n`;
  text += `💰 Saldo Bersih: ${(balance < 0 ? '-' : '+') + fmt(Math.abs(balance))}\n\n`;

  if (todayTx.length > 0) {
    text += `📋 DETAIL TRANSAKSI\n`;
    todayTx.forEach(t => {
      text += `${t.type === 'in' ? '⬆' : '⬇'} ${t.desc} — ${(t.type === 'in' ? '+' : '-') + fmt(t.amount)}\n`;
      text += `   ${t.cat} | ${t.time}\n`;
    });
  } else {
    text += `(Belum ada transaksi hari ini)`;
  }

  document.getElementById('ringkasanText').textContent = text;
}

function exportCSV() {
  const today = new Date().toLocaleDateString('id-ID');
  const todayTx = transactions.filter(t => t.date === today);
  if (todayTx.length === 0) { showToast('Tidak ada data untuk diexport!'); return; }

  let csv = 'Waktu,Jenis,Keterangan,Kategori,Jumlah\n';
  todayTx.forEach(t => {
    csv += `${t.time},${t.type === 'in' ? 'Pemasukan' : 'Pengeluaran'},"${t.desc}","${t.cat}",${t.amount}\n`;
  });

  const blob = new Blob([csv], { type: 'text/csv' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `dompet-${today.replace(/\//g, '-')}.csv`;
  a.click();
  showToast('✅ CSV berhasil didownload!');
}

function copyRingkasan() {
  const text = document.getElementById('ringkasanText').textContent;
  navigator.clipboard.writeText(text).then(() => showToast('✅ Ringkasan disalin!')).catch(() => showToast('Gagal menyalin'));
}

function clearToday() {
  if (!confirm('Hapus semua transaksi hari ini?')) return;
  const today = new Date().toLocaleDateString('id-ID');
  transactions = transactions.filter(t => t.date !== today);
  save(); renderTx(); updateBalance();
  showToast('🗑️ Data hari ini dihapus');
}

function resetAll() {
  if (!confirm('Reset SEMUA data? Ini tidak bisa dibatalkan.')) return;
  transactions = [];
  save(); renderTx(); updateBalance();
  showToast('🗑️ Semua data direset');
}

function showPage(name) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('page-' + name).classList.add('active');
  document.getElementById('nav-' + name).classList.add('active');

  if (name === 'grafik') renderGrafik();
  if (name === 'ringkasan') renderRingkasan();
}

function save() { localStorage.setItem('dompet_tx', JSON.stringify(transactions)); }

function fmt(n) {
  if (n >= 1000000) return 'Rp ' + (n/1000000).toFixed(1).replace('.0','') + 'jt';
  if (n >= 1000) return 'Rp ' + (n/1000).toFixed(0) + 'rb';
  return 'Rp ' + n.toLocaleString('id-ID');
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

init();
</script>
</body>
</html>
