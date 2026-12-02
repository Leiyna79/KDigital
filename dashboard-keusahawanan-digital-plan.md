# Pelan Dashboard: Monitor Keusahawanan Digital Pelajar
## Sijil Perkhidmatan Logistik — Semester 2

---

## Gambaran Keseluruhan

**Matlamat:**
Membina dashboard bersepadu untuk pensyarah memantau kemajuan pelajar dalam subjek Keusahawanan Digital — merangkumi status pendaftaran SSM, kehadiran platform digital, kemahiran digital, jualan sebenar, dan penilaian markah berdasarkan rubrik PdP — serta menjejak KPI Unit Keusahawanan Kolej Komuniti (KPI JPT dan KPI Dalaman).

**Skop:**
- Dashboard pandangan pensyarah (admin view) — pantau semua pelajar
- Dashboard pandangan pelajar — lihat kemajuan dan hantar bukti
- Modul penilaian markah automatik + pengesahan pensyarah
- Modul KPI JPT + KPI Dalaman dalam satu paparan
- Disepadukan dengan LMS sedia ada (CIDOS atau setara)

**Bukan Skop:**
- Pembinaan semula LMS/CIDOS
- Sistem pembayaran atau e-wallet pelajar
- Pengurusan stok inventori perniagaan pelajar

---

## Sub-Tugas

---

### Sub-Tugas 1 — Rekabentuk Struktur Data & Skema Pelajar
**Status:** [ ] pending

**Tujuan:**
Tentukan semua data pelajar yang perlu dijejak supaya dashboard boleh diisi, dikira markah, dan dilaporkan dengan tepat.

**Hasil Dijangka:**
- Senarai lengkap medan data setiap pelajar
- Hubungan antara data pelajar, bukti, markah, dan KPI
- Skema ini menjadi asas kepada semua sub-tugas seterusnya

**Senarai Tugasan:**
1. Tentukan profil pelajar: nama, nombor matrik, kelas, nombor telefon
2. Tentukan medan SSM: status daftar (Ya/Tidak), nombor SSM, tarikh daftar, bukti (imej/PDF)
3. Tentukan medan platform digital: senarai platform (Shopee, TikTok, Facebook, Instagram, lain-lain), link kedai, tarikh buka, status (Aktif/Tidak Aktif)
4. Tentukan medan skills digital: 5 kemahiran utama dengan skala penilaian (Belum/Sedang/Mahir)
   - Fotografi & visual produk
   - Penulisan konten jualan (copywriting)
   - Pengurusan media sosial
   - Pemprosesan pesanan & penghantaran
   - Literasi kewangan asas (kira untung rugi)
5. Tentukan medan jualan sebenar: platform jualan, produk, bilangan transaksi, jumlah RM, bukti (skrin pesanan)
6. Tentukan medan rubrik markah: senarai komponen penilaian pensyarah (akan diisi oleh pensyarah mengikut rubrik sebenar), markah cadangan automatik, markah muktamad pensyarah, status (Belum Nilai / Dicadang / Disahkan)
7. Tentukan medan KPI: semua KPI JPT dan KPI dalaman yang berkaitan dengan data di atas

**Konteks Relevan:**
- Rubrik PdP sebenar perlu diberikan oleh pensyarah untuk langkah 6
- KPI JPT dan KPI dalaman kolej perlu dirujuk dari dokumen JPT / dokumen perancangan unit

---

### Sub-Tugas 2 — Rekabentuk Antaramuka Pelajar (Input & Semak Kemajuan)
**Status:** [ ] pending

**Tujuan:**
Pelajar boleh hantar semua bukti dan data melalui satu antaramuka mudah — tidak perlu latihan teknikal yang mendalam. Paparan harus ringkas dan mendorong tindakan.

**Hasil Dijangka:**
- Wireframe / reka bentuk skrin untuk pelajar
- Borang input yang jelas untuk setiap kategori data
- Pelajar boleh lihat kemajuan mereka sendiri (markah, status, lencana)

