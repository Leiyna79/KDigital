# Pelan Tambah Baik: Dashboard Keusahawanan Digital
## Edit Data + KPI Auto-Kemas Kini + Integrasi Google Sheets

---

## Gambaran Keseluruhan

**Matlamat:**
Tambah baik dashboard `dashboard-keusahawanan.html` supaya pensyarah boleh:
1. **Baca data pelajar secara langsung** dari Google Sheets (data diisi pelajar melalui Google Form)
2. **Edit markah dan status pelajar** dalam dashboard melalui modal borang
3. **KPI dikemas kini automatik** berdasarkan data terkini dari Google Sheets

**Pendekatan Teknikal:**
- Google Form → Google Sheets (pelajar hantar data)
- Google Sheets diterbitkan sebagai **CSV awam** → dashboard baca menggunakan `fetch()`
- Markah pensyarah disimpan dalam **localStorage** browser (tiada server diperlukan)
- KPI dikira secara dinamik dari data gabungan (Sheets + localStorage markah)
- Auto-refresh data setiap 5 minit

**Had Yang Diketahui:**
- Data markah pensyarah disimpan dalam localStorage — tidak sync antara komputer berbeza
- Dashboard hanya boleh baca Sheets (tidak tulis balik ke Sheets) — tanpa Google Apps Script
- Pelajar menghantar data melalui Google Form berasingan, bukan melalui dashboard ini

**Skop:**
- Rombak data statik dalam HTML kepada data dinamik dari Google Sheets
- Tambah fungsi edit markah dengan modal borang yang berfungsi penuh
- Kira KPI secara automatik dari data sebenar
- Tambah auto-refresh dan petunjuk "Data Terkini: [masa]"

**Bukan Skop:**
- Paparan pelajar (pelajar guna Google Form)
- Simpan data ke Google Sheets dari dashboard (memerlukan GAS)
- Sistem log masuk / pengesahan pengguna

---

## Struktur Google Sheets Yang Diperlukan

Sebelum implementasi, Google Sheets perlu disediakan dengan 2 tab:

### Tab 1: `Pelajar` (data dari Google Form pelajar)
| Lajur | Medan |
|---|---|
| A | Nama Pelajar |
| B | No. Matrik |
| C | No. Telefon |
| D | Status SSM (Daftar/Dalam Proses/Belum Daftar) |
| E | No. SSM |
| F | Tarikh Daftar SSM |
| G | Platform Shopee (link) |
| H | Platform TikTok (link) |
| I | Platform Facebook (link) |
| J | Platform Instagram (link) |
| K | Jualan Shopee (RM) |
| L | Jualan TikTok (RM) |
| M | Jualan Facebook (RM) |
| N | Jualan Instagram (RM) |
| O | Skill Fotografi (Belum/Memuaskan/Baik/Cemerlang) |
| P | Skill Copywriting |
| Q | Skill Konten |
| R | Skill Pesanan |
| S | Skill Kewangan |

### Tab 2: `Markah` (diisi pensyarah melalui dashboard)
> Nota: Tab ini hanya sebagai rujukan — markah sebenar disimpan dalam localStorage dashboard

---

## Sub-Tugas

---

### Sub-Tugas 1 — Sediakan Struktur Google Sheets & URL CSV
**Status:** [ ] pending

**Tujuan:**
Sediakan Google Sheets dengan struktur yang betul dan dapatkan URL CSV untuk dashboard baca.

**Hasil Dijangka:**
- Google Sheets dengan tab `Pelajar` yang ada data demo (sekurang-kurang 7 pelajar)
- URL CSV awam yang boleh dibaca oleh dashboard
- Pemahaman tentang format data yang akan datang dari Google Form

**Senarai Tugasan:**
1. Buat Google Sheets baru dengan nama "Data Keusahawanan Digital KD201"
2. Buat tab `Pelajar` dengan lajur mengikut struktur di atas
3. Isi data demo untuk 7 pelajar (sama seperti data dalam HTML sedia ada)
4. Terbitkan Sheets sebagai CSV: File > Share > Publish to web > CSV
5. Salin URL CSV yang dihasilkan (format: `https://docs.google.com/spreadsheets/d/[ID]/export?format=csv&gid=0`)
6. Test URL CSV dalam browser — pastikan data boleh dibaca
7. Masukkan URL CSV ke dalam `CONFIG` dalam kod JavaScript dashboard

**Konteks Relevan:**
- URL CSV perlu dimasukkan dalam pembolehubah `CONFIG.SHEETS_CSV_URL` dalam Sub-Tugas 2
- Sheet mesti ditetapkan sebagai "Anyone with the link can view" (bukan private)

---

### Sub-Tugas 2 — Rombak JavaScript: Baca Data dari Google Sheets
**Status:** [ ] pending

