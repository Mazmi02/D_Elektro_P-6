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


  { "en": "Apa Itu Antarmuka Pengguna Percakapan (CUI)?", "id": "Antarmuka Berbasis Teks Atau Suara (Chatbot)." },
  { "en": "Apa Itu Kecerdasan Buatan?", "id": "Cabang Ilmu Komputer Membuat Mesin Cerdas." },
  { "en": "Apa Itu Pembelajaran Mesin?", "id": "Subset AI Yang Belajar Dari Data." },
  { "en": "Apa Itu Pembelajaran Mendalam (Deep Learning)?", "id": "Subset Pembelajaran Mesin Menggunakan Jaringan Saraf." },
  { "en": "Apa Itu Jaringan Saraf Tiruan?", "id": "Model Komputasi Terinspirasi Struktur Otak." },
  { "en": "Apa Itu Klasifikasi?", "id": "Tugas Memprediksi Label Kategori." },
  { "en": "Apa Itu Regresi?", "id": "Tugas Memprediksi Nilai Numerik Kontinu." },
  { "en": "Apa Itu Clustering?", "id": "Tugas Mengelompokkan Data Serupa." },
  { "en": "Apa Itu Visi Komputer?", "id": "AI Memahami, Menginterpretasi Gambar, Video." },
  { "en": "Apa Itu Pemrosesan Bahasa Alami (NLP)?", "id": "AI Memahami Bahasa Manusia." },
  { "en": "Apa Itu Robotika?", "id": "Ilmu Desain, Konstruksi, Operasi Robot." },
  { "en": "Apa Itu Sistem Tertanam?", "id": "Sistem Komputer Dengan Fungsi Khusus." },
  { "en": "Apa Itu Internet of Things (IoT)?", "id": "Jaringan Perangkat Fisik Saling Terhubung." },
  { "en": "Apa Itu Komputasi Awan?", "id": "Menyediakan Layanan Komputasi Melalui Internet." },
  { "en": "Apa Itu Big Data?", "id": "Kumpulan Data Sangat Besar, Kompleks." },
  { "en": "Apa Itu Blockchain?", "id": "Buku Besar Digital Terdistribusi." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Komputasi Menggunakan Fenomena Mekanika Kuantum." },
  { "en": "Apa Itu Qubit?", "id": "Unit Dasar Informasi Kuantum." },
  { "en": "Apa Itu Keamanan Siber?", "id": "Praktik Melindungi Sistem Dari Serangan." },
  { "en": "Apa Itu Enkripsi?", "id": "Mengubah Data Menjadi Kode Rahasia." },
  { "en": "Apa Itu Rekayasa Perangkat Lunak?", "id": "Disiplin Rekayasa Pengembangan Perangkat Lunak." },
  { "en": "Apa Itu Metodologi Agile?", "id": "Pendekatan Pengembangan Perangkat Lunak Iteratif." },
  { "en": "Apa Itu DevOps?", "id": "Kultur Menggabungkan Pengembangan Dan Operasi." },
  { "en": "Apa Itu Database?", "id": "Kumpulan Data Terstruktur Secara Elektronik." },
  { "en": "Apa Itu SQL (Structured Query Language)?", "id": "Bahasa Standar Untuk Database Relasional." },
  { "en": "Apa Itu Jaringan Komputer?", "id": "Dua Atau Lebih Komputer Saling Terhubung." },
  { "en": "Apa Itu Protokol TCP/IP?", "id": "Kumpulan Protokol Inti Dari Internet." },
  { "en": "Apa Itu Sistem Operasi?", "id": "Perangkat Lunak Pengelola Perangkat Keras." },
  { "en": "Apa Itu Algoritma?", "id": "Langkah-langkah Untuk Menyelesaikan Suatu Masalah." },
  { "en": "Apa Itu Struktur Data?", "id": "Cara Mengorganisir Data Di Komputer." },
  { "en": "Apa Itu Elektronika?", "id": "Ilmu Mengontrol Aliran Partikel Elektron." },
  { "en": "Apa Itu Semikonduktor?", "id": "Material Antara Konduktor Dan Isolator." },
  { "en": "Apa Itu Transistor?", "id": "Perangkat Semikonduktor Menguatkan, Mengalihkan Sinyal." },
  { "en": "Apa Itu Sirkuit Terpadu?", "id": "Satu Set Sirkuit Elektronik Pada Chip." },
  { "en": "Apa Itu Hukum Ohm?", "id": "Hubungan Antara Tegangan, Arus, Resistansi." },
  { "en": "Apa Itu Kapasitor?", "id": "Komponen Penyimpan Energi Medan Listrik." },
  { "en": "Apa Itu Induktor?", "id": "Komponen Penyimpan Energi Medan Magnet." },
  { "en": "Apa Itu Elektronika Daya?", "id": "Kontrol Dan Konversi Daya Listrik." },
  { "en": "Apa Itu Penyearah (Rectifier)?", "id": "Mengubah Arus Bolak-Balik Menjadi Arus Searah." },
  { "en": "Apa Itu Inverter?", "id": "Mengubah Arus Searah Menjadi Arus Bolak-Balik." },
  { "en": "Apa Itu Sistem Tenaga?", "id": "Pembangkitan, Transmisi, Distribusi Tenaga Listrik." },
  { "en": "Apa Itu Energi Terbarukan?", "id": "Energi Dari Sumber Daya Alam Berkelanjutan." },
  { "en": "Apa Itu Smart Grid?", "id": "Jaringan Listrik Dengan Teknologi Informasi." },
  { "en": "Apa Itu Optik?", "id": "Cabang Fisika Mempelajari Perilaku Cahaya." },
  { "en": "Apa Itu Laser?", "id": "Sumber Cahaya Koheren, Monokromatik." },
  { "en": "Apa Itu Fotonika?", "id": "Teknologi Menghasilkan Dan Memanipulasi Foton." },
  { "en": "Apa Itu Termodinamika?", "id": "Studi Panas, Kerja, Dan Energi." },
  { "en": "Apa Itu Entropi?", "id": "Ukuran Ketidakteraturan Dalam Suatu Sistem." },
  { "en": "Apa Itu Mekanika Fluida?", "id": "Studi Fluida (Cairan Dan Gas)." },
  { "en": "Apa Itu Ilmu Material?", "id": "Mempelajari Hubungan Struktur-Sifat Material." },
  { "en": "Apa Itu Nanoteknologi?", "id": "Manipulasi Materi Pada Skala Nanometer." },
  { "en": "Apa Itu Teori Relativitas?", "id": "Teori Fisika Mengenai Ruang Dan Waktu." },
  { "en": "Apa Itu Mekanika Kuantum?", "id": "Teori Fisika Di Tingkat Atom." },
  { "en": "Apa Itu Fisika Partikel?", "id": "Studi Partikel Elementer Dan Interaksinya." },
  { "en": "Apa Itu Astrofisika?", "id": "Cabang Astronomi Menerapkan Hukum Fisika." },
  { "en": "Apa Itu Kosmologi?", "id": "Studi Asal Usul, Evolusi Alam Semesta." },
  { "en": "Apa Itu Geofisika?", "id": "Studi Fisika Bumi." },
  { "en": "Apa Itu Biokimia?", "id": "Studi Proses Kimia Dalam Organisme." },
  { "en": "Apa Itu Genetika?", "id": "Studi Gen, Pewarisan Sifat, Variasi." },
  { "en": "Apa Itu Bioinformatika?", "id": "Menggunakan Komputasi Untuk Menganalisis Data Biologis." },
  { "en": "Apa Itu Rekayasa Genetika?", "id": "Manipulasi Langsung Gen Suatu Organisme." },
  { "en": "Apa Itu Ekologi?", "id": "Studi Interaksi Organisme Dengan Lingkungannya." },
  { "en": "Apa Itu Ilmu Lingkungan?", "id": "Studi Interaksi Antara Manusia, Lingkungan." },
  { "en": "Apa Itu Meteorologi?", "id": "Ilmu Atmosfer Dan Peramalan Cuaca." },
  { "en": "Apa Itu Klimatologi?", "id": "Studi Iklim Jangka Panjang." },
  { "en": "Apa Itu Oseanografi?", "id": "Studi Ilmiah Tentang Lautan." },
  { "en": "Apa Itu Geologi?", "id": "Ilmu Tentang Bumi Fisik, Sejarahnya." },
  { "en": "Apa Itu Tektonika Lempeng?", "id": "Teori Pergerakan Lempeng Litosfer Bumi." },
  { "en": "Apa Itu Seismologi?", "id": "Studi Ilmiah Gempa Bumi." },
  { "en": "Apa Itu Vulkanologi?", "id": "Studi Gunung Berapi, Lava, Magma." },
  { "en": "Apa Itu Kimia Analitik?", "id": "Studi Pemisahan, Identifikasi, Kuantifikasi Materi." },
  { "en": "Apa Itu Spektroskopi?", "id": "Studi Interaksi Materi, Radiasi Elektromagnetik." },
  { "en": "Apa Itu Kromatografi?", "id": "Teknik Pemisahan Campuran." },
  { "en": "Apa Itu Kimia Anorganik?", "id": "Studi Senyawa Anorganik." },
  { "en": "Apa Itu Kimia Organik?", "id": "Studi Senyawa Berbasis Karbon." },
  { "en": "Apa Itu Kimia Fisik?", "id": "Studi Fenomena Makroskopis, Atomik." },
  { "en": "Apa Itu Elektrokimia?", "id": "Hubungan Listrik Dengan Reaksi Kimia." },
  { "en": "Apa Itu Matematika Murni?", "id": "Studi Konsep Matematika Independen." },
  { "en": "Apa Itu Matematika Terapan?", "id": "Aplikasi Matematika Untuk Memecahkan Masalah." },
  { "en": "Apa Itu Aljabar?", "id": "Studi Simbol Matematika Dan Aturannya." },
  { "en": "Apa Itu Geometri?", "id": "Studi Bentuk, Ukuran, Posisi Gambar." },
  { "en": "Apa Itu Kalkulus?", "id": "Studi Matematis Perubahan Berkelanjutan." },
  { "en": "Apa Itu Statistik?", "id": "Ilmu Pengumpulan, Analisis, Interpretasi Data." },
  { "en": "Apa Itu Probabilitas?", "id": "Ukuran Kemungkinan Terjadinya Suatu Peristiwa." },
  { "en": "Apa Itu Logika Matematika?", "id": "Studi Penalaran Formal Dalam Matematika." },
  { "en": "Apa Itu Teori Bilangan?", "id": "Studi Bilangan Bulat Dan Sifat-sifatnya." },
  { "en": "Apa Itu Topologi?", "id": "Studi Sifat Ruang Yang Dipertahankan." },
  { "en": "Apa Itu Analisis Kompleks?", "id": "Mempelajari Fungsi Dengan Variabel Kompleks." },
  { "en": "Apa Itu Analisis Fungsional?", "id": "Cabang Analisis Matematis." },
  { "en": "Apa Itu Persamaan Diferensial?", "id": "Persamaan Matematis Untuk Fungsi Tidak Dikenal." },
  { "en": "Apa Itu Analisis Numerik?", "id": "Studi Algoritma Untuk Aproksimasi Numerik." },
  { "en": "Apa Itu Optimisasi Matematis?", "id": "Pemilihan Elemen Terbaik Dari Sekumpulan." },
  { "en": "Apa Itu Kriptografi?", "id": "Praktik Dan Studi Teknik Komunikasi Aman." },
  { "en": "Apa Itu Teori Kode?", "id": "Studi Sifat Kode, Efisiensinya." },
  { "en": "Apa Itu Teori Informasi?", "id": "Studi Kuantifikasi Informasi Digital." },
  { "en": "Apa Itu Ilmu Komputer?", "id": "Studi Komputasi, Otomasi, Informasi." },
  { "en": "Apa Itu Teori Komputasi?", "id": "Mempelajari Apa Yang Dapat Dihitung." },
  { "en": "Apa Itu Teori Kompleksitas?", "id": "Mempelajari Sumber Daya Yang Dibutuhkan." },
  { "en": "Apa Itu Desain Algoritma?", "id": "Metode Konstruksi Algoritma Efisien." },
  { "en": "Apa Itu Bahasa Pemrograman?", "id": "Bahasa Formal Untuk Berkomunikasi Dengan Komputer." },
  { "en": "Apa Itu Struktur Data?", "id": "Organisasi, Manajemen, Penyimpanan Data." },
  { "en": "Apa Itu Rekayasa Perangkat Lunak?", "id": "Pendekatan Sistematis Pengembangan Perangkat Lunak." },
  { "en": "Apa Itu Arsitektur Komputer?", "id": "Desain Fungsional Sistem Komputer." },
  { "en": "Apa Itu Sistem Operasi?", "id": "Perangkat Lunak Sistem Pengelola Perangkat Keras." },
  { "en": "Apa Itu Jaringan Komputer?", "id": "Sekelompok Komputer Yang Saling Terhubung." },
  { "en": "Apa Itu Grafika Komputer?", "id": "Bidang Menghasilkan Gambar Dengan Komputer." },
  { "en": "Apa Itu Kecerdasan Buatan?", "id": "Kecerdasan Yang Ditunjukkan Oleh Mesin." },
  { "en": "Apa Itu Analisis Fourier?", "id": "Menguraikan Sinyal Menjadi Komponen Frekuensi Sinusoidal." },
  { "en": "Apa Itu Deret Fourier?", "id": "Representasi Sinyal Periodik Sebagai Jumlah Sinusoida." },
  { "en": "Apa Itu Transformasi Fourier?", "id": "Representasi Sinyal Non-periodik Dalam Domain Frekuensi." },
  { "en": "Apa Itu Domain Waktu?", "id": "Representasi Sinyal Sebagai Fungsi Dari Waktu." },
  { "en": "Apa Itu Domain Frekuensi?", "id": "Representasi Sinyal Sebagai Fungsi Dari Frekuensi." },
  { "en": "Apa Itu Spektrum Sinyal?", "id": "Plot Amplitudo Atau Fasa Vs Frekuensi." },
  { "en": "Apa Itu Sinyal Periodik?", "id": "Sinyal Yang Berulang Dalam Interval Waktu." },
  { "en": "Apa Itu Sinyal Aperiodik (Non-periodik)?", "id": "Sinyal Yang Tidak Memiliki Pola Berulang." },
  { "en": "Apa Itu Frekuensi Fundamental?", "id": "Frekuensi Terendah Dari Sinyal Periodik." },
  { "en": "Apa Itu Harmonik?", "id": "Kelipatan Bilangan Bulat Dari Frekuensi Fundamental." },
  { "en": "Apa Itu Simetri Gelombang Genap?", "id": "Fungsi Di Mana f(t) = f(-t)." },
  { "en": "Apa Itu Simetri Gelombang Ganjil?", "id": "Fungsi Di Mana f(t) = -f(-t)." },
  { "en": "Apa Itu Simetri Setengah Gelombang?", "id": "Setengah Siklus Adalah Inversi Dari Lainnya." },
  { "en": "Apa Itu Koefisien Fourier?", "id": "Amplitudo Komponen Sinusoidal Dalam Deret Fourier." },
  { "en": "Apa Itu Discrete Fourier Transform (DFT)?", "id": "Transformasi Fourier Untuk Sinyal Waktu Diskret." },
  { "en": "Apa Itu Fast Fourier Transform (FFT)?", "id": "Algoritma Efisien Untuk Menghitung DFT." },
  { "en": "Apa Itu Kebocoran Spektral (Spectral Leakage)?", "id": "Penyebaran Energi Ke Frekuensi Yang Berdekatan." },
  { "en": "Apa Penyebab Kebocoran Spektral?", "id": "Pemotongan Sinyal Yang Tidak Periodik Sempurna." },
  { "en": "Apa Itu Fungsi Jendela (Windowing)?", "id": "Mengurangi Efek Kebocoran Spektral." },
  { "en": "Apa Itu Transformasi Laplace?", "id": "Generalisasi Transformasi Fourier Untuk Analisis Sistem." },
  { "en": "Apa Itu Domain-S?", "id": "Bidang Kompleks Dalam Transformasi Laplace." },
  { "en": "Apa Itu Fungsi Transfer?", "id": "Rasio Output Terhadap Input Dalam Domain-S." },
  { "en": "Apa Itu Kutub (Pole) Sistem?", "id": "Akar Penyebut Fungsi Transfer." },
  { "en": "Apa Itu Nol (Zero) Sistem?", "id": "Akar Pembilang Fungsi Transfer." },
  { "en": "Apa Pengaruh Kutub Terhadap Stabilitas?", "id": "Sistem Stabil Jika Kutub Di Sisi Kiri." },
  { "en": "Apa Itu Respon Impuls?", "id": "Output Sistem Terhadap Input Impuls Dirac." },
  { "en": "Apa Itu Konvolusi?", "id": "Operasi Matematis Menghitung Output Sistem LTI." },
  { "en": "Apa Itu Sistem LTI (Linear Time-Invariant)?", "id": "Sistem Linear Yang Sifatnya Tak Berubah." },
  { "en": "Apa Itu Transformasi-Z?", "id": "Alat Matematis Untuk Menganalisis Sinyal Diskret." },
  { "en": "Apa Itu Domain-Z?", "id": "Bidang Kompleks Dalam Transformasi-Z." },
  { "en": "Apa Itu Lingkaran Satuan Dalam Domain-Z?", "id": "Batas Kunci Untuk Menentukan Stabilitas Sistem." },
  { "en": "Apa Itu Filter Digital?", "id": "Sistem Memodifikasi Sinyal Digital." },
  { "en": "Apa Itu Filter FIR (Finite Impulse Response)?", "id": "Filter Digital Tanpa Umpan Balik." },
  { "en": "Apa Itu Filter IIR (Infinite Impulse Response)?", "id": "Filter Digital Dengan Umpan Balik." },
  { "en": "Apa Itu Teori Informasi?", "id": "Studi Kuantifikasi, Penyimpanan, Komunikasi Informasi." },
  { "en": "Apa Itu Bit?", "id": "Unit Informasi Paling Dasar." },
  { "en": "Apa Itu Entropi (Teori Informasi)?", "id": "Ukuran Rata-rata Ketidakpastian Suatu Sumber." },
  { "en": "Apa Itu Kapasitas Kanal?", "id": "Laju Informasi Maksimum Dapat Ditransmisikan." },
  { "en": "Apa Itu Teorema Shannon-Hartley?", "id": "Menentukan Kapasitas Kanal Dengan Derau." },
  { "en": "Apa Itu Pengkodean Sumber (Source Coding)?", "id": "Proses Mengurangi Redundansi Data (Kompresi)." },
  { "en": "Apa Itu Pengkodean Kanal (Channel Coding)?", "id": "Menambahkan Redundansi Untuk Koreksi Error." },
  { "en": "Apa Itu Kode Blok?", "id": "Mengkodekan Blok Data Ukuran Tetap." },
  { "en": "Apa Itu Kode Konvolusional?", "id": "Mengkodekan Aliran Data Secara Berkelanjutan." },
  { "en": "Apa Itu Jarak Hamming?", "id": "Jumlah Posisi Bit Yang Berbeda." },
  { "en": "Apa Itu Bobot Hamming?", "id": "Jumlah Bit '1' Dalam Sebuah Kata Kode." },
  { "en": "Apa Itu Deteksi Error?", "id": "Kemampuan Mendeteksi Adanya Kesalahan Transmisi." },
  { "en": "Apa Itu Koreksi Error?", "id": "Kemampuan Memperbaiki Kesalahan Transmisi." },
  { "en": "Apa Itu Bit Paritas?", "id": "Bit Tambahan Untuk Deteksi Error Ganjil." },
  { "en": "Apa Itu Kode Hamming?", "id": "Keluarga Kode Koreksi Error Blok Linear." },
  { "en": "Apa Itu Algoritma Viterbi?", "id": "Algoritma Dekoding Untuk Kode Konvolusional." },
  { "en": "Apa Itu Antena Cerdas?", "id": "Array Antena Dengan Pemrosesan Sinyal Cerdas." },
  { "en": "Apa Itu Beamforming?", "id": "Mengarahkan Pola Radiasi Antena Secara Elektronik." },
  { "en": "Apa Itu Null Steering?", "id": "Mengarahkan Pola Nol Untuk Menolak Interferensi." },
  { "en": "Apa Itu Algoritma LMS (Least Mean Square)?", "id": "Algoritma Adaptif Untuk Penyesuaian Bobot." },
  { "en": "Apa Itu Adaptive Array?", "id": "Array Antena Otomatis Menyesuaikan Polanya." },
  { "en": "Apa Itu Direction of Arrival (DOA) Estimation?", "id": "Mengestimasi Arah Sinyal Radio Masuk." },
  { "en": "Apa Itu Algoritma MUSIC?", "id": "Multiple Signal Classification Untuk Estimasi DOA." },
  { "en": "Apa Itu Algoritma ESPRIT?", "id": "Estimation of Signal Parameters Via Rotational Invariance." },
  { "en": "Apa Itu Jaringan Sensor Nirkabel (WSN)?", "id": "Jaringan Sensor Terdistribusi Secara Spasial." },
  { "en": "Apa Itu Fusi Data Sensor?", "id": "Menggabungkan Data Dari Beberapa Sensor." },
  { "en": "Apa Itu Filter Kalman?", "id": "Algoritma Optimal Estimasi Keadaan Sistem." },
  { "en": "Apa Itu Filter Partikel?", "id": "Metode Monte Carlo Untuk Estimasi Non-linear." },
  { "en": "Apa Itu Radar Pasif?", "id": "Radar Menggunakan Sinyal Opportunistik (TV, Radio)." },
  { "en": "Apa Itu Radar Bistatik?", "id": "Radar Dengan Pemancar Dan Penerima Terpisah." },
  { "en": "Apa Itu Radar Multistatik?", "id": "Sistem Radar Dengan Banyak Pemancar/Penerima." },
  { "en": "Apa Itu Pencitraan Radar?", "id": "Membentuk Gambar Menggunakan Sinyal Radar." },
  { "en": "Apa Itu Resolusi Jangkauan (Range Resolution)?", "id": "Kemampuan Membedakan Target Berdasarkan Jarak." },
  { "en": "Apa Itu Resolusi Sudut (Angular Resolution)?", "id": "Kemampuan Membedakan Target Berdasarkan Sudut." },
  { "en": "Apa Itu Kompresi Pulsa?", "id": "Teknik Meningkatkan Resolusi Jangkauan Radar." },
  { "en": "Apa Itu Sinyal Chirp?", "id": "Sinyal Dengan Frekuensi Berubah Secara Linear." },
  { "en": "Apa Itu Fungsi Ambiguitas?", "id": "Menggambarkan Respon Radar Terhadap Target." },
  { "en": "Apa Itu Sistem Navigasi Inersia (INS)?", "id": "Menggunakan Akselerometer, Giroskop Menentukan Posisi." },
  { "en": "Apa Itu Drift Dalam INS?", "id": "Akumulasi Error Seiring Waktu." },
  { "en": "Apa Itu Bantuan GPS (GPS Aiding)?", "id": "Menggunakan GPS Mengoreksi Drift Sistem INS." },
  { "en": "Apa Itu Pencocokan Medan (Terrain Matching)?", "id": "Teknik Navigasi Membandingkan Peta Dengan Sensor." },
  { "en": "Apa Itu Pencitraan Medis?", "id": "Teknik Memvisualisasikan Bagian Dalam Tubuh." },
  { "en": "Apa Itu Sinar-X?", "id": "Radiasi Elektromagnetik Energi Tinggi." },
  { "en": "Apa Itu Tomografi Terkomputasi (CT Scan)?", "id": "Menggunakan Sinar-X Membuat Gambar Penampang." },
  { "en": "Apa Itu Pencitraan Resonansi Magnetik (MRI)?", "id": "Menggunakan Medan Magnet Kuat, Gelombang Radio." },
  { "en": "Apa Itu Resonansi Magnetik Nuklir (NMR)?", "id": "Fenomena Fisik Dasar Dari MRI." },
  { "en": "Apa Itu Gradien Medan Magnet?", "id": "Digunakan Dalam MRI Untuk Pengkodean Spasial." },
  { "en": "Apa Itu Ultrasonografi Medis?", "id": "Menggunakan Gelombang Suara Frekuensi Tinggi." },
  { "en": "Apa Itu Efek Doppler Dalam Ultrasonografi?", "id": "Mengukur Kecepatan Aliran Darah." },
  { "en": "Apa Itu Kedokteran Nuklir?", "id": "Penggunaan Radiofarmaka Untuk Diagnosis, Terapi." },
  { "en": "Apa Itu Pemindai PET (Positron Emission Tomography)?", "id": "Mendeteksi Foton Gamma Dari Anihilasi Positron." },
  { "en": "Apa Itu Elektroensefalografi (EEG)?", "id": "Merekam Aktivitas Listrik Otak." },
  { "en": "Apa Itu Magnetoensefalografi (MEG)?", "id": "Mengukur Medan Magnet Dihasilkan Otak." },
  { "en": "Apa Itu Elektrokardiografi (ECG/EKG)?", "id": "Merekam Aktivitas Listrik Jantung." },
  { "en": "Apa Itu Elektromiografi (EMG)?", "id": "Merekam Aktivitas Listrik Dari Otot." },
  { "en": "Apa Itu Sinyal Biomedis?", "id": "Sinyal Fisiologis Yang Berasal Dari Tubuh." },
  { "en": "Apa Itu Pengenalan Pola?", "id": "Cabang Pembelajaran Mesin Mengidentifikasi Pola." },
  { "en": "Apa Itu Ekstraksi Fitur?", "id": "Mengurangi Dimensi Data Menjadi Fitur Relevan." },
  { "en": "Apa Itu Vektor Fitur?", "id": "Kumpulan Fitur Yang Merepresentasikan Suatu Objek." },
  { "en": "Apa Itu Ruang Fitur?", "id": "Ruang Abstrak Didefinisikan Oleh Vektor Fitur." },
  { "en": "Apa Itu Batas Keputusan?", "id": "Batas Memisahkan Kelas-kelas Dalam Ruang Fitur." },
  { "en": "Apa Itu Klasifikator Linear?", "id": "Klasifikator Menggunakan Batas Keputusan Linear." },
  { "en": "Apa Itu Support Vector Machine (SVM)?", "id": "Klasifikator Mencari Margin Maksimal." },
  { "en": "Apa Itu Kernel Trick?", "id": "Memetakan Data Ke Ruang Dimensi Lebih Tinggi." },
  { "en": "Apa Itu Klasifikator Naive Bayes?", "id": "Klasifikator Probabilistik Berdasarkan Teorema Bayes." },
  { "en": "Apa Itu K-Nearest Neighbors (KNN)?", "id": "Klasifikasi Berdasarkan Suara Mayoritas Tetangga." },
  { "en": "Apa Itu Ensemble Learning?", "id": "Menggabungkan Beberapa Model Untuk Kinerja Baik." },
  { "en": "Apa Itu Bagging (Bootstrap Aggregating)?", "id": "Teknik Ensemble Melatih Model Pada Sampel." },
  { "en": "Apa Itu Random Forest?", "id": "Ensemble Pohon Keputusan Menggunakan Bagging." },
  { "en": "Apa Itu Boosting?", "id": "Teknik Ensemble Membangun Model Secara Sekuensial." },
  { "en": "Apa Itu AdaBoost?", "id": "Algoritma Boosting Adaptif." },
  { "en": "Apa Itu Gradient Boosting?", "id": "Algoritma Boosting Populer." },
  { "en": "Apa Itu Model XGBoost?", "id": "Implementasi Gradient Boosting Yang Dioptimalkan." },
  { "en": "Apa Itu LightGBM?", "id": "Kerangka Kerja Gradient Boosting Kinerja Tinggi." },
  { "en": "Apa Itu Seleksi Fitur?", "id": "Memilih Variabel Input Paling Relevan." },
  { "en": "Apa Itu Kutukan Dimensi (Curse of Dimensionality)?", "id": "Masalah Timbul Saat Bekerja Data Dimensi Tinggi." },
  { "en": "Apa Itu Analisis Komponen Utama (PCA)?", "id": "Teknik Pengurangan Dimensi Linear." },
  { "en": "Apa Itu T-distributed Stochastic Neighbor Embedding (t-SNE)?", "id": "Teknik Pengurangan Dimensi Untuk Visualisasi." },
  { "en": "Apa Itu Data Tidak Seimbang (Imbalanced Data)?", "id": "Distribusi Kelas Dalam Dataset Sangat Tidak Merata." },
  { "en": "Bagaimana Menangani Data Tidak Seimbang?", "id": "Oversampling, Undersampling, Atau SMOTE." },
  { "en": "Apa Itu SMOTE (Synthetic Minority Over-sampling Technique)?", "id": "Membuat Sampel Sintetis Kelas Minoritas." },
  { "en": "Apa Itu Deteksi Anomali?", "id": "Mengidentifikasi Titik Data Yang Berbeda Signifikan." },
  { "en": "Apa Itu Algoritma Isolation Forest?", "id": "Algoritma Efisien Untuk Deteksi Anomali." },
  { "en": "Apa Itu One-Class SVM (Support Vector Machine)?", "id": "Digunakan Untuk Deteksi Anomali." },
  { "en": "Apa Itu Model Generatif?", "id": "Model Yang Dapat Menghasilkan Data Baru." },
  { "en": "Apa Itu Model Diskriminatif?", "id": "Model Yang Belajar Batas Keputusan Antar Kelas." },
  { "en": "Apakah Regresi Logistik Generatif Atau Diskriminatif?", "id": "Model Diskriminatif." },
  { "en": "Apa Itu Hidden Markov Model (HMM)?", "id": "Model Statistik Untuk Sistem Dengan Keadaan Tersembunyi." },
  { "en": "Di Mana HMM (Hidden Markov Model) Digunakan?", "id": "Pengenalan Ucapan Dan Bioinformatika." },
  { "en": "Apa Itu Kalman Filter?", "id": "Algoritma Estimasi Keadaan Sistem Dinamis." },
  { "en": "Apa Itu Convolutional Neural Network (CNN)?", "id": "Jaringan Saraf Untuk Memproses Data Grid." },
  { "en": "Apa Itu Lapisan Konvolusi?", "id": "Menerapkan Filter Konvolusi Ke Input." },
  { "en": "Apa Itu Lapisan Pooling?", "id": "Mengurangi Dimensi Spasial Peta Fitur." },
  { "en": "Apa Itu Max Pooling?", "id": "Mengambil Nilai Maksimum Dari Wilayah." },
  { "en": "Apa Itu Average Pooling?", "id": "Mengambil Nilai Rata-rata Dari Wilayah." },
  { "en": "Apa Itu Stride Dalam Konvolusi?", "id": "Ukuran Langkah Filter Melintasi Input." },
  { "en": "Apa Itu Padding Dalam Konvolusi?", "id": "Menambahkan Piksel Di Sekitar Batas Input." },
  { "en": "Apa Itu Arsitektur LeNet?", "id": "Arsitektur CNN (Convolutional Neural Network) Awal." },
  { "en": "Apa Itu Arsitektur AlexNet?", "id": "CNN (Convolutional Neural Network) Yang Mempopulerkan Deep Learning." },
  { "en": "Apa Itu Arsitektur VGGNet?", "id": "CNN (Convolutional Neural Network) Dengan Filter Konvolusi Sangat Kecil." },
  { "en": "Apa Itu Arsitektur ResNet?", "id": "Memperkenalkan Koneksi Sisa (Residual Connections)." },
  { "en": "Apa Itu Koneksi Sisa (Residual Connection)?", "id": "Membantu Melatih Jaringan Yang Sangat Dalam." },
  { "en": "Apa Itu Arsitektur Inception (GoogLeNet)?", "id": "Menggunakan Modul Inception Paralel." },
  { "en": "Apa Itu Batch Normalization?", "id": "Teknik Menstabilkan, Mempercepat Pelatihan Jaringan." },
  { "en": "Apa Itu Data Augmentation?", "id": "Membuat Data Latih Baru Secara Sintetis." },
  { "en": "Apa Itu Transfer Learning?", "id": "Menggunakan Kembali Model Terlatih Untuk Tugas Baru." },
  { "en": "Apa Itu Recurrent Neural Network (RNN)?", "id": "Jaringan Saraf Untuk Memproses Urutan Data." },
  { "en": "Apa Itu Vanishing Gradient Problem?", "id": "Gradien Menjadi Sangat Kecil Dalam Pelatihan." },
  { "en": "Apa Itu Exploding Gradient Problem?", "id": "Gradien Menjadi Sangat Besar Dalam Pelatihan." },
  { "en": "Apa Itu Long Short-Term Memory (LSTM)?", "id": "Jenis RNN (Recurrent Neural Network) Mengatasi Masalah Gradien." },
  { "en": "Apa Itu Gated Recurrent Unit (GRU)?", "id": "Varian LSTM (Long Short-Term Memory) Yang Lebih Sederhana." },
  { "en": "Apa Itu RNN (Recurrent Neural Network) Dua Arah?", "id": "Memproses Urutan Dari Depan Dan Belakang." },
  { "en": "Apa Itu Attention Mechanism?", "id": "Memungkinkan Model Fokus Pada Bagian Input." },
  { "en": "Apa Itu Arsitektur Transformer?", "id": "Model Berbasis Sepenuhnya Pada Mekanisme Attention." },
  { "en": "Apa Itu Self-Attention?", "id": "Mekanisme Attention Menghubungkan Posisi Berbeda." },
  { "en": "Apa Itu BERT (Bidirectional Encoder Representations from Transformers)?", "id": "Model Bahasa Berbasis Arsitektur Transformer." },
  { "en": "Apa Itu Generative Pre-trained Transformer (GPT)?", "id": "Keluarga Model Bahasa Generatif." },
  { "en": "Apa Itu Word Embedding?", "id": "Representasi Vektor Padat Dari Kata." },
  { "en": "Apa Itu Word2Vec?", "id": "Model Untuk Menghasilkan Word Embedding." },
  { "en": "Apa Itu GloVe (Global Vectors for Word Representation)?", "id": "Model Lain Untuk Menghasilkan Word Embedding." },
  { "en": "Apa Itu Graph Neural Network (GNN)?", "id": "Jaringan Saraf Untuk Memproses Data Grafik." },
  { "en": "Apa Itu Autoencoder?", "id": "Jaringan Saraf Untuk Pembelajaran Representasi." },
  { "en": "Apa Itu Variational Autoencoder (VAE)?", "id": "Jenis Autoencoder Generatif." },
  { "en": "Apa Itu Generative Adversarial Network (GAN)?", "id": "Kerangka Kerja Melatih Model Generatif." },
  { "en": "Apa Saja Dua Komponen GAN?", "id": "Generator Dan Diskriminator." },
  { "en": "Apa Fungsi Generator Dalam GAN?", "id": "Mencoba Menghasilkan Data Realistis." },
  { "en": "Apa Fungsi Diskriminator Dalam GAN?", "id": "Mencoba Membedakan Data Asli, Palsu." },
  { "en": "Apa Itu Reinforcement Learning (RL)?", "id": "Pembelajaran Berdasarkan Interaksi Dengan Lingkungan." },
  { "en": "Apa Itu Agent Dalam RL (Reinforcement Learning)?", "id": "Entitas Yang Belajar Dan Bertindak." },
  { "en": "Apa Itu Environment Dalam RL (Reinforcement Learning)?", "id": "Dunia Di Mana Agent Berada." },
  { "en": "Apa Itu Reward Dalam RL (Reinforcement Learning)?", "id": "Sinyal Umpan Balik Untuk Agent." },
  { "en": "Apa Itu Policy Dalam RL (Reinforcement Learning)?", "id": "Strategi Agent Untuk Memilih Tindakan." },
  { "en": "Apa Itu Value Function?", "id": "Memprediksi Total Hadiah Masa Depan." },
  { "en": "Apa Itu Q-Learning?", "id": "Algoritma RL (Reinforcement Learning) Tanpa Model." },
  { "en": "Apa Itu Dilema Eksplorasi-Eksploitasi?", "id": "Memilih Antara Aksi Dikenal, Mencoba Aksi Baru." },
  { "en": "Apa Itu Deep Reinforcement Learning?", "id": "Menggabungkan Reinforcement Learning Dengan Deep Learning." },
  { "en": "Apa Itu Deep Q-Network (DQN)?", "id": "Algoritma Deep Reinforcement Learning Populer." },
  { "en": "Apa Itu Policy Gradient Methods?", "id": "Metode RL (Reinforcement Learning) Langsung Mengoptimalkan Policy." },
  { "en": "Apa Itu Actor-Critic Methods?", "id": "Menggabungkan Metode Policy Gradient, Value Function." },
  { "en": "Apa Itu Model-Based Reinforcement Learning?", "id": "Agent Belajar Model Dari Lingkungan." },
  { "en": "Apa Itu Model-Free Reinforcement Learning?", "id": "Agent Belajar Langsung Dari Pengalaman." },
  { "en": "Apa Itu Markov Decision Process (MDP)?", "id": "Kerangka Matematis Untuk Reinforcement Learning." },
  { "en": "Apa Itu Pembelajaran Imitasi (Imitation Learning)?", "id": "Belajar Dengan Meniru Demonstrasi Ahli." },
  { "en": "Apa Itu Inverse Reinforcement Learning?", "id": "Menentukan Fungsi Reward Dari Perilaku." },
  { "en": "Apa Itu Meta-Learning?", "id": "Belajar Cara Belajar." },
  { "en": "Apa Itu Few-Shot Learning?", "id": "Belajar Dari Sedikit Contoh Pelatihan." },
  { "en": "Apa Itu Zero-Shot Learning?", "id": "Mengenali Kelas Yang Belum Pernah Dilihat." },
  { "en": "Apa Itu Pembelajaran Semi-Terawasi?", "id": "Menggunakan Kombinasi Data Berlabel, Tak Berlabel." },
  { "en": "Apa Itu Pembelajaran Self-Supervised?", "id": "Belajar Dari Label Yang Dihasilkan Data." },
  { "en": "Apa Itu Contrastive Learning?", "id": "Metode Populer Dalam Pembelajaran Self-Supervised." },
  { "en": "Apa Itu Federated Learning?", "id": "Melatih Model Terdistribusi Tanpa Berbagi Data." },
  { "en": "Apa Itu Analisis Deret Waktu?", "id": "Menganalisis Titik Data Berurutan Waktu." },
  { "en": "Apa Itu Stasioneritas?", "id": "Sifat Statistik Deret Waktu Konstan." },
  { "en": "Apa Itu Autokorelasi?", "id": "Korelasi Deret Waktu Dengan Dirinya Sendiri." },
  { "en": "Apa Itu Model Autoregressive (AR)?", "id": "Model Berdasarkan Ketergantungan Nilai Masa Lalu." },
  { "en": "Apa Itu Model Moving Average (MA)?", "id": "Model Berdasarkan Error Prediksi Masa Lalu." },
  { "en": "Apa Itu Model ARIMA?", "id": "Autoregressive Integrated Moving Average." },
  { "en": "Apa Itu Dekomposisi Musiman?", "id": "Memisahkan Tren, Musiman, Sisa." },
  { "en": "Apa Itu Exponential Smoothing?", "id": "Metode Peramalan Menggunakan Rata-rata Tertimbang." },
  { "en": "Apa Itu Prophet?", "id": "Pustaka Peramalan Deret Waktu Facebook." },
  { "en": "Apa Itu Anomaly Detection?", "id": "Mengidentifikasi Pola Tak Terduga Dalam Data." },
  { "en": "Apa Itu Optimisasi?", "id": "Menemukan Solusi Terbaik Untuk Suatu Masalah." },
  { "en": "Apa Itu Optimisasi Konveks?", "id": "Masalah Optimisasi Dengan Fungsi, Himpunan Konveks." },
  { "en": "Apa Itu Interior Point Method?", "id": "Kelas Algoritma Untuk Optimisasi Konveks." },
  { "en": "Apa Itu Optimisasi Stokastik?", "id": "Optimisasi Melibatkan Fungsi Objektif Acak." },
  { "en": "Apa Itu Stochastic Gradient Descent (SGD)?", "id": "Varian Gradient Descent Menggunakan Mini-batch." },
  { "en": "Apa Itu Momentum Dalam Optimisasi?", "id": "Membantu Mempercepat Konvergensi." },
  { "en": "Apa Itu Adam Optimizer?", "id": "Algoritma Optimisasi Adaptif Populer." },
  { "en": "Apa Itu Pencarian Biner?", "id": "Algoritma Pencarian Efisien Untuk Larik Terurut." },
  { "en": "Apa Itu Teori Kompleksitas?", "id": "Mempelajari Sumber Daya Komputasi Algoritma." },
  { "en": "Apa Itu Kelas P?", "id": "Masalah Dapat Dipecahkan Waktu Polinomial." },
  { "en": "Apa Itu Kelas NP?", "id": "Solusi Dapat Diverifikasi Waktu Polinomial." },
  { "en": "Apa Itu Sinyal Daya (Power Signal)?", "id": "Sinyal Energi Tak Terhingga, Daya Terhingga." },
  { "en": "Apa Itu Sinyal Energi (Energy Signal)?", "id": "Sinyal Energi Terhingga, Daya Rata-rata Nol." },
  { "en": "Apa Itu Sistem Kausal (Causal System)?", "id": "Output Tergantung Input Sekarang, Masa Lalu." },
  { "en": "Apa Itu Sistem Non-Kausal?", "id": "Output Tergantung Pada Input Masa Depan." },
  { "en": "Apa Itu Sistem Stabil?", "id": "Input Terbatas Menghasilkan Output Terbatas." },
  { "en": "Apa Itu Sistem Dinamis?", "id": "Sistem Dengan Memori Atau Penyimpan Energi." },
  { "en": "Apa Itu Sistem Statis (Tanpa Memori)?", "id": "Output Hanya Tergantung Input Saat Ini." },
  { "en": "Untuk Apa Penganalisis Logika (Logic Analyzer)?", "id": "Menganalisis Dan Men-debug Banyak Sinyal Digital." },
  { "en": "Untuk Apa Penganalisis Spektrum (Spectrum Analyzer)?", "id": "Mengukur Sinyal Dalam Domain Frekuensi." },
  { "en": "Apa Itu Generator Sinyal Vektor?", "id": "Menghasilkan Sinyal Komunikasi Termodulasi Kompleks." },
  { "en": "Apa Itu Generator Gelombang Sewenang-wenang?", "id": "Menghasilkan Bentuk Gelombang Kustom Didefinisikan Pengguna." },
  { "en": "Untuk Apa LCR Meter Digunakan?", "id": "Mengukur Induktansi, Kapasitansi, Dan Resistansi." },
  { "en": "Untuk Apa Penguji Hipot (High Potential)?", "id": "Menguji Kekuatan Isolasi Listrik Tegangan Tinggi." },
  { "en": "Untuk Apa Megohmmeter Digunakan?", "id": "Mengukur Resistansi Isolasi Sangat Tinggi." },
  { "en": "Apa Itu Penganalisis Kualitas Daya?", "id": "Menganalisis Gangguan Dalam Jaringan Tenaga Listrik." },
  { "en": "Apa Tujuan MOV (Metal Oxide Varistor)?", "id": "Melindungi Sirkuit Dari Lonjakan Tegangan Transien." },
  { "en": "Apa Itu Tabung Pelepasan Gas (GDT)?", "id": "Komponen Pelindung Lonjakan Arus Sangat Tinggi." },
  { "en": "Apa Itu Rangkaian Linggis (Crowbar Circuit)?", "id": "Rangkaian Proteksi Tegangan Berlebih Hubung Singkat." },
  { "en": "Apa Itu Rangkaian Snubber?", "id": "Meredam Lonjakan Tegangan Akibat Proses Switching." },
  { "en": "Apa Itu Polyfuse Atau Sekring PTC (Positive Temperature Coefficient)?", "id": "Sekring Dapat Reset Sendiri Setelah Mendingin." },
  { "en": "Apa Itu Termistor NTC (Negative Temperature Coefficient)?", "id": "Resistansi Menurun Saat Suhu Meningkat." },
  { "en": "Apa Itu Termokopel?", "id": "Sensor Suhu Yang Menghasilkan Tegangan Listrik." },
  { "en": "Apa Itu Detektor Suhu Resistansi (RTD)?", "id": "Sensor Suhu Berbasis Resistansi Logam Presisi." },
  { "en": "Apa Itu Pengukur Regangan (Strain Gauge)?", "id": "Sensor Mengukur Regangan Mekanis Suatu Benda." },
  { "en": "Apa Itu Sel Beban (Load Cell)?", "id": "Transduser Yang Mengubah Gaya Menjadi Sinyal." },
  { "en": "Apa Itu Akselerometer?", "id": "Sensor Yang Mengukur Percepatan Dan Getaran." },
  { "en": "Apa Itu Sensor Giroskop?", "id": "Sensor Mengukur Kecepatan Sudut Atau Rotasi." },
  { "en": "Apa Itu IMU (Inertial Measurement Unit)?", "id": "Menggabungkan Akselerometer, Giroskop, Dan Magnetometer." },
  { "en": "Apa Itu Magnetometer?", "id": "Sensor Mengukur Kekuatan, Arah Medan Magnet." },
  { "en": "Apa Itu Sensor Efek Hall?", "id": "Mendeteksi Keberadaan Medan Magnet Dekat." },
  { "en": "Apa Itu Sakelar Buluh (Reed Switch)?", "id": "Sakelar Yang Dioperasikan Oleh Medan Magnet." },
  { "en": "Apa Itu Sensor Jarak (Proximity Sensor)?", "id": "Mendeteksi Objek Terdekat Tanpa Kontak Fisik." },
  { "en": "Apa Itu Sensor Fotolistrik?", "id": "Mendeteksi Objek Menggunakan Berkas Cahaya." },
  { "en": "Apa Itu Sensor Serat Optik?", "id": "Menggunakan Serat Optik Untuk Merasakan Besaran." },
  { "en": "Apa Itu Sensor Piezoelektrik?", "id": "Menghasilkan Tegangan Saat Mengalami Tekanan." },
  { "en": "Apa Itu MEMS (Micro-Electro-Mechanical System)?", "id": "Perangkat Mekanis, Listrik Berukuran Sangat Kecil." },
  { "en": "Apa Itu Listrik Statis?", "id": "Ketidakseimbangan Muatan Listrik Di Permukaan." },
  { "en": "Apa Itu Pelepasan Muatan Listrik Statis (ESD)?", "id": "Aliran Tiba-tiba Listrik Statis." },
  { "en": "Mengapa ESD (Electrostatic Discharge) Berbahaya Bagi Elektronik?", "id": "Dapat Merusak Komponen Elektronik Yang Sensitif." },
  { "en": "Apa Itu Gelang Tangan Anti-Statis?", "id": "Mengamankan Pengguna Dari Pelepasan Muatan Listrik Statis." },
  { "en": "Apa Itu Keluarga Logika (Logic Family)?", "id": "Kelompok Gerbang Logika Karakteristik Sama." },
  { "en": "Apa Level Tegangan TTL (Transistor-Transistor Logic)?", "id": "Tinggi 2V-5V, Rendah 0V-0.8V." },
  { "en": "Apa Level Tegangan CMOS (Complementary Metal-Oxide-Semiconductor)?", "id": "Mendekati Rel Tegangan Catu Daya Penuh." },
  { "en": "Apa Itu Output Kolektor Terbuka?", "id": "Transistor Output Hanya Menarik Ke Ground." },
  { "en": "Mengapa Resistor Pull-Up Dibutuhkan?", "id": "Memberi Level Logika Tinggi Ke Output." },
  { "en": "Apa Itu Output Push-Pull?", "id": "Output Aktif Mendorong Tinggi, Menarik Rendah." },
  { "en": "Apa Itu Penyangga Tiga Keadaan?", "id": "Output Bisa Tinggi, Rendah, Impedansi Tinggi." },
  { "en": "Apa Itu Transceiver Bus?", "id": "Perangkat Komunikasi Dua Arah Pada Bus." },
  { "en": "Apa Itu Input Pemicu Schmitt?", "id": "Input Dengan Histeresis Untuk Sinyal Berderau." },
  { "en": "Apa Itu Penundaan Propagasi?", "id": "Waktu Sinyal Merambat Dari Input Output." },
  { "en": "Apa Itu Fan-Out?", "id": "Jumlah Input Dapat Digerakkan Satu Output." },
  { "en": "Apa Itu Unit Mikroprosesor (MPU)?", "id": "Unit Pemrosesan Pusat Dalam Satu Chip." },
  { "en": "Apa Itu Unit Mikrokontroler (MCU)?", "id": "Komputer Lengkap Dalam Satu Chip Tunggal." },
  { "en": "Apa Itu Unit Logika Aritmetika (ALU)?", "id": "Melakukan Operasi Aritmetika Dan Logika." },
  { "en": "Apa Itu Unit Kontrol?", "id": "Mengarahkan Dan Mengkoordinasikan Operasi Prosesor." },
  { "en": "Apa Itu Register Dalam CPU?", "id": "Penyimpanan Data Berkecepatan Sangat Tinggi." },
  { "en": "Apa Itu Pencacah Program?", "id": "Menyimpan Alamat Instruksi Yang Akan Datang." },
  { "en": "Apa Itu Register Instruksi?", "id": "Menyimpan Instruksi Yang Sedang Dieksekusi." },
  { "en": "Apa Itu Siklus Instruksi?", "id": "Proses Pengambilan, Dekode, Eksekusi Instruksi." },
  { "en": "Apa Itu Interupsi (Interrupt)?", "id": "Sinyal Meminta Perhatian Segera Dari Prosesor." },
  { "en": "Apa Itu Rutinitas Layanan Interupsi (ISR)?", "id": "Kode Dijalankan Sebagai Respon Terhadap Interupsi." },
  { "en": "Apa Itu Pewaktu Anjing Penjaga (Watchdog Timer)?", "id": "Mencegah Sistem Terjebak Dalam Kegagalan Perangkat Lunak." },
  { "en": "Apa Itu Input/Output Tujuan Umum (GPIO)?", "id": "Pin Digital Dapat Diprogram Sebagai Input/Output." },
  { "en": "Apa Itu Periferal Pewaktu/Pencacah?", "id": "Menghasilkan Penundaan Waktu Atau Menghitung Event." },
  { "en": "Apa Itu Modulasi Lebar Pulsa (PWM)?", "id": "Teknik Mengubah Siklus Kerja Sinyal Persegi." },
  { "en": "Apa Itu Konverter Analog-ke-Digital (ADC)?", "id": "Mengubah Sinyal Analog Menjadi Nilai Digital." },
  { "en": "Apa Itu Konverter Digital-ke-Analog (DAC)?", "id": "Mengubah Nilai Digital Menjadi Sinyal Analog." },
  { "en": "Apa Itu Penerima/Pemancar Asinkron Universal (UART)?", "id": "Komunikasi Serial Asinkron Antar Perangkat." },
  { "en": "Apa Itu Antarmuka Periferal Serial (SPI)?", "id": "Protokol Komunikasi Serial Sinkron Empat Kawat." },
  { "en": "Apa Itu Bus Sirkuit Antar Terintegrasi (I2C)?", "id": "Bus Komunikasi Serial Dua Kawat Multimaster." },
  { "en": "Apa Itu Bus Jaringan Area Pengontrol (CAN)?", "id": "Bus Komunikasi Kuat Untuk Otomotif, Industri." },
  { "en": "Apa Itu Akses Memori Langsung (DMA)?", "id": "Transfer Data Langsung Tanpa Melibatkan CPU." },
  { "en": "Apa Itu Unit Manajemen Memori (MMU)?", "id": "Menerjemahkan Alamat Virtual Ke Alamat Fisik." },
  { "en": "Apa Itu Memori Flash?", "id": "Memori Non-Volatil Dapat Dihapus, Diprogram Ulang." },
  { "en": "Apa Itu SRAM (Static Random-Access Memory)?", "id": "Memori Volatil Cepat, Tidak Perlu Refresh." },
  { "en": "Apa Itu DRAM (Dynamic Random-Access Memory)?", "id": "Memori Volatil Kepadatan Tinggi, Perlu Refresh." },
  { "en": "Apa Itu EEPROM (Electrically Erasable Programmable Read-Only Memory)?", "id": "Memori Non-Volatil Dapat Dihapus Secara Elektrik." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Permanen Tertanam Di Perangkat Keras." },
  { "en": "Apa Itu Bootloader?", "id": "Program Kecil Memuat Sistem Operasi." },
  { "en": "Apa Itu Pemrogram Dalam Sistem (ISP)?", "id": "Memprogram Perangkat Langsung Di Dalam Sirkuit." },
  { "en": "Apa Itu Antarmuka JTAG (Joint Test Action Group)?", "id": "Antarmuka Standar Untuk Debugging, Pemrograman." },
  { "en": "Apa Itu Papan Sirkuit Tercetak (PCB)?", "id": "Papan Menghubungkan Komponen Elektronik Secara Fisik." },
  { "en": "Apa Itu Komponen Lubang Tembus?", "id": "Komponen Kaki Melewati Lubang Di PCB." },
  { "en": "Apa Itu Perangkat Pemasangan Permukaan (SMD)?", "id": "Komponen Dipasang Langsung Di Permukaan PCB." },
  { "en": "Apa Itu Solder?", "id": "Paduan Logam Titik Leleh Rendah." },
  { "en": "Apa Itu Fluks Dalam Solder?", "id": "Agen Pembersih Kimia Membantu Proses Solder." },
  { "en": "Apa Itu Masker Solder?", "id": "Lapisan Pelindung Pada PCB Mencegah Hubung Singkat." },
  { "en": "Apa Itu Sablon Sutra (Silkscreen)?", "id": "Lapisan Tinta Pada PCB Untuk Label Komponen." },
  { "en": "Apa Itu Via?", "id": "Koneksi Konduktif Antar Lapisan Berbeda PCB." },
  { "en": "Apa Itu Berkas Gerber?", "id": "Format Berkas Standar Untuk Manufaktur PCB." },
  { "en": "Apa Itu Probe Osiloskop?", "id": "Alat Menghubungkan Osiloskop Ke Sirkuit Uji." },
  { "en": "Apa Itu Kompensasi Probe?", "id": "Menyesuaikan Probe Untuk Respon Frekuensi Datar." },
  { "en": "Apa Itu Pemicuan (Triggering) Osiloskop?", "id": "Menstabilkan Tampilan Bentuk Gelombang Berulang." },
  { "en": "Apa Itu Transformasi Fourier?", "id": "Menguraikan Sinyal Menjadi Komponen Frekuensinya." },
  { "en": "Apa Itu Spektrum?", "id": "Plot Amplitudo Sinyal Terhadap Frekuensi." },
  { "en": "Apa Itu Bandwidth?", "id": "Rentang Frekuensi Di Mana Sistem Beroperasi." },
  { "en": "Apa Itu Desibel (dB)?", "id": "Satuan Logaritmik Mengukur Rasio Daya, Amplitudo." },
  { "en": "Apa Itu Angka Kebisingan (Noise Figure)?", "id": "Ukuran Degradasi SNR Oleh Suatu Perangkat." },
  { "en": "Apa Itu Integritas Sinyal?", "id": "Ukuran Kualitas Sinyal Listrik." },
  { "en": "Apa Itu Crosstalk?", "id": "Gangguan Sinyal Antara Jejak Konduktor Berdekatan." },
  { "en": "Apa Itu Sistem Tenaga Listrik?", "id": "Pembangkitan, Transmisi, Distribusi Tenaga Listrik." },
  { "en": "Apa Itu Pembangkit Listrik?", "id": "Fasilitas Mengubah Energi Menjadi Listrik." },
  { "en": "Apa Itu Transmisi Listrik?", "id": "Penyaluran Listrik Jarak Jauh Tegangan Tinggi." },
  { "en": "Apa Itu Distribusi Listrik?", "id": "Penyaluran Listrik Ke Pelanggan Akhir." },
  { "en": "Apa Itu Gardu Induk?", "id": "Fasilitas Mengubah Level Tegangan Listrik." },
  { "en": "Apa Itu Jaringan Listrik (Grid)?", "id": "Jaringan Interkoneksi Untuk Penyaluran Listrik." },
  { "en": "Apa Itu Beban Listrik?", "id": "Perangkat Yang Mengkonsumsi Energi Listrik." },
  { "en": "Apa Itu Arus Bolak-Balik (AC)?", "id": "Arus Listrik Arahnya Berubah Periodik." },
  { "en": "Apa Itu Arus Searah (DC)?", "id": "Arus Listrik Mengalir Dalam Satu Arah." },
  { "en": "Apa Itu Frekuensi Sistem Tenaga?", "id": "Jumlah Siklus Gelombang AC Per Detik." },
  { "en": "Berapa Frekuensi Standar Di Indonesia?", "id": "Lima Puluh Hertz (50 Hz)." },
  { "en": "Apa Itu Sistem Tiga Fasa?", "id": "Sistem AC Menggunakan Tiga Konduktor." },
  { "en": "Apa Keuntungan Sistem Tiga Fasa?", "id": "Penyaluran Daya Lebih Efisien Dan Konstan." },
  { "en": "Apa Itu Generator Sinkron?", "id": "Mesin Utama Pembangkit Listrik AC." },
  { "en": "Apa Itu Transformator Daya?", "id": "Mengubah Level Tegangan AC Tanpa Mengubah Frekuensi." },
  { "en": "Apa Itu Pemutus Sirkuit?", "id": "Sakelar Otomatis Melindungi Dari Arus Berlebih." },
  { "en": "Apa Itu Relai Proteksi?", "id": "Mendeteksi Gangguan Dan Memberi Sinyal Trip." },
  { "en": "Apa Itu Gangguan (Fault)?", "id": "Kondisi Abnormal Seperti Hubung Singkat." },
  { "en": "Apa Itu Analisis Aliran Daya?", "id": "Menghitung Aliran Daya, Tegangan Jaringan." },
  { "en": "Apa Itu Stabilitas Sistem Tenaga?", "id": "Kemampuan Sistem Kembali Ke Keseimbangan." },
  { "en": "Apa Itu Kualitas Daya?", "id": "Karakteristik Tegangan, Arus, Dan Frekuensi." },
  { "en": "Apa Itu Harmonik?", "id": "Komponen Frekuensi Kelipatan Dari Frekuensi Dasar." },
  { "en": "Apa Itu Faktor Daya?", "id": "Rasio Daya Nyata Terhadap Daya Semu." },
  { "en": "Apa Itu Energi Terbarukan?", "id": "Energi Dari Sumber Daya Alam Berkelanjutan." },
  { "en": "Apa Itu Tenaga Surya Fotovoltaik?", "id": "Mengubah Langsung Cahaya Matahari Menjadi Listrik." },
  { "en": "Apa Itu Tenaga Angin?", "id": "Menggunakan Angin Memutar Turbin, Generator." },
  { "en": "Apa Itu Jaringan Cerdas (Smart Grid)?", "id": "Jaringan Listrik Modern Dengan Komunikasi Digital." },
  { "en": "Apa Itu Elektronika?", "id": "Ilmu Mengontrol Aliran Partikel Elektron." },
  { "en": "Apa Itu Komponen Pasif?", "id": "Komponen Tidak Membutuhkan Sumber Energi Eksternal." },
  { "en": "Sebutkan Contoh Komponen Pasif?", "id": "Resistor, Kapasitor, Dan Induktor." },
  { "en": "Apa Itu Komponen Aktif?", "id": "Komponen Dapat Menguatkan Sinyal Listrik." },
  { "en": "Sebutkan Contoh Komponen Aktif?", "id": "Transistor Dan Penguat Operasional." },
  { "en": "Apa Itu Sirkuit Analog?", "id": "Sirkuit Yang Memproses Sinyal Analog Kontinu." },
  { "en": "Apa Itu Sirkuit Digital?", "id": "Sirkuit Memproses Sinyal Digital Diskret." },
  { "en": "Apa Itu Semikonduktor?", "id": "Material Antara Konduktor Dan Isolator." },
  { "en": "Apa Itu Dioda?", "id": "Komponen Mengizinkan Arus Mengalir Satu Arah." },
  { "en": "Apa Itu Transistor?", "id": "Perangkat Semikonduktor Menguatkan, Mengalihkan Sinyal." },
  { "en": "Apa Itu Sirkuit Terpadu (IC)?", "id": "Satu Set Sirkuit Elektronik Pada Chip." },
  { "en": "Apa Itu Hukum Ohm?", "id": "V = I x R." },
  { "en": "Apa Itu Hukum Arus Kirchhoff (KCL)?", "id": "Jumlah Arus Masuk Sama Dengan Keluar." },
  { "en": "Apa Itu Hukum Tegangan Kirchhoff (KVL)?", "id": "Jumlah Tegangan Rangkaian Tertutup Nol." },
  { "en": "Apa Itu Kapasitor?", "id": "Komponen Pasif Penyimpan Energi Medan Listrik." },
  { "en": "Apa Itu Induktor?", "id": "Komponen Pasif Penyimpan Energi Medan Magnet." },
  { "en": "Apa Itu Penguat Operasional (Op-Amp)?", "id": "Penguat Diferensial Dengan Penguatan Sangat Tinggi." },
  { "en": "Apa Itu Filter?", "id": "Sirkuit Melewatkan Frekuensi Tertentu." },
  { "en": "Apa Itu Osilator?", "id": "Sirkuit Menghasilkan Bentuk Gelombang Periodik." },
  { "en": "Apa Itu Gerbang Logika?", "id": "Blok Bangunan Dasar Sirkuit Digital." },
  { "en": "Apa Itu Flip-Flop?", "id": "Elemen Memori Menyimpan Satu Bit Data." },
  { "en": "Apa Itu Sistem Bilangan Biner?", "id": "Sistem Berbasis Dua (0 Dan 1)." },
  { "en": "Apa Itu Telekomunikasi?", "id": "Transmisi Informasi Jarak Jauh." },
  { "en": "Apa Itu Modulasi?", "id": "Menumpangkan Sinyal Informasi Ke Gelombang Pembawa." },
  { "en": "Apa Itu Demodulasi?", "id": "Mengekstrak Informasi Dari Gelombang Pembawa." },
  { "en": "Apa Itu Modulasi Amplitudo (AM)?", "id": "Amplitudo Pembawa Diubah Sesuai Informasi." },
  { "en": "Apa Itu Modulasi Frekuensi (FM)?", "id": "Frekuensi Pembawa Diubah Sesuai Informasi." },
  { "en": "Apa Itu Modulasi Fasa (PM)?", "id": "Fasa Pembawa Diubah Sesuai Informasi." },
  { "en": "Apa Itu Komunikasi Digital?", "id": "Transmisi Informasi Dalam Bentuk Digital." },
  { "en": "Apa Itu Sampling?", "id": "Mengukur Sinyal Analog Pada Interval Diskret." },
  { "en": "Apa Itu Kuantisasi?", "id": "Memetakan Nilai Sampel Ke Level Diskret." },
  { "en": "Apa Itu Pengkodean (Encoding)?", "id": "Mengubah Data Ke Format Tertentu." },
  { "en": "Apa Itu Bandwidth?", "id": "Rentang Frekuensi Yang Digunakan Oleh Sinyal." },
  { "en": "Apa Itu Antena?", "id": "Mengubah Sinyal Listrik Menjadi Gelombang Elektromagnetik." },
  { "en": "Apa Itu Serat Optik?", "id": "Media Transmisi Menggunakan Pulsa Cahaya." },
  { "en": "Apa Itu Jaringan Seluler?", "id": "Jaringan Komunikasi Nirkabel Berbasis Sel." },
  { "en": "Apa Itu Wi-Fi?", "id": "Teknologi Jaringan Area Lokal Nirkabel." },
  { "en": "Apa Itu GPS (Global Positioning System)?", "id": "Sistem Navigasi Global Berbasis Satelit." },
  { "en": "Apa Itu Teori Kendali?", "id": "Ilmu Mengontrol Perilaku Sistem Dinamis." },
  { "en": "Apa Itu Sistem Loop Terbuka?", "id": "Sistem Kontrol Tanpa Menggunakan Umpan Balik." },
  { "en": "Apa Itu Sistem Loop Tertutup?", "id": "Sistem Kontrol Menggunakan Umpan Balik." },
  { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Menggunakan Output Untuk Mempengaruhi Input." },
  { "en": "Apa Itu Stabilitas?", "id": "Kemampuan Sistem Mempertahankan Keseimbangan." },
  { "en": "Apa Itu Fungsi Transfer?", "id": "Rasio Output Terhadap Input Domain Laplace." },
  { "en": "Apa Itu Respon Waktu?", "id": "Perilaku Output Sistem Seiring Waktu." },
  { "en": "Apa Itu Respon Frekuensi?", "id": "Perilaku Output Terhadap Input Sinusoidal." },
  { "en": "Apa Itu Pengontrol PID (Proportional-Integral-Derivative)?", "id": "Mekanisme Kontrol Umpan Balik Paling Umum." },
  { "en": "Apa Itu Sistem Tertanam (Embedded Systems)?", "id": "Sistem Komputer Terdedikasi Fungsi Tertentu." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Kecil Pada Satu Sirkuit Terpadu." },
  { "en": "Apa Itu Pemrosesan Sinyal Digital (DSP)?", "id": "Memanipulasi Sinyal Menggunakan Teknik Digital." },
  { "en": "Apa Itu Transformasi Fourier Cepat (FFT)?", "id": "Algoritma Efisien Untuk Analisis Frekuensi." },
  { "en": "Apa Itu Robotika?", "id": "Bidang Rekayasa Untuk Desain Robot." },
  { "en": "Apa Itu Sensor Dalam Robotika?", "id": "Memberi Robot Informasi Tentang Lingkungannya." },
  { "en": "Apa Itu Aktuator Dalam Robotika?", "id": "Komponen Yang Menghasilkan Gerakan Fisik." },
  { "en": "Apa Itu Kecerdasan Buatan (AI)?", "id": "Simulasi Kecerdasan Manusia Oleh Mesin." },
  { "en": "Apa Itu Pembelajaran Mesin (Machine Learning)?", "id": "Subset AI Yang Belajar Dari Data." },
  { "en": "Apa Itu Visi Komputer?", "id": "AI Menginterpretasi Dan Memahami Dunia Visual." },
  { "en": "Apa Itu Elektronika Daya?", "id": "Kontrol Dan Konversi Daya Listrik Efisien." },
  { "en": "Apa Itu Penyearah?", "id": "Mengubah Arus Bolak-Balik Menjadi Arus Searah." },
  { "en": "Apa Itu Inverter?", "id": "Mengubah Arus Searah Menjadi Arus Bolak-Balik." },
  { "en": "Apa Itu Konverter DC-Ke-DC?", "id": "Mengubah Satu Level Tegangan DC Lainnya." },
  { "en": "Apa Itu Sakelar Semikonduktor?", "id": "Transistor (MOSFET, IGBT) Digunakan Elektronika Daya." },
  { "en": "Apa Itu Fotonika?", "id": "Ilmu Teknologi Pembangkitan, Manipulasi Foton." },
  { "en": "Apa Itu Laser?", "id": "Sumber Cahaya Koheren Dan Monokromatik." },
  { "en": "Apa Itu Serat Optik?", "id": "Pemandu Gelombang Transparan Untuk Transmisi Cahaya." },
  { "en": "Apa Itu Sel Surya?", "id": "Perangkat Mengubah Energi Cahaya Menjadi Listrik." },
  { "en": "Apa Itu Nanoteknologi?", "id": "Manipulasi Materi Pada Skala Atom, Molekuler." },
  { "en": "Apa Itu Material Nano?", "id": "Material Dengan Setidaknya Satu Dimensi Nanometer." },
  { "en": "Apa Itu Elektromagnetisme?", "id": "Studi Interaksi Antara Muatan Listrik." },
  { "en": "Apa Itu Persamaan Maxwell?", "id": "Kumpulan Persamaan Dasar Elektromagnetisme." },
  { "en": "Apa Itu Gelombang Elektromagnetik?", "id": "Getaran Medan Listrik, Magnet Yang Merambat." },
  { "en": "Apa Itu Spektrum Elektromagnetik?", "id": "Rentang Semua Jenis Radiasi Elektromagnetik." },
  { "en": "Apa Itu Sirkuit RLC (Resistor-Induktor-Kapasitor)?", "id": "Sirkuit Listrik Terdiri Resistor, Induktor, Kapasitor." },
  { "en": "Apa Itu Sistem Kontrol Optimal?", "id": "Menemukan Sinyal Kontrol Yang Meminimalkan Biaya." },
  { "en": "Apa Itu Fungsi Biaya (Cost Function)?", "id": "Fungsi Yang Ingin Diminimalkan Dalam Kontrol." },
  { "en": "Apa Itu Prinsip Maksimum Pontryagin?", "id": "Syarat Perlu Untuk Solusi Kontrol Optimal." },
  { "en": "Apa Itu Persamaan Hamilton-Jacobi-Bellman (HJB)?", "id": "Syarat Cukup Untuk Solusi Kontrol Optimal." },
  { "en": "Apa Itu Pemrograman Dinamis?", "id": "Metode Pemecahan Masalah Optimisasi Bertahap." },
  { "en": "Apa Itu Linear Quadratic Regulator (LQR)?", "id": "Jenis Kontrol Optimal Untuk Sistem Linear." },
  { "en": "Apa Itu Kontrol Kuat (Robust Control)?", "id": "Desain Kontroler Yang Tahan Terhadap Ketidakpastian." },
  { "en": "Apa Itu Ketidakpastian Model?", "id": "Perbedaan Antara Model Matematis Dan Sistem Nyata." },
  { "en": "Apa Itu Teorema Small Gain?", "id": "Kondisi Stabilitas Untuk Sistem Umpan Balik." },
  { "en": "Apa Itu Kontrol H-Infinity (H∞)?", "id": "Metode Desain Kontrol Kuat." },
  { "en": "Apa Itu Kontrol Adaptif?", "id": "Kontroler Yang Menyesuaikan Parameternya Secara Otomatis." },
  { "en": "Apa Itu Identifikasi Sistem?", "id": "Membangun Model Matematis Dari Data Eksperimen." },
  { "en": "Apa Itu Model Reference Adaptive Control (MRAC)?", "id": "Sistem Adaptif Yang Mengikuti Model Referensi." },
  { "en": "Apa Itu Kontrol Non-linear?", "id": "Mempelajari Sistem Yang Tidak Mematuhi Superposisi." },
  { "en": "Apa Itu Linierisasi Umpan Balik?", "id": "Teknik Mengubah Sistem Non-linear Menjadi Linear." },
  { "en": "Apa Itu Sliding Mode Control (SMC)?", "id": "Teknik Kontrol Non-linear Yang Sangat Kuat." },
  { "en": "Apa Itu Fenomena Chattering?", "id": "Osilasi Frekuensi Tinggi Dalam Sliding Mode Control." },
  { "en": "Apa Itu Kontrol Cerdas?", "id": "Menggunakan Teknik Kecerdasan Buatan Dalam Kontrol." },
  { "en": "Apa Itu Kontroler Logika Fuzzy?", "id": "Sistem Kontrol Berbasis Aturan Logika Fuzzy." },
  { "en": "Apa Itu Kontrol Jaringan Saraf?", "id": "Menggunakan Jaringan Saraf Sebagai Bagian Kontroler." },
  { "en": "Apa Itu Sistem Hibrida?", "id": "Sistem Menggabungkan Dinamika Kontinu Dan Diskret." },
  { "en": "Apa Itu Jaringan Listrik Cerdas (Smart Grid)?", "id": "Jaringan Listrik Modern Dengan Teknologi Informasi." },
  { "en": "Apa Itu Advanced Metering Infrastructure (AMI)?", "id": "Infrastruktur Komunikasi Untuk Pengukuran Cerdas." },
  { "en": "Apa Itu Smart Meter?", "id": "Meteran Listrik Dengan Komunikasi Dua Arah." },
  { "en": "Apa Itu Demand Response?", "id": "Penyesuaian Konsumsi Energi Berdasarkan Sinyal." },
  { "en": "Apa Itu Distributed Energy Resources (DER)?", "id": "Sumber Energi Terdistribusi (Panel Surya)." },
  { "en": "Apa Itu Microgrid?", "id": "Jaringan Listrik Lokal Yang Dapat Beroperasi Mandiri." },
  { "en": "Apa Itu Vehicle-to-Grid (V2G)?", "id": "Mobil Listrik Memberi Daya Kembali Ke Jaringan." },
  { "en": "Apa Itu State Estimation?", "id": "Mengestimasi Keadaan Jaringan Berdasarkan Pengukuran." },
  { "en": "Apa Itu Phasor Measurement Unit (PMU)?", "id": "Mengukur Fasor Tegangan Dan Arus Sinkron." },
  { "en": "Apa Itu Wide Area Monitoring System (WAMS)?", "id": "Sistem Pemantauan Jaringan Menggunakan Data PMU." },
  { "en": "Apa Itu Keamanan Siber Sistem Tenaga?", "id": "Melindungi Jaringan Listrik Dari Serangan Siber." },
  { "en": "Apa Itu Serangan False Data Injection?", "id": "Menyuntikkan Data Palsu Ke Sistem Pengukuran." },
  { "en": "Apa Itu Inersia Sintetis?", "id": "Inverter Meniru Respon Inersia Generator." },
  { "en": "Apa Itu Kontrol Volt/VAR?", "id": "Mengatur Tegangan Dan Aliran Daya Reaktif." },
  { "en": "Apa Itu Conservation Voltage Reduction (CVR)?", "id": "Menurunkan Tegangan Untuk Menghemat Energi." },
  { "en": "Apa Itu Peramalan Beban?", "id": "Memprediksi Permintaan Listrik Di Masa Depan." },
  { "en": "Apa Itu Unit Commitment?", "id": "Menentukan Jadwal Operasi Unit Pembangkit." },
  { "en": "Apa Itu Economic Dispatch?", "id": "Membagi Beban Antar Pembangkit Paling Ekonomis." },
  { "en": "Apa Itu Pasar Listrik?", "id": "Mekanisme Perdagangan Energi Listrik." },
  { "en": "Apa Itu Locational Marginal Pricing (LMP)?", "id": "Harga Listrik Berbeda Berdasarkan Lokasi." },
  { "en": "Apa Itu Jasa Tambahan (Ancillary Services)?", "id": "Layanan Pendukung Keandalan Jaringan." },
  { "en": "Apa Itu Regulasi Frekuensi?", "id": "Menjaga Keseimbangan Antara Pembangkitan Dan Beban." },
  { "en": "Apa Itu Cadangan Berputar (Spinning Reserve)?", "id": "Kapasitas Pembangkit Siaga Yang Sedang Sinkron." },
  { "en": "Apa Itu Black Start Capability?", "id": "Kemampuan Pembangkit Mulai Tanpa Daya Eksternal." },
  { "en": "Apa Itu Pemodelan Sinyal Kecil?", "id": "Menganalisis Stabilitas Sistem Di Sekitar Ekuilibrium." },
  { "en": "Apa Itu Osilasi Daya?", "id": "Fluktuasi Daya Antar Area Jaringan." },
  { "en": "Apa Itu Power System Stabilizer (PSS)?", "id": "Peredam Osilasi Daya Pada Sistem Eksitasi." },
  { "en": "Apa Itu Analisis Kontingensi?", "id": "Mempelajari Dampak Kegagalan Komponen Jaringan." },
  { "en": "Apa Itu Keandalan Sistem Tenaga?", "id": "Probabilitas Sistem Beroperasi Tanpa Kegagalan." },
  { "en": "Apa Itu Indeks SAIDI?", "id": "System Average Interruption Duration Index." },
  { "en": "Apa Itu Indeks SAIFI?", "id": "System Average Interruption Frequency Index." },
  { "en": "Apa Itu Pemeliharaan Berbasis Kondisi (CBM)?", "id": "Pemeliharaan Berdasarkan Kondisi Aktual Peralatan." },
  { "en": "Apa Itu Analisis Gas Terlarut (DGA)?", "id": "Mendiagnosis Kesehatan Internal Transformator." },
  { "en": "Apa Itu Termografi Inframerah?", "id": "Mendeteksi Titik Panas Menggunakan Kamera Termal." },
  { "en": "Apa Itu Emisi Akustik?", "id": "Mendeteksi Gelombang Stres Akibat Cacat Material." },
  { "en": "Apa Itu Sistem Informasi Geografis (GIS)?", "id": "Sistem Mengelola Dan Menganalisis Data Spasial." },
  { "en": "Apa Itu Penginderaan Jauh?", "id": "Memperoleh Informasi Tanpa Kontak Fisik Langsung." },
  { "en": "Apa Itu LiDAR (Light Detection and Ranging)?", "id": "Menggunakan Laser Untuk Pengukuran Jarak." },
  { "en": "Apa Itu Fotogrametri?", "id": "Ilmu Pengukuran Dari Foto." },
  { "en": "Apa Itu Sistem Navigasi Satelit Global (GNSS)?", "id": "Sistem Menentukan Posisi Di Seluruh Dunia." },
  { "en": "Apa Itu Diferensial GPS (DGPS)?", "id": "Meningkatkan Akurasi GPS Menggunakan Stasiun Referensi." },
  { "en": "Apa Itu Real-Time Kinematic (RTK)?", "id": "Teknik Penentuan Posisi Sangat Akurat." },
  { "en": "Apa Itu Datum Geodetik?", "id": "Sistem Referensi Untuk Koordinat Geografis." },
  { "en": "Apa Itu Proyeksi Peta?", "id": "Transformasi Permukaan Bumi Ke Bidang Datar." },
  { "en": "Apa Itu Analisis Spasial?", "id": "Menganalisis Pola Dan Hubungan Data Geografis." },
  { "en": "Apa Itu Data Raster?", "id": "Data Spasial Dalam Format Grid Piksel." },
  { "en": "Apa Itu Data Vektor?", "id": "Data Spasial Berbasis Titik, Garis, Poligon." },
  { "en": "Apa Itu Interaksi Manusia-Komputer (HCI)?", "id": "Studi Desain Dan Penggunaan Antarmuka Komputer." },
  { "en": "Apa Itu Desain Berpusat Pada Pengguna (UCD)?", "id": "Pendekatan Desain Yang Berfokus Pada Pengguna." },
  { "en": "Apa Itu Pengalaman Pengguna (UX)?", "id": "Keseluruhan Pengalaman Seseorang Menggunakan Produk." },
  { "en": "Apa Itu Riset Pengguna?", "id": "Memahami Perilaku, Kebutuhan, Dan Motivasi Pengguna." },
  { "en": "Apa Itu Persona?", "id": "Representasi Fiksi Dari Target Pengguna." },
  { "en": "Apa Itu Arsitektur Informasi?", "id": "Struktur Organisasi Informasi Dalam Sistem." },
  { "en": "Apa Itu Desain Interaksi (IxD)?", "id": "Mendesain Interaksi Antara Pengguna Dan Produk." },
  { "en": "Apa Itu Wireframe?", "id": "Kerangka Visual Dasar Suatu Halaman Web." },
  { "en": "Apa Itu Mockup?", "id": "Model Visual Statis Berfidelitas Tinggi." },
  { "en": "Apa Itu Prototipe?", "id": "Model Interaktif Awal Dari Suatu Produk." },
  { "en": "Apa Itu Pengujian Usability?", "id": "Mengevaluasi Kemudahan Penggunaan Dengan Pengguna Nyata." },
  { "en": "Apa Itu Heuristik Usability Nielsen?", "id": "Sepuluh Prinsip Umum Untuk Desain Interaksi." },
  { "en": "Apa Itu Aksesibilitas (Accessibility)?", "id": "Membuat Produk Dapat Diakses Semua Orang." },
  { "en": "Apa Itu Desain Inklusif?", "id": "Mendesain Untuk Beragam Orang Dan Kemampuan." },
  { "en": "Apa Itu Antarmuka Pengguna Suara (VUI)?", "id": "Antarmuka Yang Dikendalikan Melalui Perintah Suara." },
  { "en": "Apa Itu Desain Responsif?", "id": "Desain Web Beradaptasi Dengan Ukuran Layar." },
  { "en": "Apa Itu Sistem Desain?", "id": "Kumpulan Komponen Desain Dapat Digunakan Kembali." },
  { "en": "Apa Itu Teori Warna?", "id": "Panduan Praktis Untuk Pencampuran Warna." },
  { "en": "Apa Itu Tipografi?", "id": "Seni Mengatur Tipe Huruf." },
  { "en": "Apa Itu Tata Letak Grid?", "id": "Struktur Dua Dimensi Untuk Mengatur Konten." },
  { "en": "Apa Itu Psikologi Kognitif?", "id": "Studi Ilmiah Tentang Proses Mental." },
  { "en": "Apa Itu Model Mental?", "id": "Pemahaman Seseorang Tentang Cara Kerja Sesuatu." },
  { "en": "Apa Itu Beban Kognitif?", "id": "Jumlah Total Upaya Mental Yang Digunakan." },
  { "en": "Apa Itu Hukum Hick?", "id": "Waktu Keputusan Meningkat Dengan Jumlah Pilihan." },
  { "en": "Apa Itu Hukum Fitts?", "id": "Model Waktu Untuk Menunjuk Target." },
  { "en": "Apa Itu Affordance?", "id": "Sifat Objek Yang Menunjukkan Penggunaannya." },
  { "en": "Apa Itu Signifier?", "id": "Petunjuk Yang Mengkomunikasikan Affordance." },
  { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Informasi Kembali Ke Pengguna Tentang Tindakan." },
  { "en": "Apa Itu Gamifikasi?", "id": "Penerapan Elemen Game Dalam Konteks Non-game." },
  { "en": "Apa Itu Kecerdasan Kontekstual?", "id": "Kemampuan Beradaptasi Dengan Situasi Berbeda." },
  { "en": "Apa Itu Realitas Tertambah (AR)?", "id": "Melapisi Informasi Digital Ke Dunia Nyata." },
  { "en": "Apa Itu Realitas Virtual (VR)?", "id": "Menciptakan Lingkungan Imersif Yang Sepenuhnya Virtual." },
  { "en": "Apa Itu Realitas Campuran (MR)?", "id": "Interaksi Objek Nyata Dan Virtual." },
  { "en": "Apa Itu Komputasi Ubiquitous?", "id": "Komputasi Yang Ada Di Mana-mana, Menyatu Lingkungan." },
  { "en": "Apa Itu Augmented Reality (AR) Berbasis Marker?", "id": "Menggunakan Penanda Visual Untuk Menampilkan Konten." },
  { "en": "Apa Itu Augmented Reality (AR) Tanpa Marker?", "id": "Menggunakan Pelacakan Lokasi (SLAM) Untuk Menampilkan Konten." },
  { "en": "Apa Itu Proyeksi Spasial (Spatial Projection)?", "id": "Memproyeksikan Cahaya Digital Ke Objek Fisik." },
  { "en": "Apa Itu Haptics?", "id": "Teknologi Yang Berhubungan Dengan Indra Sentuh." },
  { "en": "Apa Itu Umpan Balik Kinestetik?", "id": "Umpan Balik Berupa Gaya Atau Gerakan." },
  { "en": "Apa Itu Umpan Balik Taktil?", "id": "Umpan Balik Berupa Getaran Atau Tekanan." },
  { "en": "Apa Itu Aktuator Haptik?", "id": "Perangkat Yang Menghasilkan Umpan Balik Haptik." },
  { "en": "Apa Itu Telepresensi?", "id": "Memberi Pengguna Perasaan Berada Di Lokasi Jauh." },
  { "en": "Apa Itu Antarmuka Otak-Komputer (BCI)?", "id": "Jalur Komunikasi Langsung Antara Otak, Komputer." },
  { "en": "Apa Itu BCI (Brain-Computer Interface) Invasif?", "id": "Membutuhkan Pembedahan Untuk Menanamkan Elektroda." },
  { "en": "Apa Itu BCI (Brain-Computer Interface) Non-invasif?", "id": "Menggunakan Sensor Di Luar Kepala (Contoh: EEG)." },
  { "en": "Apa Itu Kriptografi?", "id": "Ilmu Mengamankan Komunikasi Dan Data." },
  { "en": "Apa Itu Enkripsi?", "id": "Proses Mengubah Plaintext Menjadi Ciphertext." },
  { "en": "Apa Itu Dekripsi?", "id": "Proses Mengubah Ciphertext Kembali Menjadi Plaintext." },
  { "en": "Apa Itu Kunci Kriptografi?", "id": "Informasi Rahasia Digunakan Dalam Enkripsi, Dekripsi." },
  { "en": "Apa Itu Kriptografi Kunci Simetris?", "id": "Menggunakan Kunci Yang Sama Untuk Enkripsi, Dekripsi." },
  { "en": "Sebutkan Contoh Algoritma Simetris?", "id": "AES (Advanced Encryption Standard), DES (Data Encryption Standard), Blowfish." },
  { "en": "Apa Itu Kriptografi Kunci Publik (Asimetris)?", "id": "Menggunakan Pasangan Kunci Publik Dan Privat." },
  { "en": "Sebutkan Contoh Algoritma Asimetris?", "id": "RSA (Rivest–Shamir–Adleman), ECC (Elliptic Curve Cryptography)." },
  { "en": "Apa Kegunaan Kunci Publik?", "id": "Untuk Mengenkripsi Data Atau Memverifikasi Tanda Tangan." },
  { "en": "Apa Kegunaan Kunci Privat?", "id": "Untuk Mendekripsi Data Atau Membuat Tanda Tangan." },
  { "en": "Apa Itu Fungsi Hash Kriptografis?", "id": "Fungsi Satu Arah Menghasilkan Sidik Jari Data." },
  { "en": "Apa Sifat Utama Fungsi Hash?", "id": "Deterministik, Tahan Benturan, Efek Longsoran." },
  { "en": "Sebutkan Contoh Algoritma Hash?", "id": "SHA-256 (Secure Hash Algorithm 256), MD5 (Message Digest 5)." },
  { "en": "Apa Itu Tanda Tangan Digital?", "id": "Memastikan Keaslian Dan Integritas Pesan." },
  { "en": "Apa Itu Sertifikat Digital?", "id": "Mengikat Kunci Publik Dengan Suatu Identitas." },
  { "en": "Apa Itu Otoritas Sertifikat (CA)?", "id": "Entitas Terpercaya Yang Menerbitkan Sertifikat Digital." },
  { "en": "Apa Itu Infrastruktur Kunci Publik (PKI)?", "id": "Kerangka Kerja Untuk Mengelola Kriptografi Kunci Publik." },
  { "en": "Apa Itu HTTPS (Hypertext Transfer Protocol Secure)?", "id": "Versi Aman HTTP Menggunakan Enkripsi SSL/TLS." },
  { "en": "Apa Itu SSL/TLS (Secure Sockets Layer/Transport Layer Security)?", "id": "Protokol Kriptografi Mengamankan Jaringan." },
  { "en": "Apa Itu Enkripsi End-to-End?", "id": "Hanya Pengirim, Penerima Yang Dapat Membaca Pesan." },
  { "en": "Apa Itu Kriptanalisis?", "id": "Seni Dan Ilmu Memecahkan Kode Rahasia." },
  { "en": "Apa Itu Serangan Brute-Force?", "id": "Mencoba Semua Kemungkinan Kunci Hingga Menemukan." },
  { "en": "Apa Itu Analisis Frekuensi?", "id": "Menganalisis Frekuensi Huruf Dalam Ciphertext." },
  { "en": "Apa Itu Steganografi?", "id": "Seni Menyembunyikan Pesan Di Dalam Media Lain." },
  { "en": "Apa Itu Keamanan Jaringan?", "id": "Melindungi Jaringan Komputer Dari Ancaman." },
  { "en": "Apa Itu Firewall?", "id": "Sistem Keamanan Jaringan Memantau, Mengontrol Lalu Lintas." },
  { "en": "Apa Itu Sistem Deteksi Intrusi (IDS)?", "id": "Memantau Jaringan Untuk Aktivitas Mencurigakan." },
  { "en": "Apa Itu Sistem Pencegahan Intrusi (IPS)?", "id": "Dapat Menghentikan Serangan Yang Terdeteksi." },
  { "en": "Apa Itu Zona Demiliterisasi (DMZ)?", "id": "Sub-jaringan Antara Jaringan Internal, Eksternal." },
  { "en": "Apa Itu VPN (Virtual Private Network)?", "id": "Membuat Terowongan Aman Melalui Jaringan Publik." },
  { "en": "Apa Itu Malware?", "id": "Perangkat Lunak Jahat (Virus, Worm, Trojan)." },
  { "en": "Apa Itu Virus Komputer?", "id": "Malware Yang Mereplikasi Diri Dengan Menempel." },
  { "en": "Apa Itu Worm Komputer?", "id": "Malware Mandiri Yang Menyebar Melalui Jaringan." },
  { "en": "Apa Itu Kuda Troya (Trojan Horse)?", "id": "Malware Menyamar Sebagai Perangkat Lunak Sah." },
  { "en": "Apa Itu Ransomware?", "id": "Malware Mengenkripsi Berkas, Meminta Tebusan." },
  { "en": "Apa Itu Spyware?", "id": "Malware Yang Diam-diam Mengumpulkan Informasi." },
  { "en": "Apa Itu Adware?", "id": "Malware Menampilkan Iklan Yang Tidak Diinginkan." },
  { "en": "Apa Itu Botnet?", "id": "Jaringan Komputer Terinfeksi Dikendalikan Penyerang." },
  { "en": "Apa Itu Phishing?", "id": "Upaya Memperoleh Informasi Sensitif Dengan Menipu." },
  { "en": "Apa Itu Serangan Man-in-the-Middle (MITM)?", "id": "Penyerang Menyadap Komunikasi Antara Dua Pihak." },
  { "en": "Apa Itu Serangan Denial-of-Service (DoS)?", "id": "Membuat Layanan Tidak Tersedia Bagi Pengguna." },
  { "en": "Apa Itu Serangan Distributed Denial-of-Service (DDoS)?", "id": "Serangan DoS Dari Berbagai Sumber Terdistribusi." },
  { "en": "Apa Itu Injeksi SQL (SQL Injection)?", "id": "Serangan Mengeksploitasi Kerentanan Database." },
  { "en": "Apa Itu Cross-Site Scripting (XSS)?", "id": "Menyuntikkan Skrip Jahat Ke Situs Web." },
  { "en": "Apa Itu Rekayasa Sosial (Social Engineering)?", "id": "Memanipulasi Psikologis Orang Untuk Mendapatkan Informasi." },
  { "en": "Apa Itu Zero-Day Exploit?", "id": "Serangan Mengeksploitasi Kerentanan Belum Diketahui." },
  { "en": "Apa Itu Penetration Testing (Ethical Hacking)?", "id": "Simulasi Serangan Resmi Untuk Menemukan Kerentanan." },
  { "en": "Apa Itu Manajemen Patch?", "id": "Proses Menerapkan Pembaruan Perangkat Lunak." },
  { "en": "Apa Itu Autentikasi?", "id": "Proses Memverifikasi Identitas Seseorang." },
  { "en": "Apa Itu Otorisasi?", "id": "Proses Memberikan Izin Akses." },
  { "en": "Apa Itu Biometrik?", "id": "Autentikasi Berdasarkan Karakteristik Biologis." },
  { "en": "Apa Itu Autentikasi Multi-Faktor (MFA)?", "id": "Membutuhkan Dua Atau Lebih Faktor Verifikasi." },
  { "en": "Apa Itu Kontrol Akses Berbasis Peran (RBAC)?", "id": "Izin Akses Diberikan Berdasarkan Peran Pengguna." },
  { "en": "Apa Itu Forensik Digital?", "id": "Ilmu Memulihkan, Menyelidiki Materi Digital." },
  { "en": "Apa Itu Chain of Custody?", "id": "Dokumentasi Kronologis Penanganan Barang Bukti." },
  { "en": "Apa Itu Write Blocker?", "id": "Mencegah Perubahan Pada Media Penyimpanan Asli." },
  { "en": "Apa Itu Analisis Slack Space?", "id": "Memeriksa Ruang Tidak Terpakai Dalam Berkas." },
  { "en": "Apa Itu Teori Bahasa Formal?", "id": "Studi Bahasa Dan Tata Bahasa Abstrak." },
  { "en": "Apa Itu Otomata Hingga (Finite Automata)?", "id": "Model Komputasi Abstrak Sederhana." },
  { "en": "Apa Itu Otomata Hingga Deterministik (DFA)?", "id": "Setiap Keadaan Memiliki Tepat Satu Transisi." },
  { "en": "Apa Itu Otomata Hingga Non-deterministik (NFA)?", "id": "Dapat Memiliki Beberapa Transisi Untuk Input Sama." },
  { "en": "Apa Itu Ekspresi Reguler (Regular Expression)?", "id": "Urutan Karakter Menentukan Pola Pencarian." },
  { "en": "Apa Itu Tata Bahasa Bebas Konteks?", "id": "Tata Bahasa Di Mana Aturan Produksi Sederhana." },
  { "en": "Apa Itu Pushdown Automaton?", "id": "Otomata Hingga Dengan Memori Tumpukan (Stack)." },
  { "en": "Apa Itu Hirarki Chomsky?", "id": "Klasifikasi Bertingkat Dari Bahasa Formal." },
  { "en": "Apa Itu Mesin Turing?", "id": "Model Matematis Komputasi Yang Kuat." },
  { "en": "Apa Itu Tesis Church-Turing?", "id": "Menyatakan Komputer Efektif Dapat Mensimulasikan Mesin Turing." },
  { "en": "Apa Itu Halting Problem?", "id": "Masalah Penentuan Apakah Program Akan Berhenti." },
  { "en": "Apa Itu Teori Komputabilitas?", "id": "Mempelajari Masalah Mana Yang Dapat Diselesaikan." },
  { "en": "Apa Itu Teori Kompleksitas Komputasi?", "id": "Mempelajari Sumber Daya Yang Dibutuhkan Algoritma." },
  { "en": "Apa Itu Kelas Kompleksitas P?", "id": "Masalah Diselesaikan Dalam Waktu Polinomial." },
  { "en": "Apa Itu Kelas Kompleksitas NP?", "id": "Solusi Dapat Diverifikasi Dalam Waktu Polinomial." },
  { "en": "Apa Itu Masalah NP-Complete?", "id": "Masalah Tersulit Di Dalam Kelas NP." },
  { "en": "Apa Itu Masalah Kepuasan Boolean (SAT)?", "id": "Contoh Klasik Masalah NP-Complete." },
  { "en": "Apa Itu Kompiler?", "id": "Menerjemahkan Bahasa Pemrograman Tingkat Tinggi." },
  { "en": "Apa Itu Analisis Leksikal?", "id": "Tahap Awal Kompilasi, Memecah Kode Menjadi Token." },
  { "en": "Apa Itu Analisis Sintaksis (Parsing)?", "id": "Menganalisis Struktur Tata Bahasa Kode." },
  { "en": "Apa Itu Pohon Sintaksis Abstrak (AST)?", "id": "Representasi Pohon Struktur Kode." },
  { "en": "Apa Itu Analisis Semantik?", "id": "Memeriksa Makna Program, Aturan Tipe." },
  { "en": "Apa Itu Pembangkitan Kode Antara?", "id": "Menghasilkan Representasi Kode Tingkat Menengah." },
  { "en": "Apa Itu Optimisasi Kode?", "id": "Meningkatkan Efisiensi Kode Tanpa Mengubah Fungsi." },
  { "en": "Apa Itu Pembangkitan Kode?", "id": "Menghasilkan Kode Mesin Atau Bahasa Target." },
  { "en": "Apa Itu Linker?", "id": "Menggabungkan Berkas Objek Menjadi Satu Berkas." },
  { "en": "Apa Itu Loader?", "id": "Memuat Program Ke Memori Untuk Dieksekusi." },
  { "en": "Apa Itu Just-In-Time (JIT) Compilation?", "id": "Kompilasi Kode Saat Program Dijalankan." },
  { "en": "Apa Itu Bahasa Yang Diinterpretasikan?", "id": "Kode Dieksekusi Langsung Oleh Interpreter." },
  { "en": "Apa Itu Mesin Virtual?", "id": "Emulasi Perangkat Lunak Dari Sistem Komputer." },
  { "en": "Apa Itu Sistem Tenaga Listrik?", "id": "Pembangkitan, Transmisi, Distribusi Tenaga Listrik." },
  { "en": "Apa Itu Pembangkitan (Generation)?", "id": "Proses Mengubah Energi Menjadi Listrik." },
  { "en": "Apa Itu Transmisi (Transmission)?", "id": "Penyaluran Listrik Jarak Jauh Tegangan Tinggi." },
  { "en": "Apa Itu Distribusi (Distribution)?", "id": "Penyaluran Listrik Ke Pelanggan Akhir." },
  { "en": "Apa Itu Gardu Induk (Substation)?", "id": "Fasilitas Mengubah Level Tegangan Listrik." },
  { "en": "Apa Itu Jaringan Listrik (Grid)?", "id": "Jaringan Interkoneksi Untuk Penyaluran Listrik." },
  { "en": "Apa Itu Beban Listrik (Load)?", "id": "Perangkat Yang Mengkonsumsi Energi Listrik." },
  { "en": "Apa Itu Arus Bolak-Balik (AC)?", "id": "Arus Listrik Arahnya Berubah Periodik." },
  { "en": "Apa Itu Arus Searah (DC)?", "id": "Arus Listrik Mengalir Dalam Satu Arah." },
  { "en": "Apa Itu Frekuensi Sistem Tenaga?", "id": "Jumlah Siklus Gelombang AC Per Detik." },
  { "en": "Berapa Frekuensi Standar Di Amerika Utara?", "id": "Enam Puluh Hertz (60 Hz)." },
  { "en": "Apa Itu Sistem Tiga Fasa?", "id": "Sistem AC Menggunakan Tiga Konduktor Fasa." },
  { "en": "Apa Keuntungan Sistem Tiga Fasa?", "id": "Daya Lebih Konstan Dan Efisien." },
  { "en": "Apa Itu Generator Sinkron?", "id": "Mesin Utama Pembangkit Listrik Arus Bolak-balik." },
  { "en": "Apa Itu Transformator Daya?", "id": "Mengubah Level Tegangan Arus Bolak-balik." },
  { "en": "Apa Itu Pemutus Sirkuit (Circuit Breaker)?", "id": "Sakelar Otomatis Pelindung Dari Arus Berlebih." },
  { "en": "Apa Itu Relai Proteksi?", "id": "Mendeteksi Gangguan Dan Memberi Sinyal Trip." },
  { "en": "Apa Itu Gangguan (Fault)?", "id": "Kondisi Abnormal Seperti Hubung Singkat." },
  { "en": "Apa Itu Analisis Aliran Daya?", "id": "Menghitung Aliran Daya, Tegangan Jaringan." },
  { "en": "Apa Itu Stabilitas Sistem Tenaga?", "id": "Kemampuan Sistem Kembali Ke Keseimbangan." },
  { "en": "Apa Itu Kualitas Daya?", "id": "Karakteristik Tegangan, Arus, Dan Frekuensi." },
  { "en": "Apa Itu Harmonik?", "id": "Komponen Frekuensi Kelipatan Dari Frekuensi Dasar." },
  { "en": "Apa Itu Faktor Daya?", "id": "Rasio Daya Nyata Terhadap Daya Semu." },
  { "en": "Apa Itu Energi Terbarukan?", "id": "Energi Dari Sumber Daya Alam Berkelanjutan." },
  { "en": "Apa Itu Tenaga Surya Fotovoltaik?", "id": "Mengubah Langsung Cahaya Matahari Menjadi Listrik." },
  { "en": "Apa Itu Tenaga Angin?", "id": "Menggunakan Angin Memutar Turbin, Generator." },
  { "en": "Apa Itu Jaringan Cerdas (Smart Grid)?", "id": "Jaringan Listrik Modern Dengan Komunikasi Digital." },
  { "en": "Apa Itu Elektronika?", "id": "Ilmu Mengontrol Aliran Partikel Elektron." },
  { "en": "Apa Itu Komponen Pasif?", "id": "Komponen Tidak Dapat Menguatkan Daya Sinyal." },
  { "en": "Sebutkan Contoh Komponen Pasif?", "id": "Resistor, Kapasitor, Dan Induktor." },
  { "en": "Apa Itu Komponen Aktif?", "id": "Komponen Dapat Mengontrol Aliran Listrik." },
  { "en": "Sebutkan Contoh Komponen Aktif?", "id": "Transistor Dan Penguat Operasional." },
  { "en": "Apa Itu Sirkuit Analog?", "id": "Sirkuit Yang Memproses Sinyal Analog Kontinu." },
  { "en": "Apa Itu Sirkuit Digital?", "id": "Sirkuit Memproses Sinyal Digital Diskret." },
  { "en": "Apa Itu Semikonduktor?", "id": "Material Antara Konduktor Dan Isolator." },
  { "en": "Apa Itu Dioda?", "id": "Komponen Mengizinkan Arus Mengalir Satu Arah." },
  { "en": "Apa Itu Transistor?", "id": "Perangkat Semikonduktor Menguatkan, Mengalihkan Sinyal." },
  { "en": "Apa Itu Sirkuit Terpadu (IC)?", "id": "Satu Set Sirkuit Elektronik Pada Chip." },
  { "en": "Apa Itu Hukum Ohm?", "id": "V Sama Dengan I Dikalikan R." },
  { "en": "Apa Itu Hukum Arus Kirchhoff (KCL)?", "id": "Jumlah Arus Masuk Sama Dengan Keluar." },
  { "en": "Apa Itu Hukum Tegangan Kirchhoff (KVL)?", "id": "Jumlah Tegangan Rangkaian Tertutup Nol." },
  { "en": "Apa Itu Kapasitor?", "id": "Komponen Pasif Penyimpan Energi Medan Listrik." },
  { "en": "Apa Itu Induktor?", "id": "Komponen Pasif Penyimpan Energi Medan Magnet." },
  { "en": "Apa Itu Penguat Operasional (Op-Amp)?", "id": "Penguat Diferensial Dengan Penguatan Sangat Tinggi." },
  { "en": "Apa Itu Filter?", "id": "Sirkuit Melewatkan Frekuensi Tertentu." },
  { "en": "Apa Itu Osilator?", "id": "Sirkuit Menghasilkan Bentuk Gelombang Periodik." },
  { "en": "Apa Itu Gerbang Logika?", "id": "Blok Bangunan Dasar Sirkuit Digital." },
  { "en": "Apa Itu Flip-Flop?", "id": "Elemen Memori Menyimpan Satu Bit Data." },
  { "en": "Apa Itu Sistem Bilangan Biner?", "id": "Sistem Berbasis Dua (0 Dan 1)." },
  { "en": "Apa Itu Telekomunikasi?", "id": "Transmisi Informasi Jarak Jauh." },
  { "en": "Apa Itu Modulasi?", "id": "Menumpangkan Sinyal Informasi Ke Gelombang Pembawa." },
  { "en": "Apa Itu Demodulasi?", "id": "Mengekstrak Informasi Dari Gelombang Pembawa." },
  { "en": "Apa Itu Modulasi Amplitudo (AM)?", "id": "Amplitudo Pembawa Diubah Sesuai Informasi." },
  { "en": "Apa Itu Modulasi Frekuensi (FM)?", "id": "Frekuensi Pembawa Diubah Sesuai Informasi." },
  { "en": "Apa Itu Modulasi Fasa (PM)?", "id": "Fasa Pembawa Diubah Sesuai Informasi." },
  { "en": "Apa Itu Komunikasi Digital?", "id": "Transmisi Informasi Dalam Bentuk Digital." },
  { "en": "Apa Itu Sampling?", "id": "Mengukur Sinyal Analog Pada Interval Diskret." },
  { "en": "Apa Itu Kuantisasi?", "id": "Memetakan Nilai Sampel Ke Level Diskret." },
  { "en": "Apa Itu Pengkodean (Encoding)?", "id": "Mengubah Data Ke Format Tertentu." },
  { "en": "Apa Itu Bandwidth?", "id": "Rentang Frekuensi Yang Digunakan Oleh Sinyal." },
  { "en": "Apa Itu Antena?", "id": "Mengubah Sinyal Listrik Menjadi Gelombang Elektromagnetik." },
  { "en": "Apa Itu Serat Optik?", "id": "Media Transmisi Menggunakan Pulsa Cahaya." },
  { "en": "Apa Itu Jaringan Seluler?", "id": "Jaringan Komunikasi Nirkabel Berbasis Sel." },
  { "en": "Apa Itu Wi-Fi?", "id": "Teknologi Jaringan Area Lokal Nirkabel." },
  { "en": "Apa Itu GPS (Global Positioning System)?", "id": "Sistem Navigasi Global Berbasis Satelit." },
  { "en": "Apa Itu Teori Kendali?", "id": "Ilmu Mengontrol Perilaku Sistem Dinamis." },
  { "en": "Apa Itu Sistem Loop Terbuka?", "id": "Sistem Kontrol Tanpa Menggunakan Umpan Balik." },
  { "en": "Apa Itu Sistem Loop Tertutup?", "id": "Sistem Kontrol Menggunakan Umpan Balik." },
  { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Menggunakan Output Untuk Mempengaruhi Input." },
  { "en": "Apa Itu Stabilitas?", "id": "Kemampuan Sistem Mempertahankan Keseimbangan." },
  { "en": "Apa Itu Fungsi Transfer?", "id": "Rasio Output Terhadap Input Domain Laplace." },
  { "en": "Apa Itu Respon Waktu?", "id": "Perilaku Output Sistem Seiring Waktu." },
  { "en": "Apa Itu Respon Frekuensi?", "id": "Perilaku Output Terhadap Input Sinusoidal." },
  { "en": "Apa Itu Pengontrol PID (Proportional-Integral-Derivative)?", "id": "Mekanisme Kontrol Umpan Balik Paling Umum." },
  { "en": "Apa Itu Sistem Tertanam (Embedded Systems)?", "id": "Sistem Komputer Terdedikasi Fungsi Tertentu." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Kecil Pada Satu Sirkuit Terpadu." },
  { "en": "Apa Itu Pemrosesan Sinyal Digital (DSP)?", "id": "Memanipulasi Sinyal Menggunakan Teknik Digital." },
  { "en": "Apa Itu Transformasi Fourier Cepat (FFT)?", "id": "Algoritma Efisien Untuk Analisis Frekuensi." },
  { "en": "Apa Itu Robotika?", "id": "Bidang Rekayasa Untuk Desain Robot." },
  { "en": "Apa Itu Sensor Dalam Robotika?", "id": "Memberi Robot Informasi Tentang Lingkungannya." },
  { "en": "Apa Itu Aktuator Dalam Robotika?", "id": "Komponen Yang Menghasilkan Gerakan Fisik." },
  { "en": "Apa Itu Kecerdasan Buatan (AI)?", "id": "Simulasi Kecerdasan Manusia Oleh Mesin." },
  { "en": "Apa Itu Pembelajaran Mesin (Machine Learning)?", "id": "Subset AI Yang Belajar Dari Data." },
  { "en": "Apa Itu Visi Komputer?", "id": "AI Menginterpretasi Dan Memahami Dunia Visual." },
  { "en": "Apa Itu Elektronika Daya?", "id": "Kontrol Dan Konversi Daya Listrik Efisien." },
  { "en": "Apa Itu Penyearah?", "id": "Mengubah Arus Bolak-Balik Menjadi Arus Searah." },
  { "en": "Apa Itu Inverter?", "id": "Mengubah Arus Searah Menjadi Arus Bolak-Balik." },
  { "en": "Apa Itu Konverter DC-Ke-DC?", "id": "Mengubah Satu Level Tegangan DC Lainnya." },
  { "en": "Apa Itu Sakelar Semikonduktor?", "id": "Transistor (MOSFET, IGBT) Digunakan Elektronika Daya." },
  { "en": "Apa Itu Fotonika?", "id": "Ilmu Teknologi Pembangkitan, Manipulasi Foton." },
  { "en": "Apa Itu Laser?", "id": "Sumber Cahaya Koheren Dan Monokromatik." },
  { "en": "Apa Itu Serat Optik?", "id": "Pemandu Gelombang Transparan Untuk Transmisi Cahaya." },
  { "en": "Apa Itu Sel Surya?", "id": "Perangkat Mengubah Energi Cahaya Menjadi Listrik." },
  { "en": "Apa Itu Nanoteknologi?", "id": "Manipulasi Materi Pada Skala Atom, Molekuler." },
  { "en": "Apa Itu Material Nano?", "id": "Material Dengan Setidaknya Satu Dimensi Nanometer." },
  { "en": "Apa Itu Elektromagnetisme?", "id": "Studi Interaksi Antara Muatan Listrik." },
  { "en": "Apa Itu Persamaan Maxwell?", "id": "Kumpulan Persamaan Dasar Elektromagnetisme." },
  { "en": "Apa Itu Gelombang Elektromagnetik?", "id": "Getaran Medan Listrik, Magnet Yang Merambat." },
  { "en": "Apa Itu Spektrum Elektromagnetik?", "id": "Rentang Semua Jenis Radiasi Elektromagnetik." },
  { "en": "Apa Itu Sirkuit RLC (Resistor-Induktor-Kapasitor)?", "id": "Sirkuit Listrik Terdiri Resistor, Induktor, Kapasitor." },
  { "en": "Apa Itu Resonansi Dalam Sirkuit RLC?", "id": "Frekuensi Di Mana Reaktansi Induktif, Kapasitif Sama." },
  { "en": "Apa Itu Faktor Kualitas (Q)?", "id": "Ukuran Selektivitas Rangkaian Resonansi." },
  { "en": "Apa Itu Sirkuit Terkopel Magnetis?", "id": "Sirkuit Dengan Induktansi Timbal Balik." },
  { "en": "Apa Itu Induktansi Timbal Balik?", "id": "Induksi Tegangan Dalam Satu Kumparan." },
  { "en": "Apa Itu Koefisien Kopling (k)?", "id": "Ukuran Fraksi Fluks Magnetik." },
  { "en": "Apa Itu Konvensi Titik (Dot Convention)?", "id": "Menentukan Polaritas Tegangan Induksi Timbal Balik." },
  { "en": "Apa Itu Jaringan Dua Gerbang?", "id": "Sirkuit Listrik Dengan Dua Pasang Terminal." },
  { "en": "Apa Itu Parameter Z (Impedansi)?", "id": "Mendeskripsikan Jaringan Dua Gerbang." },
  { "en": "Apa Itu Parameter Y (Admitansi)?", "id": "Mendeskripsikan Jaringan Dua Gerbang." },
  { "en": "Apa Itu Parameter Hibrida (h)?", "id": "Mendeskripsikan Jaringan Dua Gerbang." },
  { "en": "Apa Itu Parameter ABCD (Transmisi)?", "id": "Mendeskripsikan Jaringan Dua Gerbang." },
  { "en": "Apa Itu Respons Frekuensi?", "id": "Perilaku Sirkuit Terhadap Frekuensi Input." },
  { "en": "Apa Itu Plot Bode?", "id": "Grafik Penguatan Dan Fasa Vs Frekuensi." },
  { "en": "Apa Itu Desibel (dB)?", "id": "Satuan Logaritmik Untuk Rasio Penguatan." },
  { "en": "Apa Itu Dekade?", "id": "Perubahan Frekuensi Faktor Sepuluh." },
  { "en": "Apa Itu Oktaf?", "id": "Perubahan Frekuensi Faktor Dua." },
  { "en": "Apa Itu Frekuensi Cutoff?", "id": "Frekuensi Di Mana Penguatan Turun 3 dB." },
  { "en": "Apa Itu Filter Low-Pass?", "id": "Melewatkan Frekuensi Rendah, Meredam Tinggi." },
  { "en": "Apa Itu Filter High-Pass?", "id": "Melewatkan Frekuensi Tinggi, Meredam Rendah." },
  { "en": "Apa Itu Filter Band-Pass?", "id": "Melewatkan Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Filter Band-Stop?", "id": "Meredam Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Filter Pasif?", "id": "Filter Menggunakan Komponen Pasif Saja." },
  { "en": "Apa Itu Filter Aktif?", "id": "Filter Menggunakan Komponen Aktif (Op-Amp)." },
  { "en": "Apa Itu Respons Butterworth?", "id": "Respons Passband Datar Maksimal." },
  { "en": "Apa Itu Respons Chebyshev?", "id": "Roll-off Lebih Tajam Dengan Riak Passband." },
  { "en": "Apa Itu Simetri Genap?", "id": "Sinyal Di Mana f(t) Sama Dengan f(-t)." },
  { "en": "Apa Itu Simetri Ganjil?", "id": "Sinyal Di Mana f(t) Sama Dengan -f(-t)." },
  { "en": "Apa Itu Daya Rata-rata?", "id": "Daya Sebenarnya Yang Dikonsumsi Beban." },
  { "en": "Apa Itu Nilai Efektif (RMS)?", "id": "Nilai DC Yang Menghasilkan Pemanasan Sama." },
  { "en": "Apa Itu Daya Semu?", "id": "Produk Tegangan RMS Dan Arus RMS." },
  { "en": "Apa Itu Daya Reaktif?", "id": "Daya Yang Berosilasi Antara Sumber, Beban." },
  { "en": "Apa Itu Segitiga Daya?", "id": "Hubungan Vektorial Antara Daya Nyata, Reaktif, Semu." },
  { "en": "Apa Itu Koreksi Faktor Daya?", "id": "Membuat Faktor Daya Lebih Dekat Ke Satu." },
  { "en": "Apa Itu Sistem Listrik Seimbang?", "id": "Sistem Tiga Fasa Dengan Beban Sama." },
  { "en": "Apa Itu Hubungan Bintang (Wye)?", "id": "Konfigurasi Tiga Fasa Dengan Titik Netral." },
  { "en": "Apa Itu Hubungan Delta?", "id": "Konfigurasi Tiga Fasa Tanpa Titik Netral." },
  { "en": "Apa Itu Urutan Fasa?", "id": "Urutan Tegangan Mencapai Nilai Puncaknya." },
  { "en": "Apa Itu Daya Tiga Fasa?", "id": "Total Daya Dalam Sistem Tiga Fasa." },
  { "en": "Apa Itu Komponen Simetris?", "id": "Metode Menganalisis Sistem Tak Seimbang." },
  { "en": "Apa Itu Respons Alami?", "id": "Perilaku Sirkuit Tanpa Sumber Eksternal." },
  { "en": "Apa Itu Respons Paksa?", "id": "Perilaku Sirkuit Akibat Sumber Eksternal." },
  { "en": "Apa Itu Konstanta Waktu?", "id": "Ukuran Seberapa Cepat Sirkuit Merespons." },
  { "en": "Apa Itu Sistem Orde Pertama?", "id": "Sirkuit Dengan Satu Elemen Penyimpan Energi." },
  { "en": "Apa Itu Sistem Orde Kedua?", "id": "Sirkuit Dengan Dua Elemen Penyimpan Energi." },
  { "en": "Apa Itu Redaman (Damping)?", "id": "Efek Disipasi Energi Dalam Osilasi." },
  { "en": "Apa Itu Keadaan Teredam Kritis?", "id": "Respon Tercepat Tanpa Osilasi." },
  { "en": "Apa Itu Keadaan Kurang Teredam?", "id": "Respon Yang Berosilasi Sebelum Stabil." },
  { "en": "Apa Itu Keadaan Lebih Teredam?", "id": "Respon Lambat Tanpa Osilasi." },
  { "en": "Apa Itu Teorema Superposisi?", "id": "Menganalisis Efek Setiap Sumber Secara Terpisah." },
  { "en": "Apa Itu Transformasi Sumber?", "id": "Mengubah Sumber Tegangan Menjadi Sumber Arus." },
  { "en": "Apa Itu Ekuivalen Thevenin?", "id": "Menyederhanakan Sirkuit Menjadi Sumber Tegangan." },
  { "en": "Apa Itu Ekuivalen Norton?", "id": "Menyederhanakan Sirkuit Menjadi Sumber Arus." },
  { "en": "Apa Itu Teorema Transfer Daya Maksimum?", "id": "Impedansi Beban Sama Dengan Impedansi Sumber." },
  { "en": "Apa Itu Teori Semikonduktor?", "id": "Fisika Material Semikonduktor." },
  { "en": "Apa Itu Semikonduktor Intrinsik?", "id": "Semikonduktor Murni Tanpa Doping." },
  { "en": "Apa Itu Semikonduktor Ekstrinsik?", "id": "Semikonduktor Dengan Penambahan Dopant." },
  { "en": "Apa Itu Doping?", "id": "Proses Menambahkan Ketidakmurnian Ke Semikonduktor." },
  { "en": "Apa Itu Semikonduktor Tipe-N?", "id": "Semikonduktor Dengan Kelebihan Elektron." },
  { "en": "Apa Itu Semikonduktor Tipe-P?", "id": "Semikonduktor Dengan Kelebihan Lubang (Hole)." },
  { "en": "Apa Itu Simpangan P-N?", "id": "Batas Antara Material Tipe-P, Tipe-N." },
  { "en": "Apa Itu Bias Maju?", "id": "Tegangan Diterapkan Mengurangi Daerah Deplesi." },
  { "en": "Apa Itu Bias Mundur?", "id": "Tegangan Diterapkan Memperluas Daerah Deplesi." },
  { "en": "Apa Itu Dioda Penyearah?", "id": "Mengubah Arus Bolak-Balik Menjadi Arus Searah." },
  { "en": "Apa Itu Dioda Zener?", "id": "Dioda Dirancang Beroperasi Dalam Keadaan Rusak." },
  { "en": "Apa Fungsi Dioda Zener?", "id": "Sebagai Regulator Tegangan." },
  { "en": "Apa Itu Dioda Pemancar Cahaya (LED)?", "id": "Dioda Yang Memancarkan Cahaya Saat Bias Maju." },
  { "en": "Apa Itu Transistor Bipolar (BJT)?", "id": "Transistor Yang Dikendalikan Oleh Arus." },
  { "en": "Apa Itu Transistor Efek Medan (FET)?", "id": "Transistor Yang Dikendalikan Oleh Tegangan." },
  { "en": "Apa Itu Daerah Aktif BJT?", "id": "Daerah Operasi Untuk Amplifikasi Linear." },
  { "en": "Apa Itu Daerah Jenuh (Saturasi)?", "id": "Transistor Bertindak Seperti Sakelar Tertutup." },
  { "en": "Apa Itu Daerah Cutoff?", "id": "Transistor Bertindak Seperti Sakelar Terbuka." },
  { "en": "Apa Itu Penguat Common-Emitter?", "id": "Konfigurasi Penguat BJT Paling Umum." },
  { "en": "Apa Itu Penguat Common-Collector?", "id": "Dikenal Sebagai Pengikut Emitor." },
  { "en": "Apa Itu Penguat Common-Base?", "id": "Konfigurasi Penguat BJT Lainnya." },
  { "en": "Apa Itu MOSFET?", "id": "Metal-Oxide-Semiconductor Field-Effect Transistor." },
  { "en": "Apa Itu Gerbang (Gate) MOSFET?", "id": "Terminal Kontrol MOSFET." },
  { "en": "Apa Itu Logika CMOS?", "id": "Complementary Metal-Oxide-Semiconductor." },
  { "en": "Apa Keuntungan Logika CMOS?", "id": "Konsumsi Daya Statis Sangat Rendah." },
  { "en": "Apa Itu Penguat Operasional (Op-Amp)?", "id": "Penguat Diferensial Penguatan Sangat Tinggi." },
  { "en": "Apa Itu Penguat Pembalik?", "id": "Konfigurasi Op-Amp Membalik Fasa Sinyal." },
  { "en": "Apa Itu Penguat Tak-Pembalik?", "id": "Konfigurasi Op-Amp Menjaga Fasa Sinyal." },
  { "en": "Apa Itu Pengikut Tegangan?", "id": "Penyangga Impedansi Dengan Penguatan Satu." },
  { "en": "Apa Itu Sirkuit Penjumlah (Summing)?", "id": "Menjumlahkan Beberapa Sinyal Tegangan." },
  { "en": "Apa Itu Sirkuit Diferensiator?", "id": "Menghasilkan Output Turunan Dari Input." },
  { "en": "Apa Itu Sirkuit Integrator?", "id": "Menghasilkan Output Integral Dari Input." },
  { "en": "Apa Itu Komparator?", "id": "Membandingkan Dua Tegangan Input." },
  { "en": "Apa Itu Pemicu Schmitt (Schmitt Trigger)?", "id": "Komparator Dengan Histeresis." },
  { "en": "Apa Itu Multivibrator Astabil?", "id": "Osilator Menghasilkan Gelombang Persegi." },
  { "en": "Apa Itu Multivibrator Monostabil?", "id": "Penghasil Pulsa Tunggal (One-Shot)." },
  { "en": "Apa Itu IC Timer 555?", "id": "Sirkuit Terpadu Populer Untuk Pewaktuan." },
  { "en": "Apa Itu Phase-Locked Loop (PLL)?", "id": "Sistem Umpan Balik Sinkronisasi Fasa." },
  { "en": "Apa Itu Aljabar Boolean?", "id": "Sistem Matematika Untuk Logika Digital." },
  { "en": "Apa Itu Gerbang AND, OR, NOT?", "id": "Operasi Logika Dasar." },
  { "en": "Apa Itu Gerbang Universal?", "id": "Gerbang NAND Dan NOR." },
  { "en": "Apa Itu Peta Karnaugh?", "id": "Metode Grafis Penyederhanaan Ekspresi Logika." },
  { "en": "Apa Itu Multiplekser (MUX)?", "id": "Memilih Satu Dari Banyak Input." },
  { "en": "Apa Itu Demultiplekser (DEMUX)?", "id": "Mengarahkan Satu Input Ke Banyak Output." },
  { "en": "Apa Itu Encoder?", "id": "Mengubah Input Aktif Menjadi Kode Biner." },
  { "en": "Apa Itu Dekoder?", "id": "Mengaktifkan Satu Output Berdasarkan Kode." },
  { "en": "Apa Itu Penjumlah Setengah (Half Adder)?", "id": "Menjumlahkan Dua Bit Tunggal." },
  { "en": "Apa Itu Penjumlah Penuh (Full Adder)?", "id": "Menjumlahkan Tiga Bit (Dengan Carry-In)." },
  { "en": "Apa Itu Sirkuit Aritmetika?", "id": "Sirkuit Digital Melakukan Operasi Matematika." },
  { "en": "Apa Itu Latch?", "id": "Elemen Memori Dasar, Sensitif Level." },
  { "en": "Apa Itu Flip-Flop?", "id": "Elemen Memori Dasar, Sensitif Tepi." },
  { "en": "Apa Itu Register Geser?", "id": "Menyimpan Dan Menggeser Data." },
  { "en": "Apa Itu Penghitung (Counter)?", "id": "Sirkuit Menghitung Urutan Pulsa." },
  { "en": "Apa Itu Memori Akses Acak Statis (SRAM)?", "id": "Memori Volatil Cepat Berbasis Flip-Flop." },
  { "en": "Apa Itu Memori Akses Acak Dinamis (DRAM)?", "id": "Memori Volatil Kepadatan Tinggi Berbasis Kapasitor." },
  { "en": "Mengapa DRAM (Dynamic Random-Access Memory) Perlu Disegarkan?", "id": "Muatan Kapasitor Bocor Seiring Waktu." },
  { "en": "Apa Itu Konverter Analog-ke-Digital (ADC)?", "id": "Mengubah Sinyal Analog Menjadi Data Digital." },
  { "en": "Apa Itu Konverter Digital-ke-Analog (DAC)?", "id": "Mengubah Data Digital Menjadi Sinyal Analog." },
  { "en": "Apa Itu Resolusi Dalam ADC/DAC?", "id": "Jumlah Bit Yang Digunakan Untuk Representasi." },
  { "en": "Apa Itu Laju Pencuplikan (Sampling Rate)?", "id": "Seberapa Cepat Sinyal Analog Diukur." },
  { "en": "Apa Itu Aliasing Dalam Sampling Sinyal?", "id": "Distorsi Akibat Laju Pencuplikan Rendah." },
  { "en": "Apa Itu Teorema Nyquist?", "id": "Laju Sampling Harus Dua Kali Frekuensi." },
  { "en": "Apa Itu Filter Anti-Aliasing?", "id": "Filter Low-Pass Sebelum Proses Sampling." },
  { "en": "Apa Itu Telekomunikasi?", "id": "Transmisi Informasi Jarak Jauh." },
  { "en": "Apa Itu Modulasi?", "id": "Menumpangkan Informasi Ke Sinyal Pembawa." },
  { "en": "Apa Itu Demodulasi?", "id": "Mengekstrak Informasi Dari Sinyal Pembawa." },
  { "en": "Apa Itu Modulasi Amplitudo (AM)?", "id": "Amplitudo Pembawa Bervariasi Sesuai Informasi." },
  { "en": "Apa Itu Modulasi Frekuensi (FM)?", "id": "Frekuensi Pembawa Bervariasi Sesuai Informasi." },
  { "en": "Apa Itu Modulasi Fasa (PM)?", "id": "Fasa Pembawa Bervariasi Sesuai Informasi." },
  { "en": "Apa Itu Antena?", "id": "Mengubah Gelombang Terpandu Menjadi Ruang Bebas." },
  { "en": "Apa Itu Polarisasi Antena?", "id": "Orientasi Medan Listrik Yang Dipancarkan." },
  { "en": "Apa Itu Penguatan (Gain) Antena?", "id": "Kemampuan Antena Memfokuskan Energi." },
  { "en": "Apa Itu Pola Radiasi?", "id": "Pola Pancaran Energi Dari Sebuah Antena." },
  { "en": "Apa Itu Sistem Kendali?", "id": "Sistem Yang Mengatur Perilaku Sistem Lain." },
  { "en": "Apa Itu Sistem Loop Terbuka?", "id": "Sistem Kendali Tanpa Umpan Balik." },
  { "en": "Apa Itu Sistem Loop Tertutup?", "id": "Sistem Kendali Dengan Umpan Balik." },
  { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Menggunakan Sinyal Output Mengoreksi Sistem." },
  { "en": "Apa Itu Fungsi Transfer?", "id": "Rasio Matematis Output Terhadap Input." },
  { "en": "Apa Itu Stabilitas Sistem Kendali?", "id": "Kemampuan Sistem Kembali Ke Keseimbangan." },
  { "en": "Apa Itu Pengontrol PID (Proportional-Integral-Derivative)?", "id": "Mekanisme Kontrol Umpan Balik Populer." },
  { "en": "Apa Itu Pemrosesan Sinyal Digital (DSP)?", "id": "Memanipulasi Sinyal Menggunakan Komputasi Digital." },
  { "en": "Apa Itu Transformasi Fourier Cepat (FFT)?", "id": "Algoritma Efisien Untuk Analisis Spektrum." },
  { "en": "Apa Itu Filter Digital?", "id": "Memodifikasi Atau Meningkatkan Sinyal Digital." },
  { "en": "Apa Itu Elektronika Daya?", "id": "Aplikasi Elektronika Untuk Konversi Daya." },
  { "en": "Apa Itu Penyearah?", "id": "Mengubah Arus Bolak-Balik Menjadi Arus Searah." },
  { "en": "Apa Itu Inverter?", "id": "Mengubah Arus Searah Menjadi Arus Bolak-Balik." },
  { "en": "Apa Itu Konverter Buck?", "id": "Konverter DC-DC Penurun Tegangan." },
  { "en": "Apa Itu Konverter Boost?", "id": "Konverter DC-DC Penaik Tegangan." },
  { "en": "Apa Itu Robotika?", "id": "Ilmu Dan Teknologi Tentang Robot." },
  { "en": "Apa Itu Derajat Kebebasan (DOF)?", "id": "Jumlah Gerakan Independen Sebuah Robot." },
  { "en": "Apa Itu Kinematika?", "id": "Studi Gerakan Tanpa Mempertimbangkan Gaya." },
  { "en": "Apa Itu Aktuator Robot?", "id": "Motor Atau Penggerak Dalam Robot." },
  { "en": "Apa Itu End-Effector?", "id": "Alat Di Ujung Lengan Robot." },
  { "en": "Apa Itu Sistem Tenaga Listrik?", "id": "Pembangkitan, Transmisi, Distribusi Tenaga Listrik." },
  { "en": "Apa Itu Generator Sinkron?", "id": "Mesin Utama Pembangkit Listrik AC." },
  { "en": "Apa Itu Jaringan Transmisi?", "id": "Menyalurkan Listrik Jarak Jauh." },
  { "en": "Apa Itu Gardu Induk?", "id": "Fasilitas Mengubah Dan Mengalihkan Listrik." },
  { "en": "Apa Itu Kualitas Daya?", "id": "Ukuran Kestabilan Sinyal Listrik." },
  { "en": "Apa Itu Visi Komputer?", "id": "Kemampuan Komputer Untuk 'Melihat'." },
  { "en": "Apa Itu Pembelajaran Mesin?", "id": "Algoritma Yang Belajar Dari Data." },
  { "en": "Apa Itu Jaringan Saraf Tiruan?", "id": "Model Komputasi Terinspirasi Otak Manusia." },
  { "en": "Apa Itu Elektromagnetisme?", "id": "Studi Medan Listrik Dan Medan Magnet." },
  { "en": "Apa Itu Persamaan Maxwell?", "id": "Kumpulan Persamaan Dasar Elektromagnetisme." },
  { "en": "Apa Itu Gelombang Elektromagnetik?", "id": "Perambatan Energi Melalui Ruang." },
  { "en": "Apa Itu Fotonika?", "id": "Ilmu Dan Aplikasi Cahaya (Foton)." },
  { "en": "Apa Itu Laser?", "id": "Sumber Cahaya Koheren Intensitas Tinggi." },
  { "en": "Apa Itu Serat Optik?", "id": "Pemandu Gelombang Transparan Untuk Komunikasi Cahaya." },
  { "en": "Apa Itu Nanoteknologi?", "id": "Rekayasa Pada Skala Atom Dan Molekul." },
  { "en": "Apa Itu Transistor Film Tipis?", "id": "Transistor Dibangun Di Atas Substrat." },
  { "en": "Apa Itu Sirkuit Terkopel Magnetis?", "id": "Sirkuit Dengan Interaksi Medan Magnet." },
  { "en": "Apa Itu Induktansi Timbal Balik?", "id": "Induksi Tegangan Antara Kumparan Berdekatan." },
  { "en": "Apa Itu Koefisien Kopling?", "id": "Ukuran Kekuatan Kopling Magnetik." },
  { "en": "Apa Itu Jaringan Dua Pintu?", "id": "Sirkuit Dengan Pasangan Terminal Input, Output." },
  { "en": "Apa Itu Parameter Hibrida (h)?", "id": "Parameter Untuk Memodelkan Transistor." },
  { "en": "Apa Itu Respons Frekuensi?", "id": "Perilaku Sirkuit Terhadap Frekuensi Berbeda." },
  { "en": "Apa Itu Frekuensi Pojok (Corner Frequency)?", "id": "Nama Lain Untuk Frekuensi Cutoff." },
  { "en": "Apa Itu Filter Butterworth?", "id": "Filter Dengan Respons Passband Sangat Datar." },
  { "en": "Apa Itu Filter Chebyshev?", "id": "Filter Dengan Roll-off Tajam, Riak Passband." },
  { "en": "Apa Itu Daya Kompleks?", "id": "Representasi Vektor Dari Daya Listrik AC." },
  { "en": "Apa Itu Daya Reaktif?", "id": "Daya Yang Disimpan, Dikembalikan Oleh Beban." },
  { "en": "Apa Itu Daya Semu?", "id": "Besaran Total Daya Dalam Sirkuit AC." },
  { "en": "Apa Itu Koreksi Faktor Daya?", "id": "Meningkatkan Efisiensi Penyaluran Daya Listrik." },
  { "en": "Apa Itu Urutan Fasa?", "id": "Urutan Tegangan Tiga Fasa Mencapai Puncak." },
  { "en": "Apa Itu Respons Alami Sirkuit?", "id": "Perilaku Sirkuit Tanpa Sumber Eksternal." },
  { "en": "Apa Itu Respons Paksa Sirkuit?", "id": "Perilaku Sirkuit Akibat Sumber Eksternal." },
  { "en": "Apa Itu Redaman (Damping)?", "id": "Efek Disipasi Energi Dalam Osilasi." },
  { "en": "Apa Itu Keadaan Teredam Kritis?", "id": "Respon Tercepat Tanpa Adanya Osilasi." },
  { "en": "Apa Itu Teorema Thevenin?", "id": "Menyederhanakan Sirkuit Menjadi Sumber Tegangan." },
  { "en": "Apa Itu Teorema Norton?", "id": "Menyederhanakan Sirkuit Menjadi Sumber Arus." },
  { "en": "Apa Itu Teorema Transfer Daya Maksimum?", "id": "Impedansi Beban Harus Sama Konjugat Sumber." },
  { "en": "Apa Itu Doping Semikonduktor?", "id": "Menambahkan Atom Asing Mengubah Konduktivitas." },
  { "en": "Apa Itu Simpangan P-N?", "id": "Wilayah Pertemuan Semikonduktor Tipe-P, Tipe-N." },
  { "en": "Apa Itu Daerah Deplesi?", "id": "Wilayah Tanpa Pembawa Muatan Bebas." },
  { "en": "Apa Itu Bias Maju?", "id": "Mengurangi Daerah Deplesi, Mengalirkan Arus." },
  { "en": "Apa Itu Bias Mundur?", "id": "Memperluas Daerah Deplesi, Menghambat Arus." },
  { "en": "Apa Itu Dioda Zener?", "id": "Dioda Dirancang Bekerja Di Daerah Rusak." },
  { "en": "Apa Itu Transistor Bipolar (BJT)?", "id": "Perangkat Tiga Lapis Semikonduktor." },
  { "en": "Apa Itu Daerah Aktif BJT?", "id": "Wilayah Operasi Untuk Fungsi Amplifikasi." },
  { "en": "Apa Itu Daerah Jenuh BJT?", "id": "Transistor Bertindak Seperti Sakelar Tertutup." },
  { "en": "Apa Itu Daerah Cutoff BJT?", "id": "Transistor Bertindak Seperti Sakelar Terbuka." },
  { "en": "Apa Itu Pengikut Emitor?", "id": "Konfigurasi Penguat BJT Penguatan Tegangan Satu." },
  { "en": "Apa Itu MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor)?", "id": "Transistor Dikendalikan Oleh Medan Listrik." },
  { "en": "Apa Itu Logika CMOS (Complementary Metal-Oxide-Semiconductor)?", "id": "Menggunakan Pasangan Transistor NMOS Dan PMOS." },
  { "en": "Apa Itu Ground Virtual Op-Amp?", "id": "Titik Input Pembalik Dianggap Berpotensial Nol." },
  { "en": "Apa Itu Penguat Penjumlah?", "id": "Konfigurasi Op-Amp Menjumlahkan Beberapa Tegangan." },
  { "en": "Apa Itu Sirkuit Integrator?", "id": "Menghasilkan Output Integral Sinyal Input." },
  { "en": "Apa Itu Sirkuit Diferensiator?", "id": "Menghasilkan Output Turunan Sinyal Input." },
  { "en": "Apa Itu Gerbang Universal?", "id": "Gerbang NAND Dan NOR." },
  { "en": "Apa Itu Peta Karnaugh?", "id": "Alat Grafis Untuk Menyederhanakan Fungsi Logika." },
  { "en": "Apa Itu Multiplekser (MUX)?", "id": "Memilih Satu Sinyal Dari Banyak Sinyal." },
  { "en": "Apa Itu Demultiplekser (DEMUX)?", "id": "Mengirim Satu Sinyal Ke Banyak Jalur." },
  { "en": "Apa Itu Encoder?", "id": "Mengubah Sinyal Input Ke Kode Biner." },
  { "en": "Apa Itu Dekoder?", "id": "Mengubah Kode Biner Ke Sinyal Output." },
  { "en": "Apa Itu Penjumlah Penuh (Full Adder)?", "id": "Menjumlahkan Tiga Bit (Termasuk Carry-in)." },
  { "en": "Apa Itu Latch?", "id": "Elemen Memori Sensitif Terhadap Level Sinyal." },
  { "en": "Apa Itu Sirkuit Penjepit (Clamper)?", "id": "Menggeser Level DC Suatu Sinyal AC." },
  { "en": "Apa Itu Sirkuit Pemotong (Clipper)?", "id": "Memotong Bagian Sinyal Di Level Tertentu." },
  { "en": "Apa Nama Lain Sirkuit Pemotong?", "id": "Limiter Atau Amplitude Slicer." },
  { "en": "Apa Itu Dioda Penjepit?", "id": "Komponen Utama Dalam Rangkaian Penjepit." },
  { "en": "Apa Itu Penyearah Presisi?", "id": "Penyearah Menggunakan Op-Amp Untuk Sinyal Kecil." },
  { "en": "Apa Itu Detektor Puncak (Peak Detector)?", "id": "Sirkuit Menangkap, Menahan Nilai Puncak." },
  { "en": "Apa Itu Amplifier Logaritmik?", "id": "Output Proporsional Logaritma Sinyal Input." },
  { "en": "Apa Itu Amplifier Anti-Logaritmik?", "id": "Output Proporsional Eksponensial Sinyal Input." },
  { "en": "Apa Itu Pengali Analog (Analog Multiplier)?", "id": "Sirkuit Menghasilkan Perkalian Dua Sinyal." },
  { "en": "Apa Itu Rangkaian Sampel-dan-Tahan?", "id": "Mencuplik Tegangan Input, Menahannya Konstan." },
  { "en": "Apa Itu Regenerative Braking?", "id": "Mengubah Energi Kinetik Menjadi Energi Listrik." },
  { "en": "Apa Itu Field Oriented Control (FOC)?", "id": "Metode Kontrol Presisi Motor AC." },
  { "en": "Apa Nama Lain Field Oriented Control (FOC)?", "id": "Kontrol Vektor (Vector Control)." },
  { "en": "Apa Itu Transformasi Clarke?", "id": "Mengubah Variabel Tiga Fasa Ke Dua Sumbu." },
  { "en": "Apa Itu Transformasi Park?", "id": "Mengubah Variabel Dua Sumbu Diam Ke Berputar." },
  { "en": "Apa Itu Enkoder Kuadratur?", "id": "Encoder Memberikan Informasi Posisi Dan Arah." },
  { "en": "Apa Fungsi Sinyal Indeks Pada Enkoder?", "id": "Satu Pulsa Per Putaran Untuk Referensi." },
  { "en": "Apa Itu Magic Tee?", "id": "Komponen Pemandu Gelombang Hibrida Empat Port." },
  { "en": "Apa Itu Power Added Efficiency (PAE)?", "id": "Ukuran Efisiensi Untuk Penguat Daya RF." },
  { "en": "Apa Itu Resonator Cincin Celah?", "id": "Elemen Resonansi Dasar Untuk Metamaterial." },
  { "en": "Apa Itu Permukaan Selektif Frekuensi (FSS)?", "id": "Permukaan Periodik Reflektif/Transmisif." },
  { "en": "Apa Itu Total Isotropic Sensitivity (TIS)?", "id": "Ukuran Kinerja Sensitivitas Penerima Radio." },
  { "en": "Apa Itu Total Radiated Power (TRP)?", "id": "Ukuran Total Daya Dipancarkan Antena." },
  { "en": "Apa Itu Locational Marginal Pricing (LMP)?", "id": "Harga Listrik Berbeda Berdasarkan Lokasi Jaringan." },
  { "en": "Apa Itu Pasar Kapasitas?", "id": "Pasar Menjamin Ketersediaan Pembangkit Listrik." },
  { "en": "Apa Itu IEEE (Institute of Electrical and Electronics Engineers) 1588?", "id": "Protokol Waktu Presisi (Precision Time Protocol)." },
  { "en": "Apa Itu Network Time Protocol (NTP)?", "id": "Protokol Sinkronisasi Waktu Di Jaringan Komputer." },
  { "en": "Apa Itu Efektivitas Pelindung (Shielding Effectiveness)?", "id": "Ukuran Kemampuan Perisai Meredam Medan." },
  { "en": "Apa Itu Kerugian Penyerapan (Absorption Loss)?", "id": "Pelemahan Medan Saat Melewati Material." },
  { "en": "Apa Itu Kerugian Pantulan (Reflection Loss)?", "id": "Pelemahan Akibat Ketidaksesuaian Impedansi." },
  { "en": "Apa Itu Via Jahitan (Stitching Vias)?", "id": "Rangkaian Via Penghubung Bidang Ground PCB." },
  { "en": "Apa Itu Sensor Magnetoresistif Anisotropik (AMR)?", "id": "Sensor Medan Magnet Berbasis Resistansi." },
  { "en": "Apa Itu Sensor Giant Magnetoresistive (GMR)?", "id": "Sensor Magnetik Lebih Sensitif Dari AMR." },
  { "en": "Apa Itu Giroskop Serat Optik (FOG)?", "id": "Sensor Rotasi Berpresisi Tinggi Berbasis Cahaya." },
  { "en": "Apa Itu Efek Sagnac?", "id": "Prinsip Fisika Di Balik Giroskop Optik." },
  { "en": "Apa Itu Assignment Blocking Dalam Verilog?", "id": "Penugasan Dieksekusi Secara Berurutan." },
  { "en": "Apa Itu Assignment Non-blocking Dalam Verilog?", "id": "Penugasan Dieksekusi Secara Paralel." },
  { "en": "Apa Itu Perintah `generate` Dalam Verilog?", "id": "Membuat Instance Perangkat Keras Berulang." },
  { "en": "Apa Beda FPGA (Field-Programmable Gate Array) Dan CPLD?", "id": "FPGA Lebih Fleksibel, CPLD Lebih Deterministik." },
  { "en": "Apa Itu Bitstream?", "id": "Berkas Data Untuk Mengkonfigurasi Perangkat FPGA." },
  { "en": "Apa Itu Block RAM (BRAM)?", "id": "Blok Memori Khusus Tertanam Dalam FPGA." },
  { "en": "Apa Itu Blok DSP (Digital Signal Processing) Dalam FPGA?", "id": "Perangkat Keras Khusus Operasi Matematika." },
  { "en": "Apa Itu Soft Core Processor?", "id": "CPU Diimplementasikan Dalam Logika FPGA." },
  { "en": "Apa Itu Hard Core Processor?", "id": "CPU Fisik Terintegrasi Dalam Chip FPGA." },
  { "en": "Apa Itu Penskalaan Tegangan Dan Frekuensi Dinamis (DVFS)?", "id": "Teknik Manajemen Daya Untuk Prosesor." },
  { "en": "Apa Itu Total Demand Distortion (TDD)?", "id": "Ukuran Distorsi Harmonik Relatif Arus Puncak." },
  { "en": "Apa Itu Faktor-K Transformator?", "id": "Rating Trafo Tahan Panas Akibat Harmonik." },
  { "en": "Apa Itu Notching Dalam Kualitas Daya?", "id": "Gangguan Periodik Akibat Operasi Konverter." },
  { "en": "Apa Itu Sistem Pentanahan TN-S?", "id": "Konduktor Netral Dan Protektif Terpisah." },
  { "en": "Apa Itu Sistem Pentanahan TN-C?", "id": "Fungsi Netral, Protektif Digabung Satu Konduktor." },
  { "en": "Apa Itu Perangkat Perlindungan Lonjakan (SPD)?", "id": "Perangkat Pelindung Terhadap Lonjakan Tegangan." },
  { "en": "Apa Itu Tegangan Clamping?", "id": "Tegangan Sisa Saat SPD Mengalihkan Lonjakan." },
  { "en": "Apa Itu Dioda Silikon Longsoran (SAD)?", "id": "Komponen SPD (Surge Protective Device) Respon Sangat Cepat." },
  { "en": "Apa Itu Sistem Terminasi Udara?", "id": "Bagian Sistem Proteksi Petir Penangkap Sambaran." },
  { "en": "Apa Itu Metode Bola Guling?", "id": "Metode Desain Zona Proteksi Petir." },
  { "en": "Apa Bentuk Gelombang Impuls Petir Standar?", "id": "Bentuk Gelombang 1.2/50 Mikrosekon." },
  { "en": "Apa Itu Penutupan Waktu (Timing Closure)?", "id": "Proses Memastikan Desain Memenuhi Batasan Waktu." },
  { "en": "Apa Itu Jitter Deterministik?", "id": "Jitter Dengan Pola Yang Dapat Diprediksi." },
  { "en": "Apa Itu Jitter Acak?", "id": "Jitter Tanpa Pola Akibat Proses Fisik Acak." },
  { "en": "Apa Itu Efek Kirk?", "id": "Perluasan Basis Efektif Transistor Bipolar." },
  { "en": "Apa Itu Ionisasi Tumbukan?", "id": "Pembawa Muatan Menghasilkan Pasangan Elektron-Lubang." },
  { "en": "Apa Itu Efisiensi Kuantum?", "id": "Rasio Elektron Terkumpul Terhadap Foton Masuk." },
  { "en": "Apa Itu Rasio Aksial Antena?", "id": "Ukuran Kualitas Polarisasi Sirkular." },
  { "en": "Apa Fungsi Kompensator Lead?", "id": "Memperbaiki Respon Transien, Margin Fasa." },
  { "en": "Apa Fungsi Kompensator Lag?", "id": "Mengurangi Error Keadaan Tunak Sistem." },
  { "en": "Apa Itu Sambungan Fluks?", "id": "Total Fluks Magnet Melingkupi Sebuah Kumparan." },
  { "en": "Apa Itu Pasangan Ekor Panjang?", "id": "Nama Lain Untuk Rangkaian Diferensial." },
  { "en": "Apa Itu Sel Gilbert?", "id": "Sirkuit Mixer Empat Kuadran Yang Seimbang." },
  { "en": "Apa Itu Osiloskop Sampling?", "id": "Mengukur Sinyal Periodik Frekuensi Sangat Tinggi." },
  { "en": "Apa Beda Guarding Dan Shielding?", "id": "Guarding Mengalihkan, Shielding Memblokir Arus Bocor." },
  { "en": "Apa Itu Batas Busur Api?", "id": "Jarak Aman Dari Potensi Bahaya Busur Api." },
  { "en": "Apa Itu Magnet Alnico?", "id": "Magnet Permanen Dari Aluminium, Nikel, Kobalt." },
  { "en": "Apa Itu Magnet Neodymium?", "id": "Magnet Tanah Jarang Paling Kuat Komersial." },
  { "en": "Apa Itu Efek Barkhausen?", "id": "Derau Dihasilkan Pergerakan Dinding Domain Magnetik." },
  { "en": "Apa Itu Dinding Domain?", "id": "Batas Antara Wilayah Magnetisasi Berbeda." },
  { "en": "Apa Itu USART (Universal Synchronous/Asynchronous Receiver/Transmitter)?", "id": "Periferal Komunikasi Serial Fleksibel." },
  { "en": "Apa Itu Debouncing?", "id": "Menghilangkan Transisi Palsu Sakelar Mekanis." },
  { "en": "Apa Itu Papan Tombol Matriks?", "id": "Susunan Tombol Dalam Grid Baris, Kolom." },
  { "en": "Apa Itu Output Open-Drain?", "id": "Mirip Open-Collector, Menggunakan Teknologi MOSFET." },
  { "en": "Apa Itu Antifuse?", "id": "Elemen Dapat Diprogram, Awalnya Terbuka." },
  { "en": "Apa Itu SONOS (Silicon-Oxide-Nitride-Oxide-Silicon)?", "id": "Teknologi Memori Flash Alternatif." },
  { "en": "Apa Itu Garbage Collection Dalam SSD?", "id": "Proses Internal Mengatur Ulang Blok Data." },
  { "en": "Apa Itu Perintah Trim?", "id": "Memberitahu SSD Blok Mana Tak Digunakan." },
  { "en": "Apa Itu Over-Provisioning?", "id": "Menyisihkan Kapasitas Ekstra Pada SSD." },
  { "en": "Apa Itu Aliran Daya DC (Direct Current)?", "id": "Model Sederhana Aliran Daya Jaringan." },
  { "en": "Apa Itu Aliran Daya Optimal (OPF)?", "id": "Menemukan Operasi Sistem Tenaga Paling Optimal." },
  { "en": "Apa Itu Estimasi Keadaan?", "id": "Mengestimasi Keadaan Jaringan Berdasarkan Pengukuran." },
  { "en": "Apa Itu Kemampuan Black Start?", "id": "Pembangkit Mulai Beroperasi Tanpa Daya Eksternal." },
  { "en": "Apa Itu Cadangan Berputar (Spinning Reserve)?", "id": "Kapasitas Pembangkit Siaga Yang Sedang Sinkron." },
  { "en": "Apa Itu Kontrol Frekuensi Primer?", "id": "Respon Otomatis Pembangkit Terhadap Deviasi Frekuensi." },
  { "en": "Apa Itu Kontrol Droop?", "id": "Metode Berbagi Beban Antara Generator Paralel." },
  { "en": "Apa Itu Synchronverter?", "id": "Inverter Yang Meniru Perilaku Generator Sinkron." },
  { "en": "Apa Itu Sistem High-Leg Delta?", "id": "Sistem Tiga Fasa Dengan Tegangan Tinggi." },
  { "en": "Apa Itu Sistem Corner-Grounded Delta?", "id": "Sistem Delta Di Mana Satu Fasa Ditanahkan." },
  { "en": "Apa Itu Sistem Ditanahkan Solid?", "id": "Titik Netral Terhubung Langsung Ke Tanah." },
  { "en": "Apa Itu Sistem Ditanahkan Tahanan?", "id": "Netral Terhubung Tanah Melalui Resistor." },
  { "en": "Apa Itu Analisis Gangguan Simetris?", "id": "Analisis Gangguan Tiga Fasa Seimbang." },
  { "en": "Apa Itu Analisis Gangguan Asimetris?", "id": "Analisis Gangguan Tidak Seimbang (Satu Fasa)." },
  { "en": "Apa Itu Persamaan Ayunan?", "id": "Mendeskripsikan Dinamika Sudut Rotor Generator." },
  { "en": "Apa Itu Kriteria Luas Sama?", "id": "Metode Grafis Analisis Stabilitas Transien." },
  { "en": "Apa Itu PMU (Phasor Measurement Unit)?", "id": "Unit Pengukuran Fasor." },
  { "en": "Apa Itu Jitter Deterministik?", "id": "Jitter Dengan Pola Berulang, Teridentifikasi." },
  { "en": "Apa Itu Jitter Acak (Random Jitter)?", "id": "Jitter Tanpa Pola Akibat Proses Acak." },
  { "en": "Apa Itu Penutupan Waktu (Timing Closure)?", "id": "Proses Memastikan Desain Memenuhi Batasan Waktu." },
  { "en": "Apa Itu Kode Gray?", "id": "Urutan Biner Dua Nilai Berurutan Beda 1 Bit." },
  { "en": "Apa Kegunaan Kode Gray?", "id": "Mengurangi Error Posisi Pada Encoder Rotari." },
  { "en": "Apa Itu One-Hot Encoding?", "id": "Representasi Di Mana Hanya Satu Bit Aktif." },
  { "en": "Apa Itu Paritas?", "id": "Metode Sederhana Untuk Deteksi Kesalahan." },
  { "en": "Apa Itu Paritas Genap?", "id": "Jumlah Total Bit '1' Adalah Genap." },
  { "en": "Apa Itu Paritas Ganjil?", "id": "Jumlah Total Bit '1' Adalah Ganjil." },
  { "en": "Apa Itu Hamming Distance?", "id": "Jumlah Posisi Bit Yang Berbeda." },
  { "en": "Apa Itu Kode Koreksi Kesalahan?", "id": "Kode Yang Dapat Mendeteksi Dan Memperbaiki Error." },
  { "en": "Apa Itu Kode Reed-Solomon?", "id": "Kode Koreksi Kesalahan Non-biner Yang Kuat." },
  { "en": "Apa Itu Mesin Keadaan Hingga (FSM)?", "id": "Model Komputasi Matematis." },
  { "en": "Apa Itu FSM (Finite State Machine) Tipe Mealy?", "id": "Output Tergantung Pada Keadaan Sekarang, Input." },
  { "en": "Apa Itu FSM (Finite State Machine) Tipe Moore?", "id": "Output Hanya Tergantung Pada Keadaan Sekarang." },
  { "en": "Apa Itu Diagram Keadaan?", "id": "Representasi Grafis Dari Mesin Keadaan." },
  { "en": "Apa Itu Tabel Keadaan?", "id": "Representasi Tabular Dari Mesin Keadaan." },
  { "en": "Apa Itu Bahasa Deskripsi Perangkat Keras (HDL)?", "id": "Bahasa Pemrograman Untuk Sirkuit Digital." },
  { "en": "Apa Itu Verilog?", "id": "Bahasa Deskripsi Perangkat Keras Populer." },
  { "en": "Apa Itu VHDL?", "id": "VHSIC Hardware Description Language." },
  { "en": "Apa Itu Sintesis Dalam Desain HDL?", "id": "Proses Menerjemahkan Kode Menjadi Gerbang Logika." },
  { "en": "Apa Itu Simulasi Dalam Desain HDL?", "id": "Memverifikasi Fungsionalitas Desain Sebelum Sintesis." },
  { "en": "Apa Itu Testbench?", "id": "Kode HDL Untuk Menguji Fungsionalitas Desain." },
  { "en": "Apa Itu ASIC (Application-Specific Integrated Circuit)?", "id": "Sirkuit Terpadu Untuk Aplikasi Khusus." },
  { "en": "Apa Beda FPGA (Field-Programmable Gate Array) Dan ASIC?", "id": "ASIC Tetap, FPGA Dapat Diprogram Ulang." },
  { "en": "Apa Itu Alur Desain ASIC?", "id": "Langkah-langkah Dari Konsep Hingga Fabrikasi." },
  { "en": "Apa Itu Desain Fisik Dalam ASIC?", "id": "Proses Penempatan Dan Perutean Sel." },
  { "en": "Apa Itu Penempatan (Placement)?", "id": "Menempatkan Sel Standar Di Atas Chip." },
  { "en": "Apa Itu Perutean (Routing)?", "id": "Menghubungkan Sel-sel Menggunakan Kawat Logam." },
  { "en": "Apa Itu Sel Standar?", "id": "Blok Bangunan Logika Pre-desain." },
  { "en": "Apa Itu Tape-out?", "id": "Tahap Akhir Pengiriman Desain Ke Pabrik." },
  { "en": "Apa Itu Fab (Fabrication Plant)?", "id": "Pabrik Pembuatan Semikonduktor." },
  { "en": "Apa Itu Wafer?", "id": "Kepingan Silikon Tipis Dasar Pembuatan Chip." },
  { "en": "Apa Itu Yield?", "id": "Persentase Chip Fungsional Per Wafer." },
  { "en": "Apa Itu Node Teknologi?", "id": "Mengacu Pada Ukuran Fitur Terkecil." },
  { "en": "Apa Itu Fotolitografi?", "id": "Proses Transfer Pola Ke Permukaan Wafer." },
  { "en": "Apa Itu Reticle (Photomask)?", "id": "Pola Sirkuit Diperbesar Pada Kaca Kuarsa." },
  { "en": "Apa Itu Etsa (Etching)?", "id": "Proses Menghilangkan Material Secara Selektif." },
  { "en": "Apa Itu Deposisi?", "id": "Proses Menambahkan Lapisan Material Tipis." },
  { "en": "Apa Itu Chemical Vapor Deposition (CVD)?", "id": "Teknik Deposisi Film Tipis." },
  { "en": "Apa Itu Physical Vapor Deposition (PVD)?", "id": "Teknik Deposisi Lainnya (Contoh: Sputtering)." },
  { "en": "Apa Itu Implantasi Ion?", "id": "Proses Doping Dengan Menembakkan Ion." },
  { "en": "Apa Itu Annealing?", "id": "Proses Pemanasan Memperbaiki Kerusakan Kristal." },
  { "en": "Apa Itu Pengemasan Chip (Packaging)?", "id": "Melindungi Die, Menyediakan Koneksi Eksternal." },
  { "en": "Apa Itu Ikatan Kawat (Wire Bonding)?", "id": "Menghubungkan Bantalan Chip Ke Kaki Paket." },
  { "en": "Apa Itu Flip-Chip?", "id": "Metode Pemasangan Die Terbalik." },
  { "en": "Apa Itu Desain Untuk Uji Coba (DFT)?", "id": "Teknik Desain Memudahkan Pengujian Chip." },
  { "en": "Apa Itu JTAG (Joint Test Action Group)?", "id": "Standar Untuk Antarmuka Pengujian." },
  { "en": "Apa Itu Boundary Scan?", "id": "Metode Pengujian Koneksi Antar Pin IC." },
  { "en": "Apa Itu Built-In Self-Test (BIST)?", "id": "Sirkuit Pengujian Terintegrasi Di Dalam Chip." },
  { "en": "Apa Itu Automatic Test Equipment (ATE)?", "id": "Peralatan Otomatis Untuk Menguji Sirkuit." },
  { "en": "Apa Itu Model Kesalahan Stuck-at?", "id": "Model Kegagalan Simpul Logika Terjebak." },
  { "en": "Apa Itu Automatic Test Pattern Generation (ATPG)?", "id": "Menghasilkan Vektor Uji Secara Otomatis." },
  { "en": "Apa Itu Analisis Waktu Statis (STA)?", "id": "Menganalisis Kinerja Waktu Sirkuit." },
  { "en": "Apa Itu Jalur Kritis?", "id": "Jalur Dengan Penundaan Terlama Dalam Sirkuit." },
  { "en": "Apa Itu Slack Dalam Analisis Waktu?", "id": "Selisih Antara Waktu Tiba, Waktu Diperlukan." },
  { "en": "Apa Itu Tegangan Tembus Terbalik?", "id": "Tegangan Mundur Maksimum Dioda." },
  { "en": "Apa Itu Arus Bocor Terbalik?", "id": "Arus Kecil Mengalir Saat Dioda Bias Mundur." },
  { "en": "Apa Itu Kapasitansi Difusi?", "id": "Kapasitansi Terkait Injeksi Muatan Saat Bias Maju." },
  { "en": "Apa Itu Kapasitansi Transisi?", "id": "Kapasitansi Daerah Deplesi Saat Bias Mundur." },
  { "en": "Apa Itu Model Ebers-Moll?", "id": "Model Matematis Transistor Bipolar." },
  { "en": "Apa Itu Efek Awal (Early Effect)?", "id": "Variasi Lebar Basis Efektif Dalam BJT." },
  { "en": "Apa Itu Modulasi Lebar Basis?", "id": "Nama Lain Untuk Efek Awal." },
  { "en": "Apa Itu Transkonduktansi (gm)?", "id": "Rasio Perubahan Arus Output Terhadap Input." },
  { "en": "Apa Itu Model Hibrida-Pi?", "id": "Model Sinyal Kecil Untuk Transistor Bipolar." },
  { "en": "Apa Itu Frekuensi Transisi (fT)?", "id": "Frekuensi Penguatan Arus Sinyal Kecil." },
  { "en": "Apa Itu Sirkuit Darlington?", "id": "Konfigurasi Dua BJT Untuk Penguatan Arus Tinggi." },
  { "en": "Apa Itu Sirkuit Cascode?", "id": "Meningkatkan Bandwidth, Impedansi Output Penguat." },
  { "en": "Apa Itu Cermin Arus (Current Mirror)?", "id": "Sirkuit Menyalin Arus Referensi." },
  { "en": "Apa Itu Beban Aktif?", "id": "Menggunakan Sumber Arus Sebagai Pengganti Resistor." },
  { "en": "Apa Itu Efek Badan (Body Effect) MOSFET?", "id": "Perubahan Tegangan Ambang Akibat Bias Substrat." },
  { "en": "Apa Itu Modulasi Panjang Kanal?", "id": "Efek Mirip Efek Awal Pada MOSFET." },
  { "en": "Apa Itu Efek Kanal Pendek?", "id": "Perilaku Non-ideal Pada MOSFET Berukuran Kecil." },
  { "en": "Apa Itu Drain-Induced Barrier Lowering (DIBL)?", "id": "Contoh Efek Kanal Pendek." },
  { "en": "Apa Itu Hot Carrier Injection (HCI)?", "id": "Mekanisme Degradasi Dalam Perangkat MOSFET." },
  { "en": "Apa Itu Negative-Bias Temperature Instability (NBTI)?", "id": "Mekanisme Degradasi Lainnya Pada PMOS." },
  { "en": "Apa Itu Sistem Kontrol Otomatis?", "id": "Sistem Yang Bekerja Tanpa Intervensi Manusia." },
  { "en": "Apa Itu Diagram Blok?", "id": "Representasi Grafis Komponen Sistem Kontrol." },
  { "en": "Apa Itu Root Locus?", "id": "Plot Lokasi Kutub Loop Tertutup." },
  { "en": "Apa Itu Margin Penguatan (Gain Margin)?", "id": "Ukuran Stabilitas Relatif Terkait Penguatan." },
  { "en": "Apa Itu Margin Fasa (Phase Margin)?", "id": "Ukuran Stabilitas Relatif Terkait Pergeseran Fasa." },
  { "en": "Apa Itu Sistem Non-minimum Phase?", "id": "Sistem Dengan Nol Di Setengah Kanan." },
  { "en": "Apa Itu Error Keadaan Tunak?", "id": "Perbedaan Antara Output, Input Di Waktu Tak Hingga." },
  { "en": "Apa Itu Kompensator?", "id": "Komponen Tambahan Memperbaiki Kinerja Sistem." },
  { "en": "Apa Itu Penempatan Kutub?", "id": "Teknik Desain Kontroler Menggunakan Umpan Balik." },
  { "en": "Apa Itu Pengamat Keadaan?", "id": "Mengestimasi Keadaan Sistem Dari Pengukuran." },
  { "en": "Apa Itu Keterkontrolan (Controllability)?", "id": "Kemampuan Menggerakkan Sistem Ke Keadaan Apapun." },
  { "en": "Apa Itu Keteramatan (Observability)?", "id": "Kemampuan Menentukan Keadaan Sistem Dari Output." },
  { "en": "Apa Itu Kontroler Kuadratik-Linear-Gaussian (LQG)?", "id": "Menggabungkan Filter Kalman Dengan Regulator LQR." },
  { "en": "Apa Itu Persamaan Diferensial?", "id": "Persamaan Yang Melibatkan Turunan Suatu Fungsi." },
  { "en": "Apa Itu Persamaan Diferensial Biasa (ODE)?", "id": "Hanya Melibatkan Turunan Terhadap Satu Variabel." },
  { "en": "Apa Itu Persamaan Diferensial Parsial (PDE)?", "id": "Melibatkan Turunan Parsial Terhadap Beberapa Variabel." },
  { "en": "Apa Itu Kondisi Awal?", "id": "Nilai Sistem Pada Waktu Awal (t=0)." },
  { "en": "Apa Itu Kondisi Batas?", "id": "Kendala Yang Diberikan Pada Batas Domain." },
  { "en": "Apa Itu Deret Taylor?", "id": "Representasi Fungsi Sebagai Jumlah Tak Hingga." },
  { "en": "Apa Itu Analisis Kompleks?", "id": "Mempelajari Fungsi Dengan Variabel Kompleks." },
  { "en": "Apa Itu Bilangan Kompleks?", "id": "Bilangan Berbentuk a + bi." },
  { "en": "Apa Itu Rumus Euler?", "id": "Menghubungkan Fungsi Eksponensial Kompleks, Trigonometri." },
  { "en": "Apa Itu Aljabar Linear?", "id": "Cabang Matematika Berurusan Dengan Vektor, Matriks." },
  { "en": "Apa Itu Vektor?", "id": "Objek Matematis Dengan Besaran Dan Arah." },
  { "en": "Apa Itu Matriks?", "id": "Susunan Angka Persegi Panjang." },
  { "en": "Apa Itu Determinan Matriks?", "id": "Nilai Skalar Yang Dapat Dihitung Dari Matriks." },
  { "en": "Apa Itu Nilai Eigen (Eigenvalue)?", "id": "Skalar Khusus Terkait Sistem Persamaan Linear." },
  { "en": "Apa Itu Vektor Eigen (Eigenvector)?", "id": "Vektor Tak Nol Arahnya Tak Berubah." },
  { "en": "Apa Itu Dekomposisi Nilai Singular (SVD)?", "id": "Faktorisasi Matriks Bilangan Riil, Kompleks." },
  { "en": "Apa Itu Probabilitas?", "id": "Cabang Matematika Tentang Peristiwa Acak." },
  { "en": "Apa Itu Variabel Acak?", "id": "Variabel Yang Nilainya Adalah Hasil Numerik." },
  { "en": "Apa Itu Fungsi Kepadatan Probabilitas (PDF)?", "id": "Mendeskripsikan Probabilitas Relatif Variabel Acak." },
  { "en": "Apa Itu Fungsi Distribusi Kumulatif (CDF)?", "id": "Probabilitas Variabel Acak Kurang Dari Nilai." },
  { "en": "Apa Itu Nilai Harapan (Expected Value)?", "id": "Rata-rata Tertimbang Jangka Panjang Suatu Variabel." },
  { "en": "Apa Itu Varians?", "id": "Ukuran Sebaran Kumpulan Data." },
  { "en": "Apa Itu Simpangan Baku?", "id": "Akar Kuadrat Dari Varians." },
  { "en": "Apa Itu Distribusi Normal (Gaussian)?", "id": "Distribusi Probabilitas Berbentuk Lonceng." },
  { "en": "Apa Itu Teorema Batas Pusat?", "id": "Jumlah Variabel Acak Cenderung Berdistribusi Normal." },
  { "en": "Apa Itu Teorema Bayes?", "id": "Mendeskripsikan Probabilitas Berdasarkan Pengetahuan." },
  { "en": "Apa Itu Proses Stokastik?", "id": "Kumpulan Variabel Acak, Mewakili Evolusi Sistem." },
  { "en": "Apa Itu Optimisasi?", "id": "Proses Menemukan Solusi Terbaik." },
  { "en": "Apa Itu Fungsi Objektif?", "id": "Fungsi Yang Akan Dimaksimalkan Atau Diminimalkan." },
  { "en": "Apa Itu Kendala (Constraint)?", "id": "Batasan Yang Harus Dipenuhi Oleh Solusi." },
  { "en": "Apa Itu Pemrograman Linear?", "id": "Optimisasi Dengan Fungsi Objektif, Kendala Linear." },
  { "en": "Apa Itu Optimisasi Konveks?", "id": "Jenis Optimisasi Di Mana Himpunan Solusi Konveks." },
  { "en": "Apa Itu Gradient Descent?", "id": "Algoritma Iteratif Untuk Menemukan Minimum Lokal." },
  { "en": "Apa Itu Laju Pembelajaran (Learning Rate)?", "id": "Ukuran Langkah Dalam Algoritma Gradient Descent." },
  { "en": "Apa Itu Ilmu Data (Data Science)?", "id": "Bidang Interdisipliner Mengekstrak Pengetahuan Dari Data." },
  { "en": "Apa Itu Analisis Data Eksplorasi (EDA)?", "id": "Menganalisis Kumpulan Data Meringkas Karakteristik." },
  { "en": "Apa Itu Visualisasi Data?", "id": "Representasi Grafis Informasi Dan Data." },
  { "en": "Apa Itu Dasbor (Dashboard)?", "id": "Tampilan Visual Informasi Kunci." },
  { "en": "Apa Itu Big Data?", "id": "Kumpulan Data Sangat Besar, Kompleks." },
  { "en": "Apa Itu Tiga V Big Data?", "id": "Volume, Velocity (Kecepatan), Dan Variety (Variasi)." },
  { "en": "Apa Itu Hadoop?", "id": "Kerangka Kerja Perangkat Lunak Terbuka." },
  { "en": "Apa Itu MapReduce?", "id": "Model Pemrograman Untuk Pemrosesan Data Paralel." },
  { "en": "Apa Itu Apache Spark?", "id": "Mesin Analitik Terpadu Untuk Big Data." },
  { "en": "Apa Itu Gudang Data (Data Warehouse)?", "id": "Penyimpanan Data Terpusat Untuk Analisis." },
  { "en": "Apa Itu Proses ETL?", "id": "Extract, Transform, Load." },
  { "en": "Apa Itu Database Relasional?", "id": "Database Berbasis Model Relasional (Tabel)." },
  { "en": "Apa Itu Database NoSQL?", "id": "Database Non-relasional Untuk Data Tak Terstruktur." },
  { "en": "Apa Itu Komputasi Awan (Cloud Computing)?", "id": "Menyediakan Layanan Komputasi Melalui Internet." },
  { "en": "Apa Itu Infrastructure as a Service (IaaS)?", "id": "Menyediakan Infrastruktur Komputasi Virtual." },
  { "en": "Apa Itu Platform as a Service (PaaS)?", "id": "Menyediakan Platform Pengembangan Aplikasi." },
  { "en": "Apa Itu Software as a Service (SaaS)?", "id": "Menyediakan Aplikasi Perangkat Lunak Melalui Internet." },
  { "en": "Apa Itu Virtualisasi?", "id": "Membuat Versi Virtual Sumber Daya Komputasi." },
  { "en": "Apa Itu Hypervisor?", "id": "Perangkat Lunak Membuat, Menjalankan Mesin Virtual." },
  { "en": "Apa Itu Kontainer?", "id": "Bentuk Virtualisasi Ringan Tingkat Sistem Operasi." },
  { "en": "Apa Itu Docker?", "id": "Platform Populer Untuk Aplikasi Berkontainer." },
  { "en": "Apa Itu Kubernetes?", "id": "Platform Orkestrasi Kontainer Open-Source." },
  { "en": "Apa Itu Orkestrasi?", "id": "Manajemen Otomatis Sistem Atau Layanan Kompleks." },
  { "en": "Apa Itu Arsitektur Microservices?", "id": "Membangun Aplikasi Sebagai Kumpulan Layanan Kecil." },
  { "en": "Apa Itu API (Application Programming Interface)?", "id": "Antarmuka Pemrograman Aplikasi." },
  { "en": "Apa Itu RESTful API?", "id": "API Yang Mengikuti Prinsip Arsitektur REST." },
  { "en": "Apa Itu DevOps?", "id": "Kultur Menggabungkan Pengembangan Perangkat Lunak, Operasi." },
  { "en": "Apa Itu Continuous Integration (CI)?", "id": "Mengintegrasikan Perubahan Kode Secara Teratur." },
  { "en": "Apa Itu Continuous Delivery/Deployment (CD)?", "id": "Otomatisasi Proses Rilis Perangkat Lunak." },
  { "en": "Apa Itu Sistem Kontrol Versi?", "id": "Mengelola Perubahan Kode Sumber Seiring Waktu." },
  { "en": "Apa Itu Git?", "id": "Sistem Kontrol Versi Terdistribusi Populer." },
  { "en": "Apa Itu Repositori Git?", "id": "Penyimpanan Untuk Proyek Git." },
  { "en": "Apa Itu Commit Dalam Git?", "id": "Rekaman Perubahan Pada Repositori." },
  { "en": "Apa Itu Branch Dalam Git?", "id": "Garis Pengembangan Independen Dalam Proyek." },
  { "en": "Apa Itu Merge Dalam Git?", "id": "Menggabungkan Perubahan Dari Branch Berbeda." },
  { "en": "Apa Itu Keamanan Siber (Cybersecurity)?", "id": "Praktik Melindungi Sistem Dari Serangan Digital." },
  { "en": "Apa Itu Malware?", "id": "Perangkat Lunak Jahat (Virus, Worm, Ransomware)." },
  { "en": "Apa Itu Phishing?", "id": "Serangan Rekayasa Sosial Mendapatkan Informasi Sensitif." },
  { "en": "Apa Itu Serangan Denial-of-Service (DoS)?", "id": "Membuat Layanan Tidak Tersedia Bagi Pengguna." },
  { "en": "Apa Itu Enkripsi?", "id": "Proses Mengubah Data Menjadi Kode Rahasia." },
  { "en": "Apa Itu Kriptografi Kunci Publik?", "id": "Menggunakan Pasangan Kunci Publik Dan Privat." },
  { "en": "Apa Itu Firewall Jaringan?", "id": "Memantau Dan Mengontrol Lalu Lintas Jaringan." },
  { "en": "Apa Itu Sistem Deteksi Intrusi (IDS)?", "id": "Memantau Jaringan Untuk Aktivitas Mencurigakan." },
  { "en": "Apa Itu Blockchain?", "id": "Buku Besar Digital Terdistribusi, Tak Terubah." },
  { "en": "Apa Itu Cryptocurrency?", "id": "Aset Digital Menggunakan Kriptografi Untuk Keamanan." },
  { "en": "Apa Itu Penambangan (Mining) Cryptocurrency?", "id": "Proses Memverifikasi Transaksi Di Blockchain." },
  { "en": "Apa Itu Kontrak Pintar (Smart Contract)?", "id": "Kontrak Otomatis Dijalankan Di Blockchain." },
  { "en": "Apa Itu Web3?", "id": "Visi Internet Terdesentralisasi Generasi Berikutnya." },
  { "en": "Apa Itu Non-Fungible Token (NFT)?", "id": "Aset Digital Unik Di Atas Blockchain." },
  { "en": "Apa Itu Kecerdasan Buatan (AI)?", "id": "Simulasi Kecerdasan Manusia Dalam Mesin." },
  { "en": "Apa Itu Pembelajaran Mesin (Machine Learning)?", "id": "Algoritma Komputer Belajar Dari Data." },
  { "en": "Apa Itu Pembelajaran Mendalam (Deep Learning)?", "id": "Pembelajaran Mesin Menggunakan Jaringan Saraf Dalam." },
  { "en": "Apa Itu Jaringan Saraf Tiruan?", "id": "Model Komputasi Terinspirasi Jaringan Saraf Biologis." },
  { "en": "Apa Itu Visi Komputer (Computer Vision)?", "id": "AI Yang 'Melihat' Dan Menginterpretasi Gambar." },
  { "en": "Apa Itu Pemrosesan Bahasa Alami (NLP)?", "id": "AI Yang Memahami Dan Memproses Bahasa." },
  { "en": "Apa Itu Robotika?", "id": "Ilmu Desain, Konstruksi, Operasi Robot." },
  { "en": "Apa Itu Sistem Tertanam?", "id": "Sistem Komputer Dengan Fungsi Khusus." },
  { "en": "Apa Itu Internet of Things (IoT)?", "id": "Jaringan Perangkat Fisik Dengan Konektivitas Internet." },
  { "en": "Apa Itu Realitas Virtual (VR)?", "id": "Menciptakan Lingkungan Imersif Yang Sepenuhnya Virtual." },
  { "en": "Apa Itu Realitas Tertambah (AR)?", "id":"Melapisi Informasi Digital Ke Dunia Nyata." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Menggunakan Fenomena Kuantum Untuk Melakukan Komputasi." },
  { "en": "Apa Itu Qubit?", "id": "Unit Dasar Informasi Dalam Komputer Kuantum." },
  { "en": "Apa Itu Rekayasa Perangkat Lunak?", "id": "Aplikasi Prinsip Rekayasa Pengembangan Perangkat Lunak." },
  { "en": "Apa Itu Algoritma?", "id": "Serangkaian Instruksi Untuk Menyelesaikan Masalah." },
  { "en": "Apa Itu Struktur Data?", "id": "Cara Mengorganisir Dan Menyimpan Data." },
  { "en": "Apa Itu Kompleksitas Algoritma?", "id": "Ukuran Sumber Daya Yang Dibutuhkan Algoritma." },
  { "en": "Apa Itu Notasi Big O?", "id": "Mendeskripsikan Kinerja Batas Atas Suatu Algoritma." },
  { "en": "Apa Itu Paradigma Pemrograman?", "id": "Gaya Atau Cara Mengklasifikasikan Bahasa Pemrograman." },
  { "en": "Apa Itu Pemrograman Berorientasi Objek (OOP)?", "id": "Paradigma Berdasarkan Konsep 'Objek'." },
  { "en": "Apa Itu Jaringan Komputer?", "id": "Dua Atau Lebih Komputer Yang Saling Terhubung." },
  { "en": "Apa Itu Protokol Jaringan?", "id": "Aturan Yang Mengatur Komunikasi Data." },
  { "en": "Apa Itu TCP/IP (Transmission Control Protocol/Internet Protocol)?", "id": "Kumpulan Protokol Komunikasi Inti Internet." },
  { "en": "Apa Itu Alamat IP (Internet Protocol)?", "id": "Label Numerik Unik Untuk Perangkat Jaringan." },
  { "en": "Apa Itu Router?", "id": "Perangkat Meneruskan Paket Data Antar Jaringan." },
  { "en": "Apa Itu Sistem Operasi (OS)?", "id": "Perangkat Lunak Pengelola Perangkat Keras Komputer." },
  { "en": "Apa Itu Kernel?", "id": "Komponen Inti Dari Sistem Operasi." },
  { "en": "Apa Itu Manajemen Memori?", "id": "Fungsi OS Mengelola Memori Utama." },
  { "en": "Apa Itu Arsitektur Komputer?", "id": "Desain Fungsional, Organisasi Sistem Komputer." },
  { "en": "Apa Itu CPU (Central Processing Unit)?", "id": "Otak Komputer Yang Menjalankan Instruksi." },
  { "en": "Apa Itu Memori Akses Acak (RAM)?", "id": "Memori Komputer Utama Yang Volatil." },
  { "en": "Apa Itu Elektronika?", "id": "Ilmu Mengontrol Aliran Partikel Elektron." },
  { "en": "Apa Itu Semikonduktor?", "id": "Material Antara Konduktor Dan Isolator." },
  { "en": "Apa Itu Transistor?", "id": "Perangkat Semikonduktor Menguatkan, Mengalihkan Sinyal." },
  { "en": "Apa Itu Sirkuit Terpadu (IC)?", "id": "Satu Set Sirkuit Elektronik Pada Chip." },
  { "en": "Apa Itu Hukum Ohm?", "id": "V = I * R." },
  { "en": "Apa Itu Kapasitor?", "id": "Komponen Pasif Penyimpan Energi Medan Listrik." },
  { "en": "Apa Itu Induktor?", "id": "Komponen Pasif Penyimpan Energi Medan Magnet." },
  { "en": "Apa Itu Dioda?", "id": "Komponen Mengizinkan Arus Mengalir Satu Arah." },
  { "en": "Apa Itu Elektronika Daya?", "id": "Kontrol Dan Konversi Daya Listrik." },
  { "en": "Apa Itu Penyearah (Rectifier)?", "id": "Mengubah Arus Bolak-Balik Menjadi Arus Searah." },
  { "en": "Apa Itu Inverter?", "id": "Mengubah Arus Searah Menjadi Arus Bolak-Balik." },
  { "en": "Apa Itu Sistem Tenaga?", "id": "Pembangkitan, Transmisi, Distribusi Tenaga Listrik." },
  { "en": "Apa Itu Energi Terbarukan?", "id": "Energi Dari Sumber Daya Alam Berkelanjutan." },
  { "en": "Apa Itu Smart Grid?", "id": "Jaringan Listrik Modern Dengan Teknologi Informasi." },
  { "en": "Apa Itu Telekomunikasi?", "id": "Transmisi Informasi Jarak Jauh." },
  { "en": "Apa Itu Modulasi?", "id": "Menumpangkan Informasi Ke Gelombang Pembawa." },
  { "en": "Apa Itu Serat Optik?", "id": "Media Transmisi Menggunakan Pulsa Cahaya." },
  { "en": "Apa Itu Teori Kendali?", "id": "Ilmu Mengontrol Perilaku Sistem Dinamis." },
  { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Menggunakan Sinyal Output Mengoreksi Sistem." },
  { "en": "Apa Itu Teori Grafik Aliran Sinyal?", "id": "Metode Grafis Menganalisis Sistem Kontrol Linear." },
  { "en": "Apa Itu Rumus Penguatan Mason?", "id": "Menghitung Penguatan Total Grafik Aliran Sinyal." },
  { "en": "Apa Itu Jalur Maju (Forward Path)?", "id": "Jalur Dari Simpul Input Ke Simpul Output." },
  { "en": "Apa Itu Loop Dalam Grafik Aliran Sinyal?", "id": "Jalur Tertutup Yang Kembali Ke Simpul Awal." },
  { "en": "Apa Itu Penguatan Loop (Loop Gain)?", "id": "Produk Penguatan Semua Cabang Dalam Loop." },
  { "en": "Apa Itu Loop Tidak Bersentuhan?", "id": "Loop Yang Tidak Memiliki Simpul Bersama." },
  { "en": "Apa Itu Sistem Fase Minimum?", "id": "Sistem Stabil Dengan Invers Yang Stabil." },
  { "en": "Apa Ciri Sistem Fase Minimum?", "id": "Semua Kutub Dan Nol Di Sisi Kiri." },
  { "en": "Apa Itu Sistem Fase Non-Minimum?", "id": "Sistem Dengan Nol Di Sisi Kanan." },
  { "en": "Apa Efek Nol Sisi Kanan?", "id": "Menyebabkan Respon Awal Yang Berlawanan Arah." },
  { "en": "Apa Itu Filter All-Pass?", "id": "Mengubah Fasa Sinyal Tanpa Mengubah Amplitudo." },
  { "en": "Apa Itu Penundaan Grup (Group Delay)?", "id": "Ukuran Penundaan Selubung Sinyal." },
  { "en": "Apa Itu Distorsi Fasa?", "id": "Terjadi Saat Penundaan Grup Tidak Konstan." },
  { "en": "Apa Itu Kontroler Deadbeat?", "id": "Mencapai Nilai Setpoint Dalam Waktu Minimum." },
  { "en": "Apa Itu Estimasi Keadaan?", "id": "Memperkirakan Variabel Internal Sistem." },
  { "en": "Apa Itu Pengamat Luenberger?", "id": "Jenis Estimator Keadaan Untuk Sistem Linear." },
  { "en": "Apa Itu Prinsip Dualitas Kontrol?", "id": "Hubungan Antara Keterkontrolan Dan Keteramatan." },
  { "en": "Apa Itu Kontrol Kuadratik-Linear-Gaussian (LQG)?", "id": "Menggabungkan Filter Kalman Dan Regulator LQR." },
  { "en": "Apa Itu Elektrolit Padat?", "id": "Material Padat Yang Menghantarkan Ion." },
  { "en": "Apa Aplikasi Elektrolit Padat?", "id": "Baterai Solid-State Dan Sel Bahan Bakar." },
  { "en": "Apa Itu Superionik Konduktor?", "id": "Padatan Dengan Konduktivitas Ionik Sangat Tinggi." },
  { "en": "Apa Itu Efek Elektro-Optik Kerr?", "id": "Perubahan Indeks Bias Kuadratik Medan Listrik." },
  { "en": "Apa Itu Efek Pockels?", "id": "Perubahan Indeks Bias Linear Medan Listrik." },
  { "en": "Apa Itu Modulator Elektro-Optik?", "id": "Perangkat Memodulasi Cahaya Menggunakan Medan Listrik." },
  { "en": "Apa Itu Efek Akusto-Optik?", "id": "Interaksi Antara Gelombang Suara Dan Cahaya." },
  { "en": "Apa Itu Efek Faraday (Magneto-Optik)?", "id": "Rotasi Polarisasi Cahaya Dalam Medan Magnet." },
  { "en": "Apa Itu Isolator Faraday?", "id": "Perangkat Optik Melewatkan Cahaya Satu Arah." },
  { "en": "Apa Itu Material Pintar?", "id": "Material Merespon Perubahan Lingkungan." },
  { "en": "Apa Itu Paduan Memori Bentuk (SMA)?", "id": "Material 'Mengingat' Bentuk Aslinya Saat Dipanaskan." },
  { "en": "Apa Itu Polimer Elektroaktif (EAP)?", "id": "Polimer Berubah Bentuk Akibat Medan Listrik." },
  { "en": "Apa Itu Fluida Magnetoreologi?", "id": "Fluida Viskositasnya Berubah Dengan Medan Magnet." },
  { "en": "Apa Itu Material Termokromik?", "id": "Material Berubah Warna Dengan Perubahan Suhu." },
  { "en": "Apa Itu Material Fotokromik?", "id": "Material Berubah Warna Akibat Paparan Cahaya." },
  { "en": "Apa Itu Gelombang Akustik Permukaan (SAW)?", "id": "Gelombang Mekanis Merambat Di Permukaan Padat." },
  { "en": "Apa Itu Filter SAW (Surface Acoustic Wave)?", "id": "Filter Frekuensi Radio Berbasis Gelombang Akustik." },
  { "en": "Apa Itu Resonator BAW (Bulk Acoustic Wave)?", "id": "Resonator Frekuensi Tinggi Untuk Aplikasi Nirkabel." },
  { "en": "Apa Itu Elektronika Kuantum?", "id": "Aplikasi Mekanika Kuantum Dalam Perangkat Elektronik." },
  { "en": "Apa Itu Efek Terowongan Kuantum?", "id": "Partikel Menembus Penghalang Energi Potensial." },
  { "en": "Apa Itu Dioda Terowongan Resonan?", "id": "Perangkat Kuantum Menunjukkan Resistansi Negatif." },
  { "en": "Apa Itu Sumur Kuantum (Quantum Well)?", "id": "Struktur Semikonduktor Mengurung Partikel." },
  { "en": "Apa Itu Kawat Kuantum (Quantum Wire)?", "id": "Struktur Mengurung Partikel Dalam Dua Dimensi." },
  { "en": "Apa Itu Titik Kuantum (Quantum Dot)?", "id": "Partikel Semikonduktor Berukuran Sangat Kecil." },
  { "en": "Apa Itu Laser Sumur Kuantum?", "id": "Dioda Laser Efisiensi Tinggi." },
  { "en": "Apa Itu Efek Hall Kuantum?", "id": "Versi Mekanika Kuantum Dari Efek Hall." },
  { "en": "Apa Itu Spintronika?", "id": "Elektronik Yang Memanfaatkan Spin Elektron." },
  { "en": "Apa Itu Katup Spin (Spin Valve)?", "id": "Struktur Berbasis Giant Magnetoresistance (GMR)." },
  { "en": "Apa Itu Tunnel Magnetoresistance (TMR)?", "id": "Efek Magnetoresistansi Berbasis Terowongan Kuantum." },
  { "en": "Apa Aplikasi MRAM (Magnetoresistive RAM)?", "id": "Memori Non-Volatil Cepat Dan Tahan Lama." },
  { "en": "Apa Itu Superkonduktor Suhu Tinggi?", "id": "Material Superkonduktor Di Atas Titik Didih Nitrogen." },
  { "en": "Apa Itu SQUID (Superconducting Quantum Interference Device)?", "id": "Sensor Medan Magnet Paling Sensitif." },
  { "en": "Apa Itu Josephson Junction?", "id": "Sambungan Lemah Antara Dua Superkonduktor." },
  { "en": "Apa Itu Komputasi Neuromorfik?", "id": "Arsitektur Komputer Meniru Struktur Otak." },
  { "en": "Apa Itu Jaringan Saraf Spiking (SNN)?", "id": "Model Jaringan Saraf Berbasis Pulsa (Spike)." },
  { "en": "Apa Itu Memristor?", "id": "Komponen Sirkuit Pasif Keempat." },
  { "en": "Apa Sifat Unik Memristor?", "id": "Resistansinya Tergantung Pada Sejarah Arus." },
  { "en": "Apa Itu Sistem Tenaga DC (Direct Current)?", "id": "Jaringan Listrik Menggunakan Tegangan Searah." },
  { "en": "Apa Itu Gardu Induk HVDC (High-Voltage Direct Current)?", "id": "Mengkonversi Antara AC Dan DC Tegangan Tinggi." },
  { "en": "Apa Itu Inverter Sumber Arus (CSI)?", "id": "Inverter Diberi Input Dari Sumber Arus DC." },
  { "en": "Apa Itu Inverter Sumber Tegangan (VSI)?", "id": "Inverter Diberi Input Dari Sumber Tegangan DC." },
  { "en": "Apa Itu Konverter Modular Multilevel (MMC)?", "id": "Topologi Konverter Canggih Untuk HVDC." },
  { "en": "Apa Itu Perlindungan Saluran DC?", "id": "Tantangan Utama Dalam Jaringan HVDC." },
  { "en": "Apa Itu Pemutus Sirkuit DC?", "id": "Perangkat Sulit Dibuat Karena Tak Ada Zero Crossing." },
  { "en": "Apa Itu Analisis Keamanan Sistem Tenaga?", "id": "Mengevaluasi Kemampuan Sistem Menahan Gangguan." },
  { "en": "Apa Itu Indeks Kinerja Sistem?", "id": "Ukuran Kuantitatif Kinerja Jaringan Listrik." },
  { "en": "Apa Itu Kestabilan Frekuensi?", "id": "Kemampuan Jaringan Mempertahankan Frekuensi Nominal." },
  { "en": "Apa Itu Keruntuhan Frekuensi?", "id": "Penurunan Frekuensi Drastis Akibat Defisit Daya." },
  { "en": "Apa Itu Under-Frequency Load Shedding (UFLS)?", "id": "Melepas Beban Otomatis Mencegah Keruntuhan Frekuensi." },
  { "en": "Apa Itu Sistem Eksitasi Generator?", "id": "Mengatur Tegangan Terminal Generator Sinkron." },
  { "en": "Apa Itu Regulator Tegangan Otomatis (AVR)?", "id": "Komponen Utama Sistem Eksitasi." },
  { "en": "Apa Itu Batas Eksitasi Kurang (UEL)?", "id": "Mencegah Pemanasan Berlebih Ujung Inti Stator." },
  { "en": "Apa Itu Batas Eksitasi Lebih (OEL)?", "id": "Mencegah Pemanasan Berlebih Lilitan Medan Rotor." },
  { "en": "Apa Itu Sinkronisasi Jaringan?", "id": "Menghubungkan Dua Jaringan AC Secara Paralel." },
  { "en": "Apa Itu Synchroscope?", "id": "Instrumen Untuk Membantu Proses Sinkronisasi." },
  { "en": "Apa Itu Relai Pengecekan Sinkronisasi (Synchro-check Relay)?", "id": "Mencegah Penutupan Pemutus Di Luar Sinkronisasi." },
  { "en": "Apa Itu Osilasi Antar Area?", "id": "Osilasi Daya Frekuensi Rendah Antar Area." },
  { "en": "Apa Itu Analisis Modal (Sistem Tenaga)?", "id": "Mengidentifikasi Mode Osilasi Dalam Jaringan." },
  { "en": "Apa Itu Faktor Partisipasi?", "id": "Menunjukkan Generator Mana Paling Berkontribusi Osilasi." },
  { "en": "Apa Itu Kontrol Peredaman (Damping Control)?", "id": "Menambahkan Redaman Untuk Meredam Osilasi." },
  { "en": "Apa Itu Resonansi Sub-Sinkron (SSR)?", "id": "Interaksi Resonansi Antara Jaringan, Generator." },
  { "en": "Apa Itu Kompensasi Seri?", "id": "Meningkatkan Kapasitas Transfer Daya Saluran." },
  { "en": "Apa Itu Kontrol Aliran Daya?", "id": "Mengatur Distribusi Aliran Daya Di Jaringan." },
  { "en": "Apa Itu Transformator Penggeser Fasa?", "id": "Mengontrol Aliran Daya Aktif Antar Saluran." },
  { "en": "Apa Itu Pasar Kapasitas?", "id": "Membayar Pembangkit Untuk Kapasitas, Bukan Energi." },
  { "en": "Apa Itu Keamanan Transaksi?", "id": "Memastikan Kemampuan Jaringan Memfasilitasi Perdagangan." },
  { "en": "Apa Itu Alokasi Kerugian Transmisi?", "id": "Membagi Biaya Kerugian Daya Antar Peserta." },
  { "en": "Apa Itu Peramalan Harga Listrik?", "id": "Memprediksi Harga Listrik Di Pasar." },
  { "en": "Apa Itu Manajemen Risiko Energi?", "id": "Mengelola Ketidakpastian Harga, Pasokan Energi." },
  { "en": "Apa Itu Derivatif Cuaca?", "id": "Instrumen Keuangan Berbasis Kondisi Cuaca." },
  { "en": "Apa Itu Penilaian Aset?", "id": "Menentukan Nilai Aset Fisik." },
  { "en": "Apa Itu Model Penuaan Aset?", "id": "Memprediksi Degradasi Kinerja Peralatan." },
  { "en": "Apa Itu Indeks Kesehatan Aset?", "id": "Ukuran Kuantitatif Kondisi Suatu Aset." },
  { "en": "Apa Itu Probabilitas Kegagalan (POF)?", "id": "Kemungkinan Suatu Aset Gagal Berfungsi." },
  { "en": "Apa Itu Konsekuensi Kegagalan (COF)?", "id": "Dampak Dari Kegagalan Suatu Aset." },
  { "en": "Apa Itu Manajemen Risiko Berbasis Aset?", "id": "Membuat Keputusan Berdasarkan Risiko Aset." },
  { "en": "Apa Itu Optimalisasi Pemeliharaan?", "id": "Menentukan Strategi Pemeliharaan Paling Efektif." },
  { "en": "Apa Itu Pemeliharaan Preventif?", "id": "Pemeliharaan Berbasis Jadwal Atau Waktu." },
  { "en": "Apa Itu Pemeliharaan Korektif?", "id": "Perbaikan Setelah Terjadi Kegagalan." },
  { "en": "Apa Itu Pemeliharaan Prediktif?", "id": "Pemeliharaan Berdasarkan Prediksi Kondisi." },
  { "en": "Apa Itu Pemantauan Kondisi Online?", "id": "Memantau Kesehatan Aset Secara Terus-menerus." },
  { "en": "Apa Itu Pemrosesan Citra Digital?", "id": "Manipulasi Gambar Menggunakan Komputer." },
  { "en": "Apa Itu Piksel?", "id": "Elemen Individual Terkecil Dari Sebuah Gambar." },
  { "en": "Apa Itu Resolusi Spasial?", "id": "Jumlah Detail Dalam Sebuah Gambar." },
  { "en": "Apa Itu Kedalaman Warna?", "id": "Jumlah Bit Digunakan Untuk Mewakili Warna Piksel." },
  { "en": "Apa Itu Histogram Gambar?", "id": "Grafik Distribusi Intensitas Piksel." },
  { "en": "Apa Itu Ekualisasi Histogram?", "id": "Teknik Untuk Meningkatkan Kontras Global." },
  { "en": "Apa Itu Konvolusi?", "id": "Operasi Matematis Menerapkan Kernel Ke Gambar." },
  { "en": "Apa Itu Kernel (Filter)?", "id": "Matriks Kecil Mendefinisikan Operasi Pemfilteran." },
  { "en": "Apa Itu Filter Penghalusan?", "id": "Mengurangi Derau Dan Detail Halus." },
  { "en": "Apa Itu Filter Penajaman?", "id": "Menonjolkan Tepi Dan Detail Halus." },
  { "en": "Apa Itu Deteksi Tepi?", "id": "Mengidentifikasi Batas Objek Dalam Gambar." },
  { "en": "Apa Itu Operator Sobel?", "id": "Operator Deteksi Tepi Berbasis Gradien." },
  { "en": "Apa Itu Operator Canny?", "id": "Algoritma Deteksi Tepi Multi-tahap." },
  { "en": "Apa Itu Segmentasi Citra?", "id": "Membagi Gambar Menjadi Beberapa Wilayah." },
  { "en": "Apa Itu Thresholding?", "id": "Metode Segmentasi Berdasarkan Nilai Ambang." },
  { "en": "Apa Itu Morfologi Matematis?", "id": "Operasi Berbasis Bentuk Pada Gambar." },
  { "en": "Apa Itu Operasi Erosi?", "id": "Menipiskan Atau Menyusutkan Objek Terang." },
  { "en": "Apa Itu Operasi Dilasi?", "id": "Menebalkan Atau Memperluas Objek Terang." },
  { "en": "Apa Itu Model Warna RGB?", "id": "Merah, Hijau, Biru - Model Aditif." },
  { "en": "Apa Itu Model Warna HSV?", "id": "Hue, Saturation, Value - Model Persepsi." },
  { "en": "Apa Itu Transformasi Fourier 2D?", "id": "Menganalisis Komponen Frekuensi Spasial Gambar." },
  { "en": "Apa Itu Kompresi Citra?", "id": "Mengurangi Ukuran Berkas Gambar." },
  { "en": "Apa Itu Kompresi Lossy?", "id": "Menghilangkan Beberapa Informasi Untuk Ukuran Kecil." },
  { "en": "Apa Itu Kompresi Lossless?", "id": "Mempertahankan Semua Informasi Asli." },
  { "en": "Apa Itu Format JPEG?", "id": "Format Kompresi Citra Lossy Populer." },
  { "en": "Apa Itu Format PNG?", "id": "Format Kompresi Citra Lossless Populer." },
  { "en": "Apa Itu Visi Komputer?", "id": "Kemampuan Komputer Untuk 'Melihat' Dunia." },
  { "en": "Apa Itu Ekstraksi Fitur?", "id": "Mengidentifikasi Karakteristik Kunci Dalam Data." },
  { "en": "Apa Itu Scale-Invariant Feature Transform (SIFT)?", "id": "Algoritma Deteksi Fitur Lokal." },
  { "en": "Apa Itu Bag-of-Visual-Words?", "id": "Model Untuk Klasifikasi Gambar." },
  { "en": "Apa Itu Optical Character Recognition (OCR)?", "id": "Mengubah Gambar Teks Menjadi Teks Digital." },
  { "en": "Apa Itu Pengenalan Wajah?", "id": "Mengidentifikasi Individu Dari Gambar Wajah." },
  { "en": "Apa Itu Jaringan Saraf Konvolusional (CNN)?", "id": "Arsitektur Deep Learning Untuk Visi Komputer." },
  { "en": "Apa Itu Lapisan Konvolusi?", "id": "Menerapkan Sekumpulan Filter Ke Input." },
  { "en": "Apa Itu Lapisan Pooling?", "id": "Mengurangi Ukuran Spasial Peta Fitur." },
  { "en": "Apa Itu Peta Fitur (Feature Map)?", "id": "Output Dari Lapisan Konvolusi." },
  { "en": "Apa Itu Data Augmentation?", "id": "Membuat Data Latih Baru Secara Artifisial." },
  { "en": "Apa Itu Transfer Learning?", "id": "Menggunakan Kembali Model Terlatih Untuk Tugas Baru." },
  { "en": "Apa Itu Deteksi Objek?", "id": "Menemukan Lokasi Objek Dalam Gambar." },
  { "en": "Apa Itu Bounding Box?", "id": "Kotak Persegi Panjang Menandai Lokasi Objek." },
  { "en": "Apa Itu Algoritma YOLO?", "id": "You Only Look Once - Algoritma Deteksi Objek." },
  { "en": "Apa Itu Segmentasi Semantik?", "id": "Memberi Label Kelas Ke Setiap Piksel." },
  { "en": "Apa Itu Segmentasi Instans?", "id": "Membedakan Antara Instans Objek Yang Berbeda." },
  { "en": "Apa Itu Generative Adversarial Network (GAN)?", "id": "Jaringan Saraf Untuk Menghasilkan Data Sintetis." },
  { "en": "Apa Itu Arsitektur Encoder-Decoder?", "id": "Arsitektur Jaringan Saraf Umum." },
  { "en": "Apa Itu Geometri Epipolar?", "id": "Geometri Visi Stereo." },
  { "en": "Apa Itu Optical Flow?", "id": "Pola Gerakan Tampak Antara Dua Gambar." },
  { "en": "Apa Itu Structure from Motion (SfM)?", "id": "Membangun Kembali Struktur 3D Dari Gambar." },
  { "en": "Apa Itu Pemrosesan Bahasa Alami (NLP)?", "id": "Interaksi Komputer Dengan Bahasa Manusia." },
  { "en": "Apa Itu Tokenisasi?", "id": "Memecah Teks Menjadi Unit (Token)." },
  { "en": "Apa Itu Stemming?", "id": "Mengurangi Kata Ke Bentuk Akarnya." },
  { "en": "Apa Itu Lematisasi?", "id": "Mengubah Kata Ke Bentuk Kamusnya." },
  { "en": "Apa Itu Stop Words?", "id": "Kata Umum Yang Sering Dihilangkan." },
  { "en": "Apa Itu Part-of-Speech (POS) Tagging?", "id": "Memberi Label Jenis Kata (Kata Benda, Kerja)." },
  { "en": "Apa Itu Named Entity Recognition (NER)?", "id": "Mengidentifikasi Entitas Bernama (Orang, Tempat)." },
  { "en": "Apa Itu Model Bag-of-Words (BoW)?", "id": "Representasi Teks Berdasarkan Frekuensi Kata." },
  { "en": "Apa Itu TF-IDF (Term Frequency-Inverse Document Frequency)?", "id": "Bobot Statistik Untuk Pentingnya Kata." },
  { "en": "Apa Itu N-gram?", "id": "Urutan N Item Berdekatan Dari Teks." },
  { "en": "Apa Itu Word Embedding?", "id": "Representasi Vektor Padat Dari Kata." },
  { "en": "Apa Itu Word2Vec?", "id": "Model Populer Untuk Membuat Word Embedding." },
  { "en": "Apa Itu Jaringan Saraf Berulang (RNN)?", "id": "Jaringan Saraf Untuk Memproses Data Sekuensial." },
  { "en": "Apa Itu Long Short-Term Memory (LSTM)?", "id": "Jenis RNN Mengatasi Masalah Gradien." },
  { "en": "Apa Itu Gated Recurrent Unit (GRU)?", "id": "Varian LSTM Yang Lebih Sederhana." },
  { "en": "Apa Itu Arsitektur Sequence-to-Sequence?", "id": "Model Untuk Mengubah Satu Urutan Ke Lainnya." },
  { "en": "Apa Itu Mekanisme Perhatian (Attention)?", "id": "Memungkinkan Model Fokus Pada Bagian Input." },
  { "en": "Apa Itu Arsitektur Transformer?", "id": "Model Berbasis Sepenuhnya Pada Mekanisme Perhatian." },
  { "en": "Apa Itu BERT (Bidirectional Encoder Representations from Transformers)?", "id": "Model Bahasa Pra-terlatih Berbasis Transformer." },
  { "en": "Apa Itu Model Bahasa?", "id": "Model Probabilistik Urutan Kata." },
  { "en": "Apa Itu Analisis Sentimen?", "id": "Menentukan Nada Emosional Suatu Teks." },
  { "en": "Apa Itu Klasifikasi Teks?", "id": "Memberi Kategori Pada Dokumen Teks." },
  { "en": "Apa Itu Peringkasan Teks?", "id": "Membuat Versi Ringkas Suatu Teks." },
  { "en": "Apa Itu Terjemahan Mesin?", "id": "Menerjemahkan Teks Secara Otomatis." },
  { "en": "Apa Itu Pengenalan Ucapan?", "id": "Mengubah Bahasa Lisan Menjadi Teks." },
  { "en": "Apa Itu Model Akustik?", "id": "Memetakan Fitur Audio Ke Unit Fonetik." },
  { "en": "Apa Itu Model Bahasa (Pengenalan Ucapan)?", "id": "Memprediksi Probabilitas Urutan Kata." },
  { "en": "Apa Itu Sintesis Ucapan (Text-to-Speech)?", "id": "Menghasilkan Ucapan Buatan Dari Teks." },
  { "en": "Apa Itu Pembelajaran Penguatan (RL)?", "id": "Agen Belajar Dari Interaksi Lingkungan." },
  { "en": "Apa Itu Agent?", "id": "Entitas Yang Membuat Keputusan." },
  { "en": "Apa Itu Environment?", "id": "Dunia Di Mana Agent Beroperasi." },
  { "en": "Apa Itu State?", "id": "Representasi Lingkungan Saat Ini." },
  { "en": "Apa Itu Action?", "id": "Keputusan Yang Diambil Oleh Agent." },
  { "en": "Apa Itu Reward?", "id": "Umpan Balik Numerik Dari Lingkungan." },
  { "en": "Apa Itu Policy?", "id": "Strategi Agent Untuk Memilih Tindakan." },
  { "en": "Apa Itu Value Function?", "id": "Memprediksi Total Reward Masa Depan." },
  { "en": "Apa Itu Q-Learning?", "id": "Algoritma RL Tanpa Model Populer." },
  { "en": "Apa Itu Proses Keputusan Markov (MDP)?", "id": "Kerangka Matematis Untuk Reinforcement Learning." },
  { "en": "Apa Itu Deep Reinforcement Learning?", "id": "Menggabungkan Deep Learning Dengan Reinforcement Learning." },
  { "en": "Apa Itu Deep Q-Network (DQN)?", "id": "Algoritma Menggunakan Jaringan Saraf Untuk Q-Learning." },
  { "en": "Apa Itu Metode Policy Gradient?", "id": "Langsung Mengoptimalkan Policy Agent." },
  { "en": "Apa Itu Metode Actor-Critic?", "id": "Menggabungkan Metode Policy Gradient Dan Value." },
  { "en": "Apa Itu Eksplorasi Vs Eksploitasi?", "id": "Dilema Antara Mencoba Aksi Baru, Memilih Aksi." },
  { "en": "Apa Itu Pembelajaran Imitasi?", "id": "Belajar Dengan Meniru Demonstrasi Ahli." },
  { "en": "Apa Itu Reinforcement Learning Terbalik?", "id": "Menentukan Fungsi Reward Dari Perilaku." },
  { "en": "Apa Itu Multi-Agent Reinforcement Learning?", "id": "Banyak Agent Belajar Secara Bersamaan." },
  { "en": "Apa Itu Pembelajaran Meta?", "id": "Belajar Cara Belajar Dengan Cepat." },
  { "en": "Apa Itu Pembelajaran Federasi?", "id": "Melatih Model Terdistribusi Tanpa Berbagi Data." },
  { "en": "Apa Itu Privasi Diferensial?", "id": "Kerangka Kerja Melindungi Privasi Individu." },
  { "en": "Apa Itu Enkripsi Homomorfik?", "id": "Melakukan Komputasi Langsung Pada Data Terenkripsi." },
  { "en": "Apa Itu Teori Antena?", "id": "Studi Radiasi, Penerimaan Gelombang Elektromagnetik." },
  { "en": "Apa Itu Resistansi Radiasi?", "id": "Bagian Resistansi Antena Akibat Radiasi Daya." },
  { "en": "Apa Itu Resistansi Kerugian Antena?", "id": "Resistansi Ekuivalen Kerugian Ohm D Penghantar." },
  { "en": "Apa Itu Efisiensi Radiasi Antena?", "id": "Rasio Resistansi Radiasi Terhadap Resistansi Total." },
  { "en": "Apa Itu Apertur Efektif Antena?", "id": "Area Efektif Antena Menangkap Daya Gelombang." },
  { "en": "Apa Hubungan Apertur Dengan Penguatan?", "id": "Penguatan Proporsional Terhadap Apertur Efektif." },
  { "en": "Apa Itu Suhu Derau Antena?", "id": "Ukuran Daya Derau Diterima Antena." },
  { "en": "Apa Itu Polarisasi Antena?", "id": "Orientasi Medan Listrik Gelombang Radio." },
  { "en": "Apa Itu Ketidaksesuaian Polarisasi?", "id": "Terjadi Saat Polarisasi Antena Tidak Cocok." },
  { "en": "Apa Itu Faktor Kerugian Polarisasi?", "id": "Kerugian Daya Akibat Ketidaksesuaian Polarisasi." },
  { "en": "Apa Itu Antena Loop Kecil?", "id": "Loop Kawat Dimensinya Jauh Lebih Kecil." },
  { "en": "Apa Pola Radiasi Antena Loop Kecil?", "id": "Mirip Dengan Dipol Listrik Pendek." },
  { "en": "Apa Itu Array Antena?", "id": "Sekelompok Elemen Antena Diatur Bersama." },
  { "en": "Apa Itu Faktor Array?", "id": "Pola Radiasi Dihasilkan Oleh Geometri Array." },
  { "en": "Apa Prinsip Perkalian Pola?", "id": "Pola Total Adalah Perkalian Pola Elemen." },
  { "en": "Apa Itu Broadside Array?", "id": "Array Memancarkan Radiasi Tegak Lurus Sumbu." },
  { "en": "Apa Itu End-Fire Array?", "id": "Array Memancarkan Radiasi Sepanjang Sumbu Array." },
  { "en": "Apa Itu Phased Array?", "id": "Array Antena Dengan Arah Sorotan Elektronik." },
  { "en": "Bagaimana Phased Array Bekerja?", "id": "Dengan Mengatur Fasa Relatif Setiap Elemen." },
  { "en": "Apa Itu Lobus Samping (Sidelobe)?", "id": "Radiasi Minor Di Luar Sorotan Utama." },
  { "en": "Apa Itu Null Dalam Pola Radiasi?", "id": "Arah Di Mana Tidak Ada Radiasi." },
  { "en": "Apa Itu Rasio Depan-ke-Belakang?", "id": "Rasio Kekuatan Radiasi Depan Terhadap Belakang." },
  { "en": "Apa Itu Pencatuan Antena (Antenna Feed)?", "id": "Struktur Menyalurkan Energi Ke Elemen Antena." },
  { "en": "Apa Itu Antena Reflektor Parabola?", "id": "Menggunakan Reflektor Berbentuk Parabola." },
  { "en": "Apa Itu Antena Corong (Horn)?", "id": "Pemandu Gelombang Yang Melebar." },
  { "en": "Apa Itu Antena Lensa?", "id": "Menggunakan Lensa Dielektrik Memfokuskan Gelombang." },
  { "en": "Apa Itu Antena Heliks?", "id": "Antena Berbentuk Spiral, Menghasilkan Polarisasi Sirkular." },
  { "en": "Apa Itu Antena Tambalan Mikrostrip?", "id": "Antena Dicetak Langsung Pada Papan Sirkuit." },
  { "en": "Apa Itu Antena Inverted-F (IFA)?", "id": "Antena Kompak Umum Digunakan Ponsel." },
  { "en": "Apa Itu Antena Cerdas (Smart Antenna)?", "id": "Antena Adaptif Dengan Pemrosesan Sinyal." },
  { "en": "Apa Itu Sistem MIMO (Multiple-Input Multiple-Output)?", "id": "Menggunakan Banyak Antena Di Pemancar, Penerima." },
  { "en": "Apa Itu Multiplexing Spasial?", "id": "Mengirim Beberapa Aliran Data Secara Paralel." },
  { "en": "Apa Itu Keanekaragaman Spasial?", "id": "Meningkatkan Keandalan Tautan Dengan Banyak Antena." },
  { "en": "Apa Itu Perambatan Gelombang Radio?", "id": "Cara Gelombang Elektromagnetik Bergerak." },
  { "en": "Apa Itu Gelombang Tanah (Ground Wave)?", "id": "Gelombang Mengikuti Kelengkungan Permukaan Bumi." },
  { "en": "Apa Itu Gelombang Langit (Skywave)?", "id": "Gelombang Dipantulkan Kembali Oleh Lapisan Ionosfer." },
  { "en": "Apa Itu Gelombang Ruang (Space Wave)?", "id": "Gelombang Garis Pandang Dan Pantulan Tanah." },
  { "en": "Apa Itu Fading?", "id": "Fluktuasi Kekuatan Sinyal Diterima." },
  { "en": "Apa Itu Fading Skala Besar?", "id": "Pelemahan Sinyal Akibat Jarak, Halangan." },
  { "en": "Apa Itu Shadowing?", "id": "Pelemahan Sinyal Akibat Objek Besar." },
  { "en": "Apa Itu Fading Skala Kecil?", "id": "Fluktuasi Cepat Akibat Interferensi Multipath." },
  { "en": "Apa Itu Model Kanal Fading Rayleigh?", "id": "Model Statistik Untuk Lingkungan Tanpa LOS." },
  { "en": "Apa Itu Model Kanal Fading Rician?", "id": "Model Statistik Untuk Lingkungan Dengan LOS." },
  { "en": "Apa Itu Sebaran Penundaan (Delay Spread)?", "id": "Perbedaan Waktu Tiba Sinyal Multipath." },
  { "en": "Apa Itu Interferensi Antar-Simbol (ISI)?", "id": "Simbol Mengganggu Simbol Berikutnya Akibat Delay Spread." },
  { "en": "Apa Itu Sebaran Doppler (Doppler Spread)?", "id": "Penyebaran Frekuensi Akibat Gerakan." },
  { "en": "Apa Itu Waktu Koherensi?", "id": "Ukuran Berapa Lama Kanal Tetap Konstan." },
  { "en": "Apa Itu Bandwidth Koherensi?", "id": "Rentang Frekuensi Kanal Dianggap Datar." },
  { "en": "Apa Itu Sistem Komunikasi?", "id": "Pemancar, Kanal, Dan Penerima." },
  { "en": "Apa Itu Pemancar (Transmitter)?", "id": "Mengubah Informasi Menjadi Sinyal Untuk Transmisi." },
  { "en": "Apa Itu Penerima (Receiver)?", "id": "Mengekstrak Informasi Dari Sinyal Diterima." },
  { "en": "Apa Itu Transceiver?", "id": "Perangkat Yang Menggabungkan Pemancar, Penerima." },
  { "en": "Apa Itu Penguat Kebisingan Rendah (LNA)?", "id": "Tahap Penguat Pertama Dalam Penerima." },
  { "en": "Apa Tujuan LNA (Low-Noise Amplifier)?", "id": "Menguatkan Sinyal Lemah Minim Kebisingan." },
  { "en": "Apa Itu Penguat Daya (PA)?", "id": "Tahap Penguat Akhir Dalam Pemancar." },
  { "en": "Apa Itu Arsitektur Penerima Homodyne?", "id": "Konversi Langsung Sinyal RF Ke Baseband." },
  { "en": "Apa Itu Arsitektur Penerima Heterodyne?", "id": "Mengubah Sinyal RF Ke Frekuensi Antara (IF)." },
  { "en": "Apa Itu Frekuensi Gambar?", "id": "Frekuensi Tak Diinginkan Dalam Penerima Heterodyne." },
  { "en": "Apa Itu Automatic Gain Control (AGC)?", "id": "Menjaga Level Output Konstan." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter) Dalam Komunikasi?", "id": "Mengubah Sinyal Analog IF Atau Baseband." },
  { "en": "Apa Itu DAC (Digital-to-Analog Converter) Dalam Komunikasi?", "id": "Menghasilkan Sinyal Analog Dari Data Digital." },
  { "en": "Apa Itu Radio Perangkat Lunak (SDR)?", "id": "Sistem Radio Sebagian Besar Fungsinya Perangkat Lunak." },
  { "en": "Apa Itu Filter Pencocokan (Matched Filter)?", "id": "Penerima Optimal Memaksimalkan SNR." },
  { "en": "Apa Itu Probabilitas Error?", "id": "Ukuran Kinerja Sistem Komunikasi Digital." },
  { "en": "Apa Itu Energi Per Bit (Eb)?", "id": "Energi Yang Digunakan Untuk Mengirim Satu Bit." },
  { "en": "Apa Itu Kepadatan Spektral Derau (N0)?", "id": "Daya Derau Per Satuan Bandwidth." },
  { "en": "Apa Itu Eb/N0?", "id": "Rasio Energi Per Bit Terhadap Kepadatan Derau." },
  { "en": "Apa Itu Efisiensi Spektral?", "id": "Laju Data Per Satuan Bandwidth (Bit/s/Hz)." },
  { "en": "Apa Itu Pengkodean Garis (Line Coding)?", "id": "Representasi Data Digital Sebagai Sinyal Baseband." },
  { "en": "Apa Itu Sinyal Unipolar?", "id": "Menggunakan Satu Level Tegangan (Positif)." },
  { "en": "Apa Itu Sinyal Polar?", "id": "Menggunakan Dua Level Tegangan (Positif, Negatif)." },
  { "en": "Apa Itu Sinyal Bipolar (AMI)?", "id": "Bit '1' Bergantian Antara Positif, Negatif." },
  { "en": "Apa Itu Pengkodean Manchester?", "id": "Transisi Terjadi Di Tengah Setiap Bit." },
  { "en": "Apa Itu Eye Diagram?", "id": "Alat Menganalisis Kualitas Sinyal Baseband." },
  { "en": "Apa Itu Jitter?", "id": "Penyimpangan Waktu Tepi Sinyal Dari Ideal." },
  { "en": "Apa Itu Jaringan Komputer?", "id": "Kumpulan Komputer Terhubung Berbagi Sumber Daya." },
  { "en": "Apa Itu Topologi Jaringan?", "id": "Tata Letak Fisik Atau Logis Jaringan." },
  { "en": "Apa Itu Model Lapisan OSI?", "id": "Kerangka Konseptual Tujuh Lapisan Jaringan." },
  { "en": "Apa Itu Paket (Packet)?", "id": "Unit Data Diformat Untuk Transmisi Jaringan." },
  { "en": "Apa Itu Pengalihan Paket (Packet Switching)?", "id": "Data Dibagi, Dikirim Sebagai Paket Individual." },
  { "en": "Apa Itu Protokol?", "id": "Satu Set Aturan Mengatur Komunikasi." },
  { "en": "Apa Itu Lapisan Fisik?", "id": "Berurusan Dengan Transmisi Bit Mentah." },
  { "en": "Apa Itu Lapisan Tautan Data?", "id": "Mengelola Transfer Data Antar Perangkat Jaringan." },
  { "en": "Apa Itu Alamat MAC (Media Access Control)?", "id": "Alamat Fisik Unik Perangkat Keras Jaringan." },
  { "en": "Apa Itu Ethernet?", "id": "Teknologi Jaringan Area Lokal Paling Umum." },
  { "en": "Apa Itu CSMA/CD (Carrier Sense Multiple Access with Collision Detection)?", "id": "Protokol Akses Media Digunakan Ethernet." },
  { "en": "Apa Itu Tabrakan (Collision) Dalam Ethernet?", "id": "Terjadi Saat Dua Perangkat Mengirim Bersamaan." },
  { "en": "Apa Itu Jembatan (Bridge)?", "id": "Menghubungkan Dua Segmen Jaringan LAN." },
  { "en": "Apa Itu Sakelar (Switch)?", "id": "Perangkat Multi-port Lebih Cerdas Dari Hub." },
  { "en": "Apa Itu Jaringan Area Lokal Virtual (VLAN)?", "id": "Memungkinkan Segmentasi Logis Jaringan LAN." },
  { "en": "Apa Itu Lapisan Jaringan?", "id": "Bertanggung Jawab Atas Perutean Antar Jaringan." },
  { "en": "Apa Itu Alamat IP (Internet Protocol)?", "id": "Pengenal Logis Unik Untuk Perangkat Jaringan." },
  { "en": "Apa Itu Router?", "id": "Perangkat Meneruskan Paket Antara Jaringan Berbeda." },
  { "en": "Apa Itu Protokol Perutean?", "id": "Digunakan Router Berbagi Informasi Tentang Jaringan." },
  { "en": "Apa Itu Lapisan Transport?", "id": "Menyediakan Komunikasi Ujung-ke-Ujung." },
  { "en": "Apa Itu TCP (Transmission Control Protocol)?", "id": "Protokol Transport Berorientasi Koneksi, Andal." },
  { "en": "Apa Itu UDP (User Datagram Protocol)?", "id": "Protokol Transport Tanpa Koneksi, Tidak Andal." },
  { "en": "Apa Itu Nomor Port?", "id": "Mengidentifikasi Aplikasi Tertentu Di Host." }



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
