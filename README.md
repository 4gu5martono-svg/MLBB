<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KEDAIMOND - Top Up Game Tercepat & Terpercaya</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700;900&display=swap');
        
        :root {
            --unipin-blue: #004a99;
            --unipin-dark: #002d5e;
            --unipin-light: #f4f7fa;
            --unipin-accent: #00a0e9;
            --brand-orange: #ff6b00;
        }

        body {
            font-family: 'Roboto', sans-serif;
            background-color: var(--unipin-light);
            color: #333;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
        }

        nav {
            background-color: var(--unipin-blue);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .nav-link {
            color: white;
            font-weight: 500;
            font-size: 14px;
            transition: opacity 0.2s;
        }

        .hero-section {
            background: linear-gradient(135deg, var(--unipin-blue) 0%, var(--unipin-accent) 100%);
            position: relative;
            overflow: hidden;
            min-height: 350px;
            display: flex;
            align-items: center;
        }

        #physics-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .content-card {
            background: white;
            border-radius: 8px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            border: 1px solid #e0e0e0;
        }

        /* Sticky header untuk data akun */
        .sticky-account-box {
            position: sticky;
            top: 64px; 
            z-index: 40;
            background: white;
            border-bottom: 2px solid var(--unipin-accent);
        }

        .step-badge {
            background-color: var(--unipin-blue);
            color: white;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 14px;
        }

        .form-input {
            width: 100%;
            padding: 10px 14px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 14px;
            transition: border-color 0.2s;
        }

        .form-input:focus {
            border-color: var(--unipin-accent);
            outline: none;
        }

        @keyframes shakeDiamond {
            0% { transform: rotate(0deg); }
            25% { transform: rotate(5deg); }
            50% { transform: rotate(0deg); }
            75% { transform: rotate(-5deg); }
            100% { transform: rotate(0deg); }
        }

        .product-card {
            border: 1px solid #e0e0e0;
            border-radius: 12px;
            padding: 16px 10px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            background: white;
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 110px;
            overflow: hidden;
        }

        .product-card:hover {
            border-color: var(--unipin-accent);
            box-shadow: 0 8px 20px rgba(0,160,233,0.15);
            transform: translateY(-4px);
        }

        .product-card:hover .diamond-icon,
        .product-card.active .diamond-icon {
            animation: shakeDiamond 0.5s ease-in-out infinite;
        }

        .product-card.active {
            border-color: var(--unipin-accent);
            background-color: #f0faff;
            border-width: 2px;
        }

        .diamond-icon {
            font-size: 24px;
            margin-bottom: 8px;
            display: inline-block;
        }

        .price-label {
            font-size: 11px;
            font-weight: 800;
            color: var(--unipin-blue);
            background: #e0f2fe;
            padding: 2px 8px;
            border-radius: 99px;
            margin-top: 4px;
            transition: background 0.3s;
        }

        .product-card.active .price-label {
            background: var(--unipin-blue);
            color: white;
        }

        .btn-primary {
            background-color: #ffca28;
            color: #333;
            font-weight: 700;
            padding: 14px;
            border-radius: 4px;
            width: 100%;
            text-transform: uppercase;
            border-bottom: 3px solid #e5b625;
            transition: transform 0.1s;
        }

        .btn-primary:active {
            transform: translateY(2px);
            border-bottom-width: 1px;
        }

        /* Animation for Running Logos */
        @keyframes marquee {
            0% { transform: translateX(0); }
            100% { transform: translateX(-50%); }
        }

        .marquee-container {
            overflow: hidden;
            white-space: nowrap;
            background: white;
            padding: 20px 0;
            border-top: 1px solid #eee;
            position: relative;
        }

        .marquee-content {
            display: inline-flex;
            gap: 50px;
            animation: marquee 30s linear infinite;
        }

        .payment-logo {
            height: 30px;
            filter: grayscale(100%);
            opacity: 0.6;
            transition: all 0.3s;
        }

        .payment-logo:hover {
            filter: grayscale(0%);
            opacity: 1;
        }

        .logo-text {
            font-family: 'Roboto', sans-serif;
            font-weight: 900;
            font-style: italic;
            text-transform: uppercase;
        }
    </style>
