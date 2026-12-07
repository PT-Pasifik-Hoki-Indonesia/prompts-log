---
name: rebuild-doc-audit
description: Audit docs/APP_BLUEPRINT_PROMPT.md hasil /rebuild-doc - cari bug dan temuan keamanan di kode, verifikasi ke kode, lalu evaluasi buta mutu dokumen dan tambal celahnya. Mahal token; jalankan sesuai kebutuhan (mis. sebelum dokumen dipakai untuk rebuild), bukan terjadwal. Hanya di branch default. Pakai saat user minta audit/evaluasi/verifikasi dokumen rebuild atau /rebuild-doc-audit.
---

# /rebuild-doc-audit

Pasangan `/rebuild-doc`. Skill itu hanya menyusun dokumen; skill ini mengerjakan bagian yang
mahal: pencarian bug, verifikasi temuan, dan evaluasi buta. Semua aturan `/rebuild-doc` berlaku
di sini (branch default saja, jalan tanpa bertanya, kunci `.rebuild-doc/lock`, Batasan keamanan,
Aturan penulisan, "Satu hal, satu tempat"). Baca SKILL.md `/rebuild-doc` dulu untuk aturan itu.

Versi skill: **2**.

Syarat: `.rebuild-doc/manifest.json` dan dokumen di `out` sudah ada, dan `commit` di manifest sama
dengan HEAD. Kalau belum, berhenti dengan status `skipped-belum-disusun`: jalankan `/rebuild-doc`
dulu.

## Argumen (opsional)

- `putaran=<n>`: maksimal putaran evaluasi buta. Default 2.
- `bagian=bug|evaluasi|semua`: default `semua`.
- `lapisan=<id,...>`: batasi ke lapisan penilaian tertentu (mis. `api,web`). Default semua.

## Tahap A. Cari bug (pakai subagent)

Pembagian area sama dengan `sections` di manifest. Setiap subagent membaca kode areanya dan bagian
dokumen miliknya, lalu menulis ke `.rebuild-doc/audit/bug-<id bagian>.md`: ID berprefiks area
(DB-1, API-14, WEB-7, MOB-3, ...), temuan, bukti `path:baris`, usulan perbaikan. **Temuan
keamanan** di subbagian sendiri. Jangan perbaiki kodenya. ID yang sudah ada di `manifest.bugs`
dipertahankan; temuan baru mendapat nomor lanjutan. Jawaban subagent ke pengatur cukup satu baris.

## Tahap B. Verifikasi temuan

Subagent bisa salah.
1. Verifikasi **semua temuan keamanan** ke kode. Bug biasa diverifikasi kalau sempat (subagent
   verifikator, diberi daftar temuan + akses repo); yang belum ditandai
   "(belum diverifikasi)". Temuan yang terbukti salah dihapus.
2. Semua bug diberi label **[PERILAKU ASLI]**: rebuild meniru persis, termasuk bug-nya. Bagian
   bug mencatat setiap bug beserta **usulan perbaikan** sebagai informasi, dengan kalimat tegas
   bahwa AI pembangun tidak menerapkannya. Temuan keamanan diperlakukan sama, tapi juga
   dilaporkan paling atas di laporan.
3. Tulis bagian terakhir dokumen (daftar bug) dan `manifest.bugs`. Bug di `manifest.bugs` yang
   sudah tidak ada di kode dihapus dari keduanya.

## Tahap C. Evaluasi buta

1. Pecah dokumen per lapisan penilaian (`evalLayer` di manifest): DB & data awal, server &
   aturan, kontrak antarmuka, UI web, mobile, deploy & test. Setiap file evaluator berisi
   Bagian 0-1, daftar isi, bagian areanya, **dan bagian lain yang dirujuk areanya**. Pecah
   lewat skrip, taruh di folder terisolasi di direktori temp.
2. Jalankan satu **agent baru** per lapisan dengan instruksi keras: hanya boleh membaca
   file-nya, tidak boleh membuka repo atau web. File besar: baca fondasi penuh, lalu baca penuh
   sampel yang ditentukan (mis. 12 layar tersebar, 25+ endpoint lintas domain) dan sebut
   sampelnya. Minta:
   - Skor kesamaan per lapisan (persen) dengan rubrik yang sama setiap putaran; untuk UI
     nilai "alur & perilaku" dan "penempatan" (bukan visual: warna/ukuran/ikon bebas).
   - Daftar tebakan (ID, apa yang kurang, tebakannya, dampak tinggi/sedang/rendah).
   - Kerjakan ulang minimal 3 contoh hitungan dan laporkan cocok/tidak.
   - Kontradiksi (kutip teks) dan masalah kegunaan dokumen.
3. **Verifikasi setiap temuan evaluator ke kode.** Evaluator bisa salah baca, dan kekurangan
   yang ternyata ada di bagian yang tidak ia terima bukan cacat dokumen.
4. Tambal di `.rebuild-doc/parts/` atau ekstraktornya (bukan langsung di dokumen), lalu
   jalankan skrip gabung lagi: tebakan berdampak tinggi ditutup dengan lapis B atau C,
   kontradiksi diselesaikan sesuai kode. Tambalan tetap mengikuti batas isi `/rebuild-doc`: celah
   visual (warna, ukuran, ikon, gambar, logo) **tidak** ditambal, karena tampilan visual memang
   dibebaskan; evaluator juga tidak menilai kemiripan visual, hanya alur dan penempatan.
5. Ulangi dengan **agent buta baru** hanya untuk lapisan yang belum lulus, sampai: lapisan
   >= 90% dan tidak ada tebakan berdampak tinggi, **atau** naik < 5 poin dari putaran
   sebelumnya, **atau** mencapai `putaran`.
6. Tambahkan skor ke `manifest.scores` (mode `audit`).

## Laporan

Tulis ke `.rebuild-doc/reports/<YYYY-MM-DD>-<sha pendek>-audit.md`. Baris pertama:

```
STATUS: audit|skipped-belum-disusun|skipped-locked|skipped-branch|failed  BRANCH: <branch>  COMMIT: <sha pendek>  BUGS: <jumlah>  SECURITY: <jumlah temuan keamanan terverifikasi>  SCORES: <lapisan=skor,...>
```

Isi: temuan keamanan terverifikasi paling atas (baru/lama), skor per lapisan dibanding audit
sebelumnya, tebakan yang tersisa, bagian yang ditambal. Sesudah audit, `commit` di manifest
tidak berubah; dokumen yang berubah di-commit oleh yang menjalankan, sama seperti `/rebuild-doc`.
