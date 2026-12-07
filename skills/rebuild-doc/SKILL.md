---
name: rebuild-doc
description: Susun dan pelihara docs/APP_BLUEPRINT_PROMPT.md - spesifikasi satu file yang memungkinkan AI agent tanpa akses repo membangun ulang aplikasi ini dengan perilaku dan tampilan setara 1:1 (evaluasi buta dan audit bug terpisah di /rebuild-doc-audit). Bisa dijalankan berulang (mis. cron harian), hanya di branch default repo - hanya bagian yang terdampak commit baru yang diperbarui. Pakai saat user minta dokumen rebuild/rewrite, "prompt untuk membangun ulang app", atau /rebuild-doc.
---

# /rebuild-doc

## Langkah pertama, sebelum apa pun: hanya di branch default

Branch default = `git symbolic-ref --short refs/remotes/origin/HEAD` tanpa awalan `origin/`;
kalau kosong, `main` atau `master` yang ada. Kalau branch saat ini
(`git rev-parse --abbrev-ref HEAD`) bukan branch default, **berhenti di sini**: jangan membuat
kunci, laporan, file, atau folder apa pun, dan sampaikan: "rebuild-doc hanya jalan di branch
`<default>`, sekarang di `<branch>`." Status `skipped-branch`. Argumen atau permintaan apa pun
tidak bisa melewati aturan ini.

Versi skill: **9**. Naikkan angka ini setiap kali isi skill berubah. Versi hanya dicatat di
manifest dan **tidak pernah** memicu penyusunan ulang.

**Hemat token adalah syarat, bukan pilihan.** Skill ini jalan terjadwal di banyak repo dengan
kuota bersama. Sejak versi 8, pencarian bug, verifikasi temuan, dan evaluasi buta **tidak**
dikerjakan di sini: semuanya pindah ke skill `/rebuild-doc-audit` yang dijalankan sesuai
kebutuhan. Skill ini hanya menyusun dan memperbarui dokumen.

**Penyusunan penuh hanya sekali**, saat manifest belum ada atau `format` di manifest bukan
`spesifikasi` (dokumen gaya lama yang berisi salinan kode: disusun ulang penuh sekali ke gaya
sekarang). Sesudahnya setiap eksekusi hanya memperbarui bagian yang terdampak, apa pun yang
terjadi (versi skill berubah, banyak file berubah, rebase).

## Argumen (opsional)

- `out=<path>`: lokasi dokumen hasil. Default `docs/APP_BLUEPRINT_PROMPT.md`.
- `commit=none|commit|pr`: default `none` (hanya menulis file). `commit` membuat commit di branch
  aktif; `pr` membuat branch `rebuild-doc/<tanggal>` dan pull request. Ikuti aturan commit repo.

## Jalan tanpa manusia (cron, headless)

Skill ini harus aman dijalankan tanpa ada yang menjawab pertanyaan:
- **Jangan pernah bertanya, juga saat dijalankan interaktif.** Langsung kerjakan sampai selesai.
  Kalau ada keputusan yang belum jelas (mis. sikap kompatibilitas data), pakai nilai di
  manifest; kalau belum ada, pakai default yang tertulis di skill ini dan catat sebagai
  [PERLU KEPUTUSAN] di laporan.
- **Kunci**: buat `.rebuild-doc/lock` berisi waktu mulai + PID/ID sesi sebelum bekerja, hapus di
  akhir (juga saat gagal). Kalau kunci sudah ada dan umurnya < 6 jam, berhenti dengan status
  `skipped-locked`. Lebih tua dari itu dianggap sisa eksekusi yang mati: timpa.
- Folder kerja sementara di direktori temp sistem (mis. `$TMPDIR/rebuild-doc-<nama repo>-<sha>`),
  bukan di repo dan bukan path khusus satu mesin.
- Selalu akhiri dengan menulis laporan eksekusi (Tahap 7), termasuk saat tidak ada perubahan
  atau gagal, supaya cron punya jejak.
