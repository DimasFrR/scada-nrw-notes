# SCADA Harian: Monitoring Debit, Tekanan, dan NRW di Perusahaan Air Minum Daerah

Catatan teknis dari pengalaman membangun dashboard monitoring untuk Perumda Air Minum Tirta Sukapura, Kabupaten Tasikmalaya. Artikel ini membahas pendekatan dan pelajarannya, tanpa membuka kode, rumus internal, atau data pelanggan.

## Masalahnya: air hilang tanpa terlihat

NRW (Non-Revenue Water) adalah selisih antara air yang diproduksi dan air yang tercatat terjual. Penyebabnya campuran: kebocoran fisik, meter tidak akurat, sambungan tidak tercatat, dan kesalahan administrasi. Di banyak PDAM, angka NRW baru diketahui setelah rekap bulanan selesai. Artinya, kebocoran yang terjadi di awal bulan baru terlihat sebulan kemudian.

Pertanyaan dari pimpinan sederhana: bagaimana menurunkan kehilangan air? Jawaban pertama yang masuk akal bukan mengganti pipa, melainkan membuat datanya terlihat setiap hari.

## Yang dibangun: SCADA Harian

SCADA Harian adalah aplikasi web untuk monitoring harian, live di [scada-harian.vercel.app](https://scada-harian.vercel.app) dengan akses login. Fitur utamanya:

- **Dashboard debit dan tekanan harian** dari titik-titik pantau, sehingga perubahan pola terlihat di hari yang sama.
- **Monitoring per zona (DMA)** untuk mempersempit area pencarian ketika ada anomali.
- **Rekap bulanan NRW** yang konsisten formatnya dari bulan ke bulan.
- **Export PDF dan Excel** untuk laporan resmi, karena administrasi tetap butuh dokumen yang bisa ditandatangani.

Pilihan teknologinya sengaja membosankan: aplikasi web biasa yang bisa dibuka dari browser kantor maupun HP di lapangan, tanpa instalasi, tanpa perangkat khusus. Di perusahaan daerah, alat yang dipakai setiap hari mengalahkan alat canggih yang hanya dibuka saat ada kunjungan.

## Hasil sejauh ini

Angka NRW bergerak turun:

| Bulan | NRW |
|---|---|
| Oktober 2026 | 34,02% |
| November 2026 | 33,47% |

Penurunan 0,55 poin dalam sebulan belum bisa diklaim sebagai kemenangan, dan sebagian bisa dipengaruhi faktor musiman. Yang lebih penting dari angkanya adalah perubahan cara kerja: anomali debit dan tekanan sekarang dibahas berdasarkan data harian, bukan berdasarkan ingatan atau catatan yang tercecer.

## Pelajaran yang bisa dipakai PDAM lain

1. **Visibilitas dulu, infrastruktur kemudian.** Tanpa data harian, anggaran perbaikan pipa adalah tebakan. Dengan data per zona, prioritas perbaikan jadi keputusan yang bisa dipertanggungjawabkan.
2. **Format laporan harus tetap.** Rekap bulanan dengan format yang sama membuat tren terbaca. Mengganti format di tengah jalan menghancurkan perbandingan.
3. **Alat harus mengikuti alur kerja, bukan sebaliknya.** Export PDF/Excel terdengar sepele, tapi itulah yang membuat dashboard dipakai oleh bagian administrasi, bukan hanya oleh yang membangunnya.
4. **Mulai dari titik pantau yang ada.** Tidak perlu menunggu semua logger terpasang. Dashboard yang hidup dengan data terbatas lebih berguna daripada rencana sempurna yang tidak pernah jalan.
5. **Angka jujur lebih berharga daripada angka bagus.** NRW 33,47% masih tinggi. Menuliskannya apa adanya membuat diskusi perbaikan tetap membumi.

## Penutup

Menurunkan NRW adalah pekerjaan bertahun-tahun yang melibatkan jaringan, meter, dan administrasi sekaligus. Kontribusi alat digital sederhana adalah memangkas waktu antara masalah terjadi dan masalah diketahui, dari sebulan menjadi sehari.

Saya Dimas Fauzi Rachman Ramdani, staf di Perumda Air Minum Tirta Sukapura dengan latar belakang IT, yang membangun alat ini sambil belajar dari lapangan. Terbuka untuk diskusi dengan rekan-rekan PDAM lain yang menghadapi tantangan serupa.
