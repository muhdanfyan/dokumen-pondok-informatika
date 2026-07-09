# LAPORAN PERBANDINGAN VISI-MISI PONDOK INFORMATIKA
**Tanggal:** 14 Juni 2026
**Sumber yang diperiksa:** 4 sumber

---

## SUMBER 1: Database PISANTRI (tb_setting)

Database: `pisantri` (MySQL 8.0 via Docker pada port 3307)
Tabel: `tb_setting`

### Visi
> "Menjadi penghasil Ekosistem IT No. 1 di Indonesia yang Rabbani karena semata-mata mengharapkan keridhoan Allah Subhanahu Wa Ta'ala"

### Misi
> 1. Membekali keterampilan IT untuk memajukan ummat
> 2. Membina pribadi sesuai dengan karakteristik PRIDE (Productive, Rabbani/Religious, Intelect, Discipline, Ethical)
> 3. Menyejahterakan anggota, ummat dan bangsa
> 4. Mengembangkan komunitas IT yang islami

*Terakhir diperbarui: 2026-01-12 03:10:25*

---

## SUMBER 2: Database PESTEK (tb_setting)

Database: `pestek` (MySQL 8.0 via Docker pada port 3307)
Tabel: `tb_setting`

### Visi
> "Terdepan dalam Penerapan Teknologi, Nilai Al Qur'an & Akhlaqul Karimah"

### Misi
> 1. Membangun sistem Pembinaan Ruhiyah yang kuat dan berkelanjutan
> 2. Menerapkan Kurikulum Teknologi Islami yang aplikatif
> 3. Menyelenggarakan Pendidikan Al-Qur'an yang menyeluruh: Tahfizh, Tilawah, Tafsir, & Tadabbur
> 4. Menanamkan Akhlak Mulia dalam kehidupan santri melalui pembiasaan dan keteladanan

*Terakhir diperbarui: 2026-01-12 17:29:27*

---

## SUMBER 3: Website pondokinformatika.id

URL: https://pondokinformatika.id (React SPA - di-render dari JavaScript bundle `assets/index-ByekpVZB.js`)
Halaman: Beranda -> section id="visi"

### Visi
> "Menjadi penghasil SDM IT No. 1 di Indonesia Timur yang terdidik menjadi Generasi IT Rabbani dengan semata-mata mengharap ridho Allah Subhanahu Wa Ta'ala."

### Misi
> "Membina pribadi dengan karakteristik PRIDE (Productive, Rabbani, Intellectual, Discipline, Ethical). Menyejahterakan anggota, umat, dan bangsa. Mengembangkan komunitas IT yang islami."

---

## SUMBER 4: File Sistem Lokal

Tidak ditemukan file HTML/MD/DOCX khusus Pondok Informatika yang berisi visi-misi. File-file terkait yang diperiksa:
- `/home/pondokinformatika/website-fix/` — isinya website Baubau 4.0, bukan Pondok Informatika
- `/home/pondokinformatika/sarjanakomputer.id/` — profil CV Sarjana Komputer Indonesia
- `/home/pondokinformatika/strategi_pendanaan_pi.html` — dokumen strategi pendanaan, tidak memuat visi-misi
- `/home/pondokinformatika/rab_pesantren_teknologi.html` — RAB teknis, tidak memuat visi-misi

---

## PERBANDINGAN PERBEDAAN

### Perbedaan VISI

| Aspek | PISANTRI (DB) | Website | PESTEK (DB) |
|-------|---------------|---------|-------------|
| Target | "Ekosistem IT No. 1 di Indonesia" | "SDM IT No. 1 di Indonesia Timur" | "Terdepan" (tanpa peringkat) |
| Fokus | Ekosistem IT (lembaga/komunitas) | SDM IT (sumber daya manusia) | Penerapan Teknologi + Al-Qur'an |
| Wilayah | Indonesia (nasional) | Indonesia Timur (regional) | (tidak disebutkan) |
| Nilai tambah | "Rabbani" | "Generasi IT Rabbani" | "Nilai Al Qur'an & Akhlaqul Karimah" |
| Akhir kalimat | "mengharapkan keridhoan Allah" | "mengharap ridho Allah" | (tidak ada penutup serupa) |
| Gaya | Formal, deklaratif | Naratif, berorientasi output | Singkat, padat |