- Kegagalan satu subagent tidak menggagalkan seluruh eksekusi: bagian itu dipertahankan dari
  versi sebelumnya, ditandai basi di manifest, dan dicoba lagi pada eksekusi berikutnya.

## Catatan kerja: `.rebuild-doc/` (tidak pernah masuk repo)

Dokumen rebuild tetap satu file. Catatan untuk pemeliharaan disimpan terpisah di folder kerja
repo, tapi **tidak pernah di-commit**: pastikan baris `.rebuild-doc/` ada di `.git/info/exclude`
(lokal, bukan `.gitignore`; jangan mengubah `.gitignore` repo). Yang menjalankan skill
bertanggung jawab menyimpan folder ini di luar repo; kalau hilang, eksekusi berikutnya menyusun
penuh.

```
.rebuild-doc/
  manifest.json     # status (lihat skema di bawah)
  brief.md          # brief bersama subagent (Tahap 1 langkah 5)
  extractors/       # skrip ekstraksi mekanis lapis C + skrip gabung, dipakai ulang setiap eksekusi
  parts/            # satu file per bagian hasil subagent (prosa + penanda ekstraktor)
  reports/          # laporan per eksekusi: <tanggal>-<sha pendek>.md, simpan 30 terakhir
  lock              # hanya ada selama eksekusi
```

Skema `manifest.json`:

```json
{
  "skillVersion": 9,
  "format": "spesifikasi",
  "out": "docs/APP_BLUEPRINT_PROMPT.md",
  "branch": "nama-branch",
  "commit": "<sha lengkap yang didokumentasikan>",
  "lastFullRun": { "date": "YYYY-MM-DD", "commit": "<sha>" },
  "compatibility": "kompatibel-db-produksi | skema-baru",
  "sections": [
    {
      "id": "server-arsitektur",
      "title": "3. Server - Arsitektur",
      "sources": ["backend/src/index.js", "backend/src/middleware/**", "backend/src/routes/**"],
      "generator": "subagent | extractor:<nama skrip>",
      "evalLayer": "server-aturan",
      "updatedAtCommit": "<sha>",
      "stale": false
    }
  ],
  "scores": [
    { "date": "YYYY-MM-DD", "commit": "<sha>", "mode": "full", "layers": { "db": 93, "api": 75 } }
  ],
  "bugs": { "DB-1": { "label": "[PERILAKU ASLI]", "verified": true, "source": "path:baris" } }
}
```

`scores` dan `bugs` hanya ditulis oleh `/rebuild-doc-audit`. Skill ini mempertahankan isinya.

`sources` memakai pola glob. Setiap file sumber yang relevan harus masuk ke **tepat satu**
bagian (bagian pemiliknya). File yang cocok dengan dua bagian atau lebih: persempit glob sampai
pemiliknya satu, sebelum menulis apa pun. File yang tidak cocok dengan bagian mana pun
dimasukkan ke bagian yang paling dekat pada eksekusi itu juga, lalu dicatat di laporan.

Kalau dokumen di lokasi `out` sudah ada tapi manifest belum ada, anggap belum pernah dijalankan:
mode full, dan dokumen lama **jangan dipakai sebagai bahan**.

### Satu hal, satu tempat (anti-dobel)

Setiap fitur, tabel, endpoint, komponen, aturan, dan rumus **ditulis lengkap hanya sekali**, di
bagian pemilik file sumbernya. Bagian lain yang membutuhkannya cukup merujuk nomor bagian, tanpa
mengulang isinya. Fitur yang menyentuh beberapa lapisan (mis. tabel, API, dan layar pembayaran)
bukan dobel: tiap lapisan menulis sisinya sendiri dan saling merujuk. Fitur baru di eksekusi
berikutnya ditambahkan ke bagian pemiliknya, tidak pernah ditulis sebagai bagian baru kalau
pemiliknya sudah ada.

## Tahap 0. Tentukan mode

