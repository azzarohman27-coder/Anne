```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Untuk Anne Tersayang ❤️</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Playfair Display & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Canvas Confetti for Heart Explosion -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        rosePastel: '#FFE4E6',
                        peachPastel: '#FFEDD5',
                        creamPastel: '#FFFBEB',
                        roseDeep: '#E11D48',
                        roseSoft: '#FB7185',
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'wave': 'wave 1.2s ease-in-out infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-12px)' },
                        },
                        wave: {
                            '0%, 100%': { height: '6px' },
                            '50%': { height: '18px' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Smooth Background & Scrollbar */
        body {
            background: linear-gradient(135deg, #ffe4e6 0%, #ffedd5 50%, #fffbeb 100%);
            min-height: 100vh;
            overflow-x: hidden;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }

        /* Floating Petals / Hearts Background Canvas */
        #bg-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        /* Envelope Styling & 3D Flap Animation */
        .envelope-wrapper {
            perspective: 1000px;
        }
        
        .envelope-flap {
            transform-origin: top;
            transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1), z-index 0.4s;
        }

        .envelope-open .envelope-flap {
            transform: rotateX(180deg);
            z-index: 0;
        }

        /* Glassmorphism Card */
        .glass-card {
            background: rgba(255, 255, 255, 0.82);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.9);
            box-shadow: 0 20px 40px -15px rgba(225, 29, 72, 0.15);
        }

        /* Smooth Fade Transitions */
        .fade-enter {
            opacity: 0;
            transform: translateY(20px) scale(0.97);
            transition: all 0.7s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .fade-enter-active {
            opacity: 1;
            transform: translateY(0) scale(1);
        }

        /* Audio Visualizer Bars */
        .bar:nth-child(1) { animation-delay: 0.0s; }
        .bar:nth-child(2) { animation-delay: 0.2s; }
        .bar:nth-child(3) { animation-delay: 0.4s; }
        .bar:nth-child(4) { animation-delay: 0.1s; }
        .paused .bar {
            animation: none !important;
            height: 5px !important;
        }

        /* Runaway Button Transition */
        #btn-angry {
            transition: all 0.28s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        /* Coupon Ticket Perforation */
        .coupon-ticket {
            background-image: radial-gradient(circle at 0 50%, transparent 10px, #fff1f2 11px), 
                              radial-gradient(circle at 100% 50%, transparent 10px, #fff1f2 11px);
            background-position: top left, top right;
            background-size: 51% 100%;
            background-repeat: no-repeat;
        }
    </style>
</head>
<body class="text-slate-700 flex flex-col items-center justify-center p-4 sm:p-6 relative selection:bg-rose-200 selection:text-rose-900">

    <!-- Background Floating Petals & Hearts Canvas -->
    <canvas id="bg-canvas"></canvas>

    <!-- Floating Music Player Controller (Appears after opening envelope) -->
    <div id="music-control" class="fixed top-4 right-4 z-50 hidden opacity-0 transition-opacity duration-700">
        <button onclick="toggleMusic()" class="glass-card px-4 py-2.5 rounded-full flex items-center gap-3 hover:scale-105 active:scale-95 transition-transform shadow-md border border-rose-200/80 cursor-pointer" title="Putar / Jeda Musik Romantis">
            <div id="visualizer" class="flex items-center gap-1 h-5">
                <span class="bar w-1 bg-rose-500 rounded-full animate-wave"></span>
                <span class="bar w-1 bg-rose-400 rounded-full animate-wave"></span>
                <span class="bar w-1 bg-rose-500 rounded-full animate-wave"></span>
                <span class="bar w-1 bg-rose-400 rounded-full animate-wave"></span>
            </div>
            <span id="music-status-text" class="text-xs font-semibold text-rose-700 tracking-wide">Melodi untuk Anne</span>
            <span id="music-icon" class="text-rose-600 text-sm">⏸️</span>
        </button>
    </div>

    <!-- MAIN CONTAINER -->
    <main class="w-full max-w-xl z-10 my-auto">

        <!-- STAGE 1: ENVELOPE INTRO SCREEN -->
        <section id="stage-envelope" class="flex flex-col items-center justify-center text-center py-8 animate-float">
            <div class="mb-6">
                <span class="inline-block px-4 py-1.5 rounded-full bg-white/70 text-rose-600 text-xs font-semibold tracking-wider uppercase shadow-sm border border-rose-100">
                    Pesan Spesial &bull; Khusus Hari Ini
                </span>
            </div>

            <!-- Interactive Envelope Visual -->
            <div id="envelope-box" class="envelope-wrapper relative w-72 sm:w-80 h-48 sm:h-52 bg-gradient-to-br from-rose-200 via-rose-100 to-amber-100 rounded-2xl shadow-2xl border-2 border-white flex flex-col items-center justify-center p-6 mb-8 cursor-pointer group" onclick="openEnvelope()">
                <!-- Top Flap -->
                <div class="envelope-flap absolute top-0 left-0 w-full h-28 bg-gradient-to-b from-rose-300/90 to-rose-200/95 rounded-t-2xl z-20 flex items-end justify-center pb-3 shadow-sm" style="clip-path: polygon(0 0, 100% 0, 50% 85%);">
                </div>
                
                <!-- Wax Seal Heart -->
                <div class="z-30 w-14 h-14 bg-gradient-to-tr from-rose-600 to-rose-400 rounded-full shadow-lg flex items-center justify-center text-white text-2xl border-2 border-rose-100 group-hover:scale-110 transition-transform duration-300 mt-4">
                    ❤️
                </div>

                <!-- Label on Envelope -->
                <div class="z-10 mt-5 text-center">
                    <p class="font-serif italic text-rose-900 text-lg sm:text-xl font-bold">Untuk Anne tersayang ❤️</p>
                    <p class="text-xs text-rose-600/80 mt-0.5">Ketuk untuk membuka isi hatiku</p>
                </div>
            </div>

            <button onclick="openEnvelope()" class="px-8 py-3.5 bg-gradient-to-r from-rose-500 to-pink-500 hover:from-rose-600 hover:to-pink-600 text-white font-semibold rounded-full shadow-lg shadow-rose-300/60 hover:shadow-rose-400/70 transform hover:-translate-y-0.5 active:translate-y-0 transition-all duration-300 flex items-center gap-2.5 text-sm sm:text-base cursor-pointer">
                <span>Buka Pesan Ini</span>
                <span class="text-lg">💌</span>
            </button>
        </section>

        <!-- STAGE 2: APOLOGY LETTER & INTERACTIVE QUESTION -->
        <section id="stage-letter" class="hidden fade-enter">
            <div class="glass-card rounded-3xl p-6 sm:p-10 relative overflow-hidden">
                <!-- Decorative Corner Glow -->
                <div class="absolute -top-16 -right-16 w-40 h-40 bg-rose-300/30 rounded-full blur-2xl pointer-events-none"></div>
                <div class="absolute -bottom-16 -left-16 w-40 h-40 bg-amber-300/30 rounded-full blur-2xl pointer-events-none"></div>

                <!-- Letter Header -->
                <div class="text-center border-b border-rose-200/70 pb-5 mb-6">
                    <p class="text-xs font-semibold uppercase tracking-widest text-rose-500 mb-1">Sebuah Permintaan Maaf Tulus</p>
                    <h1 class="font-serif text-2xl sm:text-3xl font-bold text-slate-800">
                        Hai, Anne Sayang... 🥺
                    </h1>
                </div>

                <!-- Poetic Apology Body -->
                <div class="space-y-4 text-slate-700 text-sm sm:text-base leading-relaxed font-normal">
                    <p>
                        Aku tahu belakangan ini aku mungkin bikin Anne kesal, kecewa, atau merasa nggak dimengerti. Rasanya hari-hariku langsung terasa sepi dan hambar setiap kali tahu kamu lagi marah sama aku.
                    </p>
                    <p>
                        Maafin aku ya, sayang. Nggak pernah ada sedikit pun niat di hatiku buat bikin senyum manis kamu pudar. Buatku, kebahagiaan dan ketenangan hati Anne jauh lebih penting daripada ego atau pembenaran diriku sendiri.
                    </p>
                    <p class="italic font-serif text-rose-800 bg-rose-50/80 p-4 rounded-2xl border border-rose-100 text-center text-base sm:text-lg">
                        "Dunia boleh saja ramai, tapi tanpa tawa Anne, hariku selalu terasa kurang lengkap. Maafin aku ya, cantik?"
                    </p>
                    <p>
                        Aku janji bakal belajar jadi lebih peka, lebih sabar, dan lebih baik lagi buat kamu. Jangan lama-lama ya ngambeknya... ❤️
                    </p>
                </div>

                <!-- Interactive Question Box -->
                <div class="mt-8 pt-6 border-t border-rose-200/70 text-center">
                    <h2 class="font-serif text-xl sm:text-2xl font-bold text-rose-700 mb-2">
                        Anne masih marah nggak sama aku?
                    </h2>
                    
                    <!-- Dynamic Sweet Persuasion Message -->
                    <div class="min-h-[28px] mb-5 flex items-center justify-center">
                        <p id="persuasion-text" class="text-xs sm:text-sm font-medium text-rose-600 transition-all duration-300">
                            Pilih jujur dari hati Anne yang paling dalam ya 💕
                        </p>
                    </div>

                    <!-- Buttons Container -->
                    <div id="buttons-area" class="relative min-h-[120px] sm:min-h-[80px] flex flex-col sm:flex-row items-center justify-center gap-4">
                        <!-- Forgive Button -->
                        <button id="btn-forgive" onclick="forgiveMe()" class="z-20 px-6 py-3.5 bg-gradient-to-r from-rose-500 to-pink-500 hover:from-rose-600 hover:to-pink-600 text-white font-bold rounded-full shadow-lg shadow-rose-300/70 hover:scale-105 active:scale-95 transition-all duration-300 text-sm sm:text-base cursor-pointer">
                            Maafin, nggak marah lagi ❤️
                        </button>

                        <!-- Runaway Angry Button -->
                        <button id="btn-angry" class="z-10 px-6 py-3 bg-white hover:bg-slate-50 text-slate-600 font-semibold rounded-full border border-slate-200 shadow-sm text-sm sm:text-base cursor-pointer select-none">
                            Masih marah 😤
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- STAGE 3: CELEBRATION & LOVE COUPONS -->
        <section id="stage-celebration" class="hidden fade-enter">
            <div class="glass-card rounded-3xl p-6 sm:p-10 text-center relative overflow-hidden">
                <div class="w-20 h-20 bg-rose-100 rounded-full flex items-center justify-center text-4xl mx-auto mb-4 animate-bounce shadow-inner">
                    🥰
                </div>

                <h1 class="font-serif text-2xl sm:text-4xl font-bold text-rose-600 mb-3">
                    Yeay! Makasih ya Anne sayang, I love you! 💕
                </h1>
                
                <p class="text-slate-600 text-sm sm:text-base max-w-md mx-auto mb-8 leading-relaxed">
                    Senyum Anne adalah hal terindah yang selalu aku tunggu. Sebagai tanda terima kasih karena udah maafin aku, ini hadiah kecil khusus buat kamu:
                </p>

                <!-- Sweet Promise Coupons -->
                <div class="space-y-3.5 text-left mb-8">
                    <p class="text-xs font-bold uppercase tracking-wider text-rose-500 text-center mb-2">
                        🎟️ Kupon Spesial Khusus Anne (Berlaku Selamanya)
                    </p>

                    <!-- Coupon 1 -->
                    <div class="coupon-ticket p-4 sm:p-5 rounded-2xl border border-rose-200 shadow-sm flex items-center justify-between gap-4 hover:scale-[1.02] transition-transform">
                        <div class="flex items-center gap-3.5">
                            <span class="text-2xl sm:text-3xl bg-white p-2.5 rounded-xl shadow-sm">🤗</span>
                            <div>
                                <h3 class="font-bold text-slate-800 text-sm sm:text-base">Kupon Peluk Hangat & Manja</h3>
                                <p class="text-xs text-slate-500">Bisa ditukar kapan aja pas kita ketemu tanpa batas waktu.</p>
                            </div>
                        </div>
                        <span class="text-xs font-bold text-rose-600 bg-white px-3 py-1 rounded-full border border-rose-200 shrink-0">GRATIS</span>
                    </div>

                    <!-- Coupon 2 -->
                    <div class="coupon-ticket p-4 sm:p-5 rounded-2xl border border-rose-200 shadow-sm flex items-center justify-between gap-4 hover:scale-[1.02] transition-transform">
                        <div class="flex items-center gap-3.5">
                            <span class="text-2xl sm:text-3xl bg-white p-2.5 rounded-xl shadow-sm">🧋</span>
                            <div>
                                <h3 class="font-bold text-slate-800 text-sm sm:text-base">Kupon Traktir Jajan Favorit</h3>
                                <p class="text-xs text-slate-500">Bebas pilih makanan, minuman manis, atau es krim kesukaan Anne!</p>
                            </div>
                        </div>
                        <span class="text-xs font-bold text-rose-600 bg-white px-3 py-1 rounded-full border border-rose-200 shrink-0">100% DITRAKTIR</span>
                    </div>

                    <!-- Coupon 3 -->
                    <div class="coupon-ticket p-4 sm:p-5 rounded-2xl border border-rose-200 shadow-sm flex items-center justify-between gap-4 hover:scale-[1.02] transition-transform">
                        <div class="flex items-center gap-3.5">
                            <span class="text-2xl sm:text-3xl bg-white p-2.5 rounded-xl shadow-sm">🚗</span>
                            <div>
                                <h3 class="font-bold text-slate-800 text-sm sm:text-base">Kupon Jalan-Jalan Berdua</h3>
                                <p class="text-xs text-slate-500">Anne yang tentuin mau ke mana, aku yang siap jadi supir pribadi.</p>
                            </div>
                        </div>
                        <span class="text-xs font-bold text-rose-600 bg-white px-3 py-1 rounded-full border border-rose-200 shrink-0">VIP PASS</span>
                    </div>
                </div>

                <!-- Action Buttons -->
                <div class="flex flex-col sm:flex-row items-center justify-center gap-3">
                    <button onclick="triggerHeartConfetti()" class="w-full sm:w-auto px-6 py-3 bg-rose-500 hover:bg-rose-600 text-white font-semibold rounded-full shadow-md transition-all cursor-pointer text-sm">
                        Kirim Cinta Lagi ❤️
                    </button>
                    <button onclick="copyCouponSummary()" class="w-full sm:w-auto px-6 py-3 bg-white hover:bg-rose-50 text-rose-600 font-semibold rounded-full border border-rose-200 shadow-sm transition-all cursor-pointer text-sm">
                        Salin Klaim Kupon 📋
                    </button>
                </div>

                <!-- Toast Notification for Clipboard -->
                <div id="copy-toast" class="mt-4 text-xs font-semibold text-emerald-600 opacity-0 transition-opacity duration-300">
                    ✅ Pesan klaim kupon tersalin! Tinggal kirim ke chat aku ya sayang 💕
                </div>
            </div>
        </section>

    </main>

    <script>
        /* ==========================================================================
           1. FLOATING SAKURA PETALS & HEARTS BACKGROUND ANIMATION
           ========================================================================== */
        const canvas = document.getElementById('bg-canvas');
        const ctx = canvas.getContext('2d');
        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        class Particle {
            constructor() {
                this.reset(true);
            }
            reset(initial = false) {
                this.x = Math.random() * canvas.width;
                this.y = initial ? Math.random() * canvas.height : -20;
                this.size = Math.random() * 10 + 7;
                this.speedY = Math.random() * 1.1 + 0.4;
                this.speedX = Math.random() * 0.8 - 0.4;
                this.rotation = Math.random() * 360;
                this.rotationSpeed = Math.random() * 1.5 - 0.75;
                this.opacity = Math.random() * 0.45 + 0.2;
                this.type = Math.random() > 0.4 ? 'petal' : 'heart';
                const colors = ['#fda4af', '#fb7185', '#fecdd3', '#fed7aa'];
                this.color = colors[Math.floor(Math.random() * colors.length)];
            }
            update() {
                this.y += this.speedY;
                this.x += this.speedX + Math.sin(this.y * 0.015) * 0.4;
                this.rotation += this.rotationSpeed;
                if (this.y > canvas.height + 20) {
                    this.reset();
                }
            }
            draw() {
                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate((this.rotation * Math.PI) / 180);
                ctx.globalAlpha = this.opacity;
                ctx.fillStyle = this.color;

                if (this.type === 'petal') {
                    // Sakura Petal Shape
                    ctx.beginPath();
                    ctx.moveTo(0, 0);
                    ctx.bezierCurveTo(this.size / 2, -this.size / 2, this.size, this.size / 3, 0, this.size);
                    ctx.bezierCurveTo(-this.size, this.size / 3, -this.size / 2, -this.size / 2, 0, 0);
                    ctx.fill();
                } else {
                    // Soft Heart Shape
                    const s = this.size * 0.65;
                    ctx.beginPath();
                    ctx.moveTo(0, s / 4);
                    ctx.bezierCurveTo(0, 0, -s, 0, -s, s / 2);
                    ctx.bezierCurveTo(-s, s, 0, s * 1.3, 0, s * 1.6);
                    ctx.bezierCurveTo(0, s * 1.3, s, s, s, s / 2);
                    ctx.bezierCurveTo(s, 0, 0, 0, 0, s / 4);
                    ctx.fill();
                }
                ctx.restore();
            }
        }

        for (let i = 0; i < 38; i++) {
            particles.push(new Particle());
        }

        function animateBackground() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => {
                p.update();
                p.draw();
            });
            requestAnimationFrame(animateBackground);
        }
        animateBackground();


        /* ==========================================================================
           2. ROMANTIC MUSIC BOX SYNTHESIZER (WEB AUDIO API)
           ========================================================================== */
        let audioCtx = null;
        let isPlaying = false;
        let melodyInterval = null;
        let noteIndex = 0;

        // Gentle, romantic music-box melody notes (in Hz) - C Major / A Minor / F Major / G Major progression
        const romanticMelody = [
            // Bar 1 (C major arpeggio)
            523.25, 659.25, 783.99, 1046.50, 783.99, 659.25,
            // Bar 2 (A minor arpeggio)
            440.00, 523.25, 659.25, 880.00, 659.25, 523.25,
            // Bar 3 (F major arpeggio)
            349.23, 440.00, 523.25, 698.46, 523.25, 440.00,
            // Bar 4 (G major gentle resolution)
            392.00, 493.88, 587.33, 783.99, 659.25, 587.33,
            // Bar 5 (Sweet high motif)
            659.25, 783.99, 880.00, 783.99, 659.25, 523.25,
            // Bar 6 (Warm cadence)
            587.33, 659.25, 523.25, 493.88, 523.25, 0
        ];

        function playMusicBoxNote(freq) {
            if (!audioCtx || freq === 0) return;

            const now = audioCtx.currentTime;
            
            // Primary bell/music box sine oscillator
            const osc = audioCtx.createOscillator();
            const overtone = audioCtx.createOscillator();
            const gainNode = audioCtx.createGain();
            const overtoneGain = audioCtx.createGain();

            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now);

            // Subtle harmonic shimmer (1 octave higher)
            overtone.type = 'triangle';
            overtone.frequency.setValueAtTime(freq * 2, now);

            // Envelope: soft attack, warm long decay like a music box
            gainNode.gain.setValueAtTime(0.0001, now);
            gainNode.gain.exponentialRampToValueAtTime(0.14, now + 0.03);
            gainNode.gain.exponentialRampToValueAtTime(0.0001, now + 2.2);

            overtoneGain.gain.setValueAtTime(0.0001, now);
            overtoneGain.gain.exponentialRampToValueAtTime(0.025, now + 0.02);
            overtoneGain.gain.exponentialRampToValueAtTime(0.0001, now + 0.6);

            osc.connect(gainNode);
            overtone.connect(overtoneGain);
            gainNode.connect(audioCtx.destination);
            overtoneGain.connect(audioCtx.destination);

            osc.start(now);
            overtone.start(now);
            osc.stop(now + 2.3);
            overtone.stop(now + 0.7);
        }

        function startRomanticMusic() {
            if (!audioCtx) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioContextClass();
            }
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            if (isPlaying) return;

            isPlaying = true;
            updateMusicUI();

            // Play first note immediately
            playMusicBoxNote(romanticMelody[noteIndex]);
            noteIndex = (noteIndex + 1) % romanticMelody.length;

            melodyInterval = setInterval(() => {
                if (isPlaying) {
                    playMusicBoxNote(romanticMelody[noteIndex]);
                    noteIndex = (noteIndex + 1) % romanticMelody.length;
                }
            }, 520); // Gentle, soothing tempo
        }

        function toggleMusic() {
            if (!audioCtx) {
                startRomanticMusic();
                return;
            }
            isPlaying = !isPlaying;
            if (isPlaying && audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            updateMusicUI();
        }

        function updateMusicUI() {
            const visualizer = document.getElementById('visualizer');
            const icon = document.getElementById('music-icon');
            const statusText = document.getElementById('music-status-text');

            if (isPlaying) {
                visualizer.classList.remove('paused');
                icon.textContent = '⏸️';
                statusText.textContent = 'Melodi untuk Anne';
            } else {
                visualizer.classList.add('paused');
                icon.textContent = '▶️';
                statusText.textContent = 'Musik Dijeda';
            }
        }


        /* ==========================================================================
           3. ENVELOPE OPENING & SCREEN TRANSITIONS
           ========================================================================== */
        function openEnvelope() {
            const envelopeBox = document.getElementById('envelope-box');
            const stageEnvelope = document.getElementById('stage-envelope');
            const stageLetter = document.getElementById('stage-letter');
            const musicControl = document.getElementById('music-control');

            // Start the romantic music box melody
            startRomanticMusic();

            // Trigger flap animation
            envelopeBox.classList.add('envelope-open');

            // Show floating music player
            musicControl.classList.remove('hidden');
            setTimeout(() => musicControl.classList.remove('opacity-0'), 100);

            // Transition to Letter screen
            setTimeout(() => {
                stageEnvelope.classList.add('hidden');
                stageLetter.classList.remove('hidden');
                // Trigger reflow for smooth entrance
                void stageLetter.offsetWidth;
                stageLetter.classList.add('fade-enter-active');
            }, 650);
        }


        /* ==========================================================================
           4. RUNAWAY "MASIH MARAH" BUTTON & SWEET PERSUASION MESSAGES
           ========================================================================== */
        const btnAngry = document.getElementById('btn-angry');
        const btnForgive = document.getElementById('btn-forgive');
        const persuasionText = document.getElementById('persuasion-text');

        const sweetPersuasions = [
            "Yah jangan dipencet dong 🥺",
            "Nanti cantiknya hilang lho kalau marah terus...",
            "Aku traktir makanan & minuman favorit Anne deh! 🧋",
            "Tombolnya rusak, cuma bisa pencet yang sebelah ❤️",
            "Eits nggak kena! Maafin aku ya sayangku 😘",
            "Masa Anne tega sama aku yang lagi nyesel ini? 🥺",
            "Udah ya ngambeknya, sini aku peluk dulu 🤗",
            "Klik yang pink aja ya cantik, biar kita baikan 💕"
        ];

        let dodgeCount = 0;

        function moveAngryButton(e) {
            if (e) e.preventDefault();

            // Update persuasion text sequentially
            persuasionText.style.opacity = 0;
            setTimeout(() => {
                persuasionText.textContent = sweetPersuasions[dodgeCount % sweetPersuasions.length];
                persuasionText.style.opacity = 1;
                dodgeCount++;
            }, 120);

            // Slightly grow the "Forgive" button each time Anne tries to click "Angry"
            const scaleFactor = Math.min(1 + dodgeCount * 0.05, 1.32);
            btnForgive.style.transform = `scale(${scaleFactor})`;

            // Calculate safe random offset within viewport/container bounds
            const maxX = Math.min(window.innerWidth * 0.32, 160);
            const maxY = 95;

            const randomX = (Math.random() * 2 - 1) * maxX;
            const randomY = (Math.random() * 2 - 1) * maxY;

            btnAngry.style.transform = `translate(${randomX}px, ${randomY}px)`;
        }

        // Trigger dodge on hover (desktop) and touch/click (mobile)
        btnAngry.addEventListener('mouseover', moveAngryButton);
        btnAngry.addEventListener('touchstart', moveAngryButton, { passive: false });
        btnAngry.addEventListener('click', moveAngryButton);


        /* ==========================================================================
           5. FORGIVENESS CELEBRATION & HEART CONFETTI
           ========================================================================== */
        function triggerHeartConfetti() {
            const heartShape = confetti.shapeFromPath({
                path: 'M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z'
            });

            const defaults = {
                spread: 360,
                ticks: 90,
                gravity: 0.7,
                decay: 0.94,
                startVelocity: 24,
                shapes: [heartShape],
                colors: ['#e11d48', '#fb7185', '#f43f5e', '#fda4af', '#f59e0b']
            };

            confetti({ ...defaults, particleCount: 45, scalar: 1.4 });
            setTimeout(() => {
                confetti({ ...defaults, particleCount: 35, scalar: 1.8 });
            }, 250);
        }

        function forgiveMe() {
            const stageLetter = document.getElementById('stage-letter');
            const stageCelebration = document.getElementById('stage-celebration');

            // Launch heart explosion
            triggerHeartConfetti();

            // Transition to Celebration & Coupons view
            stageLetter.classList.add('hidden');
            stageCelebration.classList.remove('hidden');
            void stageCelebration.offsetWidth;
            stageCelebration.classList.add('fade-enter-active');
        }

        /* ==========================================================================
           6. CLIPBOARD COPY FOR COUPON CLAIM (IFRAME SAFE)
           ========================================================================== */
        function copyCouponSummary() {
            const claimText = "Hai sayang, Anne udah maafin kamu kok! ❤️ Aku mau klaim: Kupon Peluk Hangat 🤗, Kupon Traktir Jajan Favorit 🧋, & Kupon Jalan-Jalan Berdua 🚗 ya!";
            
            const tempInput = document.createElement("textarea");
            tempInput.value = claimText;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand("copy");
            document.body.removeChild(tempInput);

            const toast = document.getElementById('copy-toast');
            toast.style.opacity = '1';
            setTimeout(() => {
                toast.style.opacity = '0';
            }, 3500);
        }
    </script>
</body>
</html>
```