</head>
<body>

    <nav class="h-16 flex items-center px-4 md:px-8 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto w-full flex justify-between items-center">
            <div class="flex items-center gap-3">
                <img src="https://lh3.googleusercontent.com/d/1fAeiEAawcBzJnswdN9DXFtU79-eaQICY" alt="Logo KEDAIMOND" class="h-10">
                <span class="text-white logo-text text-2xl tracking-tighter">KEDAI<span class="text-orange-500">MOND</span></span>
            </div>
            <div class="hidden md:flex gap-6">
                <a href="#" class="nav-link">Flash Sale</a>
                <a href="#" class="nav-link">Bantuan</a>
            </div>
        </div>
    </nav>

    <section class="hero-section py-16 px-4">
        <canvas id="physics-canvas"></canvas>
        <div class="max-w-7xl mx-auto w-full">
            <div class="max-w-2xl relative z-10 text-white">
                <div class="inline-block bg-orange-600 px-3 py-1 rounded text-[10px] font-bold uppercase mb-4 tracking-wider">Terpercaya</div>
                <h1 class="text-4xl md:text-5xl font-black mb-4 uppercase">Top Up Diamond<br>Mobile Legends</h1>
                <p class="text-blue-100 mb-6 text-lg leading-relaxed opacity-90">Layanan pengisian manual aman dan terpercaya melalui WhatsApp admin.</p>
            </div>
        </div>
    </section>

    <main class="max-w-7xl mx-auto px-4 py-8">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            <div class="lg:col-span-2 space-y-6">
                <!-- Tahap 1: Sticky Account Data -->
                <section class="content-card p-6 sticky-account-box">
                    <div class="flex items-center gap-3 mb-4">
                        <div class="step-badge">1</div>
                        <h2 class="text-lg font-bold">Lengkapi Data Akun</h2>
                    </div>
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                        <div>
                            <label class="block text-[10px] font-bold text-gray-400 uppercase mb-1">User ID</label>
                            <input type="number" id="userId" placeholder="ID" class="form-input">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold text-gray-400 uppercase mb-1">Zone ID</label>
                            <input type="number" id="zoneId" placeholder="Zone" class="form-input">
                        </div>
                        <div class="col-span-2 sm:col-span-1">
                            <label class="block text-[10px] font-bold text-gray-400 uppercase mb-1">Nickname</label>
                            <input type="text" id="nickname" placeholder="Nickname" class="form-input">
                        </div>
                    </div>
                </section>

                <!-- Tahap 2: Katalog -->
                <section class="content-card p-6">
                    <div class="flex items-center gap-3 mb-6">
                        <div class="step-badge">2</div>
                        <h2 class="text-lg font-bold">Pilih Nominal</h2>
                    </div>
                    <!-- Grid Produk -->
                    <div id="catalogGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4">
                        <!-- Konten diisi oleh JS -->
                    </div>
                </section>
            </div>

            <!-- Ringkasan Pesanan (Sticky Samping) -->
            <div class="lg:col-span-1">
                <section class="content-card p-6 sticky top-24">
                    <h3 class="font-bold text-sm uppercase mb-6 pb-2 border-b">Detail Pesanan</h3>
                    <div class="space-y-4 mb-8">
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-500">ID Akun:</span>
                            <span id="sumID" class="font-bold text-gray-800">-</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-500">Nickname:</span>
                            <span id="sumNick" class="font-bold text-gray-800">-</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-500">Produk:</span>
                            <span id="sumItem" class="font-bold text-gray-800">-</span>
                        </div>
                        <div class="pt-4 border-t">
                            <div class="flex justify-between items-center">
                                <span class="text-xs font-bold text-gray-500">TOTAL HARGA:</span>
                                <span id="sumPrice" class="text-2xl font-black text-blue-700">Rp 0</span>
                            </div>
                        </div>
                    </div>
                    <button id="buyBtn" onclick="checkout()" disabled class="btn-primary disabled:opacity-50 disabled:cursor-not-allowed">Beli Sekarang</button>
                    <p class="text-[10px] text-gray-400 mt-4 text-center">Klik beli akan diarahkan langsung ke WhatsApp admin 085156610321.</p>
                </section>
            </div>
        </div>
    </main>

    <!-- Running Payment Logos Section -->
    <div class="marquee-container mt-12">
        <div class="marquee-content">
            <!-- First Set -->
            <img src="https://upload.wikimedia.org/wikipedia/commons/7/72/Logo_dana_blue.svg" alt="DANA" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/8/8e/Gopay_logo.svg" alt="GOPAY" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/a/a2/Logo_QRIS.svg" alt="QRIS" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/5/5c/Bank_Central_Asia.svg" alt="BCA" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Bank_Mandiri_logo_2016.svg" alt="MANDIRI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/6/68/BANK_BRI_logo.svg" alt="BRI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/id/f/fa/Bank_Negara_Indonesia_45_logo.svg" alt="BNI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/a/a0/Bank_Syariah_Indonesia_logo.svg" alt="BSI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/id/d/d4/Logo_Seabank.svg" alt="SEABANK" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/e/eb/Logo_ovo_purple.svg" alt="OVO" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/f/f2/Logo_ShopeePay.svg" alt="SHOPEEPAY" class="payment-logo">
            
            <!-- Duplicate for Continuous Loop -->
            <img src="https://upload.wikimedia.org/wikipedia/commons/7/72/Logo_dana_blue.svg" alt="DANA" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/8/8e/Gopay_logo.svg" alt="GOPAY" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/a/a2/Logo_QRIS.svg" alt="QRIS" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/5/5c/Bank_Central_Asia.svg" alt="BCA" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Bank_Mandiri_logo_2016.svg" alt="MANDIRI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/6/68/BANK_BRI_logo.svg" alt="BRI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/id/f/fa/Bank_Negara_Indonesia_45_logo.svg" alt="BNI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/a/a0/Bank_Syariah_Indonesia_logo.svg" alt="BSI" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/id/d/d4/Logo_Seabank.svg" alt="SEABANK" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/e/eb/Logo_ovo_purple.svg" alt="OVO" class="payment-logo">
            <img src="https://upload.wikimedia.org/wikipedia/commons/f/f2/Logo_ShopeePay.svg" alt="SHOPEEPAY" class="payment-logo">
        </div>
    </div>

    <footer class="bg-gray-800 text-white py-8 px-4 text-center">
        <p class="text-sm opacity-60">© 2026 KEDAIMOND. All Rights Reserved. Not affiliated with Moonton.</p>
    </footer>

    <script>
        // Physics Engine for Hero Background
        const canvas = document.getElementById('physics-canvas');
        const ctx = canvas.getContext('2d');
        let diamonds = [];
        const diamondCount = 12;

        class Diamond {
            constructor() { this.init(true); }
            init(firstLoad = false) {
                this.radius = Math.random() * 10 + 8;
                this.x = Math.random() * canvas.width;
                this.y = firstLoad ? Math.random() * canvas.height : -50;
                this.vx = (Math.random() - 0.5) * 0.4; 
                this.vy = Math.random() * 0.3 + 0.2; 
                this.rotation = Math.random() * Math.PI * 2;
                this.vRotation = (Math.random() - 0.5) * 0.01;
            }
            update() {
                this.x += this.vx; this.y += this.vy; this.rotation += this.vRotation;
                if (this.x < -20 || this.x > canvas.width + 20) this.vx *= -1;
                if (this.y > canvas.height + 50) this.init();
            }
            draw() {
                ctx.save(); ctx.translate(this.x, this.y); ctx.rotate(this.rotation);
                ctx.font = `${this.radius * 2}px serif`; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
                ctx.globalAlpha = 0.2; ctx.fillText('💎', 0, 0); ctx.restore();
            }
        }

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = 350;
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            diamonds.forEach(d => { d.update(); d.draw(); });
            requestAnimationFrame(animate);
        }

        // Data Produk
        const baseProducts = [
            { id: 1, name: "5 (5+0) Diamonds", price: 1439 },
            { id: 2, name: "10 (10+0) Diamonds", price: 2877 },
            { id: 3, name: "12 (11+1) Diamonds", price: 3354 },
            { id: 4, name: "15 (15+0) Diamonds", price: 4315 },
            { id: 5, name: "17 (16+1) Diamonds", price: 4792 },
            { id: 6, name: "19 (17+2) Diamonds", price: 5315 },
            { id: 7, name: "20 (20+0) Diamonds", price: 5753 },
            { id: 8, name: "22 (20+2) Diamonds", price: 6231 },
            { id: 9, name: "24 (22+2) Diamonds", price: 6708 },
            { id: 10, name: "25 (25+0) Diamonds", price: 7191 },
            { id: 11, name: "28 (25+3) Diamonds", price: 7710 },
            { id: 12, name: "30 (30+3) Diamonds", price: 9148 },
            { id: 13, name: "44 (40+4) Diamonds", price: 11543 },
            { id: 14, name: "45 (41+4) Diamonds", price: 12502 },
            { id: 15, name: "47 (42+5) Diamonds", price: 13024 },
            { id: 16, name: "50 (46+4) Diamonds", price: 13940 },
            { id: 17, name: "54 (50+4) Diamonds", price: 14419 },
            { id: 18, name: "56 (51+5) Diamonds", price: 14897 },
            { id: 19, name: "59 (53+6) Diamonds", price: 15419 },
            { id: 20, name: "61 (56+5) Diamonds", price: 16335 },
            { id: 21, name: "64 (58+6) Diamonds", price: 16857 },
            { id: 22, name: "69 (63+6) Diamonds", price: 18295 },
            { id: 23, name: "71 (64+7) Diamonds", price: 18773 },
            { id: 24, name: "85 (77+8) Diamonds", price: 22170 },
            { id: 25, name: "88 (80+8) Diamonds", price: 23085 },
            { id: 26, name: "90 (82+8) Diamonds", price: 23608 },
            { id: 27, name: "93 (85+8) Diamonds", price: 24523 },
            { id: 28, name: "97 (88+9) Diamonds", price: 25524 },
            { id: 29, name: "98 (89+9) Diamonds", price: 25962 },
            { id: 30, name: "100 (91+9) Diamonds", price: 26439 },
            { id: 31, name: "104 (94+10) Diamonds", price: 27484 },
            { id: 32, name: "113 (102+11) Diamonds", price: 29879 },
            { id: 33, name: "141 (128+13) Diamonds", price: 37066 },
            { id: 34, name: "144 (139+14) Diamonds", price: 37589 },
            { id: 35, name: "170 (154+16) Diamonds", price: 44295 },
            { id: 36, name: "172 (155+17) Diamonds", price: 45298 },
            { id: 37, name: "240 (217+23) Diamonds", price: 62457 },
            { id: 38, name: "257 (233+24) Diamonds", price: 67249 },
            { id: 39, name: "278 (251+27) Diamonds", price: 73086 },
            { id: 40, name: "296 (256+40) Diamonds", price: 76874 },
            { id: 41, name: "314 (284+30) Diamonds", price: 81883 },
            { id: 42, name: "408 (367+41) Diamonds", price: 105706 },
            { id: 43, name: "430 (388+42) Diamonds", price: 111936 },
            { id: 44, name: "455 (409+46) Diamonds", price: 118730 },
            { id: 45, name: "515 (465+50) Diamonds", price: 134106 },
            { id: 46, name: "568 (503+65) Diamonds", price: 144164 },
            { id: 47, name: "601 (533+68) Diamonds", price: 153312 },
            { id: 48, name: "707 (630+77) Diamonds", price: 180753 },
            { id: 49, name: "717 (638+79) Diamonds", price: 183190 },
            { id: 50, name: "722 (643+79) Diamonds", price: 184629 },
            { id: 51, name: "792 (707+85) Diamonds", price: 202877 },
            { id: 52, name: "875 (774+101) Diamonds", price: 220994 },
            { id: 53, name: "880 (779+101) Diamonds", price: 222432 },
            { id: 54, name: "1004 (891+113) Diamonds", price: 254706 },
            { id: 55, name: "1050 (933+117) Diamonds", price: 266726 },
            { id: 56, name: "1085 (964+121) Diamonds", price: 276351 },
            { id: 57, name: "1136 (1006+130) Diamonds", price: 288328 },
            { id: 58, name: "1159 (1031+128) Diamonds", price: 294993 },
            { id: 59, name: "1221 (1083+138) Diamonds", price: 310498 },
            { id: 60, name: "1412 (1258+154) Diamonds", price: 360411 },
            { id: 61, name: "1750 (1548+202) Diamonds", price: 441987 },
            { id: 62, name: "2010 (1708+302) Diamonds", price: 480401 },
            { id: 63, name: "2195 (1877+318) Diamonds", price: 524696 },
            { id: 64, name: "2902 (2498+404) Diamonds", price: 704748 },
            { id: 65, name: "3693 (3202+491) Diamonds", price: 908015 },
            { id: 66, name: "4020 (3416+604) Diamonds", price: 960802 },
            { id: 67, name: "4830 (4003+827) Diamonds", price: 1152875 }
        ];

        const products = baseProducts.map(p => ({
            ...p,
            price: Math.ceil(p.price * 1.08)
        }));

        let selected = null;

        function renderProducts() {
            const grid = document.getElementById('catalogGrid');
            grid.innerHTML = products.map(p => `
                <div onclick="selectProduct(${p.id})" class="product-card ${selected?.id === p.id ? 'active' : ''}">
                    <div class="diamond-icon">💎</div>
                    <span class="text-[10px] font-black text-center uppercase mb-1 leading-tight h-8 flex items-center text-gray-700">${p.name}</span>
                    <span class="price-label">Rp ${p.price.toLocaleString('id-ID')}</span>
                </div>
            `).join('');
        }

        function selectProduct(id) {
            selected = products.find(p => p.id === id);
            document.getElementById('sumItem').innerText = selected.name;
            document.getElementById('sumPrice').innerText = "Rp " + selected.price.toLocaleString('id-ID');
            validate();
            renderProducts();
        }

        function validate() {
            const uid = document.getElementById('userId').value;
            const zid = document.getElementById('zoneId').value;
            const nick = document.getElementById('nickname').value;
            document.getElementById('sumID').innerText = (uid && zid) ? `${uid} (${zid})` : "-";
            document.getElementById('sumNick').innerText = nick ? nick : "-";
            document.getElementById('buyBtn').disabled = !(uid && zid && selected);
        }

        function checkout() {
            const uid = document.getElementById('userId').value;
            const zid = document.getElementById('zoneId').value;
            const nick = document.getElementById('nickname').value;
            const whatsappNumber = "6285156610321";
            
            // Format pesan WhatsApp
            const message = `Halo Admin KEDAIMOND! 👋%0A%0A` +
                            `Saya ingin memesan Diamond MLBB:%0A` +
                            `--------------------------------%0A` +
                            `ID & Server : ${uid} (${zid})%0A` +
                            `Nickname    : ${nick || 'Belum Diisi'}%0A` +
                            `Produk      : ${selected.name}%0A` +
                            `Harga       : Rp ${selected.price.toLocaleString('id-ID')}%0A` +
                            `--------------------------------%0A%0A` +
                            `Mohon diproses segera ya min. Terima kasih!`;
            
            window.open(`https://wa.me/${whatsappNumber}?text=${message}`, '_blank');
        }

        window.onload = () => {
            resize();
            window.addEventListener('resize', resize);
            for (let i = 0; i < diamondCount; i++) diamonds.push(new Diamond());
            animate();
            renderProducts();
            document.getElementById('userId').addEventListener('input', validate);
            document.getElementById('zoneId').addEventListener('input', validate);
            document.getElementById('nickname').addEventListener('input', validate);
        };
    </script>
</body>
</html>