0. Cek branch default sudah lolos (langkah pertama di atas).
1. Baca `git rev-parse --abbrev-ref HEAD` dan `git rev-parse HEAD`. Kalau working tree punya
   perubahan yang belum di-commit, abaikan perubahan itu: dokumen selalu menggambarkan commit.
2. Pilih mode:
   - **full**: hanya kalau manifest tidak ada, atau `format` bukan `spesifikasi`. Pada kasus
     kedua, `manifest.bugs`, `scores`, dan bagian bug di dokumen dipertahankan.
   - **noop**: manifest ada dan `commit` sama dengan HEAD. Tulis laporan singkat lalu selesai.
   - **incremental**: selain itu, termasuk saat `skillVersion` beda (perbarui angkanya saja) dan
     saat banyak bagian terdampak. Kalau commit tercatat bukan leluhur HEAD (mis. setelah
     rebase), pakai `git merge-base <commit tercatat> HEAD` sebagai titik pembanding; kalau
     commit itu sudah tidak ada sama sekali, tandai semua bagian terdampak.
3. Bagian terdampak = bagian yang `sources`-nya cocok dengan `git diff --name-only
   <titik pembanding>..HEAD`, ditambah bagian yang `stale: true`, ditambah **setiap bagian yang
   merujuk bagian terdampak** (cari rujukan nomor bagiannya di dokumen). Perubahan pada file
   yang dipakai banyak area (skema data, konstanta permission, route utama,
   formatter/util bersama, versi dependensi) juga menandai semua bagian yang memakainya
   (cari import/pemakaiannya di kode, bukan menebak).

Mode **incremental**:
- Jalankan ulang semua `extractors/` (murah dan deterministik), lalu ganti blok yang dihasilkan
  ekstraktor.
- Susun ulang hanya bagian terdampak lewat subagent (Tahap 2), dengan masukan tambahan: diff
  commit untuk file sumbernya dan isi bagian versi sebelumnya. Bagian itu ditulis ulang utuh
  dari kode; diff hanya penunjuk apa yang berubah.
- Bagian bug di dokumen dipertahankan apa adanya. Bug di `manifest.bugs` yang `source`-nya
  menunjuk file yang berubah dicatat di laporan sebagai "perlu audit ulang"; tidak diverifikasi.
- Bagian 0-1 dan urutan pembangunan disesuaikan bila ada fitur/modul baru.
- File baru dimasukkan ke bagian pemiliknya (aturan "tepat satu bagian"); file yang dihapus
  dibuang dari dokumen beserta isinya.
- **Selalu jalankan skrip gabung (Tahap 5) ke seluruh dokumen** (rujukan, cek dobel, cek akhir),
  bukan hanya ke bagian terdampak: nomor bagian bisa bergeser dan rujukan lama bisa basi.
- Perbarui `commit` dan `updatedAtCommit` di manifest.

Mode **full**: jalankan Tahap 1, 2, 4, 5, 7, lalu tulis manifest baru. Hanya terjadi sekali per
repo.

## Tugas

Kamu bekerja di repo ini dan boleh membaca seluruh isinya. Susun **satu file** di lokasi `out`
yang memungkinkan AI agent lain, **tanpa akses ke repo ini**, membangun ulang aplikasi ini
(rebuild atau rewrite) dengan hasil **sama secara perilaku dan pengalaman pengguna**: alur,
penempatan elemen, aturan bisnis, logika, penyimpanan data, kontrak antarmuka, teks yang dilihat
user, data awal, deploy, dan kriteria test. **Tampilan visual (warna, ukuran, jarak, ikon,
gambar) boleh berbeda**: AI pembangun mendesainnya sendiri.

Dokumen ini adalah **prompt/spesifikasi, bukan salinan kode.** Ukuran wajar: jauh lebih kecil
dari kodenya (sasaran <= ~10% baris kode asli). Kalau mendekati ukuran kode, ada yang salah.

Kamu harus memahami project ini **seluruhnya**. Mutu dokumen diuji terpisah oleh evaluator buta
di `/rebuild-doc-audit`.

## Prinsip

