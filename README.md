<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu 'Filter Low-Pass'?", "id": "Meloloskan Frekuensi Rendah, Memblokir Frekuensi Tinggi." },
  { "en": "Apa Fungsi 'Filter High-Pass'?", "id": "Meloloskan Frekuensi Tinggi, Memblokir Frekuensi Rendah." },
  { "en": "Bagaimana Cara Kerja 'Filter Band-Pass'?", "id": "Meloloskan Rentang Frekuensi Tertentu Saja." },
  { "en": "Apa Itu 'Filter Band-Stop'?", "id": "Memblokir Rentang Frekuensi Tertentu Saja." },
  { "en": "Definisi 'Cutoff Frequency'?", "id": "Batas Antara Passband Dan Stopband Filter." },
  { "en": "Apa Yang Dimaksud 'Passband'?", "id": "Rentang Frekuensi Yang Dilewatkan Oleh Filter." },
  { "en": "Apa Yang Dimaksud 'Stopband'?", "id": "Rentang Frekuensi Yang Diblokir Oleh Filter." },
  { "en": "Jelaskan 'Roll-Off' Pada Filter.", "id": "Tingkat Atenuasi Filter Di Luar Passband." },
  { "en": "Apa Itu 'Ripple' Dalam Filter?", "id": "Fluktuasi Respon Amplitudo Pada Passband." },
  { "en": "Apa Perbedaan Filter Analog Dan Digital?", "id": "Analog Memproses Sinyal Kontinu, Digital Diskrit." },
  { "en": "Apa Itu 'Filter Fir'?", "id": "Finite Impulse Response, Selalu Stabil." },
  { "en": "Apa Itu 'Filter Iir'?", "id": "Infinite Impulse Response, Menggunakan Umpan Balik." },
  { "en": "Keunggulan Filter Fir?", "id": "Fase Linier Dan Dijamin Selalu Stabil." },
  { "en": "Keunggulan Filter Iir?", "id": "Lebih Efisien Secara Komputasi Daripada Fir." },
  { "en": "Apa Karakteristik 'Filter Butterworth'?", "id": "Respon Maksimal Datar Pada Passband." },
  { "en": "Apa Karakteristik 'Filter Chebyshev'?", "id": "Roll-Off Lebih Tajam Dengan Ripple Passband." },
  { "en": "Apa Ciri Khas 'Filter Bessel'?", "id": "Fase Linier Terbaik, Menjaga Bentuk Sinyal." },
  { "en": "Bagaimana 'Filter Elliptic' Bekerja?", "id": "Roll-Off Sangat Tajam Dengan Ripple Keduanya." },
  { "en": "Apa Itu 'Filter Kalman'?", "id": "Estimasi Keadaan Sistem Dari Pengukuran Bising." },
  { "en": "Fungsi 'Filter Adaptif'?", "id": "Koefisien Berubah Menyesuaikan Sinyal Masukan." },
  { "en": "Apa Itu 'Filter Matched'?", "id": "Memaksimalkan Rasio Sinyal Terhadap Derau." },
  { "en": "Di Mana Filter Low-Pass Digunakan?", "id": "Subwoofer Audio, Penghilang Derau Frekuensi Tinggi." },
  { "en": "Aplikasi Filter High-Pass?", "id": "Memisahkan Tweeter, Menghilangkan Dengung Dc." },
  { "en": "Contoh Penggunaan Filter Band-Pass?", "id": "Penerima Radio, Equalizer Audio, Pemrosesan Sinyal." },
  { "en": "Apa Itu 'Filter Notch'?", "id": "Jenis Filter Band-Stop Dengan Bandwidth Sempit." },
  { "en": "Fungsi 'Filter Notch'?", "id": "Menghilangkan Interferensi Frekuensi Tunggal Spesifik." },
  { "en": "Apa Itu 'Filter All-Pass'?", "id": "Mengubah Fase Sinyal Tanpa Mengubah Amplitudo." },
  { "en": "Fungsi 'Filter All-Pass'?", "id": "Equalisasi Fase, Membuat Efek Audio Reverb." },
  { "en": "Apa Itu 'Filter Comb'?", "id": "Menambahkan Versi Tertunda Sinyal Ke Dirinya." },
  { "en": "Aplikasi 'Filter Comb'?", "id": "Efek Audio Flanger, Chorus, Dan Phaser." },
  { "en": "Bagaimana Filter Digital Diimplementasikan?", "id": "Menggunakan Algoritma Pada Prosesor Sinyal Digital." },
  { "en": "Apa Itu 'Orde Filter'?", "id": "Menentukan Kecuraman Roll-Off Dan Kompleksitas Filter." },
  { "en": "Apa Efek Menaikkan Orde Filter?", "id": "Roll-Off Menjadi Lebih Tajam Dan Curam." },
  { "en": "Apa Itu 'Filter Gaussian'?", "id": "Filter Low-Pass Menggunakan Fungsi Gaussian." },
  { "en": "Fungsi 'Filter Gaussian' Dalam Gambar?", "id": "Mengurangi Derau Dan Memberikan Efek Blur." },
  { "en": "Apa Itu 'Filter Median'?", "id": "Filter Non-Linier Untuk Menghilangkan Derau." },
  { "en": "Bagaimana 'Filter Median' Bekerja?", "id": "Mengganti Nilai Piksel Dengan Nilai Median." },
  { "en": "Keunggulan 'Filter Median'?", "id": "Efektif Menghilangkan Derau 'Salt-And-Pepper'." },
  { "en": "Apa Itu 'Filter Sobel'?", "id": "Filter Deteksi Tepi Dalam Pemrosesan Gambar." },
  { "en": "Bagaimana 'Filter Sobel' Mendeteksi Tepi?", "id": "Menghitung Gradien Intensitas Gambar Secara Aproksimasi." },
  { "en": "Apa Itu 'Filter Laplacian'?", "id": "Filter Deteksi Tepi Yang Sensitif Terhadap Derau." },
  { "en": "Apa Itu 'Sampling' Dalam Sinyal?", "id": "Konversi Sinyal Analog Menjadi Sinyal Digital." },
  { "en": "Apa Itu 'Aliasing'?", "id": "Distorsi Sinyal Akibat Sampling Terlalu Rendah." },
  { "en": "Bagaimana Mencegah 'Aliasing'?", "id": "Menggunakan Filter Anti-Aliasing Low-Pass Sebelum Sampling." },
  { "en": "Apa Fungsi 'Filter Anti-Aliasing'?", "id": "Membatasi Bandwidth Sinyal Sebelum Proses Sampling." },
  { "en": "Apa Itu 'Jendela' (Windowing) Dalam Dsp?", "id": "Fungsi Matematika Untuk Mengurangi Kebocoran Spektral." },
  { "en": "Contoh Fungsi Jendela?", "id": "Hamming, Hanning, Blackman, Dan Kaiser Windows." },
  { "en": "Apa Itu 'Filter Pasif'?", "id": "Filter Yang Dibuat Hanya Dari Komponen Pasif." },
  { "en": "Komponen Dalam Filter Pasif?", "id": "Resistor, Kapasitor, Dan Induktor (Rlc)." },
  { "en": "Apa Itu 'Filter Aktif'?", "id": "Filter Yang Menggunakan Komponen Aktif Seperti Op-Amp." },
  { "en": "Keuntungan Filter Aktif?", "id": "Dapat Memberikan Penguatan, Tanpa Induktor Besar." },
  { "en": "Kerugian Filter Pasif?", "id": "Atenuasi Sinyal, Membutuhkan Induktor Besar." },
  { "en": "Apa Itu 'Transformasi Fourier'?", "id": "Mengubah Sinyal Dari Domain Waktu Ke Frekuensi." },
  { "en": "Peran Transformasi Fourier Dalam Filter?", "id": "Menganalisis Dan Merancang Respon Frekuensi Filter." },
  { "en": "Apa Itu 'Konvolusi'?", "id": "Operasi Matematika Untuk Menerapkan Filter Digital." },
  { "en": "Bagaimana Konvolusi Terkait Dengan Filter?", "id": "Output Filter Adalah Konvolusi Input Dan Respon." },
  { "en": "Apa Itu 'Respon Impuls'?", "id": "Output Filter Ketika Diberi Impuls Sebagai Input." },
  { "en": "Pentingnya Respon Impuls?", "id": "Secara Penuh Menggambarkan Karakteristik Sebuah Filter." },
  { "en": "Apa Itu 'Filter Adaptif Lms'?", "id": "Algoritma Least Mean Squares Untuk Filter Adaptif." },
  { "en": "Aplikasi Filter Adaptif?", "id": "Peredam Gema, Equalisasi Kanal, Noise Cancellation." },
  { "en": "Apa Itu 'Filter Bank'?", "id": "Sejumlah Filter Untuk Memisahkan Sinyal." },
  { "en": "Fungsi 'Filter Bank'?", "id": "Membagi Sinyal Menjadi Sub-Band Frekuensi Berbeda." },
  { "en": "Apa Itu 'Quadrature Mirror Filter' (Qmf)?", "id": "Filter Bank Untuk Rekonstruksi Sinyal Sempurna." },
  { "en": "Di Mana Qmf Digunakan?", "id": "Kompresi Audio Dan Gambar, Sub-Band Coding." },
  { "en": "Apa Itu 'Filter Digital Multirate'?", "id": "Filter Yang Mengubah Laju Sampling Sinyal." },
  { "en": "Apa Itu 'Decimation'?", "id": "Proses Mengurangi Laju Sampling Sinyal Digital." },
  { "en": "Apa Itu 'Interpolation'?", "id": "Proses Meningkatkan Laju Sampling Sinyal Digital." },
  { "en": "Apa Peran Filter Dalam Decimation?", "id": "Filter Low-Pass Diperlukan Untuk Mencegah Aliasing." },
  { "en": "Apa Peran Filter Dalam Interpolation?", "id": "Filter Low-Pass Untuk Menghilangkan Gambar Spektral." },
  { "en": "Apa Itu 'Filter Bloom' Dalam Grafis?", "id": "Filter Untuk Menciptakan Efek Cahaya Berpendar." },
  { "en": "Apa Itu 'Filter Anisotropic'?", "id": "Meningkatkan Kualitas Tekstur Pada Sudut Pandang Tajam." },
  { "en": "Apa Fungsi 'Polarizing Filter' Pada Kamera?", "id": "Mengurangi Silau Dan Meningkatkan Saturasi Warna." },
  { "en": "Apa Itu 'Filter Uv' Pada Lensa?", "id": "Melindungi Lensa Dan Mengurangi Kabut Ultraviolet." },
  { "en": "Apa Itu 'Filter Neutral Density' (Nd)?", "id": "Mengurangi Jumlah Cahaya Yang Masuk Lensa." },
  { "en": "Kapan Filter Nd Digunakan?", "id": "Memungkinkan Apertur Lebar Pada Cahaya Terang." },
  { "en": "Apa Itu 'Equalizer' (Eq) Dalam Audio?", "id": "Sistem Filter Untuk Menyesuaikan Amplitudo Frekuensi." },
  { "en": "Beda Eq Parametrik Dan Grafis?", "id": "Parametrik Lebih Fleksibel, Grafis Lebih Visual." },
  { "en": "Apa Itu 'Crossover' Pada Speaker?", "id": "Jaringan Filter Yang Membagi Sinyal Audio." },
  { "en": "Fungsi 'Crossover'?", "id": "Mengirim Frekuensi Tepat Ke Driver Speaker Tepat." },
  { "en": "Apa Itu 'Spam Filter'?", "id": "Memblokir Email Yang Tidak Diinginkan (Spam)." },
  { "en": "Bagaimana 'Spam Filter' Bekerja?", "id": "Menganalisis Konten, Pengirim, Dan Metadata Email." },
  { "en": "Apa Itu 'Parental Control Filter'?", "id": "Membatasi Akses Konten Internet Yang Tidak Pantas." },
  { "en": "Apa Itu 'Filter Air'?", "id": "Menghilangkan Kotoran Dan Kontaminan Dari Air." },
  { "en": "Jenis Media Filter Air?", "id": "Karbon Aktif, Reverse Osmosis, Sedimen, Uv." },
  { "en": "Apa Itu 'Filter Hepa'?", "id": "High-Efficiency Particulate Air Filter Untuk Udara." },
  { "en": "Fungsi 'Filter Hepa'?", "id": "Menangkap Partikel Sangat Kecil Seperti Debu." },
  { "en": "Apa Itu 'Filter Oli' Pada Mesin?", "id": "Membersihkan Kontaminan Dari Oli Mesin Kendaraan." },
  { "en": "Mengapa Filter Oli Penting?", "id": "Melindungi Mesin Dari Keausan Dan Kerusakan." },
  { "en": "Apa Itu 'Filter Kopi'?", "id": "Memisahkan Ampas Dari Cairan Kopi Saat Penyeduhan." },
  { "en": "Bahan Umum Filter Kopi?", "id": "Kertas, Logam, Kain, Atau Bahan Sintetis." },
  { "en": "Apa Itu 'Filtering Bubble'?", "id": "Isolasi Intelektual Akibat Pencarian Personalisasi." },
  { "en": "Bagaimana 'Filtering Bubble' Terbentuk?", "id": "Algoritma Memilihkan Konten Berdasarkan Perilaku Pengguna." },
  { "en": "Apa Itu 'Phishing Filter'?", "id": "Melindungi Pengguna Dari Situs Web Penipuan." },
  { "en": "Apa Itu 'State-Space Representation'?", "id": "Model Matematika Untuk Menggambarkan Sistem Dinamis." },
  { "en": "Hubungannya Dengan Filter Kalman?", "id": "Filter Kalman Menggunakan Model State-Space." },
  { "en": "Apa Itu 'Filter Savitzky-Golay'?", "id": "Filter Untuk Menghaluskan Data Tanpa Distorsi." },
  { "en": "Kegunaan 'Filter Savitzky-Golay'?", "id": "Spektroskopi Dan Analisis Data Kimia Lainnya." },
  { "en": "Apa Itu 'Filter Wiener'?", "id": "Filter Optimal Untuk Reduksi Derau." },
  { "en": "Apa Itu 'Filter Rekonstruksi'?", "id": "Filter Low-pass Untuk Memulihkan Sinyal." },
  { "en": "Apa Itu 'Differentiator Filter'?", "id": "Memperkirakan Turunan Dari Sinyal Digital." },
  { "en": "Apa Itu 'Integrator Filter'?", "id": "Memperkirakan Integral Dari Sinyal Digital." },
  { "en": "Apa Itu 'Hilbert Transform Filter'?", "id": "Menggeser Fase Sinyal Sebesar 90 Derajat." },
  { "en": "Kegunaan Hilbert Transform?", "id": "Membentuk Sinyal Analitik, Modulasi Ssb." },
  { "en": "Apa Itu 'Frequency Masking'?", "id": "Menentukan Batas-Batas Passband Dan Stopband." },
  { "en": "Apa Itu 'Gibbs Phenomenon'?", "id": "Overshoot Dekat Diskontinuitas Dalam Respon Filter." },
  { "en": "Bagaimana Mengurangi Gibbs Phenomenon?", "id": "Menggunakan Fungsi Jendela (Windowing Function)." },
  { "en": "Apa Itu 'Zero-Phase Filtering'?", "id": "Memfilter Sinyal Tanpa Adanya Pergeseran Fasa." },
  { "en": "Bagaimana Melakukan Zero-Phase Filtering?", "id": "Memproses Data Maju Dan Kemudian Mundur." },
  { "en": "Apa Itu 'Filter Cascade'?", "id": "Menghubungkan Beberapa Filter Secara Berurutan." },
  { "en": "Tujuan Filter Cascade?", "id": "Mencapai Respon Frekuensi Yang Lebih Kompleks." },
  { "en": "Apa Itu 'Group Delay'?", "id": "Ukuran Rata-Rata Penundaan Filter." },
  { "en": "Apa Itu 'Phase Delay'?", "id": "Ukuran Penundaan Setiap Komponen Frekuensi." },
  { "en": "Kapan Group Delay Penting?", "id": "Dalam Aplikasi Audio Dan Komunikasi Data." },
  { "en": "Apa Itu 'Linear Phase'?", "id": "Filter Dengan Group Delay Yang Konstan." },
  { "en": "Mengapa Linear Phase Diinginkan?", "id": "Menjaga Bentuk Gelombang Sinyal Asli." },
  { "en": "Filter Mana Yang Punya Linear Phase?", "id": "Semua Filter Fir Memiliki Fase Linier." },
  { "en": "Apa Itu 'Minimum Phase'?", "id": "Filter Dengan Penundaan Energi Paling Sedikit." },
  { "en": "Karakteristik Filter Minimum Phase?", "id": "Semua Zero Berada Di Dalam Unit Circle." },
  { "en": "Apa Itu 'Pole-Zero Plot'?", "id": "Visualisasi Respon Frekuensi Filter Digital." },
  { "en": "Apa Arti 'Pole' Dalam Plot?", "id": "Menunjukkan Puncak Dalam Respon Frekuensi Filter." },
  { "en": "Apa Arti 'Zero' Dalam Plot?", "id": "Menunjukkan Lembah Atau Nol Dalam Respon." },
  { "en": "Apa Itu 'Stability' Dalam Filter?", "id": "Filter Tidak Menghasilkan Output Tak Terhingga." },
  { "en": "Bagaimana Menentukan Stabilitas Filter Iir?", "id": "Semua Pole Harus Di Dalam Unit Circle." },
  { "en": "Apa Itu 'Quantization Error'?", "id": "Kesalahan Akibat Representasi Angka Terbatas." },
  { "en": "Dampak Quantization Error Pada Filter?", "id": "Dapat Menyebabkan Derau Dan Ketidakstabilan." },
  { "en": "Apa Itu 'Limit Cycles'?", "id": "Osilasi Tak Diinginkan Dalam Output Filter." },
  { "en": "Penyebab Limit Cycles?", "id": "Efek Non-Linier Dari Kuantisasi Dalam Iir." },
  { "en": "Apa Itu 'Filter Gabor'?", "id": "Filter Linier Untuk Analisis Frekuensi Lokal." },
  { "en": "Aplikasi Filter Gabor?", "id": "Deteksi Tepi Dan Analisis Tekstur Gambar." },
  { "en": "Apa Itu 'Filter Bilateral'?", "id": "Filter Penghalus Yang Tetap Menjaga Tepi." },
  { "en": "Cara Kerja Filter Bilateral?", "id": "Mempertimbangkan Jarak Spasial Dan Intensitas Piksel." },
  { "en": "Apa Itu 'Anisotropic Diffusion'?", "id": "Teknik Penghalusan Gambar Yang Menjaga Tepi." },
  { "en": "Apa Itu 'Color Filter Array' (Cfa)?", "id": "Pola Filter Warna Di Atas Sensor Gambar." },
  { "en": "Contoh Pola Cfa?", "id": "Pola Bayer (Rggb) Adalah Yang Paling Umum." },
  { "en": "Apa Itu 'Demosaicing'?", "id": "Proses Merekonsiliasi Gambar Warna Penuh." },
  { "en": "Apa Itu 'Filter Inframerah' (Ir)?", "id": "Memblokir Cahaya Inframerah Yang Tidak Terlihat." },
  { "en": "Mengapa Sensor Kamera Butuh Ir Filter?", "id": "Sensor Sensitif Terhadap Cahaya Inframerah." },
  { "en": "Apa Itu 'Hot Mirror'?", "id": "Jenis Filter Yang Memantulkan Radiasi Inframerah." },
  { "en": "Apa Itu 'Cold Mirror'?", "id": "Memantulkan Cahaya Tampak, Meloloskan Inframerah." },
  { "en": "Apa Itu 'Dichroic Filter'?", "id": "Filter Yang Meloloskan Warna Tertentu Saja." },
  { "en": "Aplikasi Dichroic Filter?", "id": "Proyektor Lcd, Instrumen Ilmiah, Pencahayaan Panggung." },
  { "en": "Apa Itu 'Lyot Filter'?", "id": "Filter Optik Dengan Bandwidth Sangat Sempit." },
  { "en": "Penggunaan Lyot Filter?", "id": "Astronomi, Terutama Untuk Pengamatan Matahari." },
  { "en": "Apa Itu 'Atomic Line Filter'?", "id": "Filter Optik Dengan Stabilitas Frekuensi Tinggi." },
  { "en": "Apa Itu 'Filter Spasial'?", "id": "Memanipulasi Komponen Frekuensi Spasial Suatu Gambar." },
  { "en": "Contoh Filter Spasial?", "id": "Filter Low-pass (Blur), High-pass (Sharpen)." },
  { "en": "Apa Itu 'Homomorphic Filtering'?", "id": "Filter Non-Linier Untuk Koreksi Iluminasi." },
  { "en": "Aplikasi Homomorphic Filtering?", "id": "Memperbaiki Gambar Dengan Pencahayaan Tidak Merata." },
  { "en": "Apa Itu 'Wavelet Transform'?", "id": "Representasi Sinyal Dalam Skala Waktu-Frekuensi." },
  { "en": "Hubungan Wavelet Dengan Filter Bank?", "id": "Transformasi Wavelet Diimplementasikan Menggunakan Filter Bank." },
  { "en": "Apa Itu 'Filter Sharpening'?", "id": "Meningkatkan Detail Dan Kejelasan Tepi Gambar." },
  { "en": "Bagaimana Filter Sharpening Bekerja?", "id": "Menekankan Perbedaan Antara Piksel Yang Berdekatan." },
  { "en": "Apa Itu 'Unsharp Masking'?", "id": "Teknik Klasik Untuk Melakukan Penajaman Gambar." },
  { "en": "Langkah-Langkah Unsharp Masking?", "id": "Blur Gambar, Kurangi Dari Asli, Tambahkan." },
  { "en": "Apa Itu 'Switched-Capacitor Filter'?", "id": "Filter Elektronik Yang Menggunakan Kapasitor Dan Switch." },
  { "en": "Keuntungan Switched-Capacitor Filter?", "id": "Implementasi Sirkuit Terpadu Yang Sangat Akurat." },
  { "en": "Apa Itu 'Saw Filter'?", "id": "Surface Acoustic Wave Filter Untuk Frekuensi Radio." },
  { "en": "Aplikasi Saw Filter?", "id": "Ponsel, Televisi, Dan Sistem Komunikasi Nirkabel." },
  { "en": "Apa Itu 'Bulk Acoustic Wave' (Baw) Filter?", "id": "Filter Frekuensi Tinggi Dengan Kinerja Unggul." },
  { "en": "Keunggulan Baw Dibanding Saw?", "id": "Ukuran Lebih Kecil Dan Kinerja Lebih Baik." },
  { "en": "Apa Itu 'Yule-Walker Equations'?", "id": "Metode Untuk Mendesain Filter Iir Tertentu." },
  { "en": "Apa Itu 'Parks-Mcclellan Algorithm'?", "id": "Algoritma Untuk Mendesain Filter Fir Optimal." },
  { "en": "Kriteria Optimalitas Parks-Mcclellan?", "id": "Meminimalkan Kesalahan Maksimum Di Seluruh Band." },
  { "en": "Apa Itu 'Moving Average Filter'?", "id": "Filter Fir Sederhana Untuk Menghaluskan Data." },
  { "en": "Cara Kerja Moving Average Filter?", "id": "Menghitung Rata-Rata Dari Beberapa Sampel Terakhir." },
  { "en": "Apa Itu 'Exponential Moving Average' (Ema)?", "id": "Jenis Filter Rata-Rata Bergerak Tertimbang." },
  { "en": "Apa Itu 'Cic Filter'?", "id": "Cascaded Integrator-Comb Filter, Sangat Efisien." },
  { "en": "Kegunaan Cic Filter?", "id": "Aplikasi Multirate Seperti Decimation Dan Interpolation." },
  { "en": "Apa Itu 'Content Filter'?", "id": "Memblokir Akses Ke Konten Berdasarkan Aturan." },
  { "en": "Di Mana Content Filter Digunakan?", "id": "Sekolah, Perpustakaan, Dan Jaringan Perusahaan." },
  { "en": "Apa Itu 'Collaborative Filtering'?", "id": "Teknik Untuk Membuat Rekomendasi Otomatis." },
  { "en": "Bagaimana Collaborative Filtering Bekerja?", "id": "Menemukan Pola Dari Perilaku Banyak Pengguna." },
  { "en": "Contoh Collaborative Filtering?", "id": "Rekomendasi Film Netflix, Rekomendasi Produk Amazon." },
  { "en": "Apa Itu 'Item-Based Filtering'?", "id": "Jenis Collaborative Filtering Berdasarkan Item Mirip." },
  { "en": "Apa Itu 'User-Based Filtering'?", "id": "Menemukan Pengguna Dengan Selera Serupa." },
  { "en": "Apa Itu 'Cold Start Problem'?", "id": "Kesulitan Memberi Rekomendasi Untuk Item Baru." },
  { "en": "Apa Itu 'Bayesian Filter'?", "id": "Menggunakan Teorema Bayes Untuk Memisahkan Data." },
  { "en": "Contoh Bayesian Filter?", "id": "Filter Spam Yang Belajar Dari Email." },
  { "en": "Apa Itu 'Kalman Gain'?", "id": "Faktor Pembobotan Dalam Pembaruan Filter Kalman." },
  { "en": "Apa Itu 'Particle Filter'?", "id": "Metode Monte Carlo Untuk Estimasi Bayesian." },
  { "en": "Kapan Particle Filter Digunakan?", "id": "Ketika Sistem Bersifat Non-Linier Dan Non-Gaussian." },
  { "en": "Aplikasi Particle Filter?", "id": "Robotika, Pelacakan Objek Visual, Navigasi." },
  { "en": "Apa Itu 'Sallen-Key Topology'?", "id": "Struktur Populer Untuk Filter Aktif Orde Dua." },
  { "en": "Apa Itu 'Multiple Feedback Topology'?", "id": "Struktur Lain Untuk Filter Aktif Orde Dua." },
  { "en": "Apa Itu 'State Variable Filter'?", "id": "Filter Aktif Yang Menghasilkan Tiga Output." },
  { "en": "Output State Variable Filter?", "id": "Low-pass, High-pass, Dan Band-pass Secara Bersamaan." },
  { "en": "Apa Itu 'Biquad Filter'?", "id": "Jenis Filter Resonansi Yang Umum Digunakan." },
  { "en": "Apa Itu 'Quality Factor' (Q)?", "id": "Ukuran Selektivitas Atau Ketajaman Resonansi." },
  { "en": "Apa Dampak Q Yang Tinggi?", "id": "Bandwidth Yang Sangat Sempit Di Sekitar Center." },
  { "en": "Apa Dampak Q Yang Rendah?", "id": "Bandwidth Yang Lebih Lebar Dan Respon Datar." },
  { "en": "Apa Itu 'Filter Rc' Sederhana?", "id": "Filter Pasif Menggunakan Resistor Dan Kapasitor." },
  { "en": "Apa Fungsi 'Kapasitor Bypass'?", "id": "Mem-filter Derau Ac Dari Sinyal Dc." },
  { "en": "Apa Itu 'Kapasitor Decoupling'?", "id": "Mengisolasi Satu Bagian Sirkuit Dari Lainnya." },
  { "en": "Apa Itu 'Filter Rlc'?", "id": "Filter Menggunakan Resistor, Induktor, Dan Kapasitor." },
  { "en": "Apa Itu 'Frekuensi Resonansi'?", "id": "Frekuensi Osilasi Alami Dalam Rangkaian Rlc." },
  { "en": "Apa Itu 'Damping Factor'?", "id": "Ukuran Redaman Osilasi Dalam Sistem." },
  { "en": "Apa Itu 'Filter Orde Pertama'?", "id": "Filter Dengan Roll-Off Sebesar 20 Db/Dekade." },
  { "en": "Apa Itu 'Filter Orde Kedua'?", "id": "Filter Dengan Roll-Off Sebesar 40 Db/Dekade." },
  { "en": "Bagaimana Orde Mempengaruhi Fasa?", "id": "Orde Lebih Tinggi Menghasilkan Pergeseran Fasa Besar." },
  { "en": "Apa Itu 'Rangkaian Tank'?", "id": "Rangkaian Resonansi Lc Untuk Menyimpan Energi." },
  { "en": "Apa Itu 'Emi Filter'?", "id": "Menekan Interferensi Elektromagnetik Pada Jalur Listrik." },
  { "en": "Fungsi 'Ferrite Bead'?", "id": "Filter Pasif Low-Pass Untuk Derau Frekuensi Tinggi." },
  { "en": "Apa Itu 'Common Mode Choke'?", "id": "Menekan Derau Common Mode Pada Dua Saluran." },
  { "en": "Apa Itu 'Filter Pi' (Π)?", "id": "Filter Daya Menggunakan Satu Induktor Dua Kapasitor." },
  { "en": "Apa Itu 'Filter T'?", "id": "Filter Daya Menggunakan Dua Induktor Satu Kapasitor." },
  { "en": "Apa Itu 'Power Supply Filter'?", "id": "Menghaluskan Output Dc Dari Penyearah (Rectifier)." },
  { "en": "Apa Itu 'Ripple Voltage'?", "id": "Variasi Ac Kecil Pada Sinyal Dc." },
  { "en": "Apa Itu 'Bleeder Resistor'?", "id": "Membuang Muatan Kapasitor Filter Saat Mati." },
  { "en": "Apa Itu 'Filter Causal'?", "id": "Output Hanya Bergantung Pada Input Masa Lalu." },
  { "en": "Apa Itu 'Filter Non-Causal'?", "id": "Output Bergantung Pada Input Masa Depan." },
  { "en": "Apakah Filter Real-Time Causal?", "id": "Ya, Sistem Fisik Harus Bersifat Causal." },
  { "en": "Di Mana Filter Non-Causal Digunakan?", "id": "Pemrosesan Gambar Dan Sinyal Offline." },
  { "en": "Apa Itu 'Linear System'?", "id": "Sistem Yang Memenuhi Prinsip Superposisi." },
  { "en": "Apa Itu 'Time-Invariant System'?", "id": "Respon Tidak Berubah Seiring Waktu." },
  { "en": "Apa Itu 'Lti System'?", "id": "Sistem Linier Dan Time-Invariant (Lti)." },
  { "en": "Apa Itu 'Overflow' Pada Filter Digital?", "id": "Terjadi Saat Hasil Perhitungan Melebihi Batas." },
  { "en": "Apa Itu 'Scaling' Dalam Filter?", "id": "Menyesuaikan Level Sinyal Untuk Mencegah Overflow." },
  { "en": "Apa Itu 'Filter Lattice'?", "id": "Struktur Implementasi Filter Digital Yang Kokoh." },
  { "en": "Apa Itu 'Frequency Sampling Method'?", "id": "Metode Desain Filter Fir Berdasarkan Dft." },
  { "en": "Apa Itu 'Filter Bank Polifase'?", "id": "Implementasi Filter Bank Yang Sangat Efisien." },
  { "en": "Apa Itu 'Extended Kalman Filter' (Ekf)?", "id": "Varian Filter Kalman Untuk Sistem Non-Linier." },
  { "en": "Apa Itu 'Unscented Kalman Filter' (Ukf)?", "id": "Alternatif Ekf Dengan Akurasi Lebih Baik." },
  { "en": "Apa Itu 'Kalman Smoother'?", "id": "Memperkirakan Keadaan Menggunakan Seluruh Data Pengukuran." },
  { "en": "Apa Itu 'Filter Warna' Pada Fotografi?", "id": "Mengubah Keseimbangan Warna Cahaya Yang Masuk." },
  { "en": "Fungsi Filter 'Warming' (81a)?", "id": "Menambahkan Nada Hangat Kekuningan Pada Foto." },
  { "en": "Fungsi Filter 'Cooling' (80a)?", "id": "Menambahkan Nada Dingin Kebiruan Pada Foto." },
  { "en": "Apa Itu 'Filter Graduated Nd'?", "id": "Filter Nd Dengan Transisi Dari Gelap Terang." },
  { "en": "Kegunaan Filter Graduated Nd?", "id": "Menyeimbangkan Eksposur Langit Dan Daratan." },
  { "en": "Apa Itu 'Filter Close-Up'?", "id": "Lensa Tambahan Untuk Fotografi Makro." },
  { "en": "Apa Itu 'Soft Focus Filter'?", "id": "Menciptakan Efek Halus Dan Seperti Mimpi." },
  { "en": "Apa Itu 'Filter Kristal'?", "id": "Filter Band-Pass Sangat Sempit Menggunakan Kristal." },
  { "en": "Aplikasi Filter Kristal?", "id": "Penerima Radio Dan Osilator Frekuensi Stabil." },
  { "en": "Apa Itu 'Filter Keramik'?", "id": "Resonator Keramik Berbiaya Rendah Untuk Filter." },
  { "en": "Apa Itu 'Duplexer'?", "id": "Filter Yang Memungkinkan Transmit Dan Receive Bersamaan." },
  { "en": "Di Mana Duplexer Digunakan?", "id": "Repeater Radio, Base Station, Dan Ponsel." },
  { "en": "Apa Itu 'Diplexer'?", "id": "Menggabungkan Atau Memisahkan Sinyal Frekuensi Berbeda." },
  { "en": "Apa Itu 'Triplexer'?", "id": "Filter Yang Bekerja Dengan Tiga Band Frekuensi." },
  { "en": "Apa Itu 'Loop Filter' Dalam Pll?", "id": "Filter Low-Pass Kunci Dalam Phase-Locked Loop." },
  { "en": "Fungsi Loop Filter?", "id": "Menstabilkan Loop Dan Menentukan Karakteristik Dinamis." },
  { "en": "Apa Itu 'Charge Pump' Dalam Pll?", "id": "Mengubah Sinyal Pulsa Menjadi Arus Analog." },
  { "en": "Apa Itu 'Lead-Lag Compensator'?", "id": "Filter Dalam Sistem Kontrol Untuk Stabilitas." },
  { "en": "Apa Itu 'Notch Filter Aktif'?", "id": "Implementasi Filter Notch Menggunakan Op-Amp." },
  { "en": "Contoh Desain Notch Filter Aktif?", "id": "Desain Twin-T Dan Fliege Adalah Contohnya." },
  { "en": "Apa Itu 'Filter Efek Wah-Wah'?", "id": "Filter Band-Pass Yang Frekuensinya Dapat Diubah." },
  { "en": "Bagaimana Efek Wah-Wah Bekerja?", "id": "Pedal Kaki Mengontrol Frekuensi Puncak Filter." },
  { "en": "Apa Itu 'Efek Phaser'?", "id": "Dibuat Oleh Filter All-Pass Yang Menciptakan Notch." },
  { "en": "Apa Itu 'Efek Flanger'?", "id": "Dibuat Dengan Filter Comb Yang Bervariasi." },
  { "en": "Apa Itu 'Filter Vcf'?", "id": "Voltage-Controlled Filter, Filter Yang Dikontrol Tegangan." },
  { "en": "Di Mana Vcf Digunakan?", "id": "Synthesizer Analog Untuk Membentuk Suara (Timbre)." },
  { "en": "Apa Itu 'Filter Resonansi'?", "id": "Filter Dengan Puncak Tajam Pada Frekuensi Cutoff." },
  { "en": "Apa Itu 'Self-Oscillation' Pada Filter?", "id": "Filter Mulai Berosilasi Seperti Osilator." },
  { "en": "Penyebab Self-Oscillation?", "id": "Pengaturan Resonansi Atau Q Factor Sangat Tinggi." },
  { "en": "Apa Itu 'Key Tracking' Pada Synthesizer?", "id": "Frekuensi Cutoff Filter Mengikuti Nada Keyboard." },
  { "en": "Apa Itu 'Fabry-Pérot Interferometer'?", "id": "Resonator Optik Yang Bertindak Sebagai Filter." },
  { "en": "Apa Itu 'Interference Filter'?", "id": "Filter Optik Yang Menggunakan Interferensi Konstruktif." },
  { "en": "Apa Itu 'Birefringent Filter'?", "id": "Filter Optik Menggunakan Material Birefringent." },
  { "en": "Apa Itu 'Acousto-Optic Filter'?", "id": "Filter Optik Yang Dikontrol Gelombang Suara." },
  { "en": "Apa Itu 'Filter Morfologi'?", "id": "Operasi Non-Linier Pada Bentuk Dalam Gambar." },
  { "en": "Apa Itu 'Operasi Erosi'?", "id": "Filter Morfologi Yang Mengikis Batas Objek." },
  { "en": "Apa Itu 'Operasi Dilasi'?", "id": "Filter Morfologi Yang Menebalkan Batas Objek." },
  { "en": "Apa Itu 'Operasi Opening'?", "id": "Erosi Diikuti Dilasi Untuk Menghilangkan Bintik." },
  { "en": "Apa Itu 'Operasi Closing'?", "id": "Dilasi Diikuti Erosi Untuk Menutup Lubang." },
  { "en": "Apa Itu 'Guided Image Filter'?", "id": "Filter Penjaga Tepi Berdasarkan Gambar Panduan." },
  { "en": "Keunggulan Guided Filter?", "id": "Cepat, Efektif, Dan Tidak Ada Artefak Gradien." },
  { "en": "Apa Itu 'Box Blur'?", "id": "Filter Blur Sederhana Menggunakan Rata-Rata Piksel." },
  { "en": "Apa Itu 'Lens Flare Filter'?", "id": "Menambahkan Efek Silau Lensa Pada Gambar." },
  { "en": "Apa Itu 'Vignette Filter'?", "id": "Menggelapkan Sudut-Sudut Gambar Secara Artistik." },
  { "en": "Apa Itu 'Sepia Tone Filter'?", "id": "Memberi Gambar Tampilan Coklat Kemerahan Antik." },
  { "en": "Apa Itu 'Posterize Filter'?", "id": "Mengurangi Jumlah Warna Dalam Sebuah Gambar." },
  { "en": "Apa Itu 'Solarize Filter'?", "id": "Membalik Sebagian Nada Gambar Secara Unik." },
  { "en": "Apa Itu 'Emboss Filter'?", "id": "Memberi Gambar Tampilan Timbul Atau Terukir." },
  { "en": "Apa Itu 'Dithering'?", "id": "Teknik Mengurangi Kuantisasi Warna Dengan Pola." },
  { "en": "Apa Itu 'Pre-Emphasis Filter'?", "id": "Meningkatkan Amplitudo Frekuensi Tinggi Sebelum Modulasi." },
  { "en": "Apa Itu 'De-Emphasis Filter'?", "id": "Mengembalikan Respon Frekuensi Setelah Demodulasi." },
  { "en": "Di Mana Pre-Emphasis Digunakan?", "id": "Modulasi Fm, Perekaman Piringan Hitam (Vinyl)." },
  { "en": "Apa Itu 'Root Raised Cosine' (Rrc) Filter?", "id": "Filter Untuk Komunikasi Digital Bebas Isi." },
  { "en": "Apa Itu 'Intersymbol Interference' (Isi)?", "id": "Distorsi Sinyal Di Mana Simbol Berinterferensi." },
  { "en": "Apa Itu 'Nyquist Isi Criterion'?", "id": "Kondisi Untuk Transmisi Bebas Interferensi Simbol." },
  { "en": "Apa Itu 'Eye Pattern'?", "id": "Visualisasi Kualitas Sinyal Komunikasi Digital." },
  { "en": "Apa Itu 'Channel Filter'?", "id": "Filter Band-Pass Untuk Memilih Saluran Tertentu." },
  { "en": "Apa Itu 'Roofing Filter'?", "id": "Filter Awal Yang Sangat Selektif Dalam Penerima." },
  { "en": "Tujuan Roofing Filter?", "id": "Melindungi Tahap Selanjutnya Dari Sinyal Kuat." },
  { "en": "Apa Itu 'Cognitive Filter'?", "id": "Proses Mental Memilih Informasi Yang Relevan." },
  { "en": "Apa Itu 'Echo Cancellation'?", "id": "Menggunakan Filter Adaptif Untuk Menghilangkan Gema." },
  { "en": "Apa Itu 'System Identification'?", "id": "Membuat Model Sistem Menggunakan Filter Adaptif." },
  { "en": "Apa Itu 'Transfer Function'?", "id": "Representasi Matematis Hubungan Input-Output Filter." },
  { "en": "Apa Itu 'S-Plane'?", "id": "Domain Frekuensi Kompleks Untuk Menganalisis Filter Analog." },
  { "en": "Apa Itu 'Z-Plane'?", "id": "Domain Frekuensi Kompleks Untuk Menganalisis Filter Digital." },
  { "en": "Hubungan S-Plane Dan Z-Plane?", "id": "Transformasi Bilinear Memetakan S-Plane Ke Z-Plane." },
  { "en": "Apa Itu 'Impulse Invariance Method'?", "id": "Metode Desain Iir Dari Filter Analog." },
  { "en": "Apa Itu 'Bilinear Transform Method'?", "id": "Metode Populer Desain Iir Dari Filter Analog." },
  { "en": "Apa Itu 'Frequency Warping'?", "id": "Distorsi Sumbu Frekuensi Akibat Transformasi Bilinear." },
  { "en": "Bagaimana Mengatasi Frequency Warping?", "id": "Dengan Melakukan Pre-Warping Pada Frekuensi Kritis." },
  { "en": "Apa Itu 'Gyrator Circuit'?", "id": "Rangkaian Op-Amp Yang Mensimulasikan Sebuah Induktor." },
  { "en": "Mengapa Menggunakan Gyrator?", "id": "Menghindari Penggunaan Induktor Fisik Yang Besar." },
  { "en": "Apa Itu 'Filter Sensitivitas'?", "id": "Ukuran Seberapa Sensitif Filter Terhadap Perubahan Komponen." },
  { "en": "Apa Itu 'Monte Carlo Analysis'?", "id": "Menganalisis Kinerja Filter Dengan Variasi Komponen." },
  { "en": "Apa Itu 'Shelving Filter'?", "id": "Meningkatkan Atau Memotong Frekuensi Di Atas/Bawah Titik." },
  { "en": "Contoh Shelving Filter?", "id": "Kontrol Bass Dan Treble Pada Stereo." },
  { "en": "Apa Itu 'Peaking Filter'?", "id": "Meningkatkan Atau Memotong Rentang Frekuensi Sempit." },
  { "en": "Nama Lain Peaking Filter?", "id": "Bell Filter, Resonant Filter, Atau Parametric Eq." },
  { "en": "Apa Itu 'Linkwitz-Riley Crossover'?", "id": "Jenis Filter Crossover Audio Sangat Populer." },
  { "en": "Karakteristik Linkwitz-Riley?", "id": "Respon Gabungan Datar Sempurna Tanpa Puncak." },
  { "en": "Apa Itu 'Butterworth Crossover'?", "id": "Filter Crossover Dengan Puncak 3 Db." },
  { "en": "Apa Itu 'Time Alignment' Pada Speaker?", "id": "Memastikan Suara Dari Driver Tiba Bersamaan." },
  { "en": "Apa Itu 'Psychoacoustic Model'?", "id": "Model Persepsi Suara Manusia Untuk Kompresi." },
  { "en": "Bagaimana Psychoacoustics Terkait Filter?", "id": "Bertindak Seperti Filter Bank Pada Pendengaran Manusia." },
  { "en": "Apa Itu 'Bark Scale'?", "id": "Skala Psikoakustik Frekuensi Berdasarkan Critical Bands." },
  { "en": "Apa Itu 'Critical Band'?", "id": "Rentang Frekuensi Dimana Satu Nada Menutupi Lainnya." },
  { "en": "Apa Itu 'Zero-Forcing Equalizer'?", "id": "Filter Untuk Membalik Distorsi Kanal Secara Langsung." },
  { "en": "Kelemahan Zero-Forcing Equalizer?", "id": "Cenderung Meningkatkan Derau Pada Frekuensi Rendah." },
  { "en": "Apa Itu 'Mmse Equalizer'?", "id": "Filter Yang Meminimalkan Mean Square Error." },
  { "en": "Keunggulan Mmse Equalizer?", "id": "Kinerja Lebih Baik Daripada Zero-Forcing." },
  { "en": "Apa Itu 'Decision Feedback Equalizer' (Dfe)?", "id": "Equalizer Non-Linier Menggunakan Keputusan Masa Lalu." },
  { "en": "Apa Itu 'Channel Estimation'?", "id": "Proses Mengkarakterisasi Efek Kanal Komunikasi." },
  { "en": "Apa Itu 'Training Sequence'?", "id": "Sinyal Dikenal Untuk Membantu Channel Estimation." },
  { "en": "Apa Itu 'Pulse Shaping Filter'?", "id": "Filter Untuk Membentuk Pulsa Sinyal Digital." },
  { "en": "Tujuan Pulse Shaping?", "id": "Mengurangi Bandwidth Sinyal Dan Intersymbol Interference." },
  { "en": "Apa Itu 'Sinc Filter'?", "id": "Filter Low-Pass Ideal Secara Matematis." },
  { "en": "Mengapa Sinc Filter Tidak Praktis?", "id": "Karena Respon Impulsnya Tak Terhingga (Non-Causal)." },
  { "en": "Apa Itu 'Truncated Sinc Filter'?", "id": "Aproksimasi Praktis Dari Filter Sinc Ideal." },
  { "en": "Apa Itu 'Deconvolution'?", "id": "Proses Membalik Efek Konvolusi (Seperti Blur)." },
  { "en": "Apa Itu 'Wiener Deconvolution'?", "id": "Metode Deconvolution Optimal Dalam Kehadiran Derau." },
  { "en": "Apa Itu 'Point Spread Function' (Psf)?", "id": "Respon Sistem Pencitraan Terhadap Sumber Titik." },
  { "en": "Bagaimana Psf Terkait Blur?", "id": "Gambar Kabur Adalah Konvolusi Dengan Psf." },
  { "en": "Apa Itu 'Motion Blur'?", "id": "Blur Akibat Gerakan Objek Atau Kamera." },
  { "en": "Apa Itu 'Lens Distortion Correction'?", "id": "Memperbaiki Distorsi Geometris Yang Dibuat Lensa." },
  { "en": "Apa Itu 'Chromatic Aberration'?", "id": "Kegagalan Lensa Memfokuskan Semua Warna Sama." },
  { "en": "Bagaimana Memperbaiki Chromatic Aberration?", "id": "Dengan Filter Digital Yang Menyelaraskan Kanal Warna." },
  { "en": "Apa Itu 'Look-Up Table' (Lut)?", "id": "Tabel Untuk Mengubah Nilai Input Menjadi Output." },
  { "en": "Penggunaan Lut Dalam Video?", "id": "Untuk Color Grading Dan Simulasi Tampilan Film." },
  { "en": "Apa Itu '3d Lut'?", "id": "Lut Yang Bekerja Pada Ruang Warna Tiga Dimensi." },
  { "en": "Apa Itu 'Convolutional Neural Network' (Cnn)?", "id": "Jaringan Saraf Untuk Pemrosesan Data Grid." },
  { "en": "Apa Peran Filter Di Cnn?", "id": "Layer Konvolusi Bertindak Sebagai Filter Deteksi Fitur." },
  { "en": "Apa Itu 'Feature Map'?", "id": "Output Dari Aplikasi Filter Dalam Cnn." },
  { "en": "Apa Itu 'Pooling Layer'?", "id": "Mengurangi Dimensi Spasial Feature Map." },
  { "en": "Apa Itu 'Loess Smoothing'?", "id": "Metode Regresi Lokal Untuk Menghaluskan Data." },
  { "en": "Apa Itu 'Hodrick-Prescott Filter'?", "id": "Filter Data Untuk Memisahkan Tren Dari Siklus." },
  { "en": "Di Mana Hodrick-Prescott Digunakan?", "id": "Dalam Analisis Data Runtun Waktu Makroekonomi." },
  { "en": "Apa Itu 'Baxter-King Filter'?", "id": "Filter Band-Pass Untuk Data Runtun Waktu Ekonomi." },
  { "en": "Apa Itu 'Bloom Filter'?", "id": "Struktur Data Probabilistik Untuk Uji Keanggotaan." },
  { "en": "Keuntungan Bloom Filter?", "id": "Sangat Cepat Dan Efisien Secara Memori." },
  { "en": "Kelemahan Bloom Filter?", "id": "Memungkinkan False Positive, Tapi Tidak False Negative." },
  { "en": "Apa Itu 'Packet Filtering'?", "id": "Mekanisme Kontrol Akses Jaringan Berbasis Aturan." },
  { "en": "Di Mana Packet Filtering Digunakan?", "id": "Dalam Firewall Untuk Keamanan Jaringan Komputer." },
  { "en": "Apa Itu 'Stateful Firewall'?", "id": "Firewall Yang Melacak Keadaan Koneksi Jaringan." },
  { "en": "Apa Itu 'Mac Address Filtering'?", "id": "Membatasi Akses Jaringan Berdasarkan Alamat Mac." },
  { "en": "Apa Itu 'Dialysis'?", "id": "Proses Memisahkan Molekul Dalam Larutan." },
  { "en": "Apa Itu 'Osmosis Terbalik' (Reverse Osmosis)?", "id": "Teknik Pemurnian Air Menggunakan Membran Semipermeabel." },
  { "en": "Apa Itu 'Chromatography'?", "id": "Teknik Laboratorium Untuk Memisahkan Campuran." },
  { "en": "Apa Itu 'Membrane Filter'?", "id": "Filter Fisik Dengan Pori-Pori Sangat Kecil." },
  { "en": "Apa Itu 'Microfiltration'?", "id": "Proses Filtrasi Dengan Pori Berukuran Mikrometer." },
  { "en": "Apa Itu 'Ultrafiltration'?", "id": "Filtrasi Membran Dengan Ukuran Pori Lebih Kecil." },
  { "en": "Apa Itu 'Nanofiltration'?", "id": "Filtrasi Membran Dengan Ukuran Pori Skala Nanometer." },
  { "en": "Apa Itu 'Signal Transduction Pathway'?", "id": "Rantai Sinyal Molekuler Dalam Sel Biologis." },
  { "en": "Bagaimana Ini Mirip Filter?", "id": "Jalur Ini Memproses Sinyal Dan Memfilter Derau." },
  { "en": "Apa Itu 'Gene Filtering'?", "id": "Memilih Gen Yang Relevan Dari Data Microarray." },
  { "en": "Apa Itu 'Half-Band Filter'?", "id": "Filter Fir Khusus Dengan Cutoff Di Fs/4." },
  { "en": "Keuntungan Half-Band Filter?", "id": "Hampir Setengah Koefisiennya Adalah Nol, Efisien." },
  { "en": "Apa Itu 'Dyadic Filter'?", "id": "Filter Yang Terkait Dengan Transformasi Wavelet Diskrit." },
  { "en": "Apa Itu 'Matched Z-Transform Method'?", "id": "Metode Desain Iir Yang Memetakan Pole-Zero." },
  { "en": "Apa Itu 'Anti-Aliasing Filter' Optik (Olp)?", "id": "Filter Di Depan Sensor Untuk Mengurangi Moiré." },
  { "en": "Kelemahan Olpf?", "id": "Dapat Sedikit Mengurangi Ketajaman Gambar Total." },
  { "en": "Mengapa Beberapa Kamera Menghilangkan Olpf?", "id": "Untuk Mencapai Ketajaman Gambar Maksimal." },
  { "en": "Apa Itu 'Log Gabor Filter'?", "id": "Varian Filter Gabor Pada Skala Logaritmik." },
  { "en": "Apa Itu 'Steerable Filter'?", "id": "Filter Yang Dapat Diarahkan Ke Orientasi Apapun." },
  { "en": "Aplikasi Steerable Filter?", "id": "Deteksi Tepi, Analisis Gerakan, Dan Analisis Tekstur." },
  { "en": "Apa Itu 'Canny Edge Detector'?", "id": "Algoritma Deteksi Tepi Multi-Tahap Optimal." },
  { "en": "Tahapan Dalam Canny Edge Detector?", "id": "Gaussian Smoothing, Gradients, Non-Maximum Suppression." },
  { "en": "Apa Itu 'Hysteresis Thresholding'?", "id": "Menggunakan Dua Ambang Batas Untuk Mendeteksi Tepi." },
  { "en": "Apa Itu 'Integral Image'?", "id": "Struktur Data Untuk Perhitungan Cepat Jumlah Area." },
  { "en": "Kegunaan Integral Image?", "id": "Mempercepat Filter Kotak (Box Filter) Secara Dramatis." },
  { "en": "Apa Itu 'Separable Filter'?", "id": "Filter 2d Yang Dapat Dipecah Jadi Dua 1d." },
  { "en": "Keuntungan Separable Filter?", "id": "Sangat Mengurangi Kompleksitas Komputasi Filter 2d." },
  { "en": "Apakah Filter Gaussian Separable?", "id": "Ya, Filter Gaussian Adalah Contoh Utamanya." },
  { "en": "Apa Itu 'Raised Cosine Filter'?", "id": "Jenis Pulse Shaping Filter Yang Umum." },
  { "en": "Apa Itu 'Roll-Off Factor' (Β)?", "id": "Parameter Yang Mengontrol Bandwidth Filter Kosinus." },
  { "en": "Nilai Β = 0 Artinya?", "id": "Filter Seperti Sinc Ideal Dengan Bandwidth Minimum." },
  { "en": "Nilai Β = 1 Artinya?", "id": "Bandwidth Dua Kali Lipat Dari Bandwidth Minimum." },
  { "en": "Apa Itu 'Sigma-Delta Modulator'?", "id": "Menggunakan Filtering Untuk Mencapai Resolusi Tinggi Adc." },
  { "en": "Apa Itu 'Noise Shaping'?", "id": "Memindahkan Derau Kuantisasi Ke Frekuensi Lain." },
  { "en": "Di Mana Noise Shaping Digunakan?", "id": "Dalam Konverter Analog-Ke-Digital Dan Digital-Ke-Analog." },
  { "en": "Apa Itu 'Direct Form I'?", "id": "Struktur Implementasi Filter Digital Langsung." },
  { "en": "Apa Itu 'Direct Form Ii'?", "id": "Struktur Lebih Efisien Memori Daripada Direct Form I." },
  { "en": "Apa Itu 'Transposed Direct Form Ii'?", "id": "Struktur Alternatif Dengan Sifat Numerik Lebih Baik." },
  { "en": "Apa Itu 'Coefficient Symmetry'?", "id": "Sifat Koefisien Filter Fir Dengan Fase Linier." },
  { "en": "Keuntungan Coefficient Symmetry?", "id": "Mengurangi Jumlah Operasi Perkalian Hingga Setengah." },
  { "en": "Apa Itu 'Polyphase Decomposition'?", "id": "Memecah Filter Menjadi Beberapa Sub-Filter Paralel." },
  { "en": "Kegunaan Polyphase Decomposition?", "id": "Implementasi Efisien Sistem Multirate Dan Filter Bank." },
  { "en": "Apa Itu 'Overlap-Add Method'?", "id": "Metode Filtering Blok Menggunakan Fft." },
  { "en": "Apa Itu 'Overlap-Save Method'?", "id": "Metode Alternatif Untuk Melakukan Filtering Blok." },
  { "en": "Kapan Metode Ini Digunakan?", "id": "Untuk Menerapkan Filter Fir Panjang Secara Efisien." },
  { "en": "Apa Itu 'Fixed-Point Arithmetic'?", "id": "Representasi Angka Dengan Jumlah Desimal Tetap." },
  { "en": "Apa Itu 'Floating-Point Arithmetic'?", "id": "Representasi Angka Dengan Titik Desimal Mengambang." },
  { "en": "Masalah Implementasi Fixed-Point?", "id": "Rentan Terhadap Kuantisasi, Overflow, Dan Limit Cycle." },
  { "en": "Apa Itu 'Cepstrum'?", "id": "Transformasi Fourier Dari Spektrum Logaritmik Sinyal." },
  { "en": "Apa Itu 'Liftering'?", "id": "Filtering Dalam Domain Cepstral (Quefrency Domain)." },
  { "en": "Aplikasi Analisis Cepstral?", "id": "Deteksi Pitch Suara, Analisis Gema (Echo)." },
  { "en": "Apa Itu 'Homomorphic Deconvolution'?", "id": "Memisahkan Sinyal Terkonvolusi Menggunakan Analisis Cepstral." },
  { "en": "Apa Itu 'Fractional Delay Filter'?", "id": "Filter Untuk Menunda Sinyal Dengan Fraksi Sampel." },
  { "en": "Apa Itu 'Farrow Structure'?", "id": "Struktur Efisien Untuk Implementasi Filter Tunda Fraksional." },
  { "en": "Apa Itu 'Wavelet Packet Decomposition'?", "id": "Generalisasi Transformasi Wavelet Dengan Resolusi Lebih Baik." },
  { "en": "Apa Itu 'Riaa Equalization'?", "id": "Kurva Filter Standar Untuk Piringan Hitam." },
  { "en": "Tujuan Kurva Riaa?", "id": "Mengurangi Derau Dan Meningkatkan Waktu Perekaman." },
  { "en": "Apa Itu 'Feedback Destroyer'?", "id": "Filter Notch Adaptif Untuk Mencegah Audio Feedback." },
  { "en": "Bagaimana Feedback Destroyer Bekerja?", "id": "Mendeteksi Frekuensi Howling Dan Menekannya." },
  { "en": "Apa Itu 'Acoustic Echo Cancellation' (Aec)?", "id": "Mencegah Gema Suara Sendiri Dalam Telekonferensi." },
  { "en": "Bagaimana Aec Bekerja?", "id": "Menggunakan Filter Adaptif Untuk Memodelkan Gema." },
  { "en": "Apa Itu 'Ecg Baseline Wander'?", "id": "Drift Frekuensi Rendah Pada Sinyal Elektrokardiogram." },
  { "en": "Bagaimana Menghilangkan Baseline Wander?", "id": "Menggunakan Filter High-Pass Dengan Cutoff Sangat Rendah." },
  { "en": "Band Frekuensi Sinyal Eeg?", "id": "Delta, Theta, Alpha, Beta, Dan Gamma." },
  { "en": "Apa Itu 'Power Line Interference'?", "id": "Derau 50/60 Hz Dari Jaringan Listrik." },
  { "en": "Cara Menghilangkan Power Line Interference?", "id": "Menggunakan Filter Notch Pada Frekuensi 50/60 Hz." },
  { "en": "Apa Itu 'F-K Filtering'?", "id": "Filtering Data Seismik Di Domain Frekuensi-Wavenumber." },
  { "en": "Tujuan F-K Filtering?", "id": "Memisahkan Jenis Gelombang Berbeda Dalam Data Seismik." },
  { "en": "Apa Itu 'Seismic Migration'?", "id": "Proses Untuk Memfokuskan Data Seismik." },
  { "en": "Bagaimana Migration Adalah Filter?", "id": "Ini Adalah Filter Spasial Kompleks Pada Data." },
  { "en": "Apa Itu 'Deblurring Filter'?", "id": "Jenis Filter Invers Untuk Menghilangkan Blur." },
  { "en": "Apa Itu 'Inverse Filter'?", "id": "Filter Yang Dirancang Untuk Membatalkan Efek Filter." },
  { "en": "Masalah Dengan Inverse Filter?", "id": "Sangat Sensitif Terhadap Derau Dalam Sinyal." },
  { "en": "Apa Itu 'Regularization'?", "id": "Teknik Untuk Menstabilkan Solusi Masalah Invers." },
  { "en": "Contoh Regularization?", "id": "Tikhonov Regularization Adalah Contoh Yang Umum." },
  { "en": "Apa Itu 'Least Squares Filter'?", "id": "Filter Yang Meminimalkan Jumlah Kuadrat Kesalahan." },
  { "en": "Apa Itu 'Recursive Least Squares' (Rls) Filter?", "id": "Filter Adaptif Dengan Konvergensi Lebih Cepat." },
  { "en": "Kelemahan Rls Dibanding Lms?", "id": "Kompleksitas Komputasi Yang Jauh Lebih Tinggi." },
  { "en": "Apa Itu 'Kalman Filter' Di Gps?", "id": "Menggabungkan Data Gps Dengan Sensor Lain." },
  { "en": "Apa Itu 'Sensor Fusion'?", "id": "Menggabungkan Data Dari Berbagai Sensor." },
  { "en": "Apa Itu 'Slam' Dalam Robotika?", "id": "Simultaneous Localization And Mapping." },
  { "en": "Peran Filter Dalam Slam?", "id": "Filter Kalman (Ekf) Digunakan Untuk Estimasi Posisi." },
  { "en": "Apa Itu 'Luenberger Observer'?", "id": "Estimator Keadaan Untuk Sistem Linier Deterministik." },
  { "en": "Apa Itu 'Disturbance Observer'?", "id": "Memperkirakan Dan Membatalkan Gangguan Dalam Sistem Kontrol." },
  { "en": "Apa Itu 'Anti-Windup Scheme'?", "id": "Mencegah Masalah Integrator Windup Pada Kontroler." },
  { "en": "Apa Itu 'Z-Transform'?", "id": "Alat Matematis Untuk Menganalisis Sinyal Diskrit." },
  { "en": "Apa Itu 'Region Of Convergence' (Roc)?", "id": "Wilayah Di Z-Plane Di Mana Z-Transform Konvergen." },
  { "en": "Pentingnya Roc?", "id": "Menentukan Kausalitas Dan Stabilitas Sistem." },
  { "en": "Apa Itu 'Phase Unwrapping'?", "id": "Proses Merekonstruksi Fasa Kontinu Dari Fasa Terbungkus." },
  { "en": "Apa Itu 'Phase Vocoder'?", "id": "Sistem Untuk Analisis Dan Sintesis Sinyal Suara." },
  { "en": "Fungsi Phase Vocoder?", "id": "Time-Stretching Dan Pitch-Shifting Audio Secara Independen." },
  { "en": "Apa Itu 'World Synthesis'?", "id": "Sistem Sintesis Suara Berdasarkan Vocoder." },
  { "en": "Apa Itu 'Linear Predictive Coding' (Lpc)?", "id": "Metode Untuk Merepresentasikan Sinyal Ucapan Secara Efisien." },
  { "en": "Bagaimana Lpc Adalah Filter?", "id": "Memodelkan Saluran Vokal Sebagai Filter All-Pole." },
  { "en": "Apa Itu 'Line Spectral Pairs' (Lsp)?", "id": "Representasi Alternatif Dari Koefisien Filter Lpc." },
  { "en": "Apa Itu 'Goertzel Algorithm'?", "id": "Cara Efisien Untuk Mendeteksi Satu Frekuensi." },
  { "en": "Di Mana Algoritma Goertzel Digunakan?", "id": "Dalam Sistem Dtmf (Touch-Tone) Pada Telepon." },
  { "en": "Apa Itu 'Dct' (Discrete Cosine Transform)?", "id": "Transformasi Yang Mirip Dengan Dft Tetapi Real." },
  { "en": "Aplikasi Dct?", "id": "Kompresi Gambar Jpeg Dan Kompresi Audio Mp3." },
  { "en": "Apa Itu 'Mdct'?", "id": "Modified Discrete Cosine Transform Untuk Kompresi Audio." },
  { "en": "Apa Itu 'Microstrip Filter'?", "id": "Filter Frekuensi Microwave Yang Dicetak Pada Pcb." },
  { "en": "Apa Itu 'Stripline Filter'?", "id": "Filter Mirip Microstrip Tetapi Dengan Ground Plane." },
  { "en": "Apa Itu 'Cavity Filter'?", "id": "Filter Rf Kualitas Tinggi Menggunakan Resonator Logam." },
  { "en": "Karakteristik Cavity Filter?", "id": "Selektivitas Sangat Tinggi Dan Power Handling Besar." },
  { "en": "Apa Itu 'Waveguide Filter'?", "id": "Filter Yang Dibuat Dari Bagian Pemandu Gelombang." },
  { "en": "Aplikasi Waveguide Filter?", "id": "Sistem Radar, Komunikasi Satelit, Dan Microwave." },
  { "en": "Apa Itu 'Dielectric Resonator Filter'?", "id": "Menggunakan Puck Keramik Sebagai Elemen Resonansi." },
  { "en": "Apa Itu 'Combline Filter'?", "id": "Filter Menggunakan Beberapa Batang Resonansi Paralel." },
  { "en": "Apa Itu 'Interdigital Filter'?", "id": "Filter Dengan Batang Resonansi Yang Disusun Bergantian." },
  { "en": "Apa Itu 'Hairpin Filter'?", "id": "Filter Microstrip Kompak Yang Berbentuk Jepit Rambut." },
  { "en": "Apa Itu 'Stepped Impedance Filter'?", "id": "Filter Low-Pass Menggunakan Bagian Transmisi Berbeda." },
  { "en": "Apa Itu 'Band-Stop Filter Aktif'?", "id": "Filter Band-Stop Yang Diimplementasikan Dengan Op-Amp." },
  { "en": "Apa Itu 'Gaussian Minimum Shift Keying' (Gmsk)?", "id": "Skema Modulasi Menggunakan Filter Gaussian Low-Pass." },
  { "en": "Di Mana Gmsk Digunakan?", "id": "Dalam Sistem Komunikasi Seluler Gsm." },
  { "en": "Apa Itu 'Filter Bank Filtered Multicarrier' (Fbmc)?", "id": "Teknik Modulasi Calon Untuk Komunikasi 5g." },
  { "en": "Apa Itu 'Universal Filtered Multi-Carrier' (Ufmc)?", "id": "Teknik Modulasi Multi-Carrier Yang Difilter Lainnya." },
  { "en": "Apa Itu 'Total Variation Denoising'?", "id": "Teknik Penghilangan Derau Yang Menjaga Tepi." },
  { "en": "Apa Itu 'Non-Local Means Filter'?", "id": "Filter Denoising Yang Merata-ratakan Piksel Serupa." },
  { "en": "Apa Itu 'Bm3d' (Block-Matching And 3d Filtering)?", "id": "Algoritma Denoising Gambar State-Of-The-Art." },
  { "en": "Apa Itu 'Anisotropic Kuwahara Filter'?", "id": "Filter Artistik Yang Menciptakan Efek Lukisan." },
  { "en": "Apa Itu 'Rolling Shutter Correction'?", "id": "Filter Untuk Memperbaiki Distorsi Video." },
  { "en": "Apa Itu 'Video Stabilization'?", "id": "Menggunakan Filter Untuk Menghilangkan Goyangan Kamera." },
  { "en": "Apa Itu 'Frame Interpolation'?", "id": "Menciptakan Frame Baru Untuk Video Gerak Lambat." },
  { "en": "Apa Itu 'Digital Watermarking'?", "id": "Menyematkan Informasi Tak Terlihat Dalam Media." },
  { "en": "Apa Itu 'Gradient Domain Filtering'?", "id": "Memanipulasi Gambar Dengan Mengubah Gradiennya." },
  { "en": "Apa Itu 'Poisson Image Editing'?", "id": "Teknik Menggabungkan Gambar Secara Mulus." },
  { "en": "Apa Itu 'Alpha Compositing'?", "id": "Menggabungkan Gambar Menggunakan Kanal Transparansi (Alpha)." },
  { "en": "Apa Itu 'Premultiplied Alpha'?", "id": "Teknik Untuk Komposisi Alfa Yang Benar." },
  { "en": "Apa Itu 'Bayer Filter'?", "id": "Pola Cfa Paling Umum Pada Sensor Kamera." },
  { "en": "Apa Itu 'X-Trans Filter'?", "id": "Pola Cfa Alternatif Yang Digunakan Fujifilm." },
  { "en": "Tujuan X-Trans Filter?", "id": "Mengurangi Pola Moiré Tanpa Filter Anti-Aliasing." },
  { "en": "Apa Itu 'Frequency Transformation'?", "id": "Mengubah Filter Prototipe Menjadi Tipe Lain." },
  { "en": "Contoh Frequency Transformation?", "id": "Mengubah Low-Pass Menjadi High-Pass Atau Band-Pass." },
  { "en": "Apa Itu 'Digital Resonator'?", "id": "Filter Iir Orde Dua Dengan Pole Kompleks." },
  { "en": "Apa Itu 'Notch Filter Digital'?", "id": "Filter Iir Dengan Zero Di Unit Circle." },
  { "en": "Apa Itu 'Minimax Optimization'?", "id": "Desain Filter Yang Meminimalkan Kesalahan Maksimum (Equiripple)." },
  { "en": "Apa Itu 'Weighted Least Squares' (Wls)?", "id": "Desain Filter Dengan Pembobotan Kesalahan Berbeda." },
  { "en": "Apa Itu 'Constrained Least Squares Filter'?", "id": "Desain Filter Ls Dengan Batasan Tertentu." },
  { "en": "Apa Itu 'Thiran All-Pass Filter'?", "id": "Filter Untuk Mengaproksimasi Penundaan Grup Maksimal Datar." },
  { "en": "Apa Itu 'Schroeder Reverberator'?", "id": "Algoritma Gema Artifisial Menggunakan Filter Comb." },
  { "en": "Jenis Filter Comb?", "id": "Feedforward (Fir) Dan Feedback (Iir)." },
  { "en": "Apa Itu 'Nested All-Pass'?", "id": "Struktur Filter All-Pass Bertingkat Untuk Efek Phaser." },
  { "en": "Apa Itu 'Alpha-Beta Filter'?", "id": "Filter Pelacakan Sederhana, Bentuk Awal Kalman Filter." },
  { "en": "Apa Itu 'Alpha-Beta-Gamma Filter'?", "id": "Filter Pelacakan Yang Juga Memperkirakan Akselerasi." },
  { "en": "Aplikasi Alpha-Beta Filter?", "id": "Pelacakan Radar, Kontrol Gerakan, Dan Robotika." },
  { "en": "Apa Itu 'Volatility Filtering'?", "id": "Memisahkan Tren Dari Volatilitas Dalam Data Keuangan." },
  { "en": "Apa Itu 'Garch Model'?", "id": "Memodelkan Volatilitas Sebagai Filter Adaptif." },
  { "en": "Apa Itu 'Kuwahara Filter'?", "id": "Filter Non-Linier Untuk Mengurangi Derau." },
  { "en": "Efek Kuwahara Filter?", "id": "Menciptakan Tampilan Seperti Lukisan Cat Minyak." },
  { "en": "Apa Itu 'Structure Tensor'?", "id": "Menganalisis Orientasi Lokal Dalam Gambar." },
  { "en": "Kegunaan Structure Tensor?", "id": "Deteksi Sudut Dan Analisis Tekstur." },
  { "en": "Apa Itu 'Normalized Difference Vegetation Index' (Ndvi)?", "id": "Indikator Kesehatan Tanaman Berbasis Reflektansi." },
  { "en": "Bagaimana Ndvi Bekerja?", "id": "Memfilter Data Spektral Merah Dan Inframerah-Dekat." },
  { "en": "Apa Itu 'Atmospheric Correction'?", "id": "Filter Untuk Menghilangkan Efek Atmosfer." },
  { "en": "Apa Itu 'Hyperspectral Imaging'?", "id": "Menangkap Gambar Dalam Banyak Band Spektral Sempit." },
  { "en": "Apa Itu 'Matched Filter' Dalam Radar?", "id": "Mengoptimalkan Deteksi Pulsa Radar Yang Diketahui." },
  { "en": "Apa Itu 'Pulse Compression'?", "id": "Meningkatkan Resolusi Radar Menggunakan Filter Matched." },
  { "en": "Apa Itu 'Lock-In Amplifier'?", "id": "Instrumen Yang Mengekstrak Sinyal Dengan Derau." },
  { "en": "Bagaimana Lock-In Amplifier Bekerja?", "id": "Bertindak Seperti Filter Band-Pass Sangat Sempit." },
  { "en": "Apa Itu 'Boxcar Averager'?", "id": "Teknik Untuk Meningkatkan Rasio Sinyal-Derau." },
  { "en": "Apa Itu 'Wien Filter' Dalam Fisika?", "id": "Alat Yang Memfilter Partikel Berdasarkan Kecepatan." },
  { "en": "Komponen Wien Filter?", "id": "Medan Listrik Dan Magnet Yang Saling Tegak Lurus." },
  { "en": "Apa Itu 'Quantum Filtering Theory'?", "id": "Memperkirakan Keadaan Sistem Kuantum Dari Pengamatan." },
  { "en": "Apa Itu 'Ingress Filtering'?", "id": "Mencegah Paket Dengan Alamat Sumber Palsu." },
  { "en": "Apa Itu 'Egress Filtering'?", "id": "Memfilter Lalu Lintas Yang Keluar Dari Jaringan." },
  { "en": "Apa Itu 'Bgp Filtering'?", "id": "Mengontrol Rute Yang Diterima Atau Diiklankan." },
  { "en": "Apa Itu 'Deep Packet Inspection' (Dpi)?", "id": "Memeriksa Isi Data Paket Jaringan." },
  { "en": "Apa Itu 'Quotient Filter'?", "id": "Alternatif Bloom Filter Yang Lebih Hemat Ruang." },
  { "en": "Apa Itu 'Cuckoo Filter'?", "id": "Alternatif Lain Bloom Filter Yang Mendukung Penghapusan." },
  { "en": "Apa Itu 'Trie' (Pohon Prefiks)?", "id": "Struktur Data Pohon Untuk Menyimpan String." },
  { "en": "Bagaimana Trie Berfungsi Sebagai Filter?", "id": "Dapat Dengan Cepat Memfilter String Yang Tidak Cocok." },
  { "en": "Apa Itu 'Molecular Sieve'?", "id": "Material Dengan Pori Seragam Untuk Memisahkan Molekul." },
  { "en": "Apa Itu 'Zeolite'?", "id": "Jenis Umum Saringan Molekuler Kristal." },
  { "en": "Cara Kerja 'Activated Carbon'?", "id": "Menyerap Kontaminan Melalui Adsorpsi Permukaan." },
  { "en": "Apa Itu 'Hepa Filter Standard'?", "id": "Menghilangkan 99.97% Partikel Berukuran 0.3 Mikron." },
  { "en": "Apa Itu 'Ulpa Filter'?", "id": "Ultra-Low Particulate Air Filter, Lebih Ketat." },
  { "en": "Apa Itu 'Baghouse Filter'?", "id": "Sistem Filtrasi Udara Industri Skala Besar." },
  { "en": "Apa Itu 'Cyclone Separator'?", "id": "Memisahkan Partikulat Dari Udara Menggunakan Gaya Sentrifugal." },
  { "en": "Apa Itu 'Air Scrubber'?", "id": "Membersihkan Udara Dengan Melewatkannya Melalui Cairan." },
  { "en": "Apa Itu 'Pre-Emphasis' Di High-Speed Link?", "id": "Meningkatkan Transisi Sinyal Untuk Melawan Rugi-Rugi." },
  { "en": "Apa Itu 'Decision Feedback Equalization' (Dfe)?", "id": "Membatalkan Isi Berdasarkan Simbol Yang Diterima." },
  { "en": "Apa Itu 'Crosstalk'?", "id": "Interferensi Antara Saluran Sinyal Yang Berdekatan." },
  { "en": "Apa Itu 'Crosstalk Cancellation'?", "id": "Menggunakan Filter Untuk Mengurangi Efek Crosstalk." },
  { "en": "Apa Itu 'S-Parameters'?", "id": "Mengkarakterisasi Perilaku Perangkat Rf Termasuk Filter." },
  { "en": "Apa Itu 'Insertion Loss'?", "id": "Kehilangan Daya Sinyal Akibat Penyisipan Filter." },
  { "en": "Apa Itu 'Return Loss'?", "id": "Ukuran Sinyal Yang Dipantulkan Kembali Oleh Filter." },
  { "en": "Apa Itu 'Passband Ripple'?", "id": "Variasi Insertion Loss Di Dalam Passband." },
  { "en": "Apa Itu 'Stopband Attenuation'?", "id": "Seberapa Baik Filter Menolak Sinyal Di Stopband." },
  { "en": "Apa Itu 'Filter Shape Factor'?", "id": "Rasio Bandwidth Stopband Terhadap Bandwidth Passband." },
  { "en": "Apa Itu 'Ultimate Rejection'?", "id": "Tingkat Atenuasi Maksimum Di Stopband Jauh." },
  { "en": "Apa Itu 'Transversal Filter'?", "id": "Nama Lain Untuk Struktur Filter Fir." },
  { "en": "Apa Itu 'Recursive Filter'?", "id": "Nama Lain Untuk Struktur Filter Iir." },
  { "en": "Apa Itu 'Adaptive Line Enhancer' (Ale)?", "id": "Filter Adaptif Untuk Mendeteksi Sinyal Periodik." },
  { "en": "Apa Itu 'Volterra Filter'?", "id": "Generalisasi Filter Linier Untuk Sistem Non-Linier." },
  { "en": "Apa Itu 'Bilinear Filter'?", "id": "Filter Yang Mempertahankan Garis Lurus Dalam Gambar." },
  { "en": "Apa Itu 'Trilinear Filtering'?", "id": "Metode Interpolasi Tekstur Dalam Grafis 3d." },
  { "en": "Apa Itu 'Texture Filtering'?", "id": "Metode Untuk Menentukan Warna Tekstur Suatu Piksel." },
  { "en": "Apa Itu 'Mipmapping'?", "id": "Menggunakan Tekstur Pra-Filter Berbagai Ukuran." },
  { "en": "Tujuan Mipmapping?", "id": "Mengurangi Aliasing Dan Meningkatkan Kinerja Render." },
  { "en": "Apa Itu 'Summed-Area Table'?", "id": "Nama Lain Untuk Integral Image." },
  { "en": "Apa Itu 'Fast Fourier Transform' (Fft)?", "id": "Algoritma Cepat Untuk Menghitung Dft." },
  { "en": "Hubungan Fft Dan Filtering?", "id": "Memungkinkan Filtering Konvolusi Di Domain Frekuensi." },
  { "en": "Apa Itu 'Wiener-Khinchin Theorem'?", "id": "Menghubungkan Autokorelasi Dengan Kepadatan Spektral Daya." },
  { "en": "Apa Itu 'Power Spectral Density' (Psd)?", "id": "Distribusi Daya Sinyal Berdasarkan Frekuensi." },
  { "en": "Apa Itu 'Periodogram'?", "id": "Estimasi Kepadatan Spektral Daya Suatu Sinyal." },
  { "en": "Apa Itu 'Welch's Method'?", "id": "Metode Yang Disempurnakan Untuk Mengestimasi Psd." },
  { "en": "Apa Itu 'Digital Down-Converter' (Ddc)?", "id": "Menggeser Sinyal Frekuensi Tinggi Ke Baseband." },
  { "en": "Komponen Utama Ddc?", "id": "Mixer, Osilator, Dan Filter Low-Pass (Decimation)." },
  { "en": "Apa Itu 'Digital Up-Converter' (Duc)?", "id": "Menggeser Sinyal Baseband Ke Frekuensi Tinggi." },
  { "en": "Apa Itu 'Direct Digital Synthesizer' (Dds)?", "id": "Menghasilkan Gelombang Analog Dari Sinyal Digital." },
  { "en": "Apa Itu 'Phase Accumulator'?", "id": "Komponen Inti Dalam Sebuah Dds." },
  { "en": "Apa Itu 'Spur' Dalam Sinyal?", "id": "Komponen Frekuensi Palsu Yang Tidak Diinginkan." },
  { "en": "Apa Itu 'Spurious-Free Dynamic Range' (Sfdr)?", "id": "Ukuran Kualitas Sinyal Terhadap Spur Terkuat." },
  { "en": "Apa Itu 'Decimation Filter'?", "id": "Filter Anti-Aliasing Yang Digunakan Dalam Desimasi." },
  { "en": "Apa Itu 'Interpolation Filter'?", "id": "Filter Anti-Imaging Yang Digunakan Dalam Interpolasi." },
  { "en": "Apa Itu 'Moving Target Indication' (Mti)?", "id": "Filter Radar Untuk Menekan Gema Objek Diam." },
  { "en": "Apa Itu 'Doppler Filter Bank'?", "id": "Memisahkan Target Berdasarkan Pergeseran Frekuensi Doppler." },
  { "en": "Apa Itu 'Clutter' Dalam Radar?", "id": "Gema Yang Tidak Diinginkan Dari Objek Diam." },
  { "en": "Apa Itu 'Chirp Signal'?", "id": "Sinyal Di Mana Frekuensi Berubah Seiring Waktu." },
  { "en": "Apa Itu 'Stretch Processing'?", "id": "Teknik Pemrosesan Efisien Untuk Sinyal Chirp." },
  { "en": "Apa Itu 'Zero-Crossing Detector'?", "id": "Mendeteksi Titik Di Mana Sinyal Melewati Nol." },
  { "en": "Apa Itu 'Bandwidth-Time Product'?", "id": "Parameter Kunci Dalam Analisis Sinyal Radar." },
  { "en": "Apa Itu 'Filter Synthesis'?", "id": "Proses Merancang Filter Untuk Memenuhi Spesifikasi." },
  { "en": "Apa Itu 'Cascade Form'?", "id": "Mengimplementasikan Filter Sebagai Rangkaian Orde Rendah." },
  { "en": "Keuntungan Cascade Form?", "id": "Mengurangi Sensitivitas Terhadap Kesalahan Kuantisasi Koefisien." },
  { "en": "Apa Itu 'Parallel Form'?", "id": "Implementasi Filter Sebagai Penjumlahan Bagian Paralel." },
  { "en": "Apa Itu 'Wave Digital Filter' (Wdf)?", "id": "Filter Digital Yang Meniru Perilaku Filter Analog." },
  { "en": "Keunggulan Wdf?", "id": "Sifat Stabilitas Dan Robustness Numerik Yang Baik." },
  { "en": "Apa Itu 'Lattice-Ladder Structure'?", "id": "Struktur Implementasi Filter Berdasarkan Refleksi." },
  { "en": "Apa Itu 'Perfect Reconstruction'?", "id": "Sifat Filter Bank Yang Memungkinkan Sinyal Sempurna." },
  { "en": "Apa Itu 'Alias Cancellation'?", "id": "Kondisi Penting Untuk Mencapai Perfect Reconstruction." },
  { "en": "Apa Itu 'Multiresolution Analysis' (Mra)?", "id": "Dasar Matematis Untuk Transformasi Wavelet." },
  { "en": "Apa Itu 'Scaling Function'?", "id": "Fungsi Low-Pass Dasar Dalam Analisis Multiresolusi." },
  { "en": "Apa Itu 'Wavelet Function'?", "id": "Fungsi High-Pass Dasar Yang Menangkap Detail." },
  { "en": "Apa Itu 'Cyclostationary Signal Processing'?", "id": "Analisis Sinyal Dengan Statistik Periodik." },
  { "en": "Aplikasi Cyclostationary?", "id": "Komunikasi Digital, Deteksi Sinyal, Dan Identifikasi." },
  { "en": "Apa Itu 'Exponential Smoothing'?", "id": "Teknik Peramalan Runtun Waktu (Filter Iir)." },
  { "en": "Jenis Exponential Smoothing?", "id": "Simple, Holt's Linear Trend, Dan Holt-Winters'." },
  { "en": "Apa Itu 'Seasonal Decomposition'?", "id": "Memisahkan Runtun Waktu Menjadi Komponen Tren." },
  { "en": "Apa Itu 'Arima Model'?", "id": "Model Statistik Untuk Analisis Runtun Waktu." },
  { "en": "Bagian 'Ma' Dalam Arima?", "id": "Moving Average, Yang Merupakan Sebuah Filter Fir." },
  { "en": "Apa Itu 'Subtractive Synthesis'?", "id": "Menciptakan Suara Dengan Memfilter Sumber Kaya Harmonik." },
  { "en": "Apa Itu 'Formant'?", "id": "Puncak Spektral Yang Menentukan Karakter Vokal." },
  { "en": "Apa Itu 'Formant Synthesis'?", "id": "Sintesis Suara Dengan Memodelkan Formant Vokal." },
  { "en": "Apa Itu 'High-Shelf Filter'?", "id": "Meningkatkan Atau Memotong Frekuensi Di Atas Frekuensi Sudut." },
  { "en": "Apa Itu 'Low-Shelf Filter'?", "id": "Meningkatkan Atau Memotong Frekuensi Di Bawah Frekuensi Sudut." },
  { "en": "Apa Itu 'Proportional-Q' Dalam Eq?", "id": "Bandwidth Menjadi Lebih Sempit Dengan Penguatan Besar." },
  { "en": "Apa Itu 'Constant-Q' Dalam Eq?", "id": "Bandwidth Tetap Konstan Terlepas Dari Penguatan." },
  { "en": "Apa Itu 'Occupancy Grid Mapping'?", "id": "Membuat Peta Lingkungan Robot Menggunakan Filter Probabilistik." },
  { "en": "Apa Itu 'Landmark Extraction'?", "id": "Memfilter Data Sensor Untuk Menemukan Fitur Penting." },
  { "en": "Apa Itu 'Fourier Filtering' Di Mikroskop?", "id": "Menghilangkan Pola Periodik Dalam Gambar." },
  { "en": "Apa Itu 'Spatial Filtering' Di Fem?", "id": "Menghaluskan Solusi Dalam Finite Element Method." },
  { "en": "Apa Itu 'Large Eddy Simulation' (Les)?", "id": "Model Turbulensi Menggunakan Filter Spasial Low-Pass." },
  { "en": "Apa Itu 'Data Assimilation'?", "id": "Menggabungkan Observasi Dengan Model Menggunakan Filter." },
  { "en": "Contoh Data Assimilation?", "id": "Filter Kalman Untuk Prediksi Cuaca Numerik." },
  { "en": "Apa Itu 'K-Mer Filtering'?", "id": "Memfilter Pembacaan Genomik Berdasarkan Substring K-Mer." },
  { "en": "Apa Itu 'Quality Score Filtering'?", "id": "Menghapus Pembacaan Sekuensing Dna Berkualitas Rendah." },
  { "en": "Apa Itu 'Motif Finding'?", "id": "Memfilter Urutan Dna Untuk Menemukan Pola Berulang." },
  { "en": "Apa Itu 'Side-Channel Analysis'?", "id": "Serangan Kriptografi Berdasarkan Informasi Fisik." },
  { "en": "Peran Filter Dalam Sca?", "id": "Memfilter Derau Dari Pengukuran Daya Atau Elektromagnetik." },
  { "en": "Apa Itu 'Normal Form Filter'?", "id": "Struktur Filter Dengan Sensitivitas Koefisien Rendah." },
  { "en": "Apa Itu 'Gold-Rader Mfir Filter'?", "id": "Filter Fir Yang Koefisiennya Adalah Pangkat Dua." },
  { "en": "Keuntungan Mfir?", "id": "Implementasi Bebas Perkalian, Hanya Menggunakan Pergeseran." },
  { "en": "Apa Itu 'Sliding Dft'?", "id": "Algoritma Efisien Untuk Dft Berjalan." },
  { "en": "Apa Itu 'Time-Frequency Analysis'?", "id": "Menganalisis Sinyal Di Kedua Domain Secara Bersamaan." },
  { "en": "Contoh Time-Frequency Representation?", "id": "Short-Time Fourier Transform (Stft) Dan Wigner-Ville." },
  { "en": "Apa Itu 'Stft'?", "id": "Transformasi Fourier Dihitung Pada Jendela Bergeser." },
  { "en": "Apa Itu 'Spectrogram'?", "id": "Visualisasi Magnitudo Dari Short-Time Fourier Transform." },
  { "en": "Apa Itu 'Wigner-Ville Distribution'?", "id": "Representasi Waktu-Frekuensi Dengan Resolusi Tinggi." },
  { "en": "Kelemahan Wigner-Ville?", "id": "Memiliki Artefak 'Cross-Term' Untuk Sinyal Multi-Komponen." },
  { "en": "Apa Itu 'Choi-Williams Distribution'?", "id": "Distribusi Waktu-Frekuensi Yang Mengurangi Cross-Term." },
  { "en": "Apa Itu 'Fractional Fourier Transform' (Frft)?", "id": "Generalisasi Transformasi Fourier Dengan Parameter Sudut." },
  { "en": "Apa Itu 'Eigenfilter'?", "id": "Metode Desain Filter Berdasarkan Dekomposisi Eigen." },
  { "en": "Apa Itu 'Frequency-Response Masking' (Frm)?", "id": "Teknik Untuk Mendesain Filter Fir Sangat Tajam." },
  { "en": "Apa Itu 'Ifir' (Interpolated Fir)?", "id": "Teknik Desain Fir Efisien Untuk Filter Sempit." },
  { "en": "Apa Itu 'Non-Uniform Filter Bank'?", "id": "Filter Bank Dengan Bandwidth Saluran Yang Berbeda." },
  { "en": "Apa Itu 'Filter Dithering'?", "id": "Menambahkan Derau Untuk Mengurangi Artefak Kuantisasi." },
  { "en": "Apa Itu 'Greenspun's Tenth Rule'?", "id": "Setiap Program Cukup Besar Mengandung Implementasi Lisp." },
  { "en": "Apa Itu 'Gradient Filter'?", "id": "Menghitung Turunan Spasial Dari Suatu Gambar." },
  { "en": "Contoh Gradient Filter?", "id": "Filter Sobel, Prewitt, Dan Roberts Cross." },
  { "en": "Apa Itu 'Prewitt Operator'?", "id": "Operator Deteksi Tepi Mirip Dengan Sobel." },
  { "en": "Apa Itu 'Roberts Cross Operator'?", "id": "Operator Gradien 2x2 Sederhana Untuk Deteksi Tepi." },
  { "en": "Apa Itu 'Difference Of Gaussians' (Dog)?", "id": "Filter Band-Pass Yang Menyerupai Filter Laplacian." },
  { "en": "Aplikasi Dog?", "id": "Deteksi Blob Dan Deteksi Tepi Dalam Gambar." },
  { "en": "Apa Itu 'Laplacian Of Gaussian' (Log)?", "id": "Menggabungkan Smoothing Gaussian Dengan Filter Laplacian." },
  { "en": "Apa Itu 'Zero Crossing' Dalam Log?", "id": "Titik Di Mana Output Log Melewati Nol." },
  { "en": "Apa Itu 'Hessian Matrix'?", "id": "Matriks Turunan Parsial Orde Kedua." },
  { "en": "Kegunaan Hessian Matrix?", "id": "Deteksi Blob Dan Titik Sudut Dalam Gambar." },
  { "en": "Apa Itu 'Harris Corner Detector'?", "id": "Algoritma Populer Untuk Menemukan Sudut." },
  { "en": "Apa Itu 'Shi-Tomasi Corner Detector'?", "id": "Modifikasi Dari Detektor Sudut Harris." },
  { "en": "Apa Itu 'Scale-Invariant Feature Transform' (Sift)?", "id": "Algoritma Untuk Mendeteksi Fitur Lokal Kunci." },
  { "en": "Apa Itu 'Principal Component Analysis' (Pca)?", "id": "Teknik Statistik Untuk Mengurangi Dimensi Data." },
  { "en": "Bagaimana Pca Sebagai Filter?", "id": "Memfilter Variasi Data Yang Paling Signifikan." },
  { "en": "Apa Itu 'Independent Component Analysis' (Ica)?", "id": "Memisahkan Sinyal Sumber Yang Tercampur Secara Statistik." },
  { "en": "Aplikasi Ica?", "id": "Blind Source Separation, Seperti 'Cocktail Party Problem'." },
  { "en": "Apa Itu 'Blind Source Separation'?", "id": "Memisahkan Sinyal Sumber Tanpa Informasi Campuran." },
  { "en": "Apa Itu 'Matched Spatial Filter'?", "id": "Filter Korelasi Optik Untuk Pengenalan Pola." },
  { "en": "Apa Itu 'Phase-Only Filter'?", "id": "Jenis Filter Korelasi Dengan Diskriminasi Lebih Baik." },
  { "en": "Apa Itu 'Synthetic Discriminant Function' (Sdf)?", "id": "Filter Korelasi Yang Invarian Terhadap Distorsi." },
  { "en": "Apa Itu 'Kalman Tracking'?", "id": "Menggunakan Filter Kalman Untuk Melacak Objek Bergerak." },
  { "en": "Apa Itu 'Gating' Dalam Pelacakan?", "id": "Memfilter Pengukuran Yang Jauh Dari Prediksi." },
  { "en": "Apa Itu 'Joint Probabilistic Data Association' (Jpda)?", "id": "Algoritma Pelacakan Multi-Target Yang Canggih." },
  { "en": "Apa Itu 'Random Finite Set' (Rfs)?", "id": "Kerangka Kerja Matematis Untuk Pelacakan Multi-Target." },
  { "en": "Apa Itu 'Probability Hypothesis Density' (Phd) Filter?", "id": "Filter Berbasis Rfs Untuk Melacak Multi-Target." },
  { "en": "Apa Itu 'Cardinalized Phd' (Cphd) Filter?", "id": "Penyempurnaan Dari Filter Phd." },
  { "en": "Apa Itu 'Information Filter'?", "id": "Bentuk Alternatif Dari Filter Kalman." },
  { "en": "Kapan Information Filter Digunakan?", "id": "Ketika Informasi Awal Tentang Keadaan Terbatas." },
  { "en": "Apa Itu 'Square Root Filter'?", "id": "Varian Numerik Stabil Dari Filter Kalman." },
  { "en": "Apa Itu 'Dewarping Filter'?", "id": "Filter Untuk Memperbaiki Distorsi Optik Fisheye." },
  { "en": "Apa Itu 'Defogging Filter'?", "id": "Meningkatkan Visibilitas Dalam Gambar Berkabut." },
  { "en": "Apa Itu 'Low Light Enhancement'?", "id": "Filter Untuk Mencerahkan Gambar Gelap." },
  { "en": "Apa Itu 'Tone Mapping'?", "id": "Mengonversi Gambar Hdr Menjadi Format Standar." },
  { "en": "Apa Itu 'High Dynamic Range' (Hdr)?", "id": "Rentang Kecerahan Yang Lebih Luas Dari Standar." },
  { "en": "Apa Itu 'Grammar-Based Compression'?", "id": "Kompresi Data Berbasis Aturan Tata Bahasa." },
  { "en": "Apa Itu 'Turing Machine'?", "id": "Model Komputasi Matematis Abstrak." },
  { "en": "Apa Itu 'Finite Automaton'?", "id": "Model Komputasi Dengan Memori Yang Terbatas." },
  { "en": "Apa Itu 'Pushdown Automaton'?", "id": "Automata Hingga Dengan Memori Tumpukan (Stack)." },
  { "en": "Apa Itu 'Graph Signal Processing' (Gsp)?", "id": "Memproses Data Yang Didefinisikan Pada Graf." },
  { "en": "Apa Itu 'Graph Fourier Transform'?", "id": "Generalisasi Dft Untuk Sinyal Pada Graf." },
  { "en": "Apa Itu 'Graph Filter'?", "id": "Operator Yang Memodifikasi Komponen Frekuensi Graf." },
  { "en": "Apa Itu 'Graph Laplacian'?", "id": "Operator Kunci Dalam Pemrosesan Sinyal Graf." },
  { "en": "Apa Itu 'Affine Projection Algorithm' (Apa)?", "id": "Filter Adaptif, Generalisasi Dari Algoritma Nlms." },
  { "en": "Keuntungan Apa Dibanding Lms?", "id": "Konvergensi Lebih Cepat Untuk Sinyal Input Berwarna." },
  { "en": "Apa Itu 'Block Lms'?", "id": "Varian Lms Yang Memproses Blok Data." },
  { "en": "Apa Itu 'Leaky Lms'?", "id": "Modifikasi Lms Untuk Mencegah Drift Koefisien." },
  { "en": "Apa Itu 'Fast Transversal Filter' (Ftf)?", "id": "Algoritma Rls Cepat Dengan Kompleksitas Rendah." },
  { "en": "Apa Itu 'Qrd-Rls Filter'?", "id": "Implementasi Rls Stabil Menggunakan Dekomposisi Qr." },
  { "en": "Apa Itu 'H-Infinity Filtering'?", "id": "Desain Filter Optimal Untuk Ketidakpastian Terburuk." },
  { "en": "Apa Itu 'Robust Filtering'?", "id": "Desain Filter Yang Tidak Sensitif Terhadap Kesalahan Model." },
  { "en": "Apa Itu 'Cubature Kalman Filter' (Ckf)?", "id": "Filter Kalman Non-Linier Berbasis Aturan Cubature." },
  { "en": "Apa Itu 'Ensemble Kalman Filter' (Enkf)?", "id": "Filter Kalman Untuk Sistem Berdimensi Sangat Besar." },
  { "en": "Aplikasi Enkf?", "id": "Geofisika, Oseanografi, Dan Pemodelan Reservoir." },
  { "en": "Apa Itu 'Harmonic Filter'?", "id": "Filter Untuk Mengurangi Distorsi Harmonik Daya." },
  { "en": "Jenis Harmonic Filter?", "id": "Pasif, Aktif, Dan Hibrida (Gabungan Keduanya)." },
  { "en": "Apa Itu 'Active Power Filter' (Apf)?", "id": "Menggunakan Elektronika Daya Untuk Membatalkan Harmonik." },
  { "en": "Apa Itu 'Power System Stabilizer' (Pss)?", "id": "Filter Kontrol Untuk Meredam Osilasi Daya." },
  { "en": "Apa Itu 'Envelope Analysis'?", "id": "Teknik Untuk Mendeteksi Kerusakan Bearing Mesin." },
  { "en": "Bagaimana Cara Kerjanya?", "id": "Band-Pass Filter Diikuti Deteksi Amplop." },
  { "en": "Apa Itu 'Order Analysis'?", "id": "Analisis Getaran Mesin Berputar Terhadap Rpm." },
  { "en": "Apa Itu 'Order Tracking Filter'?", "id": "Filter Dengan Frekuensi Yang Bervariasi Sesuai Rpm." },
  { "en": "Apa Itu 'Point Cloud Filtering'?", "id": "Menghapus Derau Dari Data Point Cloud 3d." },
  { "en": "Apa Itu 'Statistical Outlier Removal'?", "id": "Memfilter Titik Berdasarkan Analisis Statistik Lokal." },
  { "en": "Apa Itu 'Voxel Grid Filter'?", "id": "Mengurangi Kepadatan Point Cloud Dengan Downsampling." },
  { "en": "Apa Itu 'Mesh Smoothing'?", "id": "Filter Untuk Menghaluskan Permukaan Model 3d." },
  { "en": "Apa Itu 'Stop Word Filtering'?", "id": "Menghapus Kata-Kata Umum Dari Teks (Nlp)." },
  { "en": "Apa Itu 'Profanity Filter'?", "id": "Memblokir Atau Menyensor Kata-Kata Kasar." },
  { "en": "Apa Itu 'N-Gram Model'?", "id": "Model Probabilistik Urutan N Kata Berurutan." },
  { "en": "Apa Itu 'Hilbert Space Projection'?", "id": "Dasar Matematis Untuk Estimasi Kuadrat Terkecil." },
  { "en": "Apa Itu 'Convolution Algebra'?", "id": "Struktur Aljabar Di Mana Konvolusi Adalah Perkalian." },
  { "en": "Apa Itu 'Fourier Series'?", "id": "Representasi Sinyal Periodik Sebagai Jumlah Sinusoida." },
  { "en": "Apa Itu 'Dirichlet Conditions'?", "id": "Kondisi Cukup Untuk Konvergensi Deret Fourier." },
  { "en": "Apa Itu 'Parseval's Theorem'?", "id": "Menghubungkan Energi Sinyal Di Domain Waktu Frekuensi." },
  { "en": "Apa Itu 'Plancherel Theorem'?", "id": "Generalisasi Teorema Parseval Untuk Transformasi Fourier." },
  { "en": "Apa Itu 'Convolution Theorem'?", "id": "Konvolusi Dalam Waktu Adalah Perkalian Dalam Frekuensi." },
  { "en": "Apa Itu 'Duality Property'?", "id": "Sifat Simetri Antara Transformasi Fourier Maju Mundur." },
  { "en": "Apa Itu 'Time-Bandwidth Product'?", "id": "Ukuran Yang Menggambarkan Penyebaran Sinyal." },
  { "en": "Apa Itu 'Heisenberg Uncertainty Principle'?", "id": "Sinyal Tidak Bisa Terlokalisasi Sempurna Waktu Frekuensi." },
  { "en": "Apa Itu 'Kronecker Delta Function'?", "id": "Impuls Diskrit, Elemen Identitas Untuk Konvolusi." },
  { "en": "Apa Itu 'Dirac Delta Function'?", "id": "Impuls Waktu-Kontinu, Fungsi Generalisasi." },
  { "en": "Apa Itu 'Sifting Property'?", "id": "Sifat Kunci Fungsi Delta Dalam Integral." },
  { "en": "Apa Itu 'Shannon's Sampling Theorem'?", "id": "Menetapkan Tingkat Sampling Minimum (Frekuensi Nyquist)." },
  { "en": "Apa Itu 'Nyquist Rate'?", "id": "Dua Kali Frekuensi Maksimum Dalam Sinyal." },
  { "en": "Apa Itu 'Whittaker-Shannon Interpolation'?", "id": "Formula Untuk Rekonstruksi Sinyal Sempurna Dari Sampel." },
  { "en": "Apa Itu 'Zero-Order Hold'?", "id": "Metode Praktis Rekonstruksi Sinyal Digital-Ke-Analog." },
  { "en": "Apa Itu 'First-Order Hold'?", "id": "Metode Rekonstruksi Yang Menghubungkan Sampel Garis Lurus." },
  { "en": "Apa Itu 'Signal-To-Noise Ratio' (Snr)?", "id": "Rasio Daya Sinyal Terhadap Daya Derau." },
  { "en": "Apa Itu 'Noise Figure'?", "id": "Ukuran Degradasi Snr Oleh Suatu Sistem." },
  { "en": "Apa Itu 'White Noise'?", "id": "Derau Dengan Spektrum Daya Datar Konstan." },
  { "en": "Apa Itu 'Pink Noise' (1/F Noise)?", "id": "Derau Dengan Spektrum Menurun 3 Db/Oktaf." },
  { "en": "Apa Itu 'Brownian Noise' (Red Noise)?", "id": "Derau Dengan Spektrum Menurun 6 Db/Oktaf." },
  { "en": "Apa Itu 'Blue Noise'?", "id": "Derau Dengan Spektrum Meningkat 3 Db/Oktaf." },
  { "en": "Apa Itu 'Violet Noise' (Purple Noise)?", "id": "Derau Dengan Spektrum Meningkat 6 Db/Oktaf." },
  { "en": "Apa Itu 'Gaussian Noise'?", "id": "Derau Dengan Distribusi Amplitudo Normal." },
  { "en": "Apa Itu 'Shot Noise'?", "id": "Derau Akibat Sifat Diskrit Pembawa Muatan." },
  { "en": "Apa Itu 'Thermal Noise' (Johnson-Nyquist)?", "id": "Derau Akibat Agitasi Termal Pembawa Muatan." },
  { "en": "Apa Itu 'Flicker Noise'?", "id": "Jenis Derau Frekuensi Rendah (Pink Noise)." },
  { "en": "Apa Itu 'Autocorrelation'?", "id": "Korelasi Sinyal Dengan Versi Tertunda Dirinya." },
  { "en": "Apa Itu 'Cross-Correlation'?", "id": "Ukuran Kemiripan Dua Sinyal Sebagai Fungsi Waktu." },
  { "en": "Apa Itu 'Ergodicity'?", "id": "Sifat Di Mana Rata-Rata Waktu Sama Ensemble." },
  { "en": "Apa Itu 'Stationarity'?", "id": "Sifat Di Mana Properti Statistik Tidak Berubah." },
  { "en": "Apa Itu 'Wide-Sense Stationary' (Wss)?", "id": "Bentuk Stasioneritas Yang Lebih Lemah." },
  { "en": "Apa Itu 'Matched Filter Theorem'?", "id": "Menyatakan Bahwa Filter Matched Memaksimalkan Snr." },
  { "en": "Apa Itu 'Wiener Filter Derivation'?", "id": "Diturunkan Dari Prinsip Ortogonalitas." },
  { "en": "Apa Itu 'Orthogonality Principle'?", "id": "Kesalahan Estimasi Harus Ortogonal Terhadap Data." },
  { "en": "Apa Itu 'Innovation Process'?", "id": "Bagian Baru Dari Pengukuran Dalam Filter Kalman." },
  { "en": "Apa Itu 'Covariance Matrix'?", "id": "Menggambarkan Ketidakpastian Dalam Estimasi Kalman." },
  { "en": "Apa Itu 'State Transition Matrix'?", "id": "Memprediksi Keadaan Berikutnya Tanpa Input." },
  { "en": "Apa Itu 'Control-Input Matrix'?", "id": "Menghubungkan Input Kontrol Dengan Perubahan Keadaan." },
  { "en": "Apa Itu 'Measurement Matrix'?", "id": "Menghubungkan Keadaan Dengan Pengukuran Yang Diamati." },
  { "en": "Apa Itu 'Controllability'?", "id": "Kemampuan Input Untuk Mempengaruhi Keadaan Sistem." },
  { "en": "Apa Itu 'Observability'?", "id": "Kemampuan Pengukuran Untuk Menentukan Keadaan Sistem." },
  { "en": "Apa Itu 'Separation Principle'?", "id": "Desain Kontroler Dan Observer Dapat Dipisahkan." },
  { "en": "Apa Itu 'Lyapunov Stability'?", "id": "Kriteria Matematis Untuk Stabilitas Sistem Dinamis." },
  { "en": "Apa Itu 'Jury Stability Test'?", "id": "Metode Untuk Menguji Stabilitas Sistem Diskrit." },
  { "en": "Apa Itu 'Routh-Hurwitz Stability Criterion'?", "id": "Metode Untuk Stabilitas Sistem Waktu Kontinu." },
  { "en": "Apa Itu 'Nyquist Stability Criterion'?", "id": "Metode Stabilitas Grafis Berdasarkan Respon Frekuensi." },
  { "en": "Apa Itu 'Gain Margin'?", "id": "Ukuran Stabilitas Relatif Terhadap Perubahan Penguatan." },
  { "en": "Apa Itu 'Phase Margin'?", "id": "Ukuran Stabilitas Relatif Terhadap Perubahan Fasa." },
  { "en": "Apa Itu 'Bode Plot'?", "id": "Grafik Respon Frekuensi (Magnitudo Dan Fasa)." },
  { "en": "Apa Itu 'Nichols Chart'?", "id": "Plot Respon Frekuensi Dalam Domain Gain-Phase." },
  { "en": "Apa Itu 'Nyquist Plot'?", "id": "Plot Respon Frekuensi Di Bidang Kompleks." },
  { "en": "Apa Itu 'Root Locus'?", "id": "Plot Lokasi Pole Loop Tertutup." },
  { "en": "Apa Itu 'Chebyshev's Inequality'?", "id": "Memberikan Batas Probabilitas Dalam Statistik." },
  { "en": "Apa Itu 'Cramér-Rao Bound'?", "id": "Batas Bawah Varians Estimator Tak Bias." },
  { "en": "Apa Itu 'Maximum Likelihood Estimation' (Mle)?", "id": "Metode Untuk Mengestimasi Parameter Model." },
  { "en": "Apa Itu 'Bayesian Inference'?", "id": "Metode Statistik Berdasarkan Teorema Bayes." },
  { "en": "Apa Itu 'Prior Distribution'?", "id": "Distribusi Probabilitas Sebelum Data Diamati." },
  { "en": "Apa Itu 'Posterior Distribution'?", "id": "Distribusi Probabilitas Setelah Data Diamati." },
  { "en": "Apa Itu 'Savitzky-Golay Filter'?", "id": "Menghaluskan Data Dengan Metode Least-Squares Polinomial." },
  { "en": "Keuntungan Savitzky-Golay?", "id": "Menjaga Bentuk Dan Ketinggian Puncak Sinyal." },
  { "en": "Apa Itu 'Gatekeeping Theory'?", "id": "Proses Memfilter Informasi Untuk Disebarkan Media." },
  { "en": "Apa Itu 'Selective Exposure'?", "id": "Kecenderungan Memilih Informasi Yang Sesuai Keyakinan." },
  { "en": "Apa Itu 'Echo Chamber'?", "id": "Lingkungan Di Mana Keyakinan Diperkuat Oleh Pengulangan." },
  { "en": "Apa Itu 'Cognitive Bias'?", "id": "Pola Penyimpangan Sistematis Dalam Penalaran Manusia." },
  { "en": "Apa Itu 'Confirmation Bias'?", "id": "Filter Mental Yang Mencari Bukti Yang Mendukung." },
  { "en": "Apa Itu 'Sensory Gating'?", "id": "Proses Saraf Memfilter Stimulus Lingkungan Berulang." },
  { "en": "Apa Itu 'Occam's Razor'?", "id": "Prinsip Filosofis Memilih Penjelasan Paling Sederhana." },
  { "en": "Apa Itu 'Hanlon's Razor'?", "id": "Jangan Mengasumsikan Niat Buruk Yang Cukup Dijelaskan." },
  { "en": "Apa Itu 'Higher-Order Function'?", "id": "Fungsi Yang Menerima Fungsi Lain Sebagai Argumen." },
  { "en": "Contoh Fungsi Filter Dalam Kode?", "id": "Membuat List Baru Berisi Elemen Lolos Tes." },
  { "en": "Apa Itu 'List Comprehension'?", "id": "Cara Ringkas Untuk Membuat List Berdasarkan Iterables." },
  { "en": "Apa Itu 'Reactive Programming'?", "id": "Paradigma Pemrograman Berurusan Dengan Aliran Data Asinkron." },
  { "en": "Operator 'Debounce' Dalam Rx?", "id": "Memfilter Item Yang Diikuti Item Lain Cepat." },
  { "en": "Operator 'Throttle' Dalam Rx?", "id": "Memfilter Item Yang Terlalu Cepat Berurutan." },
  { "en": "Apa Itu 'Digital Forensics Filtering'?", "id": "Mengisolasi File Relevan Berdasarkan Tanda Tangan." },
  { "en": "Apa Itu 'Steganography'?", "id": "Menyembunyikan Pesan Di Dalam File Media Lain." },
  { "en": "Bagaimana Mendeteksi Steganography?", "id": "Dengan Filter Statistik Yang Menganalisis Artefak." },
  { "en": "Apa Itu 'Synaptic Plasticity'?", "id": "Kemampuan Sinapsis Untuk Menguat Atau Melemah." },
  { "en": "Bagaimana Ini Adalah Filter?", "id": "Memfilter Dan Memprioritaskan Jalur Sinyal Saraf." },
  { "en": "Apa Itu 'Neural Adaptation'?", "id": "Penurunan Responsivitas Neuron Terhadap Stimulus Konstan." },
  { "en": "Peran 'Thalamus' Dalam Sensorik?", "id": "Bertindak Sebagai Stasiun Relay Dan Filter Informasi." },
  { "en": "Apa Itu 'Chemoreception'?", "id": "Proses Fisiologis Merespons Stimulus Kimia." },
  { "en": "Apa Itu 'Fractional Distillation'?", "id": "Memisahkan Campuran Cairan Dengan Titik Didih Berbeda." },
  { "en": "Apa Itu 'Merv Rating'?", "id": "Minimum Efficiency Reporting Value Untuk Filter Udara." },
  { "en": "Apa Arti Merv Tinggi?", "id": "Filtrasi Partikel Yang Lebih Kecil Dan Lebih Baik." },
  { "en": "Apa Itu 'Hydraulic Filter'?", "id": "Menghilangkan Kontaminan Dari Cairan Hidrolik." },
  { "en": "Apa Itu 'Beta Ratio' (β) Filter?", "id": "Ukuran Kinerja Efisiensi Penangkapan Filter Cairan." },
  { "en": "Apa Itu 'Spatial Light Modulator' (Slm)?", "id": "Perangkat Yang Memodulasi Properti Cahaya Spasial." },
  { "en": "Bagaimana Slm Adalah Filter?", "id": "Dapat Diprogram Untuk Bertindak Sebagai Filter Optik." },
  { "en": "Apa Itu 'Bragg Grating'?", "id": "Filter Optik Yang Memantulkan Panjang Gelombang Tertentu." },
  { "en": "Apa Itu 'Fiber Bragg Grating' (Fbg)?", "id": "Bragg Grating Dibuat Di Dalam Serat Optik." },
  { "en": "Apa Itu 'Etalon'?", "id": "Resonator Optik Yang Digunakan Sebagai Filter Pass-Band." },
  { "en": "Apa Itu 'Chiaroscuro' Dalam Seni?", "id": "Penggunaan Kontras Kuat Antara Terang Dan Gelap." },
  { "en": "Apa Itu 'Sfumato'?", "id": "Teknik Seni Untuk Melembutkan Transisi Antar Warna." },
  { "en": "Apa Itu 'Non-Photorealistic Rendering' (Npr)?", "id": "Gaya Grafis Komputer Yang Terlihat Seperti Lukisan." },
  { "en": "Apa Itu 'Toon Shading' (Cel Shading)?", "id": "Teknik Npr Yang Membuat Gambar Seperti Kartun." },
  { "en": "Apa Itu 'Daubechies Wavelet'?", "id": "Keluarga Wavelet Ortogonal Yang Populer." },
  { "en": "Apa Itu 'Coiflet'?", "id": "Jenis Wavelet Dengan Momen Menghilang Yang Tinggi." },
  { "en": "Apa Itu 'Symlet'?", "id": "Modifikasi Wavelet Daubechies Agar Lebih Simetris." },
  { "en": "Apa Itu 'Biorthogonal Wavelet'?", "id": "Wavelet Dengan Fungsi Dekomposisi Dan Rekonstruksi Berbeda." },
  { "en": "Apa Itu 'Fractional-N Pll'?", "id": "Pll Yang Dapat Mensintesis Frekuensi Non-Integer." },
  { "en": "Peran Filter Di Sana?", "id": "Loop Filter Kunci Untuk Stabilitas Dan Kinerja." },
  { "en": "Apa Itu 'Sigma-Delta Modulator' Dalam Pll?", "id": "Teknik Untuk Mencapai Resolusi Frekuensi Tinggi." },
  { "en": "Apa Itu 'Charge Pump'?", "id": "Sirkuit Yang Mengonversi Sinyal Logika Menjadi Arus." },
  { "en": "Fungsi Charge Pump?", "id": "Mendorong Loop Filter Dalam Sirkuit Pll." },
  { "en": "Apa Itu 'Residual Filtering' (Seismik)?", "id": "Memfilter Data Gravitasi Untuk Menekankan Anomali Lokal." },
  { "en": "Apa Itu 'Wavelength Filtering' (Seismik)?", "id": "Memisahkan Anomali Berdasarkan Ukuran Spasialnya." },
  { "en": "Apa Itu 'Information Cascade'?", "id": "Fenomena Sosial Di Mana Orang Mengikuti Tindakan Lain." },
  { "en": "Apa Itu 'Ideological Turing Test'?", "id": "Tes Di Mana Seseorang Mensimulasikan Pandangan Lawan." },
  { "en": "Apa Itu 'Epistemic Filtering'?", "id": "Proses Sosial Yang Menyaring Pengetahuan Dan Keyakinan." },
  { "en": "Apa Itu 'Median Of Medians'?", "id": "Algoritma Seleksi Dengan Kinerja Waktu Terburuk Linier." },
  { "en": "Apa Itu 'Deterministic Selection'?", "id": "Algoritma Seleksi Non-Randomized Seperti Median Of Medians." },
  { "en": "Apa Itu 'Quickselect'?", "id": "Algoritma Seleksi Mirip Quicksort, Umumnya Lebih Cepat." },
  { "en": "Apa Itu 'Introselect'?", "id": "Algoritma Seleksi Hibrida Yang Cepat Dan Terjamin." },
  { "en": "Apa Itu 'Kalman Consensus Filter'?", "id": "Filter Kalman Terdistribusi Untuk Jaringan Sensor." },
  { "en": "Apa Itu 'Active Noise Control' (Anc)?", "id": "Membatalkan Suara Dengan Menciptakan Anti-Suara." },
  { "en": "Prinsip Kerja Anc?", "id": "Menggunakan Filter Adaptif Untuk Menciptakan Sinyal Pembatalan." },
  { "en": "Apa Itu 'Feedforward Anc'?", "id": "Sistem Anc Menggunakan Mikrofon Referensi Eksternal." },
  { "en": "Apa Itu 'Feedback Anc'?", "id": "Sistem Anc Menggunakan Mikrofon Di Dekat Telinga." },
  { "en": "Apa Itu 'Hybrid Anc'?", "id": "Menggabungkan Sistem Anc Feedforward Dan Feedback." },
  { "en": "Apa Itu 'Talk-Through' Mode?", "id": "Memungkinkan Suara Luar Masuk Melalui Headphone Anc." },
  { "en": "Apa Itu 'Wind Noise Reduction'?", "id": "Filter Untuk Mengurangi Efek Angin Pada Mikrofon." },
  { "en": "Apa Itu 'Sidetone'?", "id": "Efek Mendengar Suara Sendiri Di Earpiece." },
  { "en": "Mengapa Sidetone Penting?", "id": "Membantu Pengguna Mengatur Volume Suara Mereka." },
  { "en": "Apa Itu 'Psychoacoustic Bass Enhancement'?", "id": "Menciptakan Persepsi Bass Tanpa Frekuensi Rendah." },
  { "en": "Apa Itu 'Virtual Surround Sound'?", "id": "Mensimulasikan Suara Surround Dengan Dua Speaker." },
  { "en": "Bagaimana Cara Kerjanya?", "id": "Menggunakan Filter Hrtf Untuk Memanipulasi Sinyal." },
  { "en": "Apa Itu 'Head-Related Transfer Function' (Hrtf)?", "id": "Respon Filter Telinga Manusia Terhadap Sumber Suara." },
  { "en": "Apa Itu 'Binaural Recording'?", "id": "Merekam Suara Menggunakan Mikrofon Di Kepala Dummy." },
  { "en": "Apa Itu 'Ambisonics'?", "id": "Format Audio Full-Sphere Untuk Vr/Ar." },
  { "en": "Apa Itu 'A-Format'?", "id": "Sinyal Mentah Dari Mikrofon Ambisonik Tetrahedral." },
  { "en": "Apa Itu 'B-Format'?", "id": "Representasi Suara Ambisonik Yang Terstandarisasi." },
  { "en": "Apa Itu 'Spatial Audio'?", "id": "Audio Yang Memberi Kesan Suara Dari Ruang." },
  { "en": "Apa Itu 'Object-Based Audio'?", "id": "Format Audio Seperti Dolby Atmos Atau Dts:x." },
  { "en": "Apa Itu 'Dolby A-Type Noise Reduction'?", "id": "Sistem Pengurangan Derau Analog Profesional." },
  { "en": "Apa Itu 'Dolby B/C/S'?", "id": "Sistem Pengurangan Derau Untuk Kaset Audio Konsumen." },
  { "en": "Apa Itu 'Dbx Noise Reduction'?", "id": "Sistem Pengurangan Derau Analog Kompetitor Dolby." },
  { "en": "Apa Itu 'Companding'?", "id": "Mengompresi Rentang Dinamis Sebelum, Mengembangkannya Sesudah." },
  { "en": "Apa Itu 'K-Weighting'?", "id": "Kurva Filter Untuk Mengukur Kenyaringan Siaran." },
  { "en": "Apa Itu 'A-Weighting'?", "id": "Kurva Filter Standar Untuk Mengukur Tingkat Kebisingan." },
  { "en": "Apa Itu 'C-Weighting'?", "id": "Kurva Filter Untuk Mengukur Tingkat Kebisingan Puncak." },
  { "en": "Apa Itu 'Loudness Units Full Scale' (Lufs)?", "id": "Standar Pengukuran Kenyaringan Audio Modern." },
  { "en": "Apa Itu 'True Peak'?", "id": "Tingkat Puncak Sinyal Setelah Konversi D-Ke-A." },
  { "en": "Apa Itu 'Upsampling'?", "id": "Meningkatkan Laju Sampel Sinyal Digital." },
  { "en": "Apa Itu 'Downsampling'?", "id": "Mengurangi Laju Sampel Sinyal Digital." },
  { "en": "Apa Itu 'Oversampling'?", "id": "Sampling Pada Laju Jauh Di Atas Nyquist." },
  { "en": "Keuntungan Oversampling?", "id": "Memungkinkan Penggunaan Filter Anti-Aliasing Yang Lebih Sederhana." },
  { "en": "Apa Itu 'Digital Crossover'?", "id": "Implementasi Crossover Speaker Menggunakan Dsp." },
  { "en": "Keuntungan Digital Crossover?", "id": "Fleksibilitas, Fase Linier, Dan Presisi Lebih Tinggi." },
  { "en": "Apa Itu 'Room Correction'?", "id": "Menggunakan Filter Dsp Untuk Memperbaiki Akustik Ruangan." },
  { "en": "Bagaimana Cara Kerjanya?", "id": "Mengukur Respon Ruangan Dan Menerapkan Filter Invers." },
  { "en": "Apa Itu 'Impulse Response Measurement'?", "id": "Mengukur Karakteristik Akustik Dengan Sinyal Tes." },
  { "en": "Contoh Sinyal Tes?", "id": "Maximum Length Sequence (Mls) Atau Swept Sine." },
  { "en": "Apa Itu 'Zobel Network'?", "id": "Filter Pencocokan Impedansi Awal, Filter K Konstan." },
  { "en": "Apa Itu 'M-Derived Filter'?", "id": "Modifikasi Filter K Konstan Dengan Roll-Off Tajam." },
  { "en": "Apa Itu 'Lattice Phase Equaliser'?", "id": "Filter All-Pass Awal Menggunakan Struktur Kisi." },
  { "en": "Apa Itu 'Mechanical Filter'?", "id": "Filter Menggunakan Resonansi Mekanis Untuk Selektivitas." },
  { "en": "Aplikasi Mechanical Filter?", "id": "Penerima Radio Superheterodyne Transistor High-End." },
  { "en": "Apa Itu 'Spintronic Filter'?", "id": "Filter Yang Memanipulasi Spin Elektron." },
  { "en": "Apa Itu 'Phononic Crystal'?", "id": "Material Yang Memblokir Getaran Mekanis (Fonon)." },
  { "en": "Bagaimana Phononic Crystal Bekerja?", "id": "Sebagai Filter Akustik Atau Termal." },
  { "en": "Apa Itu 'Metamaterial'?", "id": "Material Buatan Dengan Sifat Elektromagnetik Tidak Biasa." },
  { "en": "Kegunaan Metamaterial Sebagai Filter?", "id": "Filter Spasial Sempurna, Cloaking Device." },
  { "en": "Apa Itu 'Mode Filter' Dalam Optik?", "id": "Filter Yang Hanya Melewatkan Mode Spasial Tertentu." },
  { "en": "Apa Itu 'Haar Wavelet'?", "id": "Wavelet Paling Sederhana, Berbentuk Gelombang Kotak." },
  { "en": "Apa Itu 'Morlet Wavelet'?", "id": "Wavelet Kompleks Non-Ortogonal Untuk Analisis Waktu-Frekuensi." },
  { "en": "Apa Itu 'Mexican Hat Wavelet'?", "id": "Wavelet Simetris Yang Merupakan Turunan Gaussian." },
  { "en": "Apa Itu 'Wavelet Scattering Transform'?", "id": "Representasi Sinyal Stabil Terhadap Deformasi Kecil." },
  { "en": "Apa Itu 'Frame Theory'?", "id": "Generalisasi Konsep Basis Dalam Ruang Hilbert." },
  { "en": "Apa Itu 'Dictionary Learning'?", "id": "Mempelajari Representasi Jarang (Sparse) Untuk Sinyal." },
  { "en": "Apa Itu 'Sparse Coding'?", "id": "Merepresentasikan Sinyal Sebagai Kombinasi Linier Sedikit Atom." },
  { "en": "Apa Itu 'Domain Transform Filter'?", "id": "Filter Penjaga Tepi Cepat Berbasis Geodesik." },
  { "en": "Apa Itu 'Rolling Guidance Filter'?", "id": "Filter Iteratif Untuk Menghaluskan Gambar Skala Besar." },
  { "en": "Apa Itu 'Optical Flow'?", "id": "Pola Gerakan Objek Antara Frame Video." },
  { "en": "Peran Filter Dalam Optical Flow?", "id": "Filter Kalman Digunakan Untuk Menghaluskan Estimasi Gerakan." },
  { "en": "Apa Itu 'Local Tone Mapping'?", "id": "Operator Tone Mapping Yang Mempertimbangkan Piksel Sekitar." },
  { "en": "Apa Itu 'Global Tone Mapping'?", "id": "Menerapkan Kurva Yang Sama Ke Semua Piksel." },
  { "en": "Aturan 'Admissibility Of Evidence'?", "id": "Filter Hukum Untuk Bukti Yang Boleh Disajikan." },
  { "en": "Apa Itu 'Hearsay'?", "id": "Jenis Kesaksian Yang Seringkali Disaring Keluar." },
  { "en": "Apa Itu 'Ethical Filter'?", "id": "Kerangka Kerja Mental Untuk Membuat Keputusan Bermoral." },
  { "en": "Apa Itu 'Phonological Filter'?", "id": "Aturan Mental Yang Membatasi Kombinasi Suara." },
  { "en": "Apa Itu 'Grammaticality Judgment'?", "id": "Proses Mental Memfilter Kalimat Yang Tidak Benar." },
  { "en": "Apa Itu 'Association Rule Mining'?", "id": "Menemukan Hubungan Antar Variabel Dalam Data Besar." },
  { "en": "Ukuran 'Support' Dan 'Confidence'?", "id": "Filter Untuk Menemukan Aturan Yang Paling Relevan." },
  { "en": "Apa Itu 'Outlier Detection'?", "id": "Mengidentifikasi Titik Data Yang Berbeda Secara Signifikan." },
  { "en": "Apa Itu 'Local Outlier Factor' (Lof)?", "id": "Algoritma Deteksi Outlier Berbasis Kepadatan." },
  { "en": "Apa Itu 'Bag Filter'?", "id": "Filter Udara Industri Yang Menggunakan Kantong Kain." },
  { "en": "Apa Itu 'Cartridge Filter'?", "id": "Filter Cairan Atau Udara Sekali Pakai." },
  { "en": "Apa Itu 'Filter Press'?", "id": "Mesin Untuk Memisahkan Padatan Dari Cairan." },
  { "en": "Apa Itu 'Membrane Bioreactor' (Mbr)?", "id": "Proses Pengolahan Air Limbah Menggunakan Membran." },
  { "en": "Apa Itu 'Consonance' Dalam Musik?", "id": "Kombinasi Nada Yang Terdengar Stabil Dan Menyenangkan." },
  { "en": "Apa Itu 'Dissonance' Dalam Musik?", "id": "Kombinasi Nada Yang Terdengar Tegang Atau Tidak Stabil." },
  { "en": "Apa Itu 'Circle Of Fifths'?", "id": "Representasi Geometris Hubungan Antara 12 Nada." },
  { "en": "Apa Itu 'Just Intonation'?", "id": "Sistem Tuning Berdasarkan Rasio Bilangan Bulat Sederhana." },
  { "en": "Apa Itu 'Equal Temperament'?", "id": "Sistem Tuning Piano Modern Yang Membagi Oktaf." },
  { "en": "Apa Itu 'Shepard Tone'?", "id": "Ilusi Auditori Nada Yang Terus Naik Turun." },
  { "en": "Bagaimana Shepard Tone Dibuat?", "id": "Dengan Filter Bank Yang Memudarkan Oktaf." },
  { "en": "Apa Itu 'Constant-Q Transform' (Cqt)?", "id": "Transformasi Waktu-Frekuensi Dengan Resolusi Logaritmik." },
  { "en": "Aplikasi Cqt?", "id": "Analisis Sinyal Musik, Di Mana Nada Terdistribusi Logaritmik." },
  { "en": "Apa Itu 'Chroma Features'?", "id": "Representasi Energi Musik Di Seluruh 12 Kelas Nada." },
  { "en": "Apa Itu 'Singular Spectrum Analysis' (Ssa)?", "id": "Teknik Untuk Dekomposisi Runtun Waktu." },
  { "en": "Apa Itu 'Information Field Filter' (Iff)?", "id": "Varian Terdistribusi Dari Information Filter Kalman." },
  { "en": "Apa Itu 'Decentralized Data Fusion'?", "id": "Menggabungkan Data Sensor Tanpa Titik Pusat." },
  { "en": "Apa Itu 'Fuzzy Logic Controller'?", "id": "Sistem Kontrol Berdasarkan Logika 'Derajat Kebenaran'." },
  { "en": "Apa Itu 'Defuzzification'?", "id": "Mengonversi Himpunan Fuzzy Kembali Menjadi Nilai Crisp." },
  { "en": "Apa Itu 'Neuro-Fuzzy System'?", "id": "Menggabungkan Jaringan Saraf Tiruan Dan Logika Fuzzy." },
  { "en": "Apa Itu 'Self-Organizing Map' (Som)?", "id": "Jenis Jaringan Saraf Untuk Visualisasi Data." },
  { "en": "Apa Itu 'Generative Adversarial Network' (Gan)?", "id": "Arsitektur Pembelajaran Mesin Dengan Dua Jaringan Saraf." },
  { "en": "Apa Itu 'Discriminator' Dalam Gan?", "id": "Jaringan Yang Memfilter Antara Data Asli Palsu." },
  { "en": "Apa Itu 'Autocorrelation Matrix'?", "id": "Matriks Yang Elemennya Adalah Autokorelasi." },
  { "en": "Apa Itu 'Toeplitz Matrix'?", "id": "Matriks Dengan Elemen Konstan Di Setiap Diagonal." },
  { "en": "Mengapa Matriks Toeplitz Penting?", "id": "Matriks Autokorelasi Sinyal Wss Adalah Toeplitz." },
  { "en": "Apa Itu 'Levinson-Durbin Algorithm'?", "id": "Algoritma Cepat Untuk Memecahkan Persamaan Yule-Walker." },
  { "en": "Apa Itu 'Schur-Cohn Test'?", "id": "Metode Untuk Menguji Apakah Nol Polinomial." },
  { "en": "Apa Itu 'Positive-Real Function'?", "id": "Fungsi Kompleks Yang Relevan Dalam Teori Sirkuit." },
  { "en": "Apa Itu 'Bounded-Real Function'?", "id": "Fungsi Yang Terkait Dengan Filter Pasif." },
  { "en": "Apa Itu 'Passive Circuit Synthesis'?", "id": "Merancang Sirkuit Pasif Dari Fungsi Matematis." },
  { "en": "Apa Itu 'Darlington Synthesis'?", "id": "Metode Untuk Mensintesis Jaringan Lossless Dua Port." },
  { "en": "Apa Itu 'Brune Synthesis'?", "id": "Prosedur Untuk Mensintesis Impedansi Rlc Pasif." },
  { "en": "Apa Itu 'Image Parameters'?", "id": "Metode Desain Filter Awal Berbasis Impedansi Gambar." },
  { "en": "Apa Itu 'Scattering Matrix' (S-Matrix)?", "id": "Mendeskripsikan Perilaku Jaringan Gelombang Radio." },
  { "en": "Apa Itu 'Transfer Matrix' (Abcd Matrix)?", "id": "Menghubungkan Tegangan Dan Arus Di Port Jaringan." },
  { "en": "Apa Itu 'Smith Chart'?", "id": "Alat Grafis Untuk Analisis Sirkuit Rf." },
  { "en": "Apa Itu 'Noise Temperature'?", "id": "Ukuran Kepadatan Daya Derau Suatu Sumber." },
  { "en": "Apa Itu 'Noise Floor'?", "id": "Ukuran Total Derau Dalam Sistem Pengukuran." },
  { "en": "Apa Itu 'Phase Noise'?", "id": "Fluktuasi Acak Dalam Fasa Sebuah Osilator." },
  { "en": "Apa Itu 'Allan Variance'?", "id": "Ukuran Stabilitas Frekuensi Dalam Osilator." },
  { "en": "Apa Itu 'Jitter'?", "id": "Penyimpangan Dari Periodisitas Sinyal Sebenarnya." },
  { "en": "Apa Itu 'Period Jitter'?", "id": "Variasi Dalam Durasi Satu Siklus." },
  { "en": "Apa Itu 'Cycle-To-Cycle Jitter'?", "id": "Variasi Periode Antara Siklus Yang Berurutan." },
  { "en": "Apa Itu 'Phase Jitter'?", "id": "Integral Dari Phase Noise Dalam Bandwidth Tertentu." },
  { "en": "Apa Itu 'Clock Recovery'?", "id": "Mengekstrak Sinyal Clock Dari Aliran Data." },
  { "en": "Apa Itu 'Elastic Buffer'?", "id": "Penyangga Memori Untuk Mengakomodasi Jitter." },
  { "en": "Apa Itu 'Glitches'?", "id": "Transisi Palsu Sesaat Dalam Sinyal Digital." },
  { "en": "Apa Itu 'Hazard' Dalam Logika?", "id": "Penyebab Potensial Glitch Akibat Penundaan Sirkuit." },
  { "en": "Apa Itu 'Logic Synthesis'?", "id": "Proses Menghasilkan Implementasi Rangkaian Logika." },
  { "en": "Apa Itu 'Technology Mapping'?", "id": "Memetakan Desain Logika Ke Sel Pustaka Spesifik." },
  { "en": "Apa Itu 'Formal Verification'?", "id": "Membuktikan Kebenaran Desain Sirkuit Secara Matematis." },
  { "en": "Apa Itu 'Model Checking'?", "id": "Teknik Verifikasi Formal Untuk Sistem Keadaan Terbatas." },
  { "en": "Apa Itu 'Equivalence Checking'?", "id": "Memverifikasi Apakah Dua Representasi Sirkuit Setara." },
  { "en": "Apa Itu 'Design For Test' (Dft)?", "id": "Metodologi Desain Yang Membuat Pengujian Lebih Mudah." },
  { "en": "Apa Itu 'Scan Chain'?", "id": "Teknik Dft Yang Menghubungkan Flip-Flop." },
  { "en": "Apa Itu 'Built-In Self-Test' (Bist)?", "id": "Sirkuit Yang Memungkinkan Chip Menguji Dirinya Sendiri." },
  { "en": "Apa Itu 'Automatic Test Pattern Generation' (Atpg)?", "id": "Menghasilkan Vektor Tes Untuk Sirkuit Digital." },
  { "en": "Apa Itu 'Fault Model'?", "id": "Model Cacat Fisik Untuk Tujuan Pengujian." },
  { "en": "Contoh Fault Model?", "id": "Model 'Stuck-At-0' Dan 'Stuck-At-1'." },
  { "en": "Apa Itu 'Boundary Scan' (Jtag)?", "id": "Standar Untuk Menguji Interkoneksi Pada Pcb." },
  { "en": "Apa Itu 'Sieve Of Eratosthenes'?", "id": "Algoritma Kuno Untuk Menemukan Bilangan Prima." },
  { "en": "Bagaimana Ini Adalah Filter?", "id": "Secara Iteratif Menyaring Kelipatan Bilangan." },
  { "en": "Apa Itu 'Ultrafilter' Dalam Matematika?", "id": "Jenis Himpunan Bagian Maksimal Tertentu." },
  { "en": "Apa Itu 'Attention Mechanism' Di Ai?", "id": "Memfilter Dan Membobot Informasi Input Paling Relevan." },
  { "en": "Apa Itu 'Dropout' Dalam Jaringan Saraf?", "id": "Teknik Regularisasi Yang Menonaktifkan Neuron Secara Acak." },
  { "en": "Apa Itu 'Adversarial Example'?", "id": "Input Yang Direkayasa Untuk Menipu Model Ai." },
  { "en": "Apa Itu 'Neural Style Transfer'?", "id": "Menerapkan Gaya Artistik Satu Gambar Ke Gambar Lain." },
  { "en": "Bagaimana Cara Kerjanya?", "id": "Memfilter Dan Mencocokkan Statistik Fitur Cnn." },
  { "en": "Apa Itu 'Quantum Error Correction'?", "id": "Melindungi Informasi Kuantum Dari Kesalahan (Decoherence)." },
  { "en": "Apa Itu 'Decoherence'?", "id": "Hilangnya Sifat Kuantum Akibat Interaksi Lingkungan." },
  { "en": "Filter 'Cosmic Microwave Background' (Cmb)?", "id": "Memfilter Emisi Latar Depan Untuk Mengisolasi Sinyal." },
  { "en": "Filter 'Gravitational Wave'?", "id": "Menggunakan Filter Matched Untuk Mendeteksi Sinyal Lemah." },
  { "en": "Apa Itu 'Ligo'?", "id": "Observatorium Gelombang Gravitasi Laser Interferometer." },
  { "en": "Apa Itu 'Sieving' Dalam Industri?", "id": "Memisahkan Partikel Berdasarkan Ukuran Menggunakan Ayakan." },
  { "en": "Apa Itu 'Screening'?", "id": "Istilah Serupa Untuk Pemisahan Ukuran Partikel." },
  { "en": "Filtrasi Dalam Produksi Bir?", "id": "Menghilangkan Ragi Dan Protein Untuk Kejernihan." },
  { "en": "Apa Itu 'Chill Haze'?", "id": "Kekeruhan Dalam Bir Dingin Yang Dapat Difilter." },
  { "en": "Apa Itu 'Pharmaceutical Filtration'?", "id": "Proses Kritis Untuk Menjamin Sterilitas Produk." },
  { "en": "Apa Itu 'Percolation'?", "id": "Gerakan Dan Filtrasi Cairan Melalui Material Berpori." },
  { "en": "Bagaimana Tanah Memfilter Air?", "id": "Menghilangkan Kontaminan Secara Fisik, Kimia, Dan Biologis." },
  { "en": "Apa Itu 'Bureaucracy' Sebagai Filter?", "id": "Struktur Organisasi Yang Memperlambat Aliran Informasi." },
  { "en": "Apa Itu 'Groupthink'?", "id": "Mode Berpikir Yang Memfilter Pandangan Berbeda." },
  { "en": "Siapa 'Harry Nyquist'?", "id": "Pelopor Teori Informasi Dan Stabilitas Sistem." },
  { "en": "Siapa 'Claude Shannon'?", "id": "Bapak Teori Informasi, Mengembangkan Teori Sampling." },
  { "en": "Siapa 'Hendrik Bode'?", "id": "Mengembangkan Metode Analisis Stabilitas (Bode Plot)." },
  { "en": "Siapa 'Rudolf Kálmán'?", "id": "Penemu Filter Kalman Yang Revolusioner." },
  { "en": "Apa Itu 'Filter Design Software'?", "id": "Perangkat Lunak Untuk Merancang Dan Menganalisis Filter." },
  { "en": "Contoh Perangkat Lunak Desain Filter?", "id": "Matlab, Python (Scipy), Awr, Ads." },
  { "en": "Trade-Off Utama Fir Vs Iir?", "id": "Fase Linier (Fir) Vs Efisiensi Komputasi (Iir)." },
  { "en": "Apa Itu 'Filter Taps'?", "id": "Koefisien Dan Penundaan Dalam Sebuah Filter Fir." },
  { "en": "Apa Itu 'Group Delay Variation'?", "id": "Ukuran Seberapa Non-Linier Fasa Sebuah Filter." },
  { "en": "Apa Itu 'Phase Distortion'?", "id": "Perubahan Bentuk Gelombang Akibat Respon Fasa Non-Linier." },
  { "en": "Apa Itu 'Amplitude Distortion'?", "id": "Perubahan Bentuk Gelombang Akibat Respon Amplitudo." },
  { "en": "Apa Itu 'Harmonic Distortion'?", "id": "Munculnya Harmonik Yang Tidak Ada Di Sinyal Asli." },
  { "en": "Apa Itu 'Intermodulation Distortion' (Imd)?", "id": "Munculnya Frekuensi Baru Dari Campuran Dua Sinyal." },
  { "en": "Apa Itu 'Total Harmonic Distortion' (Thd)?", "id": "Ukuran Total Distorsi Harmonik Suatu Sistem." },
  { "en": "Apa Itu 'Ringing Artifact'?", "id": "Osilasi Dekat Tepi Tajam Akibat Filter Tajam." },
  { "en": "Filter Mana Yang Rentan Ringing?", "id": "Filter Fir Dengan Jendela Persegi (Rectangular)." },
  { "en": "Apa Itu 'Pre-Ringing'?", "id": "Ringing Yang Muncul Sebelum Transien (Non-Causal)." },
  { "en": "Apa Itu 'Post-Ringing'?", "id": "Ringing Yang Muncul Setelah Transien." },
  { "en": "Apa Itu 'Signal Averaging'?", "id": "Mengurangi Derau Acak Dengan Merata-ratakan Banyak Pengukuran." },
  { "en": "Kapan Signal Averaging Efektif?", "id": "Ketika Sinyal Sinkron Dan Derau Tidak Korelasi." },
  { "en": "Apa Itu 'Lock-In Recovery'?", "id": "Teknik Pemulihan Sinyal Menggunakan Lock-In Amplifier." },
  { "en": "Apa Itu 'Damping'?", "id": "Efek Yang Mengurangi Amplitudo Osilasi." },
  { "en": "Sistem 'Underdamped'?", "id": "Sistem Yang Berosilasi Sebelum Mencapai Keseimbangan." },
  { "en": "Sistem 'Overdamped'?", "id": "Sistem Yang Kembali Ke Keseimbangan Perlahan." },
  { "en": "Sistem 'Critically Damped'?", "id": "Respon Tercepat Tanpa Melakukan Osilasi Sama Sekali." },
  { "en": "Apa Itu 'Step Response'?", "id": "Output Sistem Ketika Diberi Input Langkah." },
  { "en": "Apa Itu 'Rise Time'?", "id": "Waktu Yang Dibutuhkan Sinyal Naik Antar Level." },
  { "en": "Apa Itu 'Overshoot'?", "id": "Seberapa Jauh Sinyal Melebihi Nilai Akhirnya." },
  { "en": "Apa Itu 'Settling Time'?", "id": "Waktu Yang Dibutuhkan Sinyal Untuk Stabil." },
  { "en": "Apa Itu 'Decibel' (Db)?", "id": "Satuan Logaritmik Untuk Mengukur Rasio Daya." },
  { "en": "Apa Itu 'Neper'?", "id": "Satuan Logaritmik Lain Yang Mirip Dengan Decibel." },
  { "en": "Apa Itu 'Octave'?", "id": "Interval Frekuensi Di Mana Frekuensi Berlipat Ganda." },
  { "en": "Apa Itu 'Decade'?", "id": "Interval Frekuensi Dengan Faktor Sepuluh." },
  { "en": "Apa Itu 'White Box Model'?", "id": "Model Di Mana Struktur Internal Diketahui Sepenuhnya." },
  { "en": "Apa Itu 'Black Box Model'?", "id": "Model Di Mana Hanya Input-Output Yang Diketahui." },
  { "en": "Apa Itu 'Grey Box Model'?", "id": "Model Dengan Pengetahuan Internal Sebagian." },
  { "en": "Apa Itu 'De-Noising Autoencoder'?", "id": "Jaringan Saraf Dilatih Untuk Merekonstruksi Input Bersih." },
  { "en": "Apa Itu 'Manifold Learning'?", "id": "Teknik Pengurangan Dimensi Non-Linier." },
  { "en": "Apa Itu 'T-Sne'?", "id": "Algoritma Populer Untuk Visualisasi Data Berdimensi Tinggi." },
  { "en": "Apa Itu 'Intrinsic Dimension'?", "id": "Jumlah Derajat Kebebasan Sebenarnya Dalam Data." },
  { "en": "Apa Itu 'Johnson Noise'?", "id": "Nama Lain Untuk Derau Termal Elektronik." },
  { "en": "Apa Itu 'Barkhausen Noise'?", "id": "Derau Dalam Material Feromagnetik Selama Magnetisasi." },
  { "en": "Apa Itu 'Burst Noise' (Popcorn Noise)?", "id": "Transisi Tiba-Tiba Antara Level Tegangan." },
  { "en": "Apa Itu 'Avalanche Noise'?", "id": "Derau Yang Dihasilkan Dalam Semikonduktor." },
  { "en": "Apa Itu 'Equipartition Theorem'?", "id": "Menghubungkan Suhu Sistem Dengan Energi Rata-Ratanya." },
  { "en": "Apa Itu 'Laplace Transform'?", "id": "Generalisasi Transformasi Fourier Untuk Sistem." },
  { "en": "Kapan Menggunakan Laplace Vs Fourier?", "id": "Laplace Untuk Analisis Stabilitas, Fourier Untuk Sinyal." },
  { "en": "Apa Itu 'Residue' Dalam Analisis Kompleks?", "id": "Angka Kompleks Yang Terkait Dengan Singularitas." },
  { "en": "Kegunaan Residue?", "id": "Menghitung Transformasi Invers Dan Integral Kompleks." },
  { "en": "Apa Itu 'Analytic Signal'?", "id": "Sinyal Bernilai Kompleks Tanpa Frekuensi Negatif." },
  { "en": "Bagaimana Membuat Sinyal Analitik?", "id": "Menggunakan Transformasi Hilbert Untuk Bagian Imajiner." },
  { "en": "Apa Itu 'Instantaneous Frequency'?", "id": "Frekuensi Sinyal Pada Satu Titik Waktu." },
  { "en": "Bagaimana Menghitungnya?", "id": "Sebagai Turunan Waktu Dari Fasa Sinyal Analitik." },
  { "en": "Apa Itu 'Lossy Compression'?", "id": "Kompresi Data Yang Membuang Beberapa Informasi." },
  { "en": "Apa Itu 'Lossless Compression'?", "id": "Kompresi Yang Memungkinkan Rekonstruksi Data Sempurna." },
  { "en": "Apa Itu 'Quantization'?", "id": "Proses Memetakan Nilai Kontinu Ke Nilai Diskrit." },
  { "en": "Apa Itu 'Vector Quantization' (Vq)?", "id": "Kuantisasi Blok Data (Vektor) Sekaligus." },
  { "en": "Apa Itu 'Entropy Coding'?", "id": "Metode Kompresi Lossless (Huffman, Arithmetic)." },
  { "en": "Apa Itu 'Run-Length Encoding' (Rle)?", "id": "Kompresi Data Dengan Menyimpan Data Berulang." },
  { "en": "Apa Itu 'Perceptual Coding'?", "id": "Kompresi Lossy Berdasarkan Keterbatasan Persepsi Manusia." },
  { "en": "Apa Itu 'Masking Threshold'?", "id": "Level Di Mana Suara Menjadi Tidak Terdengar." },
  { "en": "Apa Itu 'Bitrate'?", "id": "Jumlah Bit Yang Diproses Per Satuan Waktu." },
  { "en": "Apa Itu 'Variable Bitrate' (Vbr)?", "id": "Bitrate Berubah Sesuai Kompleksitas Konten." },
  { "en": "Apa Itu 'Constant Bitrate' (Cbr)?", "id": "Bitrate Tetap Sama Terlepas Dari Konten." },
  { "en": "Apa Itu 'Digital Rights Management' (Drm)?", "id": "Teknologi Kontrol Akses Untuk Media Digital." },
  { "en": "Apa Itu 'A/B Testing'?", "id": "Membandingkan Dua Versi Untuk Menentukan Yang Terbaik." },
  { "en": "Apa Itu 'Cohort Analysis'?", "id": "Menganalisis Perilaku Kelompok Pengguna Seiring Waktu." },
  { "en": "Apa Itu 'Funnel Analysis'?", "id": "Menganalisis Langkah-Langkah Pengguna Menuju Tujuan." },
  { "en": "Apa Itu 'Survivorship Bias'?", "id": "Kesalahan Logis Fokus Pada 'Pemenang'." },
  { "en": "Apa Itu 'Cherry Picking'?", "id": "Memilih Data Yang Mendukung Argumen." },
  { "en": "Apa Itu 'Correlation Does Not Imply Causation'?", "id": "Prinsip Dasar Dalam Analisis Data." },
  { "en": "Apa Itu 'P-Value'?", "id": "Ukuran Signifikansi Statistik Dalam Pengujian Hipotesis." },
  { "en": "Apa Itu 'Confidence Interval'?", "id": "Rentang Estimasi Untuk Parameter Yang Tidak Diketahui." },
  { "en": "Apa Itu 'Regression Analysis'?", "id": "Memodelkan Hubungan Antara Variabel Dependen Dan Independen." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
