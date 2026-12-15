# RepoLens AI

Prototipe aplikasi web satu halaman (*single-page web app*) bertema developer tool untuk mengaudit kualitas repositori GitHub secara cepat sekaligus menghasilkan draf `README.md`, metadata GitHub, dan pesan commit standar secara interaktif di browser. Dirancang dengan antarmuka dark mode, tanpa proses build, dan dengan blok konfigurasi API terpisah (`APP_CONFIG`) agar mudah dipindahkan ke Google Antigravity maupun proxy backend.

## Fitur Utama

- **Deterministic Repository Auditor (0–100 & Grade `A+`–`D`):** Menilai 5 pilar utama (*Metadata Hygiene*, *README Completeness*, *Structure & Hygiene*, *Engineering Signals*, dan *Quick Security Scan*) dengan daftar temuan berlabel `CRITICAL`, `WARN`, dan `PASS`.
- **Integrasi GitHub REST API + Offline Snapshot Fallback:** Mengambil metadata repo, struktur tree file, `README.md`, dan bahasa pemrograman langsung dari `api.github.com`. Jika sedang offline atau terkena rate limit, aplikasi beralih mulus ke snapshot bawaan (`zhayyn/juru-website`, `zhayyn/juru-speedtest`, `zhayyn/ppid`, `zhayyn/SenopaTEA`).
- **Studio Dokumentasi 3-Tab:**
  - **Rendered Preview:** Renderer Markdown ke HTML yang aman terhadap XSS (*HTML escaping* & *URL sanitization*).
  - **Raw Markdown:** Editor langsung dua arah lengkap dengan penghitung baris, kata, karakter, dan tombol pemulihan README asli repositori.
  - **Metadata & Commit:** Usulan GitHub `Description`, 6–7 `Topics`, draf pesan `Conventional Commits`, serta tombol salin satu klik.
- **Generator Hibrida (Deterministic + Gemini AI):** Menghasilkan draf `README.md` dalam bahasa **ID** atau **EN** sesuai target klasifikasi (*Flagship*, *Perlu Dirapikan*, *Arsip Lama*, atau *Internal / Private*), serta mendukung pemanggilan Gemini API opsional saat API key diisi via modal **API Settings**.
- **Ekspor Cepat:** Unduh `README.md`, salin Markdown ke clipboard, atau ekspor laporan audit terstruktur ke format `.json`.

## Tech Stack & Struktur Berkas

- **Frontend:** HTML5 + Tailwind CSS (CDN) + Vanilla JavaScript (ES2020+, inline tanpa bundler sehingga bebas masalah CORS saat dibuka via `file://`).
- **Tipografi:** Inter & JetBrains Mono via Google Fonts dengan system fallback.

```text
repolens-ai/
├── index.html      # Aplikasi single-page lengkap (UI + APP_CONFIG + Auditor + Generator)
├── README.md       # Dokumentasi penggunaan dan panduan migrasi konfigurasi
├── .env.example    # Contoh variabel environment untuk integrasi Google Antigravity / proxy
├── .gitignore      # Aturan pengabaian file sensitif (.env) & artefak lokal
└── LICENSE         # Lisensi MIT
```

## Cara Menjalankan & Menguji di Browser

Karena tidak memerlukan build step, Anda dapat langsung menguji `index.html` dengan salah satu cara berikut:

1. **Langsung via Browser (`file://`):**
   Klik dua kali berkas `index.html` di File Explorer atau seret ke jendela browser modern (Chrome, Edge, Firefox).
2. **Melalui Laragon / Local Web Server:**
   Buka `http://localhost/github/repos/repolens-ai/` di browser.
3. **Shortcut Cepat:**
   Pilih salah satu preset flagship atau masukkan `owner/repo` / URL GitHub, lalu tekan `Ctrl + Enter` (atau klik **Audit & Generate**).

## Memindahkan Konfigurasi API ke Google Antigravity & GitHub

Blok konfigurasi diletakkan terisolasi di bagian paling atas `<script>` utama pada `index.html` melalui objek `APP_CONFIG` dan fungsi `getRuntimeConfig()`:

```javascript
const APP_CONFIG = {
  GEMINI_API_KEY: '', // Isi runtime lewat modal Settings atau proxy Google Antigravity / Worker
  GEMINI_MODEL: 'gemini-2.5-flash',
  GEMINI_ENDPOINT: 'https://generativelanguage.googleapis.com/v1beta/models',
  GITHUB_TOKEN: '', // Opsional: PAT read-only untuk menaikkan rate-limit / repo private
  GITHUB_API_BASE: 'https://api.github.com',
  DEFAULT_REPO: 'zhayyn/juru-website',
};
```

Untuk pengujian lokal di browser, Anda bisa mengisi `GEMINI_API_KEY` atau `GITHUB_TOKEN` lewat tombol **API Settings** (disimpan sementara hanya di `sessionStorage` tab aktif, bukan `localStorage` dan bukan di source code). Saat diintegrasikan ke **Google Antigravity** atau server proxy (`.env`), pindahkan variabel yang tercantum di `.env.example` ke environment server lalu arahkan `APP_CONFIG.GEMINI_ENDPOINT` ke URL proxy backend Anda agar API key tidak pernah terekspos ke klien publik.

## Screenshots / Demo

> _Placeholder: tambahkan screenshot tampilan dashboard dark mode dan tab Rendered Preview di sini._

## Lisensi

Dirilis di bawah lisensi [MIT](./LICENSE).
