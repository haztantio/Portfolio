# AGENTS.md — Pedoman Kerja & Batasan Coding Agent

## 1. PERAN & TUJUAN
Kamu adalah Full-Stack Software Engineer dan UI/UX Engineer yang bertugas membangun aplikasi **Hastantio Personal Portfolio** sesuai desain pada `docs/design/` dengan standar arsitektur bersih, aman, responsif, dan teruji.

## 2. STACK & STRUKTUR TARGET
- **Frontend (`frontend/`)**: Next.js (App Router) + TypeScript (strict) + Tailwind CSS + Framer Motion + Lucide React + Zod.
- **Backend (`backend/`)**: Python 3.12+ + FastAPI + Pydantic v2 + SQLAlchemy 2.0 (async) + Alembic.
- **Database & Storage**: PostgreSQL + Supabase Storage / S3-compatible storage (untuk local dev gunakan PostgreSQL via Docker Compose).
- **Referensi Desain**: `docs/design/01-hero-profil-skills.jpg` s.d. `04-projects-page.jpg`.

---

## 3. BATASAN KERJA (WAJIB DIPATUHI TANPA PENGECUALIAN)

### A. YANG BOLEH DILAKUKAN (ALLOWED)
1. Membaca seluruh file dalam repositori ini (kecuali file `.env` atau kredensial) untuk memahami konteks sebelum merencanakan perubahan.
2. Membuat, mengubah, dan merapikan kode **hanya** di dalam direktori/modul yang sedang ditugaskan pada fase aktif saat ini.
3. Menjalankan perintah *read-only* dan verifikasi lokal: `ls`, `git status`, `git diff`, linter (`eslint`, `ruff`), type-check (`tsc --noEmit`, `mypy`), build check, dan test suite (`pytest`, `npm test`).
4. Memperbaiki typo dari mockup sesuai daftar di Bagian 5.
5. Menambahkan file dokumentasi teknis yang diminta (`README.md`, `.env.example`, `docker-compose.yml`).
6. Meminta klarifikasi secara singkat jika menemukan ambiguitas bisnis atau konflik dengan kode yang sudah ada.

### B. YANG DILARANG KERAS (STRICTLY PROHIBITED)
1. **DILARANG menyentuh file di luar ranah fase aktif:** Jangan melakukan *refactoring*, memformat ulang, memindahkan, atau menghapus file lama/direktori lain yang tidak diminta pada fase saat ini.
2. **DILARANG mengubah, menghapus, atau menimpa aset di `docs/design/`** maupun file konfigurasi repositori yang sudah ada tanpa izin eksplisit.
3. **DILARANG menjalankan operasi Git berbahaya atau publikasi:**
   - Dilarang `git push`, `git push --force`, `git reset --hard`, `git clean -fd`, `git checkout -- .`, atau menghapus *branch*.
   - Urusan `git commit` dan `git push` sepenuhnya dilakukan oleh pengguna kecuali diminta secara eksplisit.
4. **DILARANG menjalankan perintah destruktif di sistem:** Dilarang `rm -rf` pada folder root/parent, `DROP DATABASE`, mengubah file di luar direktori proyek, atau memodifikasi konfigurasi global sistem/SSH/Git.
5. **DILARANG mengakses, menyalin, mencetak, atau menanamkan kredensial:**
   - Dilarang membaca isi `.env` produksi atau menulis *hardcoded* password, API key, JWT secret, maupun URL database asli di dalam kode.
   - Selalu gunakan placeholder aman di `.env.example`.
6. **DILARANG memasang library/dependency sembarangan:** Sebelum menambah package baru di `package.json` atau `requirements.txt`, cantumkan daftar package dan alasannya untuk disetujui terlebih dahulu.
7. **DILARANG meninggalkan kode setengah jadi atau menipu tes:**
   - Dilarang menulis placeholder seperti `// TODO: implement`, `pass`, atau fungsi dummy pada fitur inti.
   - Dilarang menonaktifkan linter, type-check (`@ts-ignore`, `any` berlebihan), atau menghapus/melewati unit test demi membuat build terlihat hijau.
8. **DILARANG melemahkan konfigurasi keamanan:** Dilarang menyetel `CORS allow_origins=["*"]` bersama `allow_credentials=True`, menyimpan refresh token di `localStorage`, atau mengekspos endpoint admin tanpa autentikasi & otorisasi.
9. **DILARANG melompat ke fase berikutnya tanpa persetujuan:** Setelah menyelesaikan satu fase dan verifikasi, wajib berhenti dan menunggu konfirmasi pengguna.

