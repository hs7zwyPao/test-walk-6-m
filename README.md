<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ทดสอบเดิน 6 นาที</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<style>
  * { box-sizing: border-box; }
  body { margin: 0; font-family: "Sarabun", "Segoe UI", sans-serif; background: #f2f5f9; color: #1c2733; }
  header { background: #0b6e4f; color: #fff; padding: 14px 16px; text-align: center; font-size: 1.25rem; font-weight: 600; }
  main { max-width: 760px; margin: 0 auto; padding: 12px; }
  .card { background: #fff; border-radius: 12px; padding: 14px; margin-bottom: 12px; box-shadow: 0 1px 4px rgba(0,0,0,.1); }
  label { font-weight: 600; display: block; margin-bottom: 6px; }
  input[type=text] { width: 100%; padding: 12px; font-size: 1.05rem; border: 1px solid #b8c4d0; border-radius: 8px; }
  #map { height: 340px; border-radius: 12px; }
  .row { display: flex; gap: 10px; }
  .row > * { flex: 1; }
  button { font-size: 1.15rem; padding: 14px; border: 0; border-radius: 10px; cursor: pointer; font-weight: 600; }
  #startBtn { background: #0b6e4f; color: #fff; }
  #cancelBtn { background: #d9534f; color: #fff; }
  button:disabled { opacity: .4; cursor: not-allowed; }
  .timer { font-size: 3.6rem; font-weight: 700; text-align: center; font-variant-numeric: tabular-nums; }
  .dist { font-size: 2.2rem; font-weight: 700; text-align: center; color: #0b6e4f; }
  .sub { text-align: center; color: #5b6b7b; font-size: .95rem; }
  #gpsStatus { font-size: .9rem; margin-top: 8px; text-align: center; }
  .ok { color: #0b6e4f; } .warn { color: #c77700; } .bad { color: #c0392b; }
  #result { display: none; text-align: center; background: #e8f6ef; border: 2px solid #0b6e4f; }
  #result .big { font-size: 2.8rem; font-weight: 800; color: #0b6e4f; }
  table { width: 100%; border-collapse: collapse; font-size: .95rem; }
  th, td { padding: 8px 6px; border-bottom: 1px solid #e1e7ee; text-align: left; }
  th { background: #f0f4f8; }
  .tools { display: flex; gap: 8px; margin-top: 10px; }
  .tools button { font-size: .95rem; padding: 10px; background: #e1e7ee; }
</style>
</head>
<body>
<header>🚶 ทดสอบเดิน 6 นาที (6MWT)</header>
<main>

  <div class="card">
    <label for="name">ชื่อผู้ทดสอบ</label>
    <input type="text" id="name" placeholder="กรอกชื่อ-นามสกุล" autocomplete="off">
  </div>

  <div class="card">
    <div id="map"></div>
    <div id="gpsStatus" class="warn">กำลังค้นหาตำแหน่ง GPS...</div>
  </div>

  <div class="card">
    <div class="timer" id="timer">06:00</div>
    <div class="dist"><span id="dist">0.0</span> เมตร</div>
    <div class="sub" id="liveInfo">พร้อมเริ่มเมื่อกรอกชื่อและ GPS พร้อมใช้งาน</div>
    <div class="row" style="margin-top:12px">
      <button id="startBtn" disabled>▶ START</button>
      <button id="cancelBtn" disabled>■ ยกเลิก</button>
    </div>
  </div>

  <div class="card" id="result">
    <div>ผลการทดสอบของ <b id="rName"></b></div>
    <div class="big"><span id="rDist"></span> เมตร</div>
    <div class="sub" id="rExtra"></div>
  </div>

  <div class="card">
    <b>ประวัติผลการทดสอบ</b>
    <div style="overflow-x:auto; margin-top:8px">
      <table>
        <thead><tr><th>#</th><th>ชื่อ</th><th>วันที่-เวลา</th><th>ระยะ (ม.)</th></tr></thead>
        <tbody id="history"></tbody>
      </table>
    </div>
    <div class="tools">
      <button id="csvBtn">⬇ ดาวน์โหลด CSV</button>
      <button id="clearBtn">🗑 ล้างประวัติ</button>
    </div>
  </div>
</main>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
// ---------- การตั้งค่า ----------
const DURATION_MS = 6 * 60 * 1000; // 6 นาที
const MAX_ACCURACY = 30;           // ทิ้งจุดที่ความแม่นยำแย่กว่า 30 ม.
const MIN_STEP = 2;                // ละเว้นการขยับน้อยกว่า 2 ม. (กัน GPS สั่น)
const MAX_SPEED = 4;               // เกิน 4 ม./วินาที ถือว่าเป็นค่าผิดปกติ
const STORE_KEY = "sixmwt_results";

// ---------- ตัวแปรสถานะ ----------
let map, marker, accCircle, pathLine;
let running = false, startTime = 0, timerId = null;
let distance = 0, lastPt = null, latest = null, skipped = 0, wakeLock = null;

const $ = id => document.getElementById(id);

// ---------- แผนที่ ----------
map = L.map("map").setView([13.7563, 100.5018], 16);

// แผนที่หลัก (CARTO)
const streetMap = L.tileLayer(
  "https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png", {
    subdomains: "abcd", maxZoom: 20,
    attribution: "© OpenStreetMap contributors © CARTO"
  });

// แผนที่สำรอง (Esri)
const backupMap = L.tileLayer(
  "https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}", {
    maxZoom: 19, attribution: "Tiles © Esri"
  });

// ภาพดาวเทียม (Esri)
const satelliteMap = L.tileLayer(
  "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}", {
    maxZoom: 19, attribution: "Tiles © Esri"
  });

streetMap.addTo(map);
L.control.layers({ "แผนที่": streetMap, "ดาวเทียม": satelliteMap }).addTo(map);

// ถ้าแผนที่หลักโหลดไม่ได้ ให้สลับไปแผนที่สำรอง
let swapped = false;
streetMap.on("tileerror", () => {
  if (swapped) return;
  swapped = true;
  map.removeLayer(streetMap);
  backupMap.addTo(map);
});

pathLine = L.polyline([], { color: "#d9534f", weight: 5 }).addTo(map);

// ---------- GPS ----------
if (!("geolocation" in navigator)) {
  $("gpsStatus").textContent = "อุปกรณ์นี้ไม่รองรับ GPS";
  $("gpsStatus").className = "bad";
} else {
  navigator.geolocation.watchPosition(onPosition, onGpsError, {
    enableHighAccuracy: true, maximumAge: 0, timeout: 15000
  });
}

function onGpsError(e) {
  const msg = e.code === 1 ? "ไม่ได้รับอนุญาตใช้ตำแหน่ง กรุณาอนุญาตในเบราว์เซอร์"
            : "ไม่สามารถอ่านตำแหน่งได้ (" + e.message + ")";
  $("gpsStatus").textContent = msg;
  $("gpsStatus").className = "bad";
}

function onPosition(p) {
  const { latitude: lat, longitude: lng, accuracy } = p.coords;
  const pt = { lat, lng, acc: accuracy, t: p.timestamp };
  latest = pt;

  // อัปเดตหมุดและวงกลมความแม่นยำ
  if (!marker) {
    marker = L.marker([lat, lng]).addTo(map);
    accCircle = L.circle([lat, lng], { radius: accuracy, color: "#2a7de1", weight: 1 }).addTo(map);
    map.setView([lat, lng], 18);
  } else {
    marker.setLatLng([lat, lng]);
    accCircle.setLatLng([lat, lng]).setRadius(accuracy);
    if (running) map.panTo([lat, lng]);
  }

  const good = accuracy <= MAX_ACCURACY;
  $("gpsStatus").textContent = "ความแม่นยำ GPS ±" + Math.round(accuracy) + " ม. " +
    (good ? "(พร้อมใช้งาน)" : "(ยังไม่แม่นพอ รอสักครู่ / ออกที่โล่ง)");
  $("gpsStatus").className = good ? "ok" : "warn";
  updateStartBtn();

  if (!running) return;

  // ---------- สะสมระยะทางระหว่างทดสอบ ----------
  if (!good) { skipped++; return; }
  if (!lastPt) { lastPt = pt; pathLine.addLatLng([lat, lng]); return; }

  const d = haversine(lastPt.lat, lastPt.lng, lat, lng);
  const dt = (pt.t - lastPt.t) / 1000;
  if (d < MIN_STEP) return;
  if (dt > 0 && d / dt > MAX_SPEED) { skipped++; return; }

  distance += d;
  lastPt = pt;
  pathLine.addLatLng([lat, lng]);
  $("dist").textContent = distance.toFixed(1);
}

function haversine(lat1, lon1, lat2, lon2) {
  const R = 6371000, rad = x => x * Math.PI / 180;
  const dLat = rad(lat2 - lat1), dLon = rad(lon2 - lon1);
  const a = Math.sin(dLat / 2) ** 2 +
            Math.cos(rad(lat1)) * Math.cos(rad(lat2)) * Math.sin(dLon / 2) ** 2;
  return 2 * R * Math.asin(Math.sqrt(a));
}

// ---------- ควบคุมการทดสอบ ----------
function updateStartBtn() {
  const ready = $("name").value.trim() && latest && latest.acc <= MAX_ACCURACY && !running;
  $("startBtn").disabled = !ready;
}
$("name").addEventListener("input", updateStartBtn);

$("startBtn").addEventListener("click", async () => {
  distance = 0; skipped = 0; lastPt = latest;
  pathLine.setLatLngs([[latest.lat, latest.lng]]);
  $("dist").textContent = "0.0";
  $("result").style.display = "none";
  running = true;
  startTime = Date.now();
  $("startBtn").disabled = true;
  $("cancelBtn").disabled = false;
  $("name").disabled = true;
  $("liveInfo").textContent = "กำลังทดสอบ... เดินด้วยความเร็วที่สบายที่สุด";
  unlockAudio();
  try { wakeLock = await navigator.wakeLock?.request("screen"); } catch (e) {}
  timerId = setInterval(tick, 200);
  tick();
});

$("cancelBtn").addEventListener("click", () => {
  if (confirm("ยกเลิกการทดสอบนี้? (จะไม่บันทึกผล)")) endTest(false);
});

function tick() {
  const elapsed = Date.now() - startTime;
  const remain = Math.max(0, DURATION_MS - elapsed);
  const s = Math.ceil(remain / 1000);
  $("timer").textContent = String(Math.floor(s / 60)).padStart(2, "0") + ":" + String(s % 60).padStart(2, "0");
  if (remain <= 0) endTest(true);
}

function endTest(completed) {
  running = false;
  clearInterval(timerId);
  wakeLock?.release?.(); wakeLock = null;
  $("cancelBtn").disabled = true;
  $("name").disabled = false;
  updateStartBtn();

  if (!completed) {
    $("timer").textContent = "06:00";
    $("liveInfo").textContent = "ยกเลิกการทดสอบแล้ว";
    return;
  }

  $("timer").textContent = "00:00";
  beep(); navigator.vibrate?.([400, 200, 400, 200, 800]);

  const name = $("name").value.trim();
  const meters = Math.round(distance * 10) / 10;
  $("rName").textContent = name;
  $("rDist").textContent = meters.toFixed(1);
  $("rExtra").textContent = "เฉลี่ย " + (meters / 360 * 3.6).toFixed(2) + " กม./ชม. | ตัดจุด GPS ที่ไม่น่าเชื่อถือ " + skipped + " จุด";
  $("result").style.display = "block";
  $("liveInfo").textContent = "ครบ 6 นาทีแล้ว";
  $("result").scrollIntoView({ behavior: "smooth" });

  const list = loadResults();
  list.push({ name, time: new Date().toISOString(), meters });
  localStorage.setItem(STORE_KEY, JSON.stringify(list));
  renderHistory();
}

// ---------- เสียงแจ้งเตือน ----------
let audioCtx;
function unlockAudio() {
  try { audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)(); audioCtx.resume(); } catch (e) {}
}
function beep() {
  if (!audioCtx) return;
  [0, 0.35, 0.7].forEach(delay => {
    const o = audioCtx.createOscillator(), g = audioCtx.createGain();
    o.frequency.value = 880; o.connect(g); g.connect(audioCtx.destination);
    g.gain.value = 0.3;
    o.start(audioCtx.currentTime + delay); o.stop(audioCtx.currentTime + delay + 0.25);
  });
}

// ---------- ประวัติ / CSV ----------
function loadResults() {
  try { return JSON.parse(localStorage.getItem(STORE_KEY)) || []; } catch (e) { return []; }
}
function renderHistory() {
  const tbody = $("history");
  tbody.innerHTML = "";
  const list = loadResults().slice().reverse();
  if (!list.length) {
    tbody.innerHTML = '<tr><td colspan="4" class="sub">ยังไม่มีข้อมูล</td></tr>';
    return;
  }
  list.forEach((r, i) => {
    const tr = document.createElement("tr");
    [list.length - i, r.name, new Date(r.time).toLocaleString("th-TH"), r.meters.toFixed(1)]
      .forEach(v => { const td = document.createElement("td"); td.textContent = v; tr.appendChild(td); });
    tbody.appendChild(tr);
  });
}
$("csvBtn").addEventListener("click", () => {
  const list = loadResults();
  if (!list.length) return alert("ยังไม่มีข้อมูล");
  const esc = s => '"' + String(s).replace(/"/g, '""') + '"';
  const csv = "\uFEFFชื่อ,วันที่-เวลา,ระยะทาง(เมตร)\n" +
    list.map(r => [esc(r.name), esc(new Date(r.time).toLocaleString("th-TH")), r.meters].join(",")).join("\n");
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([csv], { type: "text/csv;charset=utf-8" }));
  a.download = "6mwt_results.csv";
  a.click();
});
$("clearBtn").addEventListener("click", () => {
  if (confirm("ลบประวัติทั้งหมด?")) { localStorage.removeItem(STORE_KEY); renderHistory(); }
});

renderHistory();
</script>
</body>
</html>