**Senarai Tugasan:**
1. Reka skrin utama pelajar dengan 4 panel utama:
   - Status SSM (Daftar / Belum Daftar + butang hantar bukti)
   - Platform Digital Saya (senarai platform dengan status + link)
   - Jualan Saya (ringkasan jumlah & carta mingguan)
   - Markah & Kemajuan (progress bar setiap komponen rubrik)
2. Reka borang hantar bukti SSM: upload imej/PDF, nombor SSM, tarikh
3. Reka borang hantar platform digital: pilih platform, masuk link, tangkap skrin kedai
4. Reka borang log jualan mingguan: platform, produk, bilangan jualan, jumlah RM, skrin resit/pesanan
5. Reka paparan skills digital pelajar: radar chart 5 kemahiran, status setiap kemahiran
6. Reka paparan pencapaian (gamifikasi ringan): lencana SSM Berdaftar, Penjual Pertama, RM 100 Club, Multi-Platform
7. Pastikan antaramuka boleh diakses melalui telefon (mobile-first)
8. Tentukan titik integrasi dengan LMS/CIDOS sedia ada (SSO log masuk, atau pautan terus)

**Konteks Relevan:**
- Pelajar akan lebih rajin jika paparan mudah dan ada elemen pencapaian/lencana
- Semua input mesti ada butang "Hantar Bukti" — tanpa bukti, markah tidak dikira

---

### Sub-Tugas 3 — Rekabentuk Antaramuka Pensyarah (Monitor & Nilai)
**Status:** [ ] pending

**Tujuan:**
Pensyarah boleh pantau semua pelajar sekaligus, kenal pasti pelajar yang perlu intervensi, semak bukti, dan luluskan markah — semua dalam satu paparan.

**Hasil Dijangka:**
- Wireframe / reka bentuk skrin untuk pensyarah
- Pensyarah boleh lihat status semua pelajar dalam satu grid
- Pensyarah boleh semak bukti dan luluskan atau edit markah cadangan

**Senarai Tugasan:**
1. Reka skrin ringkasan kelas (overview):
   - Jumlah pelajar daftar SSM vs belum (dengan peratusan)
   - Jumlah pelajar ada platform aktif (berapa platform)
   - Jumlah pelajar buat jualan sebenar
   - Jumlah hasil jualan keseluruhan kelas
   - Bilangan pelajar yang perlu perhatian segera (merah)
2. Reka grid pelajar — satu baris satu pelajar, tunjuk:
   - Nama + no matrik
   - Status SSM (✅/❌)
   - Bilangan platform aktif
   - Jumlah jualan (RM)
   - Status markah (Belum/Dicadang/Disahkan)
   - Warna baris: Hijau/Kuning/Merah
3. Reka panel detail pelajar (klik nama): semua data, semua bukti, markah cadangan vs markah muktamad
4. Reka modul semak & nilai:
   - Senarai bukti yang dihantar (gambar/PDF/link)
   - Markah cadangan sistem (berdasarkan checklist selesai)
   - Medan markah boleh edit oleh pensyarah
   - Butang "Sahkan Markah" atau "Hantar Balik untuk Perbaiki"
   - Ruang komen/maklum balas kepada pelajar
5. Reka penapis dan carian: tapis mengikut status SSM, platform, jualan, markah
6. Reka paparan amaran automatik: notifikasi pelajar tiada aktiviti >1 minggu, bukti belum disemak, markah belum disahkan

**Konteks Relevan:**
- Pensyarah mempunyai rubrik PdP sendiri — medan markah perlu fleksibel mengikut komponen rubrik sebenar
- Sistem cadangkan markah automatik berdasarkan: jumlah bukti dihantar + checklist lengkap + jumlah jualan tercapai

---

### Sub-Tugas 4 — Modul SSM & Platform Digital
**Status:** [ ] pending

**Tujuan:**
Jejak dan sahkan status pendaftaran SSM serta kehadiran platform digital pelajar sebagai dua KPI penting yang sering diperlukan untuk laporan JPT dan kolej.

**Hasil Dijangka:**
- Pelajar boleh hantar bukti pendaftaran SSM dengan mudah
- Pensyarah boleh sahkan dan rekod SSM pelajar
- Semua link platform digital pelajar boleh diklik dan disemak secara langsung
- Data ini auto-suap ke modul KPI