1. **Ringkasan kabur membuat pembaca menebak**: bentuk data, teks penting, pesan error, rumus,
   urutan, dan kondisi harus ditulis persis. Yang boleh hilang hanya detail visual.
2. **Dokumen internal (README, CLAUDE.md, docs/) sering usang.** Sumber kebenaran adalah kode.
3. **Penempatan dijelaskan dengan kata-kata, bukan disalin.** Susunan layar dari atas ke bawah,
   posisi elemen penting, pengelompokan, dan perbedaan mobile/desktop cukup untuk tata letak
   yang mirip.
4. **Logika ditulis sebagai pseudocode + contoh**, bukan disalin dari kode: langkah, cabang,
   rumus, lalu dikunci dengan contoh input -> output.
5. **Judul test bukan spesifikasi.** Kriteria test ditulis sebagai daftar kasus input -> hasil
   yang diharapkan.
6. **Placeholder dan rujukan kabur** ("semua kolom X", "lihat bagian bug") membuat pembaca menebak.

### Tiga lapis isi

| Lapis | Isi | Aturan |
|---|---|---|
| **A. Spesifikasi & UX** | Produk, arsitektur, alur pengguna, spesifikasi per layar, urutan pembangunan | Prosa padat, setiap aturan bisa diuji, alur multi-langkah dijabarkan langkah demi langkah |
| **B. Logika & kontrak** | Pseudocode logika/aturan bisnis, contoh request/response semua endpoint, rumus + contoh hitungan | Contoh konkret dengan **semua field ditulis**, bukan deskripsi |
| **C. Verbatim (kecil)** | Deklarasi data yang hilang kalau diparafrasekan | **Disalin identik oleh skrip**, dengan path sumber |

**Spesifikasi per layar (lapis A)**, untuk setiap layar/halaman:
- tujuan layar dan siapa yang membukanya (route, guard);
- susunan dari atas ke bawah; posisi elemen penting (mis. "tombol Pesan di kanan bawah kartu");
  elemen yang dikelompokkan dalam satu kartu/panel/tab; perbedaan mobile vs desktop;
- data yang ditampilkan dan dari endpoint mana;
- setiap aksi pengguna -> apa yang dipanggil -> efeknya (navigasi, pesan, perubahan data);
- keadaan kosong, memuat, error; dialog konfirmasi dan teksnya.

**Pseudocode (lapis B)** untuk logika server maupun klien yang menentukan hasil:
- aturan bisnis, perhitungan, alur multi-langkah, permission (cara izin efektif dihitung);
- validasi dan pesan error-nya (termasuk yang hanya ada di klien);
- format tanggal/jam/angka/mata uang, locale, zona waktu dan batas hari, pembulatan;
- sorting/filter default, tie-break, pagination, batas jumlah;
- nilai default, kondisi tampil/sembunyi/nonaktif, nilai turunan;
- debounce, polling, timeout, retry, cache dan masa berlakunya;
- pembuatan ID/nomor dokumen/slug/nama file; normalisasi input; aturan pencarian.
Setiap rumus dan logika penentu hasil dikunci dengan minimal satu contoh input -> output persis.

**Kontrak (lapis B)**: setiap endpoint dengan method, path, guard, request dan response contoh
dengan semua field, error + pesan persis. **Integrasi pihak luar**: method, path (host jadi
placeholder), header (tanpa nilai rahasia), body semua field, respons yang ditangani, timeout/retry,
webhook masuk + verifikasi tanda tangan + idempotensi + pemetaan status.

Yang masuk **lapis C** (hanya ini, lewati yang tidak ada di project):
- Definisi penyimpanan data (skema/migrasi) + aturan tersembunyi (index khusus, constraint,
  trigger, data yang di-insert migrasi). Perlu persis supaya kompatibel dengan database yang ada.
- Skema validasi input endpoint (Joi/Zod/pydantic/form request): nama field yang salah tebak
  merusak fitur diam-diam.
