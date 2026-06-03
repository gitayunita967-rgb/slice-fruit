```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, maximum-scale=2.0, minimum-scale=0.5">
  <title>🍉 Game Potong Buah - 5 Poin per Buah</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: linear-gradient(180deg, #0f2b3d 0%, #1a4b5e 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Segoe UI', 'Poppins', Roboto, sans-serif;
      padding: 15px;
      margin: 0;
      touch-action: none; /* mencegah scroll saat swipe di mobile */
      user-select: none;
    }

    .game-wrapper {
      background: rgba(255, 248, 240, 0.15);
      backdrop-filter: blur(18px);
      border-radius: 70px;
      padding: 20px 20px 30px;
      box-shadow: 0 35px 50px rgba(0, 0, 0, 0.7), inset 0 0 30px rgba(255, 200, 120, 0.4);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      border: 1px solid rgba(255, 255, 180, 0.4);
    }

    h1 {
      font-size: 2.6rem;
      font-weight: 800;
      color: #ffecaa;
      text-shadow: 4px 4px 0 #8b3a3a, 6px 6px 0 rgba(0,0,0,0.5);
      letter-spacing: 3px;
      display: flex;
      align-items: center;
      gap: 10px;
      margin-top: -5px;
      text-transform: uppercase;
    }

    canvas {
      display: block;
      width: min(100%, 500px);
      height: auto;
      aspect-ratio: 1 / 1;
      background: radial-gradient(circle at 20% 20%, #ffe7c4, #c98f5c);
      border-radius: 60px;
      box-shadow: inset 0 0 50px rgba(0, 0, 0, 0.6), 0 25px 35px rgba(0, 0, 0, 0.7);
      border: 4px solid #ffdead;
      cursor: crosshair;
      touch-action: none; /* penting untuk mobile */
    }

    .score-panel {
      background: #2e1e0f;
      padding: 14px 35px;
      border-radius: 50px;
      display: flex;
      align-items: center;
      gap: 30px;
      box-shadow: 0 10px 20px rgba(0,0,0,0.6), inset 0 2px 8px #fbe29c;
      color: #ffd78b;
      font-weight: bold;
      font-size: 1.7rem;
      flex-wrap: wrap;
      justify-content: center;
    }

    .score-box {
      background: #fde7b4;
      color: #3e2c1b;
      padding: 8px 28px;
      border-radius: 40px;
      box-shadow: inset 0 2px 6px rgba(0,0,0,0.5);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .button-group {
      display: flex;
      gap: 15px;
    }

    .btn {
      background: #ffb347;
      border: none;
      padding: 12px 28px;
      border-radius: 40px;
      font-weight: 800;
      font-size: 1.1rem;
      letter-spacing: 1px;
      color: #2e2e1f;
      background: #fed082;
      box-shadow: 0 6px 0 #b4532a, 0 8px 18px black;
      cursor: pointer;
      transition: 0.08s linear;
      display: flex;
      align-items: center;
      gap: 6px;
      border: 1px solid #fff2cf;
      text-transform: uppercase;
    }

    .btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #87481f, 0 6px 12px black;
    }

    .info-text {
      color: #ffeac5;
      font-weight: 600;
      font-size: 1rem;
      background: rgba(0,0,0,0.4);
      padding: 6px 22px;
      border-radius: 30px;
    }

    @media (max-width: 500px) {
      .btn {
        padding: 10px 18px;
        font-size: 0.9rem;
      }
    }
  </style>
</head>
<body>
<div class="game-wrapper">
  <h1>
    <span>🔪</span> POTONG BUAH <span>🍓</span>
  </h1>

  <!-- Canvas untuk game -->
  <canvas id="gameCanvas" width="500" height="500"></canvas>

  <div class="score-panel">
    <div class="score-box">
      <span>⭐</span> <span id="scoreDisplay">0</span>
    </div>
    <div class="button-group">
      <button class="btn" id="restartButton"><span>🔄</span> Ulang</button>
    </div>
  </div>
  <div class="info-text">
    ✦ Geser / sentuh buah untuk memotong ✦ <strong>+5 poin</strong> per buah ✦
  </div>
</div>

<script>
  (function() {
    // --- KONFIGURASI GAME ---
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // Ukuran canvas tetap 500x500 (sudah diatur di HTML)
    const W = 500;
    const H = 500;

    // State game
    let fruits = [];                // array objek buah
    let score = 0;
    let gameActive = true;

    // Untuk mendeteksi gesekan (swipe) mouse/touch
    let isDragging = false;
    let lastMousePos = { x: 0, y: 0 };
    let currentMousePos = { x: 0, y: 0 };

    // Konstanta
    const POINTS_PER_FRUIT = 5;
    const GRAVITY = 0.25;
    const MAX_FRUITS = 15;         // maksimal buah di layar sekaligus
    const SPAWN_RATE = 38;        // frame interval spawn (semakin kecil semakin sering)
    let frameCounter = 0;

    // ID animasi
    let animationId = null;

    // --- DAFTAR BUAH (gambar dengan emoji + warna) ---
    const fruitTypes = [
      { emoji: '🍉', name: 'semangka', color: '#2e6b2e', radius: 28, points: 5 },
      { emoji: '🍎', name: 'apel', color: '#c42e2e', radius: 26, points: 5 },
      { emoji: '🍌', name: 'pisang', color: '#f4e04a', radius: 24, points: 5 },
      { emoji: '🍊', name: 'jeruk', color: '#f78c2e', radius: 25, points: 5 },
      { emoji: '🍇', name: 'anggur', color: '#8e4a9e', radius: 22, points: 5 },
      { emoji: '🥝', name: 'kiwi', color: '#7b943e', radius: 23, points: 5 },
      { emoji: '🍑', name: 'persik', color: '#f9ac7c', radius: 25, points: 5 },
      { emoji: '🍓', name: 'stroberi', color: '#d4444f', radius: 21, points: 5 },
    ];

    // --- CLASS BUAH ---
    class Fruit {
      constructor(x, y, type) {
        this.x = x;
        this.y = y;
        this.type = type;         // objek dari fruitTypes
        this.radius = type.radius;
        this.vx = (Math.random() - 0.5) * 4.5;  // kecepatan horizontal acak
        this.vy = -(Math.random() * 7 + 7);    // lompatan ke atas (negatif)
        this.cut = false;         // sudah terpotong?
        this.rotation = Math.random() * Math.PI * 2;
        this.rotSpeed = (Math.random() - 0.5) * 0.25;
      }

      update() {
        if (this.cut) return; // buah terpotong tidak bergerak (akan dihapus)

        // Terapkan gravitasi
        this.vy += GRAVITY;
        this.x += this.vx;
        this.y += this.vy;

        // Rotasi sedikit
        this.rotation += this.rotSpeed;

        // Pantulan ringan di dinding kiri/kanan (biar tetap di area)
        if (this.x - this.radius < 10) {
          this.x = 10 + this.radius;
          this.vx *= -0.6;
        } else if (this.x + this.radius > W - 10) {
          this.x = W - 10 - this.radius;
          this.vx *= -0.6;
        }

        // Buah keluar dari layar (di bawah) tandai untuk dihapus
        if (this.y - this.radius > H + 40) {
          return false; // false berarti harus dihapus
        }
        // Jika terlalu tinggi (mungkin terlempar) biarkan saja
        return true;
      }

      draw(ctx) {
        if (this.cut) return; // tidak digambar (akan segera dihapus)

        ctx.save();
        ctx.translate(this.x, this.y);
        ctx.rotate(this.rotation);

        // Gambar lingkaran buah dengan warna
        ctx.beginPath();
        ctx.arc(0, 0, this.radius, 0, Math.PI * 2);
        ctx.fillStyle = this.type.color;
        ctx.fill();
        ctx.strokeStyle = '#3a2e1e';
        ctx.lineWidth = 2.5;
        ctx.stroke();

        // Tambahkan efek kilau
        ctx.beginPath();
        ctx.arc(-5, -6, this.radius * 0.25, 0, Math.PI * 2);
        ctx.fillStyle = 'rgba(255,255,240,0.45)';
        ctx.fill();

        // Gambar emoji di tengah
        ctx.font = `${this.radius * 1.2}px "Segoe UI Emoji", "Apple Color Emoji", "Noto Color Emoji", system-ui, sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.shadowColor = 'rgba(0,0,0,0.4)';
        ctx.shadowBlur = 4;
        ctx.fillStyle = 'white';
        ctx.fillText(this.type.emoji, 0, 2);
        ctx.shadowColor = 'transparent';
        ctx.shadowBlur = 0;
        
        ctx.restore();
      }
    }

    // --- FUNGSI SPAWN BUAH ---
    function spawnFruit() {
      if (!gameActive) return;
      if (fruits.length >= MAX_FRUITS) return;

      // Pilih tipe buah acak
      const type = fruitTypes[Math.floor(Math.random() * fruitTypes.length)];
      
      // Posisi x acak di bagian bawah layar (agar melompat ke atas)
      const x = 30 + Math.random() * (W - 60);
      const y = H - 25 - Math.random() * 30; // dekat bawah
      
      fruits.push(new Fruit(x, y, type));
    }

    // --- DETEKSI GARIS POTONG (swipe) dengan buah ---
    function checkSlice(lineStart, lineEnd) {
      if (!gameActive) return;
      
      // Untuk setiap buah yang belum terpotong
      for (let i = fruits.length - 1; i >= 0; i--) {
        const fruit = fruits[i];
        if (fruit.cut) continue;
        
        // Cek interseksi garis dengan lingkaran buah
        if (lineIntersectsCircle(lineStart, lineEnd, fruit.x, fruit.y, fruit.radius)) {
          // Potong buah!
          fruit.cut = true;
          score += POINTS_PER_FRUIT;
          updateScoreDisplay();
          
          // Hapus buah dari array (bisa langsung splice)
          fruits.splice(i, 1);
        }
      }
    }

    // Fungsi matematika: cek apakah segmen garis (p1->p2) memotong lingkaran (cx,cy,r)
    function lineIntersectsCircle(p1, p2, cx, cy, r) {
      // Vektor arah
      const dx = p2.x - p1.x;
      const dy = p2.y - p1.y;
      const fx = p1.x - cx;
      const fy = p1.y - cy;

      const a = dx * dx + dy * dy;
      const b = 2 * (fx * dx + fy * dy);
      const c = fx * fx + fy * fy - r * r;

      let discriminant = b * b - 4 * a * c;
      if (discriminant < 0) return false;

      discriminant = Math.sqrt(discriminant);
      const t1 = (-b - discriminant) / (2 * a);
      const t2 = (-b + discriminant) / (2 * a);

      // Cek apakah salah satu t berada di antara 0 dan 1 (segmen)
      if ((t1 >= 0 && t1 <= 1) || (t2 >= 0 && t2 <= 1)) {
        return true;
      }
      // Kasus jika segmen sepenuhnya di dalam lingkaran
      return false;
    }

    // --- UPDATE SKOR DI HTML ---
    function updateScoreDisplay() {
      document.getElementById('scoreDisplay').textContent = score;
    }

    // --- RESET GAME ---
    function resetGame() {
      fruits = [];
      score = 0;
      gameActive = true;
      isDragging = false;
      updateScoreDisplay();
      
      // Spawn beberapa buah awal
      for (let i = 0; i < 4; i++) {
        spawnFruit();
      }
    }

    // --- GAME LOOP ---
    function gameLoop() {
      if (!gameActive) {
        // Tetap gambar kondisi terakhir
        drawScene();
        animationId = requestAnimationFrame(gameLoop);
        return;
      }

      // Update semua buah
      for (let i = fruits.length - 1; i >= 0; i--) {
        const fruit = fruits[i];
        const stillAlive = fruit.update();
        if (!stillAlive && !fruit.cut) {
          // Buah jatuh keluar layar tanpa dipotong, hapus saja
          fruits.splice(i, 1);
        }
      }

      // Spawn buah secara berkala
      frameCounter++;
      if (frameCounter % SPAWN_RATE === 0) {
        spawnFruit();
        // Kadang spawn dua sekaligus biar seru
        if (Math.random() < 0.5 && fruits.length < MAX_FRUITS - 1) {
          spawnFruit();
        }
      }

      drawScene();
      animationId = requestAnimationFrame(gameLoop);
    }

    function drawScene() {
      ctx.clearRect(0, 0, W, H);
      
      // Gambar latar subtle
      ctx.fillStyle = '#f9e3b6';
      ctx.fillRect(0, 0, W, H);
      
      // Gambar semua buah
      fruits.forEach(fruit => fruit.draw(ctx));
      
      // Jika sedang drag, tampilkan garis pedang semi transparan
      if (isDragging && gameActive) {
        ctx.beginPath();
        ctx.moveTo(lastMousePos.x, lastMousePos.y);
        ctx.lineTo(currentMousePos.x, currentMousePos.y);
        ctx.strokeStyle = 'rgba(255, 255, 200, 0.9)';
        ctx.lineWidth = 5;
        ctx.shadowColor = '#ffbb00';
        ctx.shadowBlur = 15;
        ctx.stroke();
        ctx.shadowColor = 'transparent';
        ctx.shadowBlur = 0;
      }
    }

    // --- KONVERSI KOORDINAT MOUSE / TOUCH KE CANVAS ---
    function getCanvasCoords(e) {
      const rect = canvas.getBoundingClientRect();
      const scaleX = W / rect.width;   // skala canvas
      const scaleY = H / rect.height;

      let clientX, clientY;

      if (e.touches) {
        // Touch event
        if (e.touches.length === 0) return null;
        clientX = e.touches[0].clientX;
        clientY = e.touches[0].clientY;
      } else {
        clientX = e.clientX;
        clientY = e.clientY;
      }

      // Koordinat relatif terhadap canvas
      const canvasX = (clientX - rect.left) * scaleX;
      const canvasY = (clientY - rect.top) * scaleY;
      
      // Batasi agar tetap di dalam canvas
      return {
        x: Math.min(Math.max(canvasX, 0), W),
        y: Math.min(Math.max(canvasY, 0), H)
      };
    }

    // --- EVENT HANDLER ---
    function onDragStart(e) {
      e.preventDefault();
      if (!gameActive) return;
      
      const coords = getCanvasCoords(e);
      if (!coords) return;
      
      isDragging = true;
      lastMousePos = { x: coords.x, y: coords.y };
      currentMousePos = { x: coords.x, y: coords.y };
    }

    function onDragMove(e) {
      e.preventDefault();
      if (!isDragging || !gameActive) return;
      
      const coords = getCanvasCoords(e);
      if (!coords) return;
      
      // Update posisi sekarang
      currentMousePos = { x: coords.x, y: coords.y };
      
      // Cek potongan antara posisi sebelumnya dan sekarang
      checkSlice(lastMousePos, currentMousePos);
      
      // Update lastMousePos ke posisi sekarang
      lastMousePos = { x: currentMousePos.x, y: currentMousePos.y };
    }

    function onDragEnd(e) {
      e.preventDefault();
      isDragging = false;
      // Tidak perlu bersihkan garis, akan hilang di draw
    }

    // Untuk mouse leave canvas saat drag
    function onMouseLeave(e) {
      if (isDragging) {
        isDragging = false;
      }
    }

    // --- BINDING EVENTS ---
    function bindEvents() {
      // Mouse events
      canvas.addEventListener('mousedown', onDragStart);
      window.addEventListener('mousemove', (e) => {
        // Hanya jika drag aktif
        if (!isDragging) return;
        onDragMove(e);
      });
      window.addEventListener('mouseup', onDragEnd);
      canvas.addEventListener('mouseleave', onMouseLeave);

      // Touch events
      canvas.addEventListener('touchstart', onDragStart, { passive: false });
      canvas.addEventListener('touchmove', onDragMove, { passive: false });
      canvas.addEventListener('touchend', onDragEnd);
      canvas.addEventListener('touchcancel', onDragEnd);
    }

    // --- RESTART BUTTON ---
    document.getElementById('restartButton').addEventListener('click', () => {
      resetGame();
    });

    // --- INIT ---
    function init() {
      bindEvents();
      resetGame();
      if (animationId) cancelAnimationFrame(animationId);
      gameLoop();
    }

    init();
  })();
</script>
</body>
</html>
```
