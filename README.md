<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
  <title>Yılbaşı Hediye Çekilişi</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: radial-gradient(circle at top center, #13383e 0%, #071318 65%, #040b0e 100%);
      color: #f8fafc;
      min-height: 100vh;
    }
    .font-serif-title { font-family: 'Playfair Display', serif; }
    .glass-card {
      background: rgba(14, 31, 38, 0.92);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(245, 158, 11, 0.25);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }
    .snowflake {
      position: fixed;
      top: -10px;
      color: rgba(255, 255, 255, 0.45);
      user-select: none;
      pointer-events: none;
      z-index: 1;
      animation: fall linear infinite;
    }
    @keyframes fall {
      0% { transform: translateY(-10vh) rotate(0deg); }
      100% { transform: translateY(110vh) rotate(360deg); }
    }
  </style>
</head>
<body class="relative antialiased selection:bg-amber-500 selection:text-slate-950">

  <div id="snow-container" aria-hidden="true"></div>

  <header class="relative z-10 max-w-2xl mx-auto pt-8 pb-4 px-4 text-center">
    <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-500/10 border border-amber-400/30 text-amber-300 text-xs font-semibold tracking-wide mb-3">
      <span>🎄</span> YILBAŞI HEDİYE ÇEKİLİŞİ
    </div>
    <h1 class="font-serif-title text-3xl sm:text-4xl font-bold text-white">
      Yeni Yıl Sürpriz Eşleşmesi
    </h1>
    <p id="header-subtitle" class="text-slate-300 text-sm mt-2 max-w-md mx-auto">
      Kimin kime çıkacağını kimse bilmeden, canlı hediye notlarıyla adil çekiliş.
    </p>
  </header>

  <main class="relative z-10 max-w-2xl mx-auto px-4 pb-16">

    <!-- 1. KURULUM EKRANI -->
    <section id="setup-view" class="glass-card rounded-2xl p-6 sm:p-8 space-y-6">
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-amber-300 mb-1.5">
            Çekiliş Başlığı
          </label>
          <input id="draw-title" type="text" value="Yılbaşı Çekilişi"
            class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400" />
        </div>
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-amber-300 mb-1.5">
            Bütçe & Tarih Notu
          </label>
          <input id="draw-budget" type="text" value="Maksimum 500 TL • 31 Aralık"
            class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400" />
        </div>
      </div>

      <!-- Katılımcı Listesi -->
      <div>
        <div class="flex items-center justify-between mb-2.5">
          <label class="text-xs font-semibold uppercase tracking-wider text-amber-300">
            Katılımcılar (<span id="participant-count">3</span> Kişi)
          </label>
          <button type="button" onclick="toggleBulkBox()" class="text-xs text-amber-300 hover:underline font-medium">
            📋 Toplu İsim Yapıştır
          </button>
        </div>

        <div id="bulk-box" class="hidden mb-3 p-3.5 rounded-xl bg-slate-900 border border-slate-700 space-y-2">
          <p class="text-xs text-slate-300">İsimleri her satıra bir kişi gelecek şekilde alt alta yapıştırın:</p>
          <textarea id="bulk-textarea" rows="4"
            class="w-full rounded-lg bg-slate-950 border border-slate-700 p-2.5 text-sm text-white focus:outline-none focus:border-amber-400"
            placeholder="Ahmet&#10;Ayşe&#10;Mehmet&#10;Zeynep"></textarea>
          <button type="button" onclick="applyBulkNames()"
            class="px-4 py-1.5 rounded-lg bg-amber-500 text-slate-950 text-xs font-bold hover:bg-amber-400">
            Listeye Aktar
          </button>
        </div>

        <div id="participants-list" class="space-y-2.5"></div>

        <button type="button" onclick="addParticipant()"
          class="mt-3 w-full py-2.5 px-4 rounded-xl border border-dashed border-amber-400/50 bg-amber-500/10 hover:bg-amber-500/20 text-amber-300 text-sm font-semibold transition flex items-center justify-center gap-2 cursor-pointer">
          <span class="text-lg leading-none">+</span> Kişi Ekle
        </button>
      </div>

      <!-- Kısıtlama Kuralları -->
      <div class="pt-2 border-t border-slate-800">
        <button type="button" onclick="toggleRulesPanel()"
          class="text-xs font-semibold text-slate-300 hover:text-amber-300 flex items-center gap-1.5 cursor-pointer">
          <span>⚙️</span> Birbirine Çıkmaması Gereken Kişileri Ekle (İsteğe Bağlı)
        </button>
        <div id="rules-panel" class="hidden mt-3 p-4 rounded-xl bg-slate-900/80 border border-slate-800 space-y-3">
          <p class="text-xs text-slate-400">Seçilen iki kişi birbirine çıkmaz:</p>
          <div class="flex flex-col sm:flex-row gap-2">
            <select id="rule-person-a" class="flex-1 rounded-lg bg-slate-800 border border-slate-700 px-3 py-2 text-xs text-white"></select>
            <span class="self-center text-xs text-slate-400">ile</span>
            <select id="rule-person-b" class="flex-1 rounded-lg bg-slate-800 border border-slate-700 px-3 py-2 text-xs text-white"></select>
            <button type="button" onclick="addRestriction()"
              class="px-3.5 py-2 rounded-lg bg-amber-500 text-slate-950 font-semibold text-xs hover:bg-amber-400 cursor-pointer">
              Kural Ekle
            </button>
          </div>
          <div id="rules-list" class="flex flex-wrap gap-2"></div>
        </div>
      </div>

      <div id="setup-error" class="hidden rounded-xl bg-rose-500/15 border border-rose-500/40 px-4 py-3 text-xs text-rose-200"></div>

      <button type="button" id="generate-btn" onclick="generateDraw()"
        class="w-full py-3.5 px-6 rounded-xl bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 font-bold text-base shadow-lg transition cursor-pointer">
        🎁 Çekilişi Yap ve Linkleri Oluştur
      </button>
    </section>

    <!-- 2. LİNK DAĞITIM EKRANI -->
    <section id="links-view" class="hidden glass-card rounded-2xl p-6 sm:p-8 space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-slate-800">
        <div>
          <span class="inline-block px-2.5 py-0.5 rounded-md bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-semibold mb-1">
            ✓ Eşleşmeler ve Canlı Not Odası Hazır
          </span>
          <h2 id="result-draw-title" class="font-serif-title text-2xl font-bold text-white"></h2>
          <p id="result-draw-budget" class="text-xs text-amber-300 mt-0.5"></p>
        </div>
        <button type="button" onclick="resetToSetup()"
          class="self-start sm:self-center px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-300 border border-slate-700 cursor-pointer">
          Yeni Çekiliş Yap
        </button>
      </div>

      <div class="rounded-xl bg-amber-500/10 border border-amber-400/25 p-3.5 text-xs text-amber-100 leading-relaxed">
        <strong>Nasıl Çalışır?</strong> Her ismin yanındaki <strong>WhatsApp</strong> butonuna basarak kişiye özel linkini gönderin. Katılımcılar kendi sayfalarına hediye notu yazdığında, kendilerine hediye alacak kişi kendi linkini açtığında bu notu otomatik görür.
      </div>

      <div id="participant-links-container" class="space-y-3"></div>
    </section>

    <!-- 3. KATILIMCI ZARF & CANLI HEDİYE NOTU EKRANI -->
    <section id="participant-view" class="hidden glass-card rounded-2xl p-6 sm:p-8 space-y-6">
      <div class="text-center space-y-2">
        <span class="inline-block px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-semibold">
          🎅 Sana Özel Davetiye
        </span>
        <h2 class="font-serif-title text-2xl sm:text-3xl font-bold text-white">
          Merhaba, <span id="viewer-name" class="text-amber-300"></span>!
        </h2>
        <p id="viewer-draw-meta" class="text-xs sm:text-sm text-slate-300"></p>
      </div>

      <div id="envelope-closed" class="py-8 px-4 rounded-2xl bg-slate-900 border border-amber-500/30 text-center space-y-4">
        <div class="text-5xl">✉️</div>
        <p class="text-sm text-slate-300 max-w-xs mx-auto">
          Hediye alacağın kişiyi ve varsa bıraktığı hediye notunu görmek için zarfına dokun.
        </p>
        <button type="button" onclick="openEnvelope()"
          class="px-7 py-3.5 rounded-xl bg-gradient-to-r from-amber-500 to-yellow-500 text-slate-950 font-bold text-sm sm:text-base hover:from-amber-400 hover:to-yellow-400 cursor-pointer">
          🎁 Zarfı Aç ve Kişiyi Gör
        </button>
      </div>

      <div id="envelope-opened" class="hidden space-y-5">
        <!-- Eşleşilen Kişi ve Onun Yazdığı Hediye Notu -->
        <div class="p-6 rounded-2xl bg-gradient-to-b from-amber-500/20 to-slate-900 border border-amber-400/40 text-center space-y-3">
          <p class="text-xs uppercase tracking-widest text-amber-300 font-semibold">Hediye Alacağın Şanslı Kişi</p>
          <div id="target-name" class="font-serif-title text-3xl sm:text-4xl font-bold text-white py-1"></div>

          <!-- Karşı Tarafın Not Kutusu -->
          <div class="mt-3 p-4 rounded-xl bg-slate-950/80 border border-amber-400/30 text-left space-y-1.5">
            <div class="flex items-center justify-between">
              <span class="text-xs font-bold text-amber-300">🎁 <span id="target-note-owner"></span> Kişisinin Hediye İpucu:</span>
              <button type="button" onclick="refreshNotesFromCloud(true)" class="text-[11px] text-slate-300 hover:text-amber-300 underline cursor-pointer">
                🔄 Yenile
              </button>
            </div>
            <p id="target-gift-note-display" class="text-sm text-slate-200 italic leading-relaxed">
              Yükleniyor...
            </p>
          </div>

          <p class="text-xs text-slate-400 pt-1">Sürprizin bozulmaması için kimseye söyleme! 🤫</p>
        </div>

        <!-- Kullanıcının Kendi Hediye İpucunu Yazacağı Alan -->
        <div class="p-5 rounded-2xl bg-slate-900 border border-slate-800 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-emerald-300">📝 Senin Hediye İpucun (Sana Alacak Kişi Görür)</h3>
            <span id="note-saved-badge" class="hidden text-xs text-emerald-400 font-medium">✓ Canlı Kaydedildi</span>
          </div>
          <p class="text-xs text-slate-400">
            Buraya yazdığın not kaydedildiğinde, sana hediye alacak kişi kendi zarfını açtığında bu notu otomatik görecek:
          </p>
          <textarea id="my-gift-note" rows="3"
            class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400"
            placeholder="Örn: Kahve kupalarını çok severim, M beden giyiyorum, kitaplara bayılırım..."></textarea>
          <button type="button" id="save-note-btn" onclick="saveNoteToCloud()"
            class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-semibold cursor-pointer transition">
            💾 Notumu Kaydet ve Karşı Tarafa Göster
          </button>
          <p id="cloud-warning" class="hidden text-xs text-amber-300/90 bg-amber-500/10 border border-amber-500/30 rounded-lg p-2.5"></p>
        </div>
      </div>

      <div class="pt-2 text-center">
        <a href="#" onclick="goHome(event)" class="text-xs text-slate-400 hover:text-amber-300 underline">
          Yeni çekiliş oluşturmak için tıklayın
        </a>
      </div>
    </section>

  </main>

  <script>
    // Kar Efekti
    (function () {
      var container = document.getElementById('snow-container');
      var flakes = ['❄', '❅', '❆', '•'];
      for (var i = 0; i < 22; i++) {
        var span = document.createElement('span');
        span.className = 'snowflake';
        span.textContent = flakes[i % flakes.length];
        span.style.left = Math.random() * 100 + 'vw';
        span.style.fontSize = (Math.random() * 12 + 10) + 'px';
        span.style.animationDuration = (Math.random() * 8 + 7) + 's';
        span.style.animationDelay = (Math.random() * 6) + 's';
        container.appendChild(span);
      }
    })();

    var participants = ['', '', ''];
    var restrictions = [];
    var currentInviteData = null;

    // --- ÜCRETSİZ ORTAK BULUT NOT SERVİSİ (JSONBlob REST API) ---
    async function createCloudRoom(namesList) {
      var initialNotes = {};
      namesList.forEach(function (n) { initialNotes[n] = ''; });
      try {
        var res = await fetch('https://jsonblob.com/api/jsonBlob', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
          },
          body: JSON.stringify({ notes: initialNotes })
        });
        if (!res.ok) return null;
        var loc = res.headers.get('Location') || res.headers.get('X-jsonblob');
        if (!loc) return null;
        var parts = loc.split('/');
        return parts[parts.length - 1];
      } catch (e) {
        return null;
      }
    }

    async function fetchCloudNotes(roomId) {
      if (!roomId) return null;
      try {
        var res = await fetch('https://jsonblob.com/api/jsonBlob/' + roomId + '?t=' + Date.now(), {
          method: 'GET',
          headers: { 'Accept': 'application/json' }
        });
        if (!res.ok) return null;
        var data = await res.json();
        return data && data.notes ? data.notes : null;
      } catch (e) {
        return null;
      }
    }

    async function updateCloudNote(roomId, personName, noteText) {
      if (!roomId) return false;
      try {
        var currentNotes = await fetchCloudNotes(roomId);
        if (!currentNotes) currentNotes = {};
        currentNotes[personName] = noteText;

        var res = await fetch('https://jsonblob.com/api/jsonBlob/' + roomId, {
          method: 'PUT',
          headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
          },
          body: JSON.stringify({ notes: currentNotes })
        });
        return res.ok;
      } catch (e) {
        return false;
      }
    }

    function encodeHex(obj) {
      var json = JSON.stringify(obj);
      var bytes = new TextEncoder().encode(json);
      var hex = '';
      for (var i = 0; i < bytes.length; i++) {
        hex += bytes[i].toString(16).padStart(2, '0');
      }
      return hex;
    }

    function decodeHex(hexStr) {
      try {
        var clean = hexStr.replace(/[^0-9a-fA-F]/g, '');
        if (!clean || clean.length % 2 !== 0) return null;
        var bytes = new Uint8Array(clean.length / 2);
        for (var i = 0; i < clean.length; i += 2) {
          bytes[i / 2] = parseInt(clean.substr(i, 2), 16);
        }
        return JSON.parse(new TextDecoder().decode(bytes));
      } catch (e) {
        return null;
      }
    }

    function renderParticipants() {
      var listEl = document.getElementById('participants-list');
      var countEl = document.getElementById('participant-count');
      listEl.innerHTML = '';
      countEl.textContent = participants.length;

      for (var i = 0; i < participants.length; i++) {
        (function (idx) {
          var row = document.createElement('div');
          row.className = 'flex items-center gap-2';

          var badge = document.createElement('span');
          badge.className = 'w-7 h-7 rounded-lg bg-slate-800 border border-slate-700 text-xs font-bold text-amber-300 flex items-center justify-center shrink-0';
          badge.textContent = idx + 1;

          var input = document.createElement('input');
          input.type = 'text';
          input.value = participants[idx];
          input.placeholder = (idx + 1) + '. Katılımcı Adı';
          input.className = 'flex-1 rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400';
          input.oninput = function (e) {
            participants[idx] = e.target.value;
            updateRuleSelectors();
          };

          row.appendChild(badge);
          row.appendChild(input);

          if (participants.length > 3) {
            var delBtn = document.createElement('button');
            delBtn.type = 'button';
            delBtn.className = 'w-9 h-9 rounded-xl bg-rose-500/15 hover:bg-rose-500/30 border border-rose-500/30 text-rose-300 text-sm flex items-center justify-center shrink-0 cursor-pointer';
            delBtn.textContent = '✕';
            delBtn.onclick = function () {
              removeParticipant(idx);
            };
            row.appendChild(delBtn);
          }

          listEl.appendChild(row);
        })(i);
      }
      updateRuleSelectors();
    }

    function addParticipant() {
      participants.push('');
      renderParticipants();
      var inputs = document.getElementById('participants-list').querySelectorAll('input');
      if (inputs.length > 0) inputs[inputs.length - 1].focus();
    }

    function removeParticipant(idx) {
      if (participants.length <= 3) return;
      participants.splice(idx, 1);
      restrictions = restrictions
        .filter(function (r) { return r.a !== idx && r.b !== idx; })
        .map(function (r) {
          return {
            a: r.a > idx ? r.a - 1 : r.a,
            b: r.b > idx ? r.b - 1 : r.b
          };
        });
      renderParticipants();
      renderRules();
    }

    function toggleBulkBox() {
      document.getElementById('bulk-box').classList.toggle('hidden');
    }

    function applyBulkNames() {
      var raw = document.getElementById('bulk-textarea').value;
      var lines = raw.split(/\r?\n/).map(function (s) { return s.trim(); }).filter(function (s) { return s.length > 0; });
      if (lines.length === 0) return;
      while (lines.length < 3) lines.push('');
      participants = lines;
      restrictions = [];
      renderParticipants();
      renderRules();
      document.getElementById('bulk-box').classList.add('hidden');
    }

    function toggleRulesPanel() {
      document.getElementById('rules-panel').classList.toggle('hidden');
      updateRuleSelectors();
    }

    function updateRuleSelectors() {
      var selA = document.getElementById('rule-person-a');
      var selB = document.getElementById('rule-person-b');
      var prevA = selA.value;
      var prevB = selB.value;
      var html = '';
      for (var i = 0; i < participants.length; i++) {
        var label = participants[i].trim() || ((i + 1) + '. Katılımcı');
        html += '<option value="' + i + '">' + label + '</option>';
      }
      selA.innerHTML = html;
      selB.innerHTML = html;
      if (prevA && Number(prevA) < participants.length) selA.value = prevA;
      if (prevB && Number(prevB) < participants.length) selB.value = prevB;
      else if (participants.length > 1) selB.value = '1';
    }

    function addRestriction() {
      var a = Number(document.getElementById('rule-person-a').value);
      var b = Number(document.getElementById('rule-person-b').value);
      if (a === b) return;
      var exists = restrictions.some(function (r) {
        return (r.a === a && r.b === b) || (r.a === b && r.b === a);
      });
      if (!exists) {
        restrictions.push({ a: a, b: b });
        renderRules();
      }
    }

    function renderRules() {
      var listEl = document.getElementById('rules-list');
      listEl.innerHTML = '';
      restrictions.forEach(function (r, idx) {
        var nameA = (participants[r.a] || '').trim() || ((r.a + 1) + '. Kişi');
        var nameB = (participants[r.b] || '').trim() || ((r.b + 1) + '. Kişi');
        var tag = document.createElement('span');
        tag.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-xs text-slate-200';
        tag.innerHTML = '<span>' + nameA + ' ↔ ' + nameB + '</span>';
        var rm = document.createElement('button');
        rm.type = 'button';
        rm.className = 'text-rose-400 hover:text-rose-300 font-bold ml-1 cursor-pointer';
        rm.textContent = '×';
        rm.onclick = function () {
          restrictions.splice(idx, 1);
          renderRules();
        };
        tag.appendChild(rm);
        listEl.appendChild(tag);
      });
    }

    function solveDerangement(n, blockedSet) {
      var assigned = new Array(n).fill(-1);
      var used = new Array(n).fill(false);

      function backtrack(pos) {
        if (pos === n) return true;
        var candidates = [];
        for (var target = 0; target < n; target++) {
          if (target === pos || used[target]) continue;
          if (blockedSet.has(pos + '-' + target)) continue;
          candidates.push(target);
        }
        for (var i = candidates.length - 1; i > 0; i--) {
          var j = Math.floor(Math.random() * (i + 1));
          var tmp = candidates[i];
          candidates[i] = candidates[j];
          candidates[j] = tmp;
        }
        for (var k = 0; k < candidates.length; k++) {
          var t = candidates[k];
          assigned[pos] = t;
          used[t] = true;
          if (backtrack(pos + 1)) return true;
          used[t] = false;
          assigned[pos] = -1;
        }
        return false;
      }

      return backtrack(0) ? assigned : null;
    }

    function getBaseUrl() {
      return window.location.href.split('#')[0].split('?')[0];
    }

    function showError(msg) {
      var errEl = document.getElementById('setup-error');
      errEl.textContent = msg;
      errEl.classList.remove('hidden');
    }

    async function generateDraw() {
      document.getElementById('setup-error').classList.add('hidden');
      var cleaned = participants.map(function (p) { return p.trim(); });

      if (cleaned.length < 3) {
        showError('Çekiliş için en az 3 katılımcı eklemelisiniz.');
        return;
      }
      if (cleaned.some(function (n) { return !n; })) {
        showError('Lütfen tüm katılımcı kutucuklarını doldurun veya boş satırları silin.');
        return;
      }
      var uniqueSet = new Set(cleaned.map(function (n) { return n.toLocaleLowerCase('tr-TR'); }));
      if (uniqueSet.size !== cleaned.length) {
        showError('Aynı isimden birden fazla var. Lütfen isimleri ayırt edici yazın.');
        return;
      }

      var blockedSet = new Set();
      restrictions.forEach(function (r) {
        blockedSet.add(r.a + '-' + r.b);
        blockedSet.add(r.b + '-' + r.a);
      });

      var matches = solveDerangement(cleaned.length, blockedSet);
      if (!matches) {
        showError('Eklediğiniz kısıtlama kuralları ile geçerli bir eşleşme bulunamadı.');
        return;
      }

      var genBtn = document.getElementById('generate-btn');
      genBtn.disabled = true;
      genBtn.textContent = '⏳ Eşleşmeler ve Canlı Not Odası Hazırlanıyor...';

      var roomId = await createCloudRoom(cleaned);

      genBtn.disabled = false;
      genBtn.textContent = '🎁 Çekilişi Yap ve Linkleri Oluştur';

      var title = document.getElementById('draw-title').value.trim() || 'Yılbaşı Hediye Çekilişi';
      var budget = document.getElementById('draw-budget').value.trim();
      var baseUrl = getBaseUrl();

      var drawList = cleaned.map(function (giverName, idx) {
        var receiverName = cleaned[matches[idx]];
        var payload = encodeHex({
          t: title,
          b: budget,
          g: giverName,
          r: receiverName,
          m: roomId || ''
        });
        return {
          giverName: giverName,
          inviteUrl: baseUrl + '#c=' + payload
        };
      });

      document.getElementById('setup-view').classList.add('hidden');
      document.getElementById('links-view').classList.remove('hidden');
      document.getElementById('result-draw-title').textContent = title;
      document.getElementById('result-draw-budget').textContent = budget || 'Bütçe belirtilmedi';

      var container = document.getElementById('participant-links-container');
      container.innerHTML = '';

      drawList.forEach(function (item) {
        var card = document.createElement('div');
        card.className = 'p-4 rounded-xl bg-slate-900 border border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-3';

        var info = document.createElement('div');
        info.innerHTML = '<div class="font-bold text-white text-base">' + item.giverName + '</div><div class="text-xs text-slate-400">Özel davet linki hazır</div>';

        var actions = document.createElement('div');
        actions.className = 'flex items-center gap-2';

        var copyBtn = document.createElement('button');
        copyBtn.type = 'button';
        copyBtn.className = 'px-3.5 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-semibold text-amber-300 cursor-pointer';
        copyBtn.textContent = '📋 Linki Kopyala';
        copyBtn.onclick = function () {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            navigator.clipboard.writeText(item.inviteUrl).then(function () {
              copyBtn.textContent = '✓ Kopyalandı!';
              setTimeout(function () { copyBtn.textContent = '📋 Linki Kopyala'; }, 2000);
            }).catch(function () {
              prompt('Linki kopyalayın:', item.inviteUrl);
            });
          } else {
            prompt('Linki kopyalayın:', item.inviteUrl);
          }
        };

        var waBtn = document.createElement('a');
        var waMessage = item.inviteUrl + '\n\n🎄 Merhaba ' + item.giverName + '! "' + title + '" için sana özel çekiliş zarfın hazır. Yukarıdaki linke tıklayıp kime hediye alacağını görebilir ve hediye ipucu bırakabilirsin.';
        waBtn.href = 'https://api.whatsapp.com/send?text=' + encodeURIComponent(waMessage);
        waBtn.target = '_blank';
        waBtn.rel = 'noopener noreferrer';
        waBtn.className = 'px-3.5 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-xs font-semibold text-white';
        waBtn.textContent = '📲 WhatsApp';

        actions.appendChild(copyBtn);
        actions.appendChild(waBtn);
        card.appendChild(info);
        card.appendChild(actions);
        container.appendChild(card);
      });
    }

    function resetToSetup() {
      document.getElementById('links-view').classList.add('hidden');
      document.getElementById('setup-view').classList.remove('hidden');
    }

    async function refreshNotesFromCloud(isManual) {
      if (!currentInviteData) return;
      var displayEl = document.getElementById('target-gift-note-display');
      if (isManual) displayEl.textContent = 'Kontrol ediliyor...';

      if (!currentInviteData.m) {
        displayEl.textContent = 'Henüz not eklenmemiş.';
        return;
      }

      var notes = await fetchCloudNotes(currentInviteData.m);
      if (notes) {
        // Karşı tarafın (hediye alacağımız kişinin) yazdığı notu göster
        var targetNote = notes[currentInviteData.r];
        if (targetNote && targetNote.trim().length > 0) {
          displayEl.textContent = '"' + targetNote.trim() + '"';
          displayEl.classList.remove('italic', 'text-slate-400');
          displayEl.classList.add('text-white', 'font-medium');
        } else {
          displayEl.textContent = currentInviteData.r + ' henüz bir hediye ipucu yazmadı. Daha sonra tekrar kontrol edebilirsin.';
          displayEl.classList.add('italic', 'text-slate-400');
          displayEl.classList.remove('text-white', 'font-medium');
        }

        // Kullanıcının kendi daha önce buluta kaydettiği not varsa kutuya doldur
        var myCloudNote = notes[currentInviteData.g];
        var myInput = document.getElementById('my-gift-note');
        if (myCloudNote && !myInput.value) {
          myInput.value = myCloudNote;
        }
      } else {
        displayEl.textContent = 'Not bilgisi şu an alınamadı, tekrar yenilemeyi deneyin.';
      }
    }

    function openEnvelope() {
      document.getElementById('envelope-closed').classList.add('hidden');
      document.getElementById('envelope-opened').classList.remove('hidden');
      refreshNotesFromCloud(false);
    }

    async function saveNoteToCloud() {
      if (!currentInviteData) return;
      var noteText = document.getElementById('my-gift-note').value.trim();
      var saveBtn = document.getElementById('save-note-btn');
      var badge = document.getElementById('note-saved-badge');
      var warn = document.getElementById('cloud-warning');

      var localKey = 'yilbasi_note_' + currentInviteData.t + '_' + currentInviteData.g;
      localStorage.setItem(localKey, noteText);

      saveBtn.disabled = true;
      saveBtn.textContent = '⏳ Kaydediliyor...';
      warn.classList.add('hidden');

      var ok = await updateCloudNote(currentInviteData.m, currentInviteData.g, noteText);

      saveBtn.disabled = false;
      saveBtn.textContent = '💾 Notumu Kaydet ve Karşı Tarafa Göster';

      if (ok) {
        badge.classList.remove('hidden');
        setTimeout(function () { badge.classList.add('hidden'); }, 3000);
      } else {
        warn.textContent = 'İnternet bağlantısı nedeniyle bulut senkronizasyonu gecikti, lütfen birkaç saniye sonra tekrar kaydet butonuna basın.';
        warn.classList.remove('hidden');
      }
    }

    function goHome(e) {
      e.preventDefault();
      window.location.href = getBaseUrl();
    }

    function checkIncomingInvite() {
      var fullUrl = window.location.href;
      var match = fullUrl.match(/[#?&]c=([0-9a-fA-F]+)/);
      if (!match) return false;

      var data = decodeHex(match[1]);
      if (!data || !data.g || !data.r) return false;

      currentInviteData = data;
      document.getElementById('setup-view').classList.add('hidden');
      document.getElementById('links-view').classList.add('hidden');
      document.getElementById('participant-view').classList.remove('hidden');
      document.getElementById('header-subtitle').textContent = data.t || 'Yılbaşı Hediye Çekilişi';
      document.getElementById('viewer-name').textContent = data.g;
      document.getElementById('viewer-draw-meta').textContent = data.b ? ('📌 ' + data.b) : 'Yeni yıl sürprizin hazır!';
      document.getElementById('target-name').textContent = data.r;
      document.getElementById('target-note-owner').textContent = data.r;

      var key = 'yilbasi_note_' + data.t + '_' + data.g;
      var existingNote = localStorage.getItem(key);
      if (existingNote) document.getElementById('my-gift-note').value = existingNote;

      return true;
    }

    if (!checkIncomingInvite()) {
      renderParticipants();
    }
    window.addEventListener('hashchange', checkIncomingInvite);
  </script>
</body>
</html>