**Senarai Tugasan:**
1. Bina borang pendaftaran SSM pelajar:
   - Status: Daftar / Dalam Proses / Belum Daftar
   - Jenis pendaftaran: Pemilikan Tunggal / Perkongsian / Lain-lain
   - Nombor SSM (jika sudah daftar)
   - Tarikh pendaftaran
   - Muat naik sijil/bukti SSM (gambar atau PDF)
2. Bina paparan semakan SSM untuk pensyarah:
   - Semak bukti muat naik
   - Sahkan atau tolak (dengan sebab)
   - Rekod tarikh pengesahan
3. Bina borang platform digital pelajar:
   - Shopee: masukkan link kedai, tangkap skrin halaman kedai
   - TikTok Shop: link profil / link kedai
   - Facebook: link Facebook Page perniagaan
   - Instagram: link profil perniagaan
   - Marketplace lain: nama platform + link
4. Bina paparan semakan platform untuk pensyarah:
   - Pautan terus ke kedai pelajar (klik dan semak sendiri)
   - Status: Aktif / Tidak Aktif / Palsu (jika gagal semak)
   - Pensyarah sahkan setiap platform
5. Bina ringkasan: berapa platform aktif per pelajar (1/2/3/4+)
6. Data SSM dan platform digital menyuap terus ke Modul KPI (Sub-Tugas 6)

**Konteks Relevan:**
- SSM perlu disahkan oleh pensyarah secara manual — sistem tidak boleh auto-sahkan
- Link platform perlu disemak hidup oleh pensyarah — sistem hanya simpan dan papar

---

### Sub-Tugas 5 — Modul Jualan Sebenar & Skills Digital
**Status:** [ ] pending

**Tujuan:**
Rekod dan papar jualan sebenar pelajar dengan bukti, serta ukur kemahiran digital pelajar melalui tugasan praktikal yang telah disiapkan.

**Hasil Dijangka:**
- Semua jualan pelajar direkod dengan bukti sahih
- Carta trend jualan kelas tersedia untuk laporan
- Skills digital pelajar dinilai berdasarkan tugasan praktikal yang dihantar

**Senarai Tugasan:**
1. Bina log jualan mingguan pelajar:
   - Tarikh jualan
   - Platform (Shopee / TikTok / Facebook / Instagram / Lain)
   - Nama produk
   - Harga jual (RM)
   - Kos produk (RM)
   - Bilangan unit terjual
   - Untung bersih (auto-kira)
   - Bukti: tangkap skrin pesanan / resit
2. Bina paparan jualan pelajar (pandangan pelajar):
   - Jumlah jualan bulan ini vs sasaran
   - Carta bar mingguan
   - Rekod semua transaksi
   - Kalkulator untung bersih
3. Bina paparan jualan kelas (pandangan pensyarah):
   - Jumlah jualan keseluruhan kelas
   - Trend mingguan kelas
   - Senarai pelajar ada jualan vs tiada jualan
   - Platform mana yang paling banyak digunakan
4. Bina modul skills digital — penilaian berdasarkan tugasan praktikal:
   - Skill 1 Fotografi Produk: pelajar muat naik gambar produk terbaik
   - Skill 2 Copywriting: pelajar hantar contoh caption jualan
   - Skill 3 Konten Media Sosial: pelajar hantar link atau skrin post
   - Skill 4 Pengurusan Pesanan: pelajar hantar bukti proses & hantar pesanan
   - Skill 5 Literasi Kewangan: pelajar hantar laporan untung rugi ringkas
5. Setiap skill: pensyarah nilai (Belum / Memuaskan / Baik / Cemerlang)
6. Papar radar chart 5 kemahiran per pelajar
7. Data jualan dan skills menyuap ke Modul Markah (Sub-Tugas 6) dan Modul KPI (Sub-Tugas 7)

**Konteks Relevan:**
- Jualan mesti disertakan bukti — tanpa skrin resit/pesanan, jualan tidak dikira
- Skills dinilai oleh pensyarah, bukan auto — sistem hanya kumpul bukti dan papar untuk semakan

---

### Sub-Tugas 6 — Modul Markah & Rubrik PdP
**Status:** [ ] pending