- Enum, konstanta domain, matriks permission/role.
- Teks yang dilihat user dari file locale/string.
- Template keluaran (email, notifikasi, dokumen yang di-generate).
- Tabel route (server dan klien) + guard.
- Seed kanonik (data yang dibuat sistem, bukan data demo/akun uji).
- Nama environment variable (tanpa nilai); versi runtime dan versi **dependensi langsung**
  (nama + versi, bukan lockfile); konfigurasi deploy yang ada di repo (Docker, web server, CI,
  crontab). Yang di luar repo jangan ditebak: tulis "di luar repo, tidak tercatat".

**Jangan dimasukkan sama sekali**: kode style/CSS, design token, markup/template komponen,
isi file kode utuh, logo, ikon, gambar, font, aset biner (juga tidak sebagai base64), lockfile,
dan file test utuh. Aset cukup disebut perannya kalau perlu (mis. "logo di kiri header").
Library UI cukup disebut nama + versinya.

**Lapis C wajib lewat ekstraksi mekanis** (skrip yang menyalin file atau mem-parse
AST/template). Agent **tidak pernah mengetik ulang** isi verbatim. Agent hanya menaruh penanda
di tempat blok itu harus muncul: `<!-- rebuild-doc:extractor <nama> -->` ...
`<!-- /rebuild-doc:extractor -->` (isi di antaranya diisi skrip gabung). Skrip tidak boleh
memotong atau melipat isi. Simpan skripnya di `.rebuild-doc/extractors/` supaya dipakai ulang
setiap eksekusi: deterministik, tanpa dependensi di luar yang sudah dipakai repo, dengan cara
menjalankan tertulis di baris pertama skrip.

## Batasan keamanan (wajib)

- Jangan menyalin nilai rahasia: isi file environment, password, token, API key, private key,
  sertifikat, keystore/signing, team ID, IP atau hostname server, email/telepon asli, data
  pelanggan. Ganti dengan placeholder `<API_HOST>`, `<BUNDLE_ID>`, dsb.
- Jangan membuka file yang berisi rahasia. Ambil nama variabel dari contoh konfigurasi atau dari
  cara kode membaca environment.
- Contoh data memakai data fiktif.
- Kalau salinan verbatim memuat nilai rahasia yang di-hardcode di kode, ganti nilainya dengan
  placeholder dan catat sebagai temuan keamanan.
- Jangan mengubah file sumber, jangan commit, jangan menjalankan aplikasi, test, atau query
  database kecuali user mengizinkan.

## Aturan penulisan

- **Blok verbatim identik byte per byte**, termasuk komentar dan karakter apa pun di dalamnya.
  Aturan gaya (mis. larangan em-dash) hanya berlaku untuk prosa.
- **Tanpa placeholder.** Jangan menulis `"...": "semua kolom X"` atau "dst". Tulis semua field,
  atau rujuk nomor bagian yang memuat daftarnya.
- **Rujukan memakai nomor bagian** (mis. "Bagian 7.3", "Bagian 12, bug API-14"), tidak pernah
  "lihat di atas", "lihat bagian bug", atau path file repo.
- Setiap temuan bug diberi ID berprefiks area (DB-1, API-14, WEB-7, MOB-3, ...) supaya tetap
  bisa dirujuk setelah dipindah ke bagian bug.
- Bahasa prosa: bahasa tim (default Bahasa Indonesia), tanpa em-dash.
- **Jangan menulis sha commit, tanggal eksekusi, atau skor evaluasi di dalam dokumen.** Semua itu
  hanya di manifest dan laporan. Dokumen hanya boleh berubah kalau isi aplikasinya berubah; commit
  yang tidak menyentuh sumber sebuah bagian tidak boleh mengubah satu baris pun di bagian itu.

## Tahapan kerja

### Tahap 1. Inventaris & rencana (kerjakan sendiri)

1. Petakan struktur repo, stack, dan ukuran per area: baris kode, jumlah layar/komponen, jumlah
   endpoint, jumlah migrasi, jumlah file test, file locale.
