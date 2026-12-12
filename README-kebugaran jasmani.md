# Protokol Uji Fisik, Bleep Test & Logbook Evaluasi Lari

**Disusun oleh:** M. Faris Muhadriyan  
**Kategori:** Sport Science, Physical Conditioning & Field Testing Protocol

Aplikasi web statis interaktif berbasis standar literatur ilmu keolahragaan (*sport science*) untuk pengujian kebugaran kardiorespirasi di lapangan (*Bleep Test* 20 meter & *Cooper 12-Minute Run Test*), pemetaan zona detak jantung (*Heart Rate*) dan *pace*, program latihan progresif 4 minggu, pencatatan logbook uji coba, serta pembaca buku panduan PDF terintegrasi.

---

## Fitur Utama Aplikasi

1. **Simulasi Audio Bleep Test (20 Meter)**
   - Menggunakan *Web Audio API* untuk menghasilkan sinyal bunyi *beep* akurat sesuai protokol 21 level (Léger & Lambert, 1982; Léger dkk., 1988).
   - Dilengkapi animasi lintasan bolak-balik 20 meter, penghitung jarak kumulatif otomatis, estimasi VO₂ max *real-time*, serta penyimpanan skor langsung ke logbook.

2. **Kalkulator Konversi Lari & Zona Detak Jantung (HR)**
   - Mengonversi catatan waktu lari 5 km ke estimasi jarak tempuh lari 12 menit (*Cooper Test*) menggunakan persamaan ketahanan eksponensial Riegel (1981).
   - Menghitung rentang detak jantung target (BPM) dan *pace* untuk sesi **Easy Run**, **Long Run**, **Tempo Run**, dan **Interval Kecepatan** berdasarkan usia (ACSM, 2021; Seiler, 2010; Fox dkk., 1971).

3. **Program Latihan Terstruktur 4 Minggu**
   - Panduan latihan bertahap (*progressive overload*) dari fase adaptasi hingga *tapering* untuk meningkatkan kapasitas aerobik dan target jarak lari 12 menit.

4. **Logbook Uji Coba, Ekspor Excel/CSV & Sinkronisasi `.JSON`**
   - Penyimpanan data otomatis di memori lokal browser (`localStorage`).
   - **Ekspor Excel (`.XLS`) & CSV:** Format tabel rapi berstandar regional Indonesia (pemisah titik koma `;`) yang siap dibuka langsung di Microsoft Excel.
   - **Sinkronisasi `.JSON`:** Fitur *backup* dan *restore* (gabung atau timpa data) agar riwayat latihan dapat dipindahkan antar-perangkat (HP dan laptop) dengan mudah.

5. **Buku Panduan PDF Viewer Terintegrasi**
   - Membaca dokumen `Panduan_Uji_Fisik_M_Faris_Muhadriyan.pdf` langsung di dalam halaman web maupun memuat file PDF dari penyimpanan perangkat lokal.

---

## Struktur Repositori

Pastikan kedua file berikut berada di dalam folder utama (*root*) repositori GitHub agar seluruh fitur (termasuk *PDF Viewer*) berjalan otomatis:

```text
├── index.html                                    # Aplikasi web utama (HTML, CSS, JS)
├── Panduan_Uji_Fisik_M_Faris_Muhadriyan.pdf      # Buku panduan uji lapangan (8 halaman)
└── README.md                                     # Dokumentasi repositori
```

---

## Cara Menjalankan di GitHub Pages

1. Unggah `index.html`, `Panduan_Uji_Fisik_M_Faris_Muhadriyan.pdf`, dan `README.md` ke dalam repositori GitHub publik.
2. Buka menu **Settings** > **Pages** pada repositori Anda.
3. Pada bagian **Build and deployment** (*Source: Deploy from a branch*), pilih branch **`main`** dan folder **`/(root)`**, lalu klik **Save**.
4. Tunggu 1–2 menit hingga tautan GitHub Pages aktif dan dapat diakses melalui browser HP maupun komputer.

---

## Referensi Ilmiah Utama

1. **Léger, L. A., & Lambert, J. (1982).** *A maximal multistage 20-m shuttle run test to predict VO₂ max.* European Journal of Applied Physiology and Occupational Physiology, 49(1), 1–12. DOI: `10.1007/BF00428958`
2. **Léger, L. A., Mercier, D., Gadoury, C., & Lambert, J. (1988).** *The multistage 20 metre shuttle run test for aerobic fitness.* Journal of Sports Sciences, 6(2), 93–101. DOI: `10.1080/02640418808729800`
3. **Cooper, K. H. (1968).** *A means of assessing maximal oxygen intake: Correlation between field and treadmill testing.* JAMA, 203(3), 201–204. DOI: `10.1001/jama.1968.03140030033008`
4. **Riegel, P. S. (1981).** *Athletic Records and Human Endurance.* American Scientist, 69(3), 285–290.
5. **American College of Sports Medicine (ACSM). (2021).** *ACSM's Guidelines for Exercise Testing and Prescription* (11th ed.). Wolters Kluwer.
6. **Seiler, S. (2010).** *What is best practice for training intensity and duration distribution in endurance athletes?* International Journal of Sports Physiology and Performance, 5(3), 276–291. DOI: `10.1123/ijspp.5.3.276`
7. **Fox, S. M., Naughton, J. P., & Haskell, W. L. (1971).** *Physical activity and the prevention of coronary heart disease.* Annals of Clinical Research, 3(6), 404–432.

---

*Catatan: Materi dan perhitungan dalam aplikasi ini disusun untuk tujuan informasi, edukasi, dan pemantauan latihan mandiri.*