**Tujuan:**
Sistem cadangkan markah secara automatik berdasarkan data dan checklist yang diselesaikan oleh pelajar, pensyarah semak dan luluskan markah muktamad mengikut rubrik PdP sebenar.

**Hasil Dijangka:**
- Markah cadangan dikira automatik berdasarkan aktiviti pelajar
- Pensyarah boleh edit dan sahkan markah dengan mudah
- Markah setiap komponen rubrik tersimpan dan boleh dieksport
- Laporan markah boleh dihasilkan untuk penyerahan rasmi

**Senarai Tugasan:**
1. Bina modul konfigurasi rubrik (pensyarah set satu kali):
   - Komponen penilaian (pensyarah masukkan mengikut rubrik sebenar)
   - Wajaran / peratusan setiap komponen
   - Kriteria setiap tahap (Lemah / Memuaskan / Baik / Cemerlang)
2. Bina logik markah cadangan automatik berdasarkan:
   - SSM berdaftar dan disahkan = markah penuh komponen SSM
   - Bilangan platform aktif dan disahkan = markah mengikut skala
   - Jumlah jualan capai sasaran = markah penuh komponen jualan
   - Skills digital semua disahkan = markah komponen skills
   - Semua bukti dihantar lengkap = markah komponen dokumentasi
3. Bina paparan markah pelajar (pandangan pelajar):
   - Markah setiap komponen (bar progress)
   - Status: Belum Nilai / Dicadang / Disahkan
   - Maklum balas pensyarah
4. Bina paparan nilai pelajar (pandangan pensyarah):
   - Markah cadangan sistem sebelah kiri
   - Medan markah boleh edit sebelah kanan
   - Butang Sahkan Markah
   - Ruang tulis komen/maklum balas
5. Bina ringkasan markah kelas: taburan gred (A/B/C/D), purata kelas, pelajar terbaik
6. Bina fungsi eksport laporan markah: format PDF dan Excel untuk penyerahan rasmi

**Konteks Relevan:**
- Komponen rubrik sebenar perlu diberikan oleh pensyarah sebelum modul ini dibina sepenuhnya
- Markah cadangan automatik adalah panduan sahaja — pensyarah sentiasa ada kuasa terakhir

---

### Sub-Tugas 7 — Modul KPI Unit Keusahawanan
**Status:** [ ] pending

**Tujuan:**
Jejak dan papar semua KPI JPT dan KPI dalaman kolej secara automatik berdasarkan data yang sudah dikumpul dalam sub-tugas sebelum ini — pensyarah boleh hasilkan laporan untuk diserahkan ke pengurusan kolej.

**Hasil Dijangka:**
- Semua KPI dikira automatik tanpa input manual tambahan
- Paparan KPI jelas dengan status (Tercapai / Dalam Proses / Gagal)
- Laporan KPI boleh dieksport untuk penyerahan ke JPT dan pengurusan kolej

**Senarai Tugasan:**
1. Tentukan dan konfigurasi KPI JPT (berdasarkan dokumen JPT):
   - Bilangan pelajar mendaftar SSM
   - Bilangan perniagaan aktif (ada jualan)
   - Jumlah hasil jualan pelajar keseluruhan
   - Bilangan pelajar aktif di platform digital
2. Tentukan dan konfigurasi KPI Dalaman Kolej:
   - Peratusan pelajar ada kedai aktif di sekurang-kurangnya 1 platform
   - Peratusan pelajar ada jualan sebenar (buktikan)
   - Peratusan pelajar mahir sekurang-kurangnya 3 skills digital
   - Purata markah kelas dalam komponen jualan
3. Bina paparan KPI (pandangan pensyarah):
   - Setiap KPI: sasaran vs pencapaian semasa + peratusan
   - Warna status: Hijau (tercapai) / Kuning (dalam proses) / Merah (jauh dari sasaran)
   - Carta progress bar bagi setiap KPI
4. Bina paparan KPI ringkasan satu muka surat untuk pengurusan kolej
5. Bina fungsi eksport laporan KPI: PDF rasmi dengan tarikh laporan, nama kelas, nama pensyarah
6. Bina fungsi tetapkan sasaran KPI: pensyarah atau pihak pengurusan boleh set sasaran KPI setiap semester

