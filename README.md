<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>PDB Orde 2 | Osilasi Massa Pegas & Rangkaian RLC</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Inter', system-ui, -apple-system, sans-serif;
            background: linear-gradient(135deg, #eef2f9 0%, #dce5f0 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 30px 20px;
        }

        .presentation-container {
            max-width: 1050px;
            width: 100%;
            background: white;
            border-radius: 2rem;
            box-shadow: 0 25px 45px -12px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        .slide-card {
            padding: 2rem 2.5rem;
            min-height: 550px;
            background: white;
        }

        .nav-controls {
            display: flex;
            justify-content: center;
            gap: 1.2rem;
            margin-top: 1.5rem;
        }

        button {
            background: #1e3c72;
            color: white;
            border: none;
            padding: 12px 28px;
            font-size: 1rem;
            font-weight: 600;
            border-radius: 60px;
            cursor: pointer;
            transition: all 0.2s;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }

        button:hover:not(:disabled) {
            background: #0f2b4f;
            transform: scale(0.97);
        }

        button:disabled {
            background: #9aaebf;
            cursor: not-allowed;
        }

        .slide-indicator {
            text-align: center;
            margin-top: 1rem;
            font-weight: 500;
            color: #1e3c72;
            background: rgba(255,255,240,0.9);
            display: inline-block;
            padding: 6px 20px;
            border-radius: 40px;
            font-size: 0.85rem;
        }

        .indicator-wrapper {
            text-align: center;
            margin-top: 12px;
        }

        .content-block {
            margin: 1rem 0;
            padding: 1rem 1.5rem;
            background: #f8fafd;
            border-radius: 1.2rem;
            border-left: 6px solid #2c7da0;
            line-height: 1.55;
        }

        .math-block {
            background: #eef4ff;
            border-left-color: #1e5f7a;
            overflow-x: auto;
            font-family: 'Courier New', 'STIXGeneral', monospace;
        }

        .step-item {
            margin: 0.5rem 0;
            padding: 0.8rem 1.2rem;
            background: #f0f4f9;
            border-radius: 1rem;
            border-left: 4px solid #1f6392;
            animation: slideIn 0.3s ease forwards;
        }

        .substep-item {
            margin: 0.3rem 0 0.3rem 1.5rem;
            padding: 0.5rem 1rem;
            background: #f9fbfe;
            border-radius: 0.8rem;
            border-left: 3px solid #6c9ebf;
            font-size: 0.95rem;
            animation: slideIn 0.25s ease forwards;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h2 {
            color: #0a2b44;
            font-size: 1.8rem;
            margin-bottom: 0.8rem;
            border-left: 5px solid #2c7da0;
            padding-left: 1rem;
        }

        h3 {
            color: #1f5e8c;
            margin: 1rem 0 0.5rem;
        }

        h4 {
            color: #154f6b;
            margin: 0.8rem 0;
        }

        .step-badge {
            background: #2c7da0;
            color: white;
            border-radius: 30px;
            padding: 5px 18px;
            font-size: 0.75rem;
            font-weight: bold;
            display: inline-block;
            margin-bottom: 1rem;
            width: fit-content;
        }

        .progress-steps {
            margin-top: 1.5rem;
            padding-top: 1rem;
            border-top: 1px solid #e0e7ed;
            display: flex;
            gap: 0.5rem;
            flex-wrap: wrap;
            align-items: center;
        }

        .step-dot {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background: #e2e8f0;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 0.75rem;
            font-weight: bold;
            color: #64748b;
            transition: all 0.2s;
        }

        .step-dot.active {
            background: #1f6392;
            color: white;
            box-shadow: 0 0 0 2px #a0c4e2;
        }

        .step-dot.done {
            background: #2b9348;
            color: white;
        }

        .progress-label {
            font-size: 0.75rem;
            color: #475569;
            margin-left: 0.5rem;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: #f9f9fe;
            border-radius: 16px;
            overflow: hidden;
            margin: 1rem 0;
        }
        th, td {
            border: 1px solid #cddfe7;
            padding: 10px 12px;
            text-align: left;
            vertical-align: top;
        }
        th {
            background: #e2edf7;
        }

        hr {
            margin: 1rem 0;
        }

        .member-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 0.75rem;
            margin-top: 1.2rem;
            background: #f1f5f9;
            padding: 1rem;
            border-radius: 1rem;
        }
        .member-item {
            padding: 0.5rem 0.8rem;
            background: white;
            border-radius: 0.75rem;
            border-left: 4px solid #2c7da0;
            font-size: 0.9rem;
        }
        .member-nim {
            font-size: 0.7rem;
            color: #5b6e8c;
            font-family: monospace;
        }

        @media (max-width: 700px) {
            .slide-card {
                padding: 1.5rem;
            }
            .substep-item {
                margin-left: 0.5rem;
            }
            .member-list {
                grid-template-columns: 1fr;
            }
        }
    </style>
    <script>
        window.MathJax = {
            tex: {
                inlineMath: [['\\(', '\\)']],
                displayMath: [['\\[', '\\]']]
            },
            startup: { typeset: false }
        };
    </script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
</head>
<body>
<div class="presentation-container">
    <div class="slide-card" id="slideContent"></div>
</div>
<div class="nav-controls">
    <button id="prevBtn">◀ Sebelumnya</button>
    <button id="nextBtn">Selanjutnya ▶</button>
</div>
<div class="indicator-wrapper">
    <span class="slide-indicator" id="slideCounter">Slide 1 / 0</span>
</div>

<script>
    // ======================= DATA SLIDE DENGAN SUB-LANGKAH =======================
    
    // Data anggota kelompok
    const anggotaKelompok = [
        "Try Novian Karlinabila (240210101007)",
        "Rika Dwi Agustin (240210101012)",
        "Fiona Ambae Efendi (240210101018)",
        "Naisyla Risma Egayanti (240210101042)",
        "Sony Risky (240210101142)",
        "Rahma Aprilesa (240210101158)",
        "Bintang Afra Kirania (240210101160)"
    ];

    const slideData = [
        // 0. COVER
        { id: 0, title: "Cover", type: "normal", html: `<div style="text-align:center; padding: 1rem 0;"><h2>📘 Aplikasi Persamaan Diferensial Orde Dua</h2><h3 style="color:#1f6392;">Osilasi Massa Pegas & Rangkaian Listrik RLC</h3><p>Buku Ajar PDB | Materi Lengkap</p><hr><p>✅ Hukum Newton · Hooke · Kirchhoff<br>✅ Osilasi Bebas Tak Teredam & Teredam<br>✅ Rangkaian RLC Seri<br>✅ Setiap Perhitungan Muncul Satu Per Satu</p><p style="margin-top:1rem;">Kelompok 1 - Presentasi PDB</p></div>` },
        
        // 1. Capaian + Nama Anggota (sesuai permintaan)
        { 
            id: 1, title: "Capaian Pembelajaran & Anggota Kelompok", type: "normal", 
            html: `<div>
                <div style="background:#e3f0f9; border-radius:20px; padding:10px 18px; margin-bottom:1rem;">
                    <strong>🎯 Capaian Pembelajaran</strong>
                </div>
                <ul style="margin-top:12px;">
                    <li>Berpikir logis, kritis, sistematis dalam PDB orde dua</li>
                    <li>Menjelaskan aplikasi: osilasi bebas tak teredam, osilasi bebas teredam, rangkaian RLC seri</li>
                    <li>Menentukan solusi eksak dan interpretasi fisis</li>
                </ul>
                <hr style="margin: 1.2rem 0;">
                <div style="background:#e8f0fe; border-radius:20px; padding:10px 18px; margin-bottom:0.8rem;">
                    <strong>👥 Anggota Kelompok 1</strong>
                </div>
                <div class="member-list">
                    ${anggotaKelompok.map(nama => `<div class="member-item">📌 ${nama}</div>`).join('')}
                </div>
            </div>`
        },
        
        // 2. Hukum Newton & Hooke
        { id: 2, title: "Hukum Newton & Hooke", type: "normal", html: `<h3>Hukum Dasar (1)</h3><div class="content-block math-block"><strong>Hukum Newton II:</strong> \\(\\sum F = m a = m y''\\)<br><strong>Hukum Hooke:</strong> \\(F_{\\text{pegas}} = -k y\\)<br>Keterangan: m (kg), y'' (m/s²), k (N/m), y (m)</div>` },
        
        // 3. Hukum Kirchhoff
        { id: 3, title: "Hukum Kirchhoff", type: "normal", html: `<h3>Hukum Dasar (2) - Kirchhoff</h3><div class="content-block math-block">\\[ \\sum V = 0 \\quad \\text{atau} \\quad RI + L\\frac{dI}{dt} + \\frac{1}{C}\\int I dt = E(t) \\]<br>Resistor: \\(E_R=RI\\) ; Induktor: \\(E_L = L\\frac{dI}{dt}\\) ; Kapasitor: \\(E_C = \\frac{Q}{C}\\) ; \\(I = dQ/dt\\).</div>` },
        
        // 4. Osilasi Tak Teredam
        { id: 4, title: "Osilasi Bebas Tak Teredam", type: "normal", html: `<h3>⚡ Osilasi Bebas Tak Teredam</h3><div class="content-block">Sistem massa + pegas (tanpa redaman & gaya luar).<br>Gaya pegas = \\(-ky\\). Hukum Newton: \\( -ky = m y'' \\)<br>\\[ m y'' + k y = 0 \\quad \\Rightarrow \\quad y'' + \\frac{k}{m} y = 0 \\]<br>Frekuensi alami: \\(\\omega_0 = \\sqrt{k/m}\\) (rad/s)</div><div class="content-block math-block">Solusi umum: \\( y(t) = A \\cos(\\omega_0 t) + B \\sin(\\omega_0 t) \\)</div>` },
        
        // =================== CONTOH SOAL 1 ===================
        { 
            id: 5, title: "Contoh Soal 1 - Osilasi Tak Teredam", type: "stepped",
            soal: `<h4>📌 Contoh Soal 1</h4><div class="content-block">Sebuah bola besi dengan berat W = 70 N meregangkan pegas 5 cm. Mula-mula ditarik ke bawah 10 cm dari titik setimbang, lalu dilepaskan (v₀=0). Tentukan: (a) Persamaan gerak y(t), (b) Frekuensi osilasi.</div>`,
            steps: [
                { mainTitle: "Langkah 1: Menentukan konstanta pegas k", substeps: [
                    "Rumus kesetimbangan: \\( W = k \\cdot \\Delta s \\)",
                    "Masukkan nilai: \\( 70 = k \\cdot 0,05 \\)",
                    "Hitung: \\( k = \\frac{70}{0,05} = 1400 \\; \\text{N/m} \\)"
                ]},
                { mainTitle: "Langkah 2: Menentukan massa m", substeps: [
                    "Rumus berat: \\( W = m \\cdot g \\) dengan g = 9,8 m/s²",
                    "\\( 70 = m \\cdot 9,8 \\)",
                    "\\( m = \\frac{70}{9,8} = 7,143 \\; \\text{kg} \\)"
                ]},
                { mainTitle: "Langkah 3: Menentukan frekuensi alami ω₀", substeps: [
                    "Rumus: \\( \\omega_0 = \\sqrt{\\frac{k}{m}} \\)",
                    "\\( \\frac{k}{m} = \\frac{1400}{7,143} = 196 \\)",
                    "\\( \\omega_0 = \\sqrt{196} = 14 \\; \\text{rad/s} \\)"
                ]},
                { mainTitle: "Langkah 4: Membentuk PD dan solusi umum", substeps: [
                    "PD: \\( y'' + \\frac{k}{m}y = 0 \\) → \\( y'' + 196y = 0 \\)",
                    "Persamaan karakteristik: \\( \\lambda^2 + 196 = 0 \\)",
                    "\\( \\lambda = \\pm 14i \\)",
                    "Solusi umum: \\( y(t) = A \\cos 14t + B \\sin 14t \\)"
                ]},
                { mainTitle: "Langkah 5: Menerapkan syarat awal", substeps: [
                    "Syarat awal: y(0) = 0,1 m ; y'(0) = 0",
                    "\\( y(0) = A \\cos 0 + B \\sin 0 = A = 0,1 \\)",
                    "\\( y'(t) = -14A \\sin 14t + 14B \\cos 14t \\)",
                    "\\( y'(0) = -14A \\cdot 0 + 14B \\cdot 1 = 14B = 0 \\)",
                    "\\( B = 0 \\)"
                ]},
                { mainTitle: "Langkah 6: Hasil akhir", substeps: [
                    "Persamaan gerak: \\( y(t) = 0,1 \\cos(14t) \\) meter",
                    "Frekuensi: \\( f = \\frac{\\omega_0}{2\\pi} = \\frac{14}{2\\pi} = 2,23 \\; \\text{Hz} \\)",
                    "Periode: \\( T = \\frac{1}{f} = 0,448 \\; \\text{detik} \\)"
                ]}
            ]
        },
        
        // Osilasi Teredam & Kasus
        { id: 6, title: "Osilasi Bebas Teredam", type: "normal", html: `<h3>🌊 Osilasi Bebas Teredam</h3><div class="content-block">Gaya pegas \\(-ky\\) + gaya redaman \\(-cy'\\).<br>Hukum Newton: \\( m y'' + c y' + k y = 0 \\)<br>Persamaan karakteristik: \\(\\lambda^2 + \\frac{c}{m}\\lambda + \\frac{k}{m}=0\\)<br>Diskriminan \\(D = c^2 - 4mk\\)</div>` },
        { id: 7, title: "Tiga Kasus Redaman", type: "normal", html: `<table><th>Kasus</th><th>Syarat</th><th>Solusi Umum</th><tr><tr><td>Overdamped</th><td>\\(c^2 > 4mk\\)</th><td>\\(C_1 e^{\\lambda_1 t}+C_2 e^{\\lambda_2 t}\\)</th></tr><tr><th>Critically damped</th><td>\\(c^2 = 4mk\\)</th><td>\\((C_1+C_2 t)e^{\\lambda t}\\)</th></tr><tr><th>Underdamped</th><td>\\(c^2 < 4mk\\)</th><td>\\(e^{at}(C_1 \\cos bt + C_2 \\sin bt)\\)</th></table></table>` },
        
        // =================== CONTOH SOAL 2 ===================
        { 
            id: 8, title: "Contoh Soal 2 - Teredam Kritis", type: "stepped",
            soal: `<h4>📌 Contoh Soal 2 (Teredam Kritis)</h4><div class="content-block">Bola besi yang sama (W=70N, k=1400 N/m, m≈7,14 kg) dipasang redaman c = 200 kg/s. Mula-mula ditarik ke bawah 10 cm lalu dilepas (y(0)=0,1 ; y'(0)=0). Tentukan persamaan gerak y(t).</div>`,
            steps: [
                { mainTitle: "Langkah 1: Membentuk PD teredam", substeps: [
                    "Bentuk umum: \\( y'' + \\frac{c}{m}y' + \\frac{k}{m}y = 0 \\)",
                    "\\( \\frac{c}{m} = \\frac{200}{7,14} = 28 \\)",
                    "\\( \\frac{k}{m} = 196 \\)",
                    "PD: \\( y'' + 28y' + 196y = 0 \\)"
                ]},
                { mainTitle: "Langkah 2: Persamaan karakteristik", substeps: [
                    "\\( \\lambda^2 + 28\\lambda + 196 = 0 \\)",
                    "Diskriminan: \\( D = 28^2 - 4 \\cdot 1 \\cdot 196 = 784 - 784 = 0 \\)",
                    "Karena D = 0 → akar real kembar",
                    "\\( \\lambda = \\frac{-28}{2} = -14 \\) (redaman kritis)"
                ]},
                { mainTitle: "Langkah 3: Solusi umum (kritis)", substeps: [
                    "Bentuk solusi: \\( y(t) = (C_1 + C_2 t) e^{\\lambda t} \\)",
                    "\\( y(t) = (C_1 + C_2 t) e^{-14t} \\)",
                    "\\( y'(t) = C_2 e^{-14t} - 14(C_1 + C_2 t) e^{-14t} \\)"
                ]},
                { mainTitle: "Langkah 4: Menerapkan syarat awal", substeps: [
                    "y(0) = 0,1 → \\( C_1 = 0,1 \\)",
                    "y'(0) = 0 → \\( C_2 - 14(0,1) = 0 \\)",
                    "\\( C_2 = 1,4 \\)"
                ]},
                { mainTitle: "Langkah 5: Hasil akhir", substeps: [
                    "\\[ y(t) = (0,1 + 1,4t) e^{-14t} \\]",
                    "Interpretasi: redaman kritis, sistem kembali ke setimbang tanpa osilasi dalam waktu tercepat."
                ]}
            ]
        },
        
        // Rangkaian RLC
        { id: 9, title: "Rangkaian RLC Seri", type: "normal", html: `<h3>⚡ Rangkaian RLC Seri</h3><div class="content-block math-block">Hukum Kirchhoff: \\( L\\frac{dI}{dt}+RI+\\frac{1}{C}\\int I dt = 0 \\)<br>Turunkan: \\( L I'' + R I' + \\frac{1}{C} I = 0 \\)<br>Bagi L: \\( I'' + \\frac{R}{L} I' + \\frac{1}{LC} I = 0 \\)<br>Analogi mekanik: m→L, c→R, k→1/C.</div>` },
        
        // =================== CONTOH SOAL 3 ===================
        { 
            id: 10, title: "Contoh Soal 3 - Rangkaian RLC", type: "stepped",
            soal: `<h4>🔌 Contoh Soal 3 (RLC tanpa sumber)</h4><div class="content-block">Resistor R = 100 Ω, induktor L = 0,1 H, kapasitor C = 1 mF. Pada t=0, rangkaian dihubung singkat. Arus awal I(0)=3 mA dan I'(0)=0. Hitung I(t).</div>`,
            steps: [
                { mainTitle: "Langkah 1: Hukum Kirchhoff", substeps: [
                    "Persamaan: \\( L\\frac{dI}{dt} + RI + \\frac{1}{C}\\int I dt = 0 \\)",
                    "Turunkan terhadap t: \\( L I'' + R I' + \\frac{1}{C} I = 0 \\)",
                    "Bagi dengan L: \\( I'' + \\frac{R}{L} I' + \\frac{1}{LC} I = 0 \\)"
                ]},
                { mainTitle: "Langkah 2: Substitusi nilai R, L, C", substeps: [
                    "R = 100 Ω, L = 0,1 H, C = 1 × 10⁻³ F",
                    "\\( \\frac{R}{L} = \\frac{100}{0,1} = 1000 \\)",
                    "\\( \\frac{1}{LC} = \\frac{1}{0,1 \\times 10^{-3}} = \\frac{1}{10^{-4}} = 10000 \\)",
                    "PD: \\( I'' + 1000 I' + 10000 I = 0 \\)"
                ]},
                { mainTitle: "Langkah 3: Persamaan karakteristik", substeps: [
                    "\\( \\lambda^2 + 1000\\lambda + 10000 = 0 \\)",
                    "Diskriminan: \\( D = 1000^2 - 4(1)(10000) = 1.000.000 - 40.000 = 960.000 \\)",
                    "Karena D > 0 → overdamped",
                    "\\( \\sqrt{D} = \\sqrt{960.000} = \\sqrt{96 \\times 10000} = 100\\sqrt{96} = 100 \\times 4\\sqrt{6} = 400\\sqrt{6} \\approx 979,8 \\)"
                ]},
                { mainTitle: "Langkah 4: Menentukan akar-akar λ", substeps: [
                    "\\( \\lambda_{1,2} = \\frac{-1000 \\pm 400\\sqrt{6}}{2} \\)",
                    "\\( \\lambda_{1} = \\frac{-1000 + 979,8}{2} = \\frac{-20,2}{2} = -10,1 \\)",
                    "\\( \\lambda_{2} = \\frac{-1000 - 979,8}{2} = \\frac{-1979,8}{2} = -989,9 \\)"
                ]},
                { mainTitle: "Langkah 5: Solusi umum", substeps: [
                    "\\( I(t) = C_1 e^{\\lambda_1 t} + C_2 e^{\\lambda_2 t} \\)",
                    "\\( I(t) = C_1 e^{-10,1t} + C_2 e^{-990t} \\)",
                    "\\( I'(t) = -10,1 C_1 e^{-10,1t} - 990 C_2 e^{-990t} \\)"
                ]},
                { mainTitle: "Langkah 6: Syarat awal I(0)=0,003 ; I'(0)=0", substeps: [
                    "\\( I(0) = C_1 + C_2 = 0,003 \\)",
                    "\\( I'(0) = -10,1 C_1 - 990 C_2 = 0 \\)",
                    "Dari persamaan pertama: \\( C_1 = 0,003 - C_2 \\)",
                    "Substitusi: \\( -10,1(0,003 - C_2) - 990 C_2 = 0 \\)",
                    "\\( -0,0303 + 10,1 C_2 - 990 C_2 = 0 \\)",
                    "\\( -0,0303 - 979,9 C_2 = 0 \\)",
                    "\\( C_2 = -\\frac{0,0303}{979,9} \\approx -3,09 \\times 10^{-5} \\)",
                    "\\( C_1 = 0,003 - (-3,09 \\times 10^{-5}) = 0,003031 \\)"
                ]},
                { mainTitle: "Langkah 7: Hasil akhir", substeps: [
                    "\\[ I(t) = 0,00303 e^{-10,1t} - 3,09 \\times 10^{-5} e^{-990t} \\] ampere",
                    "Interpretasi: suku kedua meluruh sangat cepat (nilai kecil), arus didominasi oleh \\( 0,00303 e^{-10,1t} \\)."
                ]}
            ]
        },
        
        // =================== LATIHAN SOAL 1 ===================
        { 
            id: 11, title: "Latihan Soal 1", type: "stepped",
            soal: `<h4>📝 Latihan Soal 1</h4><div class="content-block">Sebuah benda dengan berat W = 50 N meregangkan pegas 6 cm. Mula-mula ditarik ke bawah 5 cm lalu dilepas. Tentukan persamaan gerak y(t).</div>`,
            steps: [
                { mainTitle: "Langkah 1: Menentukan k", substeps: ["W = k·ΔL → \\( 50 = k \\cdot 0,06 \\)", "\\( k = \\frac{50}{0,06} = 833,333 \\; \\text{N/m} \\)"] },
                { mainTitle: "Langkah 2: Menentukan m", substeps: ["\\( m = \\frac{W}{g} = \\frac{50}{9,8} \\)", "\\( m = 5,102 \\; \\text{kg} \\)"] },
                { mainTitle: "Langkah 3: Menentukan ω₀", substeps: ["\\( \\frac{k}{m} = \\frac{833,333}{5,102} = 163,33 \\)", "\\( \\omega_0 = \\sqrt{163,33} = 12,78 \\; \\text{rad/s} \\)"] },
                { mainTitle: "Langkah 4: PD dan solusi", substeps: ["PD: \\( y'' + 163,33 y = 0 \\)", "\\( y(t) = C_1 \\cos(12,78t) + C_2 \\sin(12,78t) \\)"] },
                { mainTitle: "Langkah 5: Syarat awal", substeps: ["y(0) = 0,05 → \\( C_1 = 0,05 \\)", "y'(0) = 0 → \\( 12,78 C_2 = 0 \\) → \\( C_2 = 0 \\)"] },
                { mainTitle: "Langkah 6: Hasil", substeps: ["\\[ y(t) = 0,05 \\cos(12,78t) \\] meter"] }
            ]
        },
        
        // =================== LATIHAN SOAL 2 ===================
        { 
            id: 12, title: "Latihan Soal 2", type: "stepped",
            soal: `<h4>📝 Latihan Soal 2</h4><div class="content-block">Massa m = 1 kg, k = 12 N/m, c = 0. Pegas ditarik 1 m, dilepas ke atas dengan kecepatan 8 m/s. Tentukan amplitudo, frekuensi, periode.</div>`,
            steps: [
                { mainTitle: "Langkah 1: PD", substeps: ["\\( x'' + 12x = 0 \\) → \\( \\omega_0 = \\sqrt{12} = 2\\sqrt{3} \\; \\text{rad/s} \\)"] },
                { mainTitle: "Langkah 2: Solusi umum", substeps: ["\\( y(t) = C_1 \\cos(2\\sqrt{3}t) + C_2 \\sin(2\\sqrt{3}t) \\)"] },
                { mainTitle: "Langkah 3: Syarat awal", substeps: ["y(0) = 1 → \\( C_1 = 1 \\)", "y'(0) = -8 → \\( 2\\sqrt{3}C_2 = -8 \\)", "\\( C_2 = -\\frac{4}{\\sqrt{3}} \\)"] },
                { mainTitle: "Langkah 4: Persamaan gerak", substeps: ["\\[ y(t) = \\cos(2\\sqrt{3}t) - \\frac{4}{\\sqrt{3}} \\sin(2\\sqrt{3}t) \\]"] },
                { mainTitle: "Langkah 5: Amplitudo", substeps: ["\\( R = \\sqrt{1^2 + \\left(\\frac{4}{\\sqrt{3}}\\right)^2} \\)", "\\( R = \\sqrt{1 + \\frac{16}{3}} = \\sqrt{\\frac{19}{3}} \\approx 2,516 \\; \\text{m} \\)"] },
                { mainTitle: "Langkah 6: Frekuensi", substeps: ["\\( f = \\frac{\\omega_0}{2\\pi} = \\frac{2\\sqrt{3}}{2\\pi} = \\frac{\\sqrt{3}}{\\pi} \\approx 0,551 \\; \\text{Hz} \\)"] },
                { mainTitle: "Langkah 7: Periode", substeps: ["\\( T = \\frac{2\\pi}{\\omega_0} = \\frac{\\pi}{\\sqrt{3}} \\approx 1,814 \\; \\text{s} \\)"] }
            ]
        },
        
        // =================== LATIHAN SOAL 3 ===================
        { 
            id: 13, title: "Latihan Soal 3", type: "stepped",
            soal: `<h4>📝 Latihan Soal 3</h4><div class="content-block">Bola besi berat 89 N meregangkan pegas 10 cm. Ditarik ke bawah 15 cm lalu dilepas. Redaman c = 100 kg/det. Tentukan y(t).</div>`,
            steps: [
                { mainTitle: "Langkah 1: Menentukan k", substeps: ["\\( k = \\frac{89}{0,1} = 890 \\; \\text{N/m} \\)"] },
                { mainTitle: "Langkah 2: Menentukan m", substeps: ["\\( m = \\frac{89}{9,8} = 9,082 \\; \\text{kg} \\)"] },
                { mainTitle: "Langkah 3: PD teredam", substeps: ["\\( 9,082 y'' + 100 y' + 890 y = 0 \\)", "\\( y'' + 11,01 y' + 98,02 y = 0 \\)"] },
                { mainTitle: "Langkah 4: Persamaan karakteristik", substeps: ["\\( r^2 + 11,01 r + 98,02 = 0 \\)", "D = \\( 121,2201 - 392,08 = -270,8599 \\) (underdamped)"] },
                { mainTitle: "Langkah 5: Akar kompleks", substeps: ["\\( r = \\frac{-11,01 \\pm i\\sqrt{270,86}}{2} \\)", "\\( r = -5,505 \\pm 8,23 i \\)"] },
                { mainTitle: "Langkah 6: Solusi umum", substeps: ["\\( y(t) = e^{-5,505t} (C_1 \\cos 8,23t + C_2 \\sin 8,23t) \\)"] },
                { mainTitle: "Langkah 7: Syarat awal", substeps: ["y(0) = 0,15 → \\( C_1 = 0,15 \\)", "y'(0) = 0 → \\( -5,505(0,15) + 8,23 C_2 = 0 \\)", "\\( -0,82575 + 8,23 C_2 = 0 \\) → \\( C_2 = 0,1003 \\)"] },
                { mainTitle: "Langkah 8: Hasil akhir", substeps: ["\\[ y(t) = e^{-5,505t} (0,15 \\cos 8,23t + 0,1003 \\sin 8,23t) \\] meter"] }
            ]
        },
        
        // Ringkasan & Penutup
        { id: 14, title: "Ringkasan Kasus", type: "normal", html: `</table><th>Kasus</th><th>Syarat Mekanik</th><th>Syarat Listrik</th><th>Bentuk Solusi</th></tr><tr><th>Tak teredam</th><td>c=0</th><td>R=0</th><td>\\(A\\cos\\omega t + B\\sin\\omega t\\)</th></tr><tr><th>Underdamped</th><td>\\(c^2<4mk\\)</th><td>\\(R^2<4L/C\\)</th><td>\\(e^{at}(C_1\\cos\\omega_d t+C_2\\sin\\omega_d t)\\)</th></tr><tr><th>Critically damped</th><td>\\(c^2=4mk\\)</th><td>\\(R^2=4L/C\\)</th><td>\\((C_1+C_2t)e^{at}\\)</th></tr><tr><th>Overdamped</th><td>\\(c^2>4mk\\)</th><td>\\(R^2>4L/C\\)</th><td>\\(C_1 e^{\\lambda_1 t}+C_2 e^{\\lambda_2 t}\\)</th></tr></table>` },
        { id: 15, title: "Penutup", type: "normal", html: `<div style="text-align:center; padding: 2rem 0;"><h2>✨ Terima Kasih</h2><p>Aplikasi Persamaan Diferensial Orde Dua : Osilasi Massa Pegas & Rangkaian Listrik RLC</p><p>Referensi: Boyce & DiPrima, Kreyszig, Dafik</p><p>✅ Setiap perhitungan dan perubahan angka muncul satu per satu.</p><p style="margin-top:1rem;">~ Kelompok 1 ~</p></div>` }
    ];

    // State
    let currentSlideIdx = 0;
    let currentMainStep = 0;
    let currentSubStep = 0;
    let totalSlides = slideData.length;
    
    const slideDiv = document.getElementById('slideContent');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const counterSpan = document.getElementById('slideCounter');

    function getCurrentSubstepCount() {
        const slide = slideData[currentSlideIdx];
        if (slide.type !== 'stepped') return 0;
        if (currentMainStep >= slide.steps.length) return 0;
        return slide.steps[currentMainStep].substeps.length;
    }

    function renderCurrentSlide() {
        const slide = slideData[currentSlideIdx];
        
        if (slide.type === 'normal') {
            let html = `<div>`;
            if (slide.title && !slide.html.includes('Cover') && !slide.html.includes('Penutup') && !slide.html.includes('Capaian')) {
                html += `<div class="step-badge">📌 ${slide.title}</div>`;
            }
            html += slide.html + `</div>`;
            slideDiv.innerHTML = html;
        } 
        else if (slide.type === 'stepped') {
            let html = `<div>`;
            if (slide.title) {
                html += `<div class="step-badge">📌 ${slide.title}</div>`;
            }
            html += slide.soal;
            
            for (let i = 0; i < currentMainStep; i++) {
                html += `<div class="step-item"><strong>${slide.steps[i].mainTitle}</strong>`;
                for (let sub of slide.steps[i].substeps) {
                    html += `<div class="substep-item">${sub}</div>`;
                }
                html += `</div>`;
            }
            
            if (currentMainStep < slide.steps.length) {
                html += `<div class="step-item"><strong>${slide.steps[currentMainStep].mainTitle}</strong>`;
                for (let i = 0; i < currentSubStep && i < slide.steps[currentMainStep].substeps.length; i++) {
                    html += `<div class="substep-item">${slide.steps[currentMainStep].substeps[i]}</div>`;
                }
                html += `</div>`;
            }
            
            html += `<div class="progress-steps">`;
            for (let i = 0; i < slide.steps.length; i++) {
                let status = '';
                if (i < currentMainStep) status = 'done';
                else if (i === currentMainStep) status = 'active';
                html += `<div class="step-dot ${status}" title="${slide.steps[i].mainTitle}">${i+1}</div>`;
            }
            html += `<span class="progress-label">Langkah ${currentMainStep+1}/${slide.steps.length} · Sub-langkah ${currentSubStep}/${getCurrentSubstepCount()}</span>`;
            html += `</div></div>`;
            slideDiv.innerHTML = html;
        }
        
        counterSpan.innerText = `Slide ${currentSlideIdx+1} / ${totalSlides}`;
        updateButtons();
        
        if (window.MathJax && window.MathJax.typesetPromise) {
            window.MathJax.typesetPromise([slideDiv]).catch(e => console.warn(e));
        }
    }

    function updateButtons() {
        const slide = slideData[currentSlideIdx];
        if (slide.type === 'stepped') {
            const substepCount = getCurrentSubstepCount();
            const isComplete = (currentMainStep === slide.steps.length);
            if (isComplete) {
                nextBtn.disabled = (currentSlideIdx === totalSlides - 1);
            } else {
                nextBtn.disabled = false;
            }
            const isFirstMainStep = (currentMainStep === 0);
            const isFirstSubStep = (currentSubStep === 0);
            if (isFirstMainStep && isFirstSubStep && currentSlideIdx === 0) {
                prevBtn.disabled = true;
            } else {
                prevBtn.disabled = false;
            }
        } else {
            nextBtn.disabled = (currentSlideIdx === totalSlides - 1);
            prevBtn.disabled = (currentSlideIdx === 0);
        }
    }

    function nextAction() {
        const slide = slideData[currentSlideIdx];
        
        if (slide.type === 'stepped') {
            const substepCount = getCurrentSubstepCount();
            
            if (currentSubStep < substepCount) {
                currentSubStep++;
                renderCurrentSlide();
            } 
            else if (currentMainStep < slide.steps.length - 1) {
                currentMainStep++;
                currentSubStep = 0;
                renderCurrentSlide();
            }
            else if (currentMainStep === slide.steps.length - 1 && currentSubStep === substepCount) {
                if (currentSlideIdx < totalSlides - 1) {
                    currentSlideIdx++;
                    currentMainStep = 0;
                    currentSubStep = 0;
                    renderCurrentSlide();
                }
            }
        } else {
            if (currentSlideIdx < totalSlides - 1) {
                currentSlideIdx++;
                currentMainStep = 0;
                currentSubStep = 0;
                renderCurrentSlide();
            }
        }
    }

    function prevAction() {
        const slide = slideData[currentSlideIdx];
        
        if (slide.type === 'stepped') {
            if (currentSubStep > 0) {
                currentSubStep--;
                renderCurrentSlide();
            }
            else if (currentMainStep > 0) {
                currentMainStep--;
                currentSubStep = slide.steps[currentMainStep].substeps.length;
                renderCurrentSlide();
            }
            else if (currentSlideIdx > 0) {
                currentSlideIdx--;
                const prevSlide = slideData[currentSlideIdx];
                if (prevSlide.type === 'stepped') {
                    currentMainStep = prevSlide.steps.length;
                    currentSubStep = 0;
                } else {
                    currentMainStep = 0;
                    currentSubStep = 0;
                }
                renderCurrentSlide();
            }
        } else {
            if (currentSlideIdx > 0) {
                currentSlideIdx--;
                renderCurrentSlide();
            }
        }
    }

    prevBtn.onclick = prevAction;
    nextBtn.onclick = nextAction;
    
    document.addEventListener('keydown', (e) => {
        if (e.key === 'ArrowRight') { e.preventDefault(); nextAction(); }
        if (e.key === 'ArrowLeft') { e.preventDefault(); prevAction(); }
    });
    
    renderCurrentSlide();
</script>
</body>
</html>
