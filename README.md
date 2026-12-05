# 🧊 Panduan Interaktif Rubik 3x3

Aplikasi web interaktif **Full Solve Rubik 3x3 (8 Langkah)** lengkap dengan **Simulator 3D** dan **Diagram 2D Dinamis (Awal → Hasil)**. Dirancang khusus untuk kamu yang ingin menyelesaikan Rubik dari awal hingga 100% *solved* dengan **POV Kuning tetap di atas** dari awal sampai akhir — **tanpa gerakan `F` (Depan), tanpa `D` (Bawah), dan tanpa rotasi seluruh rubik (`y`)**.

🔗 **Live Demo:** `https://r3dz0n3-plysafe.github.io/rubiks-guides/`

---

## ✨ Fitur Utama

- **Simulator 3D Pure-JS (Zero WebGL / Zero CDN):** Dibangun murni di atas HTML5 Canvas 2D dengan sistem *render-on-demand* (0% beban CPU saat diam), ringan dan anti-macet di perangkat mobile maupun desktop.
- **Kontrol Animasi Lengkap:**
  - `Animasikan / Jeda` — putar rumus secara otomatis dengan penyorotan notasi *real-time*.
  - `Step -1` & `Step +1` — maju atau mundur per satu gerakan lengkap dengan animasi dan panah 3D arah putaran.
  - `Ulangi` — kembalikan kubus ke posisi awal sub-kasus aktif.
  - `0.5x / 1x / 1.5x` — atur kecepatan putaran animasi.
  - `Reset POV` — kembalikan sudut pandang kamera ke posisi default secara halus (*smooth lerp*) setelah diputar dengan mouse/sentuhan.
- **100% Sinkronisasi Matematis (3D + Diagram 2D):** Kubus 3D dan diagram mini 2D (**Awal → Hasil**) dirender dari satu engine matematis `CubeModel` yang sama, dilengkapi *self-check* otomatis.
- **Kondisi Kubus Realistis per Tahap:** Pada Langkah 1–7, bagian rubik yang belum dikerjakan tetap tampil teracak secara realistis, dan baru berubah menjadi **100% Full Solved** pada Langkah 8.
- **Mobile-First & Ringkas:** Tata letak proporsional tanpa *scroll* panjang di HP, lengkap dengan fitur **Salin Rumus**, **Legenda Notasi**, dan **Pelacak Progres (0/8 – 8/8)**.

---

## 🗺️ Alur 8 Langkah Full Solve

### Tahap 1 — Layer Putih & Layer Tengah (Layer 1 & 2)
| Langkah | Fokus | Gerakan Utama |
| :---: | :--- | :--- |
| **1** | **Daisy & Cross Putih di Bawah** | `R`, `L`, `U` |
| **2** | **Sudut Putih (Layer 1 Full)** | `R U R'`, `L' U' L` |
| **3** | **Layer Tengah / F2L Edge (Layer 2 Full)** | `R' U' R' U' R' U R U R` / `L U L U L U' L' U' L'` |

### Tahap 2 — Metode Ikan & Penyelesaian Akhir (Layer 3 Kuning)
| Langkah | Fokus | Gerakan Utama |
| :---: | :--- | :--- |
| **4** | **Cross Kuning di Atas** *(Titik → Garis → L-Kecil → Cross)* | `R U R' U' R' r U R U' r'` *(wide-right `r`)* |
| **5** | **Cari Pola Ikan** *(Sune)* | `R U R' U R U2 R'` |
| **6** | **Eksekusi Pola Ikan (Full Kuning Atas)** | `R U R' U R U2 R'` |
| **7** | **Corner Atas / Lampu Sorot** *(J-Perm pendek 10+1)* | `R' U L' U2 R U' R' U2 R L U'` / `L' U R' U2 L U' L' U2 L R U'` |
| **8** | **Edge Terakhir (100% Full Solved)** *(U-Perm & H-Perm)* | `R U' R U R U R U' R' U' R2` / `R2 U R U R' U' R' U' R' U R'` |

> **Catatan Notasi:** Seluruh panduan hanya memakai `R`, `L`, `U` (serta `r` / `r'` khusus pada Langkah 4 untuk membalik orientasi *edge* tanpa menyentuh sisi `F`).

---

## 📁 Struktur Proyek

Aplikasi ini bersifat *single-file standalone* (tanpa *build tools*, tanpa framework eksternal, dan bisa dibuka langsung secara *offline*).

```text
.
├── index.html   # Aplikasi utama (HTML, CSS, Engine CubeModel, & Simulator 3D)
└── README.md    # Dokumentasi repositori
```

---

## 🚀 Cara Menjalankan & Deploy ke GitHub Pages

### Menjalankan Secara Lokal
1. Clone repositori ini atau unduh file `index.html`:
   ```bash
   git clone https://github.com/r3dz0n3-plysafe/rubiks-guides.git
   ```
2. Klik dua kali file `index.html` untuk langsung membukanya di browser (Chrome, Safari, Firefox, atau Edge).

### Publish Gratis via GitHub Pages
1. Pastikan file HTML utama sudah dinamai **`index.html`** di root repositori.
2. Buka tab **Settings** → **Pages** pada repositori GitHub.
3. Pada bagian **Build and deployment**, pilih Source: **Deploy from a branch**.
4. Pilih branch **`main`** dengan folder **`/ (root)`**, lalu klik **Save**.
5. Tunggu 30–60 detik hingga URL publik aktif di `https://r3dz0n3-plysafe.github.io/rubiks-guides/`.

---

## 🛠️ Teknologi

- **HTML5 & CSS3** (Responsive Mobile-First Layout)
- **Vanilla JavaScript (ES6+)** (Engine Rubik `CubeModel` + Custom 3D Projection di HTML5 Canvas 2D)

---

## 📄 Lisensi

Proyek ini bersifat *open-source* dan bebas digunakan, dimodifikasi, maupun dibagikan kembali untuk keperluan belajar.