**Catatan penting:** Visi di PISANTRI dan Website berbeda secara signifikan:
- **PISANTRI:** "Ekosistem IT No. 1 di Indonesia" + "Rabbani"
- **Website:** "SDM IT No. 1 di Indonesia Timur" + "Generasi IT Rabbani"
→ Website versi ini tampaknya merupakan versi yang lebih baru atau disederhanakan untuk publik.

### Perbedaan MISI

| Aspek | PISANTRI (DB) | Website | PESTEK (DB) |
|-------|---------------|---------|-------------|
| Jumlah poin | 4 poin (terstruktur <ol>) | 3 poin (paragraf) | 4 poin (terstruktur <ol>) |
| Poin 1 | Membekali keterampilan IT | Membina pribadi dengan PRIDE | Membangun Pembinaan Ruhiyah |
| Poin 2 | Membina pribadi dgn PRIDE | Menyejahterakan anggota, umat, bangsa | Menerapkan Kurikulum Teknologi Islami |
| Poin 3 | Menyejahterakan anggota, ummat, bangsa | Mengembangkan komunitas IT islami | Pendidikan Al-Qur'an menyeluruh |
| Poin 4 | Mengembangkan komunitas IT islami | (tidak ada) | Menanamkan Akhlak Mulia |
| Ejaan "PRIDE" | "Intelect" (salah eja) | "Intellectual" (benar) | (tidak memakai PRIDE) |
| Ejaan "ummat" | "ummat" (double 'm') | "umat" (single 'm') | (tidak disebut) |

### Analisis Perbedaan

1. **Visi PISANTRI vs Website**: Keduanya berbeda kata kunci. PISANTRI versi admin/backend menggunakan "Ekosistem IT" (lebih luas: lembaga, infrastruktur, komunitas). Website versi publik menggunakan "SDM IT" (lebih spesifik ke manusia/santri). Ada kemungkinan website adalah versi yang lebih baru atau disesuaikan untuk audiens publik.

2. **Misi Website (lebih pendek, 3 poin)**: Website hanya menampilkan 3 dari 4 poin misi yang ada di PISANTRI, dan poin 1 dari database (Membekali keterampilan IT) tidak muncul di website. Ini bisa jadi kesalahan rendering atau memang sengaja disederhanakan.

3. **PESTEK vs PISANTRI**: PESTEK adalah program pendidikan di bawah Pondok Informatika, sehingga visi-misinya lebih spesifik ke pembinaan santri (ruhiyah, akhlak, Al-Qur'an, teknologi). Sedangkan PISANTRI adalah visi-misi kelembagaan Pondok Informatika secara keseluruhan.

4. **Ejaan**: Ada inkonsistensi ejaan "ummat" (PISANTRI) vs "umat" (Website) dan "Intelect" (PISANTRI, salah ketik) vs "Intellectual" (Website, benar).

---

## KESIMPULAN

Ada **3 versi** visi-misi yang ditemukan:

| Versi | Visi | Misi | Status |
|-------|------|------|--------|
| **PISANTRI (DB)** | Ekosistem IT No. 1 di Indonesia | 4 poin dengan PRIDE (eja: Intelect) | Versi internal/admin |
| **Website** | SDM IT No. 1 di Indonesia Timur | 3 poin dengan PRIDE (eja: Intellectual) | Versi publik/terbaru |
| **PESTEK (DB)** | Terdepan dalam Teknologi & Al-Qur'an | 4 poin ruhiyah, teknologi, Qur'an, akhlak | Program pendidikan santri |

**Rekomendasi:**
1. Konsistenkan ejaan "Intelect" menjadi "Intellectual" di database PISANTRI
2. Konsistenkan ejaan "ummat" menjadi "umat" di database PISANTRI
3. Verifikasi apakah misi poin 1 (Membekali keterampilan IT) sengaja tidak ditampilkan di website publik
4. Tentukan satu versi visi yang resmi: "Ekosistem IT" (lembaga) atau "SDM IT" (SDM)
