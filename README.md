# Panduan generate laporan dengan bantuan gemini

## prasyarat
1. gemini
2. google docs / google dokumen
3. catatan harian (dalam bentuk teks)
4. unduh template nya [folder](./bahan/)

## Unduh bahan dan masukan ke google doc/dokumen
1. pasang google doc lewat play store setelah itu unduh bahan template [folder](./bahan).
<video src="https://github.com/user-attachments/assets/a3b31ebb-91ea-45d1-bc6f-33ceceeb01ad" controls muted></video>   
2. setelah di unduh buka di pengelola file kalian, klik templatenya buka dengan google doc/documen, liat video panduan dibawah
<video src="https://github.com/user-attachments/assets/f834be27-37e4-4c99-876c-65d92fa513de" controls muted></video>   
3. Buat file txt atau md yang berisi catatan harian kalian selama pkl seperti ini

| tanggal | Bidang Kerja | Jenis Kegiatan |
| ------- | ------------ | -------------- |
| 10 Agustus | teknisi | Troubleshooting dan pengecekan koneksi Wi-Fi pelanggan |
|14 Agustus|teknisi|Pemeliharaan fisik (cleaning casing) komputer dan pengujian fungsi NVR CCTV|
| dan seterusnya |

## Gemini ai
- siapkan gemini, pastikan satu akun dengan google doc
- pembuatan akan memakan token dan waktu, pastikan token harian belum terkena limit google

1. buka gemini kemudian buat percakapan baru dan tempelkan ini promt ini
```text
Bantu saya membuat laporan pkl sekolah, kamu cukup membuat Dan mengalin doc template Yang saya berikan. Saya sudah memberikan block kode untuk memberikan arahan, jika kamu paham cukup balas "iya"
```

2. suruh gemini mencari file di google doc kalian dengan promt ini. pastikan pasang konektor google doc dengan menyebut @Google Docs

```text
@Google Docs ,Cari file "template-laporan-automasi.docx", jika ketemu cukup balas "iya"
```
jika gemini tidak membalas "iya" pastikan konektor terpasang dan akun google gemini serta google doc dalam satu akun yang sama

3. berikan data untuk gemini melakukan tugasnya dengan baik dengan mengirimkan promt ini, (edit sesuaikan dengan diri kalian)
```text
Berikut data Yang perlu kamu catat Dulu. Jika paham cukup balas "iya"

1. Nama: Riski pratama
2. Kelas: xii tjkt 2
3. NIS: 00984
4. Jurusan: TJKT
5. Judul Laporan: pemeliharaan infra it Di  lab sekolah lppm ri 2 kedungreja 
6. Waktu Mulai Pelaksanaan PKL: 27 September 2026
7. Waktu Selesai Pelaksanaan PKL: 27 November 2026
8. Jam Kerja PKL (opsional): 07:00 -14:00 WIB
9. Tanggal Persetujuan: 
10. Tanggal Penulisan: 2 December 2026
11. Tempat PKL: lab sekolah lppm ri 2 kedungreja 
12. Kecamatan (Kabupaten Cilacap): kedungreja 
13. Alamat Lengkap Tempat PKL (opsional): jln Raya tambaksari
14. Guru Pembimbing PKL: M. rahmat nugroho
15. Ketua Program Keahlian (Ketua Prodi): M. rahmat nugroho 
16. Pembimbing PKL DU/DI: Priyatno S.Pd
17. Pimpinan Tempat PKL: sarjono
18. Profil Singkat Tempat PKL: sekolah kejuruan Di kedungreja dengan 3 jurusan tjkt mplb Dan akl
19. Sejarah Singkat Tempat PKL: sekolah Yang Di didirakan pada 2005 dibawah yayasan lppm ri Bandung 
20. Visi Tempat PKL: Berprestasi dilandasi Iman, Berbudaya Lingkungan serta Berwawasan Global
21. Misi Tempat PKL: 1. Membentuk peserta didik yang memiliki moralitas baik, kuat dalam iman dan takwa serta terampil dalam ilmu pengetahuan teknologi, 2. Mewujudkan sumber daya manusia yang peduli dalam mencegah pencemaran, mencegah kerusakan lingkungan dan melestarikan lingkungan hidup, 3.Menghasilkan sumber daya manusia yang memiliki etos kerja tinggi, profesional dalam kompetensi keahlian yang dikuasai serta mampu beradaptasi dengan perkembangan dunia usaha, dunia industri/instansi (DUDI), 4. Mewujudkan sumber daya yang mampu berkontribusi pada kehidupan bermasyarakat, berbangsa, dan bernegara
22. Struktur Organisasi Tempat PKL (Jabatan — Nama): Kepala Sekolah :Sarjono S.Pd, S.Kom. Waka Kurikulum :Miftahudin S.Pd.i.
23. Kendala / Hambatan di Lapangan: koneksi terputus, pc bermasalah 
24. Cara Mengatasi Kendala: memriksa Dan melakukan pengecekan, meminta Izzin sebelum melakukan eksekusi perbaikan
25. Topik / Materi Kompetensi Utama Jurusan: jaringan lan Dan cctv
26. Tambahan Penerima Persembahan / Ucapan Terima Kasih (opsional): kedua orang Tua, pembimbing pkl, para guru Dan teman teman pkl
```

4. unggah file catatan harian pkl kalian yang telah kalian buat sebelumnya dengan format .txt ataupun .md, klik icon + dan pilih file untuk mengunggah file dan cari file kalian. 
<video src="https://github.com/user-attachments/assets/10948ca0-2a0b-40fb-b7e3-e12ddef6b162" controls muted></video>
sertakan promt ini sebelum mengirimkan 
```text
Baca Dan pahami catatan harian, jika paham cukup balas iya "iya"
```
5. jika semua sudah lengkap saatnya gemini membuat laporan, berikan konektor lagi dan berikan promt ini.
```text 
@Google Docs buat salinan dari template Yang diberikan, ubah data sesuai blok kode, gambar Dan tatahalaman jangan diubah, default template, lampiran jangan di isi.
```

## penutupan
cara di atas masih perlu ditinjau dan diedit ulang untuk disesuaikan agar lebih sesuai yang diharapkan.

jika kalian terbantu dengan cara ini kalian bisa memberikan saya kopi lewat qris, [kasih kopi](https://github.com/user-attachments/assets/fbe3cf65-8aea-4756-9421-51a3fa236f02)