2. Baca dokumen internal sebagai **klaim yang harus diverifikasi ke kode**.
3. Tentukan **sikap kompatibilitas data**: apakah hasil rebuild harus bisa langsung memakai
   database produksi yang ada (riwayat migrasi, nama constraint, format data harus sama), atau
   boleh mulai dari skema baru. Pakai nilai di manifest kalau ada. Kalau belum ada, jangan
   bertanya: pakai default `kompatibel-db-produksi` dan catat sebagai [PERLU KEPUTUSAN].
   Tulis sikapnya di Bagian 0 dan di manifest.
4. **Tulis ekstraktor dulu.** Untuk setiap jenis isi lapis C di repo ini, tulis skripnya di
   `.rebuild-doc/extractors/` dan jalankan sekali untuk memastikan hasilnya benar. Area yang
   isinya murni deklarasi (migrasi/skema, file locale, tabel route, versi dependensi, env var)
   **tidak diberi subagent**: bagiannya `generator: extractor:<nama>`,
   prosa pengantarnya (beberapa kalimat) ditulis pengatur.
5. Rencanakan pembagian area untuk Tahap 2. **Area kecil**: satu subagent membaca maksimal
   ~60 file / ~8.000 baris kode dan menulis maksimal ~800 baris (tanpa blok verbatim).
   Area besar dipecah: kontrak API per kelompok route, layar per kelompok fitur, mobile per
   platform atau per modul. Konteks agent yang menumpuk adalah biaya terbesar: lebih banyak
   agent kecil lebih murah daripada sedikit agent besar.
6. Tulis **brief bersama** untuk subagent ke `.rebuild-doc/brief.md`: salin bagian Prinsip,
   Batasan keamanan, dan Aturan penulisan dari skill ini, ditambah instruksi subagent di Tahap 2
   dan daftar nama ekstraktor yang tersedia (nama + blok apa yang dihasilkannya).
7. Susun daftar bagian manifest (`id`, `title`, `sources`, `generator`, `evalLayer`) dari rencana
   area ini. Setiap subagent bertanggung jawab atas satu atau beberapa bagian. Periksa dengan
   mencocokkan semua file repo ke semua glob **lewat skrip, bukan membaca**: setiap file sumber
   harus punya tepat satu bagian pemilik (lihat "Satu hal, satu tempat").

### Tahap 2. Penyusunan paralel (pakai subagent kalau tersedia)

Subagent memakai model sesi (jangan diturunkan ke model yang lebih kecil): hematnya datang dari
cara kerja di bawah, bukan dari model. Jalankan paralel, maksimal ~5 sekaligus.

Setiap subagent membaca brief bersama, membaca kode areanya **secara penuh**, dan menulis ke
`.rebuild-doc/parts/<id bagian>.md` (tidak membaca file subagent lain; tidak membaca dokumen
versi lama, kecuali di mode incremental di mana ia menerima bagian miliknya sendiri dari versi
sebelumnya). **Tulis ke file sedikit demi sedikit** setelah tiap kelompok file selesai dibaca,
jangan menumpuk seluruh hasil di percakapan lalu menulis sekali di akhir. Jawaban akhir subagent
ke pengatur cukup satu baris (path file + jumlah baris), bukan isinya.
Contoh pembagian untuk aplikasi server + web + mobile; sesuaikan dengan bentuk project (CLI,
library, desktop, dsb.):

| Area | Lapis A | Lapis B | Lapis C |
|---|---|---|---|
| Model data | tujuan entitas, relasi, field yang tidak dibaca lagi | - | definisi penyimpanan + aturan khusus migrasi |
| Server: arsitektur | auth, proses terjadwal, realtime, upload, integrasi, penanganan error nyata | pseudocode alur penting | tabel route + guard, konstanta, template keluaran, env var |
| Kontrak antarmuka (dipecah) | - | contoh request/response **semua** endpoint, semua field, error + pesan persis | skema validasi input per endpoint |
| Aturan bisnis & rumus | setiap aturan + alasan + "jangan" | pseudocode + contoh hitungan + test vector | matriks permission |
| Web/mobile: fondasi | struktur, state, client API, navigasi, kerangka layout (header/sidebar/footer) | - | route klien, teks locale |
| Web/mobile: layar (dipecah) | spesifikasi per layar (susunan, posisi, aksi -> efek, state) | pseudocode logika penentu hasil di layar | - |
| Data awal & deploy | apa yang dibuat saat entitas baru lahir; pipeline, setup | - | seed kanonik, env var, konfigurasi deploy di repo |
| Test | cara menyiapkan lingkungan test | daftar kasus input -> hasil yang diharapkan | - |