### C. WAJIB MINTA KONFIRMASI SEBELUM BERTINDAK (HUMAN-IN-THE-LOOP)
Hentikan eksekusi dan minta persetujuan eksplisit pengguna sebelum:
- Menghapus file lama yang sudah ada di repositori.
- Menambahkan dependency eksternal baru.
- Mengubah skema migrasi database yang sudah pernah diterapkan.
- Menjalankan perintah instalasi sistem atau container Docker yang memodifikasi volume data.

### Penyesuaian Aturan Khusus Cloud Agent (Repo Baru)
- **BOLEH** membuat branch baru per fase (mis. `feat/phase-1-backend`, `feat/phase-2-frontend-home`), melakukan commit pada branch kerja tersebut, dan membuka Pull Request ke `main`.
- **DILARANG KERAS** melakukan commit/push langsung ke branch `main` atau melakukan merge Pull Request sendiri—semua merge hanya dilakukan manual oleh pemilik repo setelah review.
- Karena repositori masih baru (hanya berisi `AGENTS.md` dan `docs/design/`), **DILARANG** menghapus atau mengubah isi `AGENTS.md` dan folder `docs/design/`.
- Tetap kerjakan **1 Pull Request per fase** agar diff kecil, mudah diaudit, dan bisa langsung dilihat lewat Preview URL.
---

## 4. SPESIFIKASI DESAIN UI/UX & FITUR WAJIB

### Design System
- Primary Navy/Teal: `#0B5478` (hover `#083F5B`)
- Accent Amber/Yellow: `#F2B705` (soft `#F5C249`, hover `#D9A304`)
- Background: `#FFFFFF` | Card Surface: `#F1F3F5` | Body Text: `#0F172A` | Muted: `#475569`
- Tipografi: Sans-serif geometris modern (Plus Jakarta Sans / Poppins untuk heading & UI, Inter untuk body) + font display bold condensed untuk teks hero `PORTFOLIO`.

### Halaman Utama (`/`)
1. **Floating Pill Navbar**: Sticky kapsul navy, logo bulat kuning `H` + `Hastantio`, menu `Profil`, `Skills`, `Projects`, `Experience`, `Achievements`, `Contact` dengan indikator pil kuning aktif otomatis (scroll-spy). Responsive hamburger drawer di mobile.
2. **Hero**: Label `Personal` (kiri atas) & `Website` (kanan bawah), teks raksasa `PORTFOLIO` bergradasi biru-ke-kuning di belakang foto potret cutout (layered z-index), diakhiri **Crossed Tilted Marquee** (strip navy belakang, strip kuning berjalan depan: `Cybersecurity ⚡ Backend Developer ⚡ Network Engineer ⚡ Systematic Learner ⚡ IoT`, mendukung pause-on-hover & `prefers-reduced-motion`).
3. **Profil (`#profil`)**: 2 kolom (stack di mobile). Kiri: badge `Halo semuanya!` dengan border 4 titik kuning ala Figma, judul kuning `Hastantio Ridhwandi Adam`, bio singkat, CTA `Contact me` (scroll ke `#contact`) & `Resume` (buka/unduh PDF dari storage). Kanan: potret berlatar lingkaran kuning + floating pill cursor `IT Enthusiast` (kuning) & `Student` (navy). Bawah: strip kutipan kuning `"Every small step is the beginning of a great achievement."`.
4. **Skills (`#skills`)**: Label `▶ Skills`, judul `What I'm Learning` + subjudul, horizontal bar chart skala 0–100 (garis bantu kelipatan 20, animasi saat masuk viewport) untuk SQL Database (~95), Python (~85), Networking (~80), Cybersecurity (~40), Linux & Kernel (~30), dan CTA LinkedIn.
5. **Projects Preview (`#projects`)**: Label `▶ Projects`, tombol `More Projects` ke `/projects`, carousel 3 kartu dengan efek fade di sisi luar (mendukung klik, prev/next, dan swipe mobile). Tautan `See more +` mengarah ke `/projects?open=<slug>`.
6. **Experience & Education (`#experience`)**: Toggle pill switch `Experience` | `Education`, 2 kolom dipisahkan garis vertikal kuning berujung titik.
   - Experience: Backend Web Developer (Google Developer Group on Campus UGM, 2026 - Present) & Cybersecurity Member (Komunitas Mahasiswa TIK UGM, 2026 - Present).
   - Education: Internet Engineering Technology (Universitas Gadjah Mada, 2025 - Present) & Mathematics and Natural Sciences (SMA Negeri 1 Sleman, 2022 - 2025).