**Tujuan:**
Gantikan semua data statik dalam HTML dengan data dinamik yang diambil dari Google Sheets CSV.

**Hasil Dijangka:**
- Dashboard baca data pelajar dari Google Sheets bila dimuatkan
- Jadual "Semua Pelajar" diisi dari data Sheets
- Status SSM, Platform, Jualan dikira dari data Sheets
- Petunjuk "Data Terkini: [masa]" muncul di topbar
- Auto-refresh setiap 5 minit

**Senarai Tugasan:**
1. Tambah blok `CONFIG` di bahagian atas JavaScript dengan URL Sheets, nama kelas, dan sasaran
2. Bina fungsi `fetchSheetData()` — fetch CSV dari URL, parse kepada array objek pelajar
3. Bina fungsi `parseCSV(text)` — tukar teks CSV kepada array JavaScript
4. Bina fungsi `renderAllPages()` — panggil semua fungsi render selepas data diambil
5. Bina fungsi `renderJadualPelajar(data)` — isi jadual halaman "Semua Pelajar" dari data
6. Bina fungsi `renderStatCards(data)` — kemas kini semua kad statistik di halaman Ringkasan
7. Bina fungsi `renderSSM(data)` — isi halaman Status SSM
8. Bina fungsi `renderPlatform(data)` — isi halaman Platform Digital
9. Bina fungsi `renderJualan(data)` — isi halaman Jualan Sebenar
10. Bina fungsi `renderSkills(data)` — isi halaman Skills Digital
11. Tambah petunjuk masa data terkini dalam topbar
12. Tambah `setInterval` untuk auto-refresh setiap 5 minit (300000ms)
13. Tambah paparan loading spinner semasa data diambil
14. Tambah paparan mesej ralat jika data gagal diambil (dengan butang cuba semula)

**Konteks Relevan:**
- Fail: `KEUSAHAWANAN DIGITAL/dashboard-keusahawanan.html`
- Data pelajar perlu disimpan dalam pembolehubah global `window.appData` supaya boleh diakses oleh sub-tugas lain
- Format CSV dari Sheets: baris pertama adalah header, baris seterusnya adalah data

---

### Sub-Tugas 3 — Fungsi Edit Markah dalam Modal (Pensyarah)
**Status:** [ ] pending

**Tujuan:**
Pensyarah boleh klik butang "Nilai" atau "Butiran" untuk mana-mana pelajar, edit markah dalam modal borang, dan data disimpan dalam localStorage.

**Hasil Dijangka:**
- Butang "Butiran" / "Nilai" buka modal dengan data pelajar yang BETUL (bukan statik Ain Nabila sahaja)
- Pensyarah boleh edit markah komponen (SSM, Platform, Jualan, Skills) dalam modal
- Jumlah markah dikira automatik bila mana-mana markah diubah
- Butang "Sahkan Markah" simpan markah ke localStorage dengan kunci `markah_[noMatrik]`
- Markah yang disimpan dipaparkan semula bila modal dibuka sekali lagi
- Badge status pelajar dalam jadual dikemas kini selepas markah disahkan
- Butang "Hantar Balik untuk Perbaiki" tukar status pelajar kepada "Perlu Semak Semula"
- Pensyarah boleh tulis maklum balas teks dalam medan komen

**Senarai Tugasan:**
1. Tambah atribut `data-matrik` pada setiap butang "Butiran" / "Nilai" dalam jadual pelajar
2. Ubah fungsi `openModal(noMatrik)` supaya terima parameter no. matrik
3. Bina fungsi `loadMarkahFromStorage(noMatrik)` — baca markah tersimpan dari localStorage
4. Bina fungsi `isiModalData(pelajar, markah)` — isi semua medan dalam modal dengan data pelajar + markah
5. Tambah event listener `input` pada semua medan markah — kira dan papar jumlah automatik
6. Bina fungsi `simpanMarkah(noMatrik)` — simpan markah muktamad + maklum balas ke localStorage
7. Bina fungsi `sahkanMarkah(noMatrik)` — tukar status kepada "Disahkan", panggil `simpanMarkah`
8. Bina fungsi `hantarBaik(noMatrik)` — tukar status kepada "Perlu Semak Semula", panggil `simpanMarkah`
9. Update badge dan warna baris dalam jadual pelajar selepas modal ditutup
10. Tambah pengesahan input — markah tidak boleh melebihi nilai maksimum setiap komponen

**Konteks Relevan:**
- Simpan markah dalam format: `localStorage.setItem('markah_2024L001', JSON.stringify({ssm:20, platform:18, jualan:35, skills:15, komen:'...', status:'Disahkan', tarikh:'...'}))` 
- Modal sedia ada ada dua: `modal-butiran` dan `modal-markah` — satukan kepada satu modal penuh

---