Instruksi untuk setiap subagent (masukkan ke brief bersama):
- Ambil dari **kode**, kutip path sumber per bagian.
- Kalau dokumen internal bertentangan dengan kode, ikuti kode dan catat klaim yang usang di
  baris terakhir file (`<!-- usang: ... -->`), bukan di jawaban.
- **Jangan mengetik ulang isi verbatim**: taruh penanda ekstraktor (lihat lapis C). Butuh blok
  yang belum ada ekstraktornya: tulis penanda dengan nama baru + satu baris
  `<!-- perlu-ekstraktor: <glob/aturan> -->`; pengatur yang membuat skripnya.
- **Jangan mencari atau menulis bug.** Perilaku aneh tetap dideskripsikan apa adanya sebagai
  perilaku aplikasi. Pencarian bug ada di `/rebuild-doc-audit`.
- Rujukan ke bagian lain memakai nama area (mis. "lihat area Aturan bisnis, rumus skor");
  skrip gabung mengubahnya jadi nomor bagian.

### Tahap 3. (dipindah)

Pencarian bug, verifikasi temuan, dan label [PERILAKU ASLI] dikerjakan `/rebuild-doc-audit`.
Bagian bug di dokumen hanya ditulis oleh skill itu.

### Tahap 4. Bagian yang ditulis pengatur

Tulis sendiri: Bagian 0 (cara pakai, peran AI pembangun, sikap kompatibilitas data, urutan
prioritas jika bertentangan: aturan bisnis > kontrak & verbatim > prosa umum; tampilan visual
bebas didesain, penempatan dan alur mengikuti spesifikasi layar), Bagian 1
(gambaran produk, stack, terminologi kode vs UI), kebutuhan non-fungsional, dan urutan
pembangunan per milestone dengan kriteria selesai yang merujuk ke test vector dan kriteria
penerimaan.

### Tahap 5. Penggabungan (lewat skrip, pengatur tidak membaca dokumen utuh)

Tulis skrip `.rebuild-doc/extractors/gabung.*` (sekali, dipakai ulang setiap eksekusi). Pengatur
hanya membaca keluaran skrip (ringkasan masalah), **tidak pernah membaca dokumen hasil secara
utuh**: dokumennya bisa ratusan ribu baris.

1. Urutan dokumen (skrip menyambung `parts/` dan bagian tulisan pengatur):
   - 0. Cara pakai, peran, kompatibilitas, prioritas
   - **Daftar isi + peta baca per milestone** (bagian mana yang dibuka untuk milestone apa).
     Wajib: dokumen lengkap biasanya terlalu besar untuk dibaca sekaligus.
   - 1. Gambaran produk, stack, terminologi
   - 2..n. Satu bagian per area (model data, server, kontrak, aturan & rumus, web, mobile, ...)
   - Kebutuhan non-fungsional, urutan pembangunan
   - Data awal, deploy, test (lingkungan + daftar kasus input -> hasil)
   - Bagian terakhir: daftar bug, **disalin apa adanya dari dokumen versi sebelumnya** (milik
     `/rebuild-doc-audit`). Belum ada: satu kalimat "Belum diaudit." tanpa isi lain.
2. Skrip mengisi setiap penanda ekstraktor dengan hasil skripnya, menurunkan level heading
   tiap bagian supaya penomoran konsisten (abaikan baris `#` di dalam blok kode), dan membuat
   daftar isi.