**Konteks Relevan:**
- KPI JPT yang tepat perlu dirujuk dari dokumen pelan strategik JPT / CIDOS
- KPI dalaman perlu dipersetujui dengan ketua unit keusahawanan kolej sebelum dikonfigurasi

---

### Sub-Tugas 8 — Integrasi LMS/CIDOS & Deployment
**Status:** [ ] pending

**Tujuan:**
Pastikan dashboard berfungsi dengan lancar bersama LMS sedia ada (CIDOS atau setara) dan boleh diakses oleh pelajar serta pensyarah melalui peranti yang mereka guna.

**Hasil Dijangka:**
- Pelajar boleh akses dashboard melalui akaun LMS sedia ada
- Data pelajar tidak perlu didaftar semula (import dari LMS)
- Dashboard berfungsi pada telefon dan komputer
- Data tersimpan dengan selamat

**Senarai Tugasan:**
1. Tentukan kaedah integrasi dengan CIDOS:
   - Pilihan A: Pautan terus (SSO) — log masuk sekali, akses kedua-dua sistem
   - Pilihan B: Import data pelajar dari CIDOS (Excel/CSV) ke dalam dashboard
   - Pilihan C: Dashboard berdiri sendiri, pelajar daftar semula
2. Tentukan keperluan teknikal:
   - Teknologi pembinaan (bergantung kepada keupayaan pasukan IT kolej)
   - Hosting: pelayan kolej / hosting awam / Google-based
   - Sandaran data
3. Bina antaramuka responsif (mobile-first):
   - Pelajar guna telefon untuk hantar bukti
   - Pensyarah guna komputer / tablet untuk pantau dan nilai
4. Lakukan ujian dengan data pelajar sebenar (pilot dengan satu kelas dahulu)
5. Sediakan panduan pengguna ringkas: pelajar (1 muka surat) + pensyarah (2 muka surat)

**Konteks Relevan:**
- Kaedah integrasi bergantung kepada akses API atau eksport data yang disediakan oleh CIDOS
- Jika integrasi penuh tidak memungkinkan, Pilihan B (import Excel) adalah paling praktikal dan mudah dilaksanakan

---

## Ringkasan Aliran Data

```
Pelajar Hantar Data & Bukti
        ↓
[ SSM ] [ Platform ] [ Jualan ] [ Skills ]
        ↓
  Auto-kira Markah Cadangan
        ↓
  Pensyarah Semak & Sahkan
        ↓
  Markah Muktamad Tersimpan
        ↓
  KPI JPT + KPI Dalaman Dikemas Kini Automatik
        ↓
  Laporan Eksport → Pengurusan Kolej
```

---

## Komponen Markah (Perlu Diisi Pensyarah)

> NOTA: Komponen rubrik di bawah adalah PLACEHOLDER. Pensyarah perlu berikan rubrik sebenar sebelum Sub-Tugas 6 dilaksanakan.

| Komponen | Wajaran | Kriteria Penilaian |
|---|---|---|
| [Komponen 1] | [X]% | [Pensyarah isi] |
| [Komponen 2] | [X]% | [Pensyarah isi] |
| [Komponen 3] | [X]% | [Pensyarah isi] |
| **JUMLAH** | **100%** | — |

---

## KPI (Perlu Disahkan)

| KPI | Jenis | Sasaran | Sumber Data |
|---|---|---|---|
| Bilangan pelajar daftar SSM | JPT | [Pensyarah/JPT isi] | Modul SSM |
| Bilangan perniagaan aktif | JPT | [Pensyarah/JPT isi] | Modul Jualan |
| Jumlah hasil jualan kelas | JPT | [Pensyarah/JPT isi] | Modul Jualan |
| % pelajar ada platform aktif | Dalaman | [Pensyarah isi] | Modul Platform |
| % pelajar ada jualan sebenar | Dalaman | [Pensyarah isi] | Modul Jualan |
| % pelajar mahir 3+ skills | Dalaman | [Pensyarah isi] | Modul Skills |