### Sub-Tugas 4 — KPI Auto-Kira dari Data Sebenar
**Status:** [ ] pending

**Tujuan:**
Halaman KPI dikira automatik dari data Google Sheets yang diambil — sebarang perubahan data pelajar akan dikemas kini dalam KPI tanpa sebarang input manual.

**Hasil Dijangka:**
- Semua angka KPI (SSM, Perniagaan Aktif, Jumlah Jualan, Platform Aktif) dikira dari data sebenar
- KPI Dalaman (% pelajar ada kedai, % ada jualan, % mahir 3+ skills) dikira automatik
- Status warna KPI (Hijau/Kuning/Merah) ditetapkan berdasarkan % pencapaian vs sasaran
- Pensyarah boleh **tetapkan sasaran KPI** melalui borang konfigurasi dalam halaman KPI
- Sasaran KPI disimpan dalam localStorage

**Senarai Tugasan:**
1. Bina fungsi `kiraSemua KPI(data)` — terima array data pelajar, kembalikan objek KPI
2. Dalam fungsi KPI: kira bilangan SSM daftar, perniagaan aktif, jumlah jualan, platform aktif
3. Dalam fungsi KPI: kira peratusan untuk setiap KPI Dalaman
4. Tambah logik warna status: Hijau ≥ 90% sasaran, Kuning 70-89%, Merah < 70%
5. Bina fungsi `renderKPI(kpiData)` — kemas kini semua kad dan progress bar di halaman KPI
6. Panggil `kiraSemuaKPI` dan `renderKPI` setiap kali data di-refresh
7. Tambah borang "Tetapkan Sasaran KPI" di bawah halaman KPI — input untuk setiap sasaran
8. Simpan sasaran dalam `localStorage` dengan kunci `kpi_sasaran`
9. Muat sasaran dari localStorage bila dashboard dibuka
10. Kemas kini ringkasan KPI di halaman Ringkasan Kelas mengikut data sebenar

**Konteks Relevan:**
- Fungsi ini dipanggil oleh Sub-Tugas 2 selepas data Sheets diambil
- Sasaran KPI lalai (default): SSM 30, Aktif Berjualan 25, Jualan RM6000, Platform Aktif 24

---

### Sub-Tugas 5 — Filter, Carian & Eksport Berfungsi
**Status:** [ ] pending

**Tujuan:**
Filter dan carian dalam jadual pelajar berfungsi, dan butang eksport laporan menghasilkan output berguna.

**Hasil Dijangka:**
- Kotak carian menapis jadual pelajar secara langsung (live search)
- Dropdown filter Status, SSM, dan Markah menapis jadual dengan betul
- Butang "Eksport PDF" buka dialog cetak browser dengan CSS print yang kemas
- Butang "Eksport Excel" muat turun fail CSV yang boleh dibuka dalam Excel

**Senarai Tugasan:**
1. Bina fungsi `filterJadual()` — panggil setiap kali input carian atau filter berubah
2. Fungsi filter menggabungkan semua kriteria filter secara serentak (AND logic)
3. Filter berdasarkan: nama/matrik (carian teks), status (Aktif/Pantau/Kritikal), SSM, status markah
4. Baris yang tidak sepadan disembunyikan, baris yang sepadan dipapar
5. Papar bilangan keputusan: "Menunjukkan 5 daripada 30 pelajar"
6. Tambah CSS `@media print` yang kemas — sembunyikan sidebar, topbar, butang, tunjuk jadual penuh
7. Butang "Eksport PDF" panggil `window.print()`
8. Bina fungsi `eksportCSV()` — tukar data pelajar + markah kepada format CSV dan muat turun
9. Butang "Eksport Excel" panggil `eksportCSV()`

**Konteks Relevan:**
- Filter perlu berfungsi pada data dalam `window.appData` (dari Sub-Tugas 2)
- Markah untuk eksport CSV perlu digabung dari localStorage (Sub-Tugas 3)

---

## Susunan Pelaksanaan

```
Sub-Tugas 1 → Sub-Tugas 2 → Sub-Tugas 3 → Sub-Tugas 4 → Sub-Tugas 5
(Sheets)       (Baca Data)   (Edit Markah)  (KPI Auto)    (Filter/Eksport)
```

## Aliran Data Lengkap

```
Google Form Pelajar
        ↓
Google Sheets (CSV awam)
        ↓ fetch() setiap 5 minit
Dashboard HTML
        ↓ render semua halaman
Jadual Pelajar / SSM / Platform / Jualan / Skills
        ↓ KPI dikira automatik
Halaman KPI (auto-kemas kini)
        ↓ Pensyarah klik "Nilai" / "Butiran"
Modal Edit Markah
        ↓ Simpan
localStorage (markah pensyarah)
        ↓ Eksport
PDF Cetakan / CSV Excel
```