3. Skrip menulis ulang rujukan nama area -> nomor bagian, lalu melaporkan sisa rujukan kabur
   ("lihat bagian", "di atas", "di bawah", path file repo di luar blok verbatim) beserta baris
   dan bagiannya. Pengatur memperbaiki hanya baris yang dilaporkan, di file `parts/` sumbernya,
   lalu menjalankan skrip lagi.
4. Cek akhir oleh skrip: jumlah ``` genap; tidak ada em-dash **di luar** blok kode; pola
   kredensial (`password=`, `secret`, `api_key`, `eyJ`, `sk_`, `BEGIN PRIVATE`, IP address,
   domain email perusahaan) dilaporkan per baris lalu diperiksa pengatur satu per satu; tidak
   ada placeholder `semua kolom` / `dst`; tidak ada penanda ekstraktor yang kosong.
   Nilai rahasia yang ternyata ter-hardcode di kode dimasukkan ke daftar penyamaran di skrip
   gabung (diganti placeholder setiap eksekusi, karena ekstraktor akan menyalinnya lagi).
5. Cek dobel oleh skrip: path sumber yang dikutip sebagai blok verbatim lebih dari sekali,
   endpoint (method + path) atau heading yang muncul di dua bagian. Yang dobel: pertahankan di
   bagian pemiliknya, ganti yang lain dengan rujukan nomor bagian.

### Tahap 6. (dipindah)

Evaluasi buta dikerjakan `/rebuild-doc-audit`, dijalankan sesuai kebutuhan, bukan setiap eksekusi.

### Tahap 7. Laporan eksekusi

Tulis ke `.rebuild-doc/reports/<YYYY-MM-DD>-<sha pendek>.md` (hapus yang lebih lama dari 30
laporan terakhir), lalu sampaikan ringkasannya di akhir jawaban. Baris pertama laporan selalu
satu baris status yang mudah dibaca mesin:

```
STATUS: noop|incremental|full|skipped-locked|skipped-branch|failed  BRANCH: <branch>  COMMIT: <sha pendek>  SECTIONS: <jumlah diperbarui>/<total>  SECURITY: <jumlah rahasia ter-hardcode yang ditemukan>
```

Isi laporan, dengan jujur:
- **Rahasia yang ditemukan tersalin atau ter-hardcode di kode, paling atas dan terpisah.**
- Mode dan alasannya, commit lama -> baru, daftar bagian yang diperbarui dan yang gagal/basi.
- Path dokumen, jumlah baris dan ukuran, rasio baris kode asli : baris dokumen (mode full).
- Skor evaluasi buta terakhir dari manifest (kalau pernah diaudit), dan bug yang perlu audit ulang.
- Rasio baris dokumen : baris kode asli (sasaran <= ~10%); kalau lebih, sebut bagian terbesar.
- Sisa celah dan alasannya; temuan [PERLU KEPUTUSAN] (baru dulu).
- **Klaim dokumen internal yang usang** (daftar per file).
- File sumber yang belum terpetakan ke bagian mana pun.

Kalau `commit=commit` atau `commit=pr`: commit hanya dokumen `out` (`.rebuild-doc/` tidak
pernah ikut), dengan pesan `docs(rebuild): <mode> sampai <sha pendek>`. Jangan commit kalau status
`noop`, `skipped-locked`, atau `failed`. Jangan pernah push ke branch utama secara langsung
kalau aturan repo melarangnya; pakai `pr`.

## Catatan kejujuran tentang "100%"

Satu file spesifikasi tidak bisa menjamin hasil identik per baris kode. Targetnya sama secara
perilaku, alur, dan penempatan; tampilan visual sengaja dibebaskan. Lapis C dan evaluasi buta (di `/rebuild-doc-audit`) adalah cara mendekatinya. Yang tetap
tidak bisa dijamin disebut di laporan akhir, jangan diklaim 100%.

Kalau tujuan sebenarnya adalah cadangan (aplikasi harus bisa dipulihkan persis), yang dijaga
adalah repo dan backup database itu sendiri. Dokumen ini pelengkap, bukan pengganti.
