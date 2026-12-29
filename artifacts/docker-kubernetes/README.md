# Docker & Kubernetes — Panduan Interaktif

Satu file HTML mandiri: **`panduan-docker-kubernetes.html`**. Tidak ada dependency, tidak ada
request jaringan, tidak ada build step — tetap jalan sepenuhnya offline.

**Versi online:** <https://jensuid.github.io/containers-park/>

Atau buka lokal: klik dua kali file-nya, atau sajikan lewat server statis apa pun.

```
python3 -m http.server 8080     # lalu buka http://localhost:8080/panduan-docker-kubernetes.html
```

Tidak perlu Docker, tidak perlu cluster — semua simulasi berjalan di browser.

---

## Isi

Urutannya dirancang sebagai satu alur berpikir, bukan daftar perintah.

| Bagian | Topik |
|---|---|
| 00 | Cara pakai panduan |
| 01–07 | Fondasi Docker: mental model container, arsitektur, image/layer/cache, lifecycle, data & volume, networking, Compose |
| 08–13 | Kubernetes: dari Docker ke K8s, arsitektur cluster, objek inti, Service & networking, Deployment & rollout, playground kubectl |
| 14 | Empat studi kasus nyata: e-commerce, CI/CD, serving model ML, kapan jangan pakai Kubernetes |
| 15–16 | Troubleshooting dan cheat sheet |
| 17 | Kuis 16 soal (ambang lulus 12/16) |
| 18 | Lab bertingkat untuk dilanjutkan sendiri |
| 19 | Glosarium 74 istilah |

## Yang interaktif

11 simulasi dan 9 animasi alur — semuanya bisa diklik dan dijalankan berulang:

- **Isolasi proses** — bungkam/buka namespaces, lihat yang "dilihat" aplikasi berubah
- **Boot race VM vs container** — selisih waktu nyala
- **Layer cake + build cache** — ubah satu baris, lihat mana yang kena cache
- **Anatomi `docker run`** — 9 langkah dari perintah sampai proses jalan
- **Lifecycle container** — mesin status, termasuk `docker create`
- **Volume vs tanpa volume** — data bertahan atau hilang
- **Empat mode jaringan** dan **port mapping**
- **Compose up/down**, **arsitektur cluster** (klik komponen), **empat tipe Service**
- **Load balancing** (matikan satu pod, lihat trafik pindah)
- **Rolling update** 6 langkah, **playground kubectl** (±14 perintah termasuk self-heal)
- **Perjalanan request** dan **urutan `kubectl apply`**

## Kemudahan membaca

- **Mode gelap** — tombol di kepala sidebar, tersimpan di `localStorage` (`cp-theme`); ikut
  `prefers-color-scheme` saat pertama dibuka
- **Pencarian dalam halaman** — sorot semua kecocokan, `Enter`/`Shift+Enter` navigasi, `Esc`
  bersihkan, pintasan `/` atau `Ctrl`/`Cmd`+`K`
- **Glosarium bertaut** — 46 istilah ditautkan otomatis pada penyebutan pertamanya; entri tujuan
  disorot saat mendarat
- **Sub-daftar isi** — hanya bagian yang sedang dibaca yang membuka sub-bagiannya
- **Penanda sudah dibaca** — titik kecil per bagian, tersimpan di `localStorage` (`cp-read`),
  dengan tombol "Hapus tanda dibaca"
- **Tombol kembali ke atas** — muncul setelah menggulir 2 layar

## Aksesibilitas

- Skip link, `aria-label` pada nav/aside, `aria-live` pada status simulator dan skor kuis
- Kontras teks memenuhi AA (warna muted `#6B6A67` di atas `#F7F6F3`)
- `:focus-visible` di semua kontrol, `prefers-reduced-motion` mematikan animasi & transisi
- Tabel dibungkus wadah gulir sendiri; di 390px lebar halaman tidak pernah melebihi viewport
- `<noscript>` memberi tahu apa yang tidak berfungsi tanpa JavaScript

## Prinsip teknis

- **Satu file.** CSS inline, tanpa font eksternal, tanpa pustaka. Ukuran ±208 KB, ~3.500 baris.
- **Sembilan blok `<script>`**: lima blok aplikasi (simulator, kuis, pencarian, tema), lalu
  penanda glosarium, sub-daftar isi, tombol ke atas, dan penanda dibaca. Dijalankan berurutan.
- **Tidak ada state di server.** Hanya `localStorage` untuk tema dan penanda dibaca.
- Setiap simulasi punya penjaga `busy` supaya klik bertubi tidak membuat output campur.

## Mengubah isi

- Konten bagian ada di dalam `<section id="sN">`; navigasi di `<nav id="nav">`.
- Simulasi ditandai `.sim`; logika tiap simulator ada di blok `<script>` setelah markup.
- Menambah h3 di dalam bagian otomatis menambah entri sub-daftar isi (JS memberi `id` sendiri).
- Menambah istilah di glosarium: isi `<div class="g" id="gl-..." data-alias="kata1|kata2">`;
  tautan otomatis di teks mengikuti atribut `data-alias`.

## Batas yang jujur

Sudah diuji: Chrome (headless, lewat CDP) — 390px dan 1440px, mode terang dan gelap, tidak ada
exception JavaScript, semua blok lolos `node --check`.

**Belum diuji:** Safari, Firefox, dan pembaca layar (VoiceOver). Kalau kamu menjalankan salah
satunya dan menemukan masalah, itu catatan yang berharga.

## Lisensi

Bebas dipakai, diubah, dan dibagikan.