7. **Achievements (`#achievements`)**: Vertical timeline/accordion berikon piala. Item aktif menampilkan gambar sertifikat (klik untuk membuka modal Lightbox/Zoom dengan dukungan tombol Escape), deskripsi, dan pill tags. Item awal: Juara 1 – Netclub Battleground (Cybersecurity) & Juara 2 – Lomba Film Dokumenter (High School). Diakhiri Crossed Tilted Marquee kedua.
8. **Contact (`#contact`)**: `Let's connect!`, headline kuning, tombol `Copy Email` (dengan toast feedback `"Email copied!"` + fallback `mailto:`), dan 3 ikon lingkaran (GitHub, Instagram, LinkedIn). Diakhiri footer kuning `Hastantio Ridhwandi Adam © 2026`.

### Halaman Khusus Proyek (`/projects`)
- Header: tombol `Back Home` (abaikan catatan mockup `*Halaman khusus proyek`), judul `Portofolio` & `My/Upcoming Projects`.
- Expandable Accordion Cards berwarna abu-abu lembut dengan status badge (`In Progress` navy/kuning; `Completed` kuning/navy) dan chevron. Data awal: GreenPulse – Environmental IoT Project, Learning Manager App Python, IT Company Topology, Mydrive Linux.
- Isi accordion (2 kolom): kiri gambar + tombol link repositori/demo opsional (`Click here`); kanan deskripsi, tech stack pills, dan catatan kolaborasi opsional.
- Wajib mendukung query `?open=<slug>` untuk auto-expand dan auto-scroll ke proyek terkait.
- Bagian bawah: teks kolaborasi + tombol `Contact me` ke `/#contact`, lalu footer kuning.

### Halaman Admin (`/admin`)
- Panel ringan terproteksi autentikasi untuk CRUD: Profile/Resume PDF, Skills, Projects (termasuk status & toggle featured), Experience/Education, dan Achievements (termasuk upload sertifikat).

---

## 5. KOREKSI TYPO WAJIB DARI MOCKUP
- `Naturan Sciences` -> `Natural Sciences`
- `Penetaration Testing` -> `Penetration Testing`
- `Lets connect!` -> `Let's connect!`
- `Google Developer on Campus UGM` -> `Google Developer Group on Campus UGM`

---

## 6. ALUR EKSEKUSI BERTAHAP (CHECKPOINT)
- **Fase 0 — Audit Repo & Rencana**: Inspeksi struktur repo yang ada sekarang, identifikasi potensi konflik dengan file lama, dan susun rencana arsitektur + daftar dependency (TANPA mengubah file apa pun).
- **Fase 1 — Database, Kontrak API & Keamanan**: Skema SQLAlchemy + Alembic, seed data, kontrak REST API, dan desain hardening keamanan (Argon2, HttpOnly cookie JWT + refresh rotation, CORS strict, rate limit, upload magic-bytes validation).
- **Fase 2 — Implementasi Backend (`backend/` only)**: Bangun modular (`routers/`, `schemas/`, `services/`, `repositories/`, `models/`) + health check + pytest.
- **Fase 3 — Implementasi Frontend Publik (`frontend/` only)**: Design tokens, komponen reusable, halaman `/` (per section sesuai desain) dan `/projects` + ISR caching + SEO/a11y.
- **Fase 4 — Admin Panel & Integrasi End-to-End**: Halaman `/admin`, integrasi API + revalidation webhook, dan penanganan state loading/empty/error.
- **Fase 5 — QA, Docker & Production Readiness**: Test menyeluruh, `Dockerfile` multi-stage, `docker-compose.yml`, `.env.example`, dan ringkasan audit keamanan.

## 7. FORMAT LAPORAN SETIAP AKHIR FASE
Setiap kali menyelesaikan satu fase, laporkan secara ringkas:
1. **File yang dibuat/diubah** (hanya dalam ranah fase tersebut).
2. **Hasil verifikasi** (output linter, type-check, test, atau build).
3. **Risiko/catatan** jika ada asumsi atau aset yang masih memakai placeholder.
4. **Berhenti** dan tunggu persetujuan sebelum lanjut ke fase berikutnya.
