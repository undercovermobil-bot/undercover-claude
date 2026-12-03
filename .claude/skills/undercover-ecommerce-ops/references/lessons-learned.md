# Pelajaran dan keputusan (bertambah seiring waktu)

Format: `YYYY-MM-DD | konteks | pelajaran`. Tambahkan di bawah, jangan menulis ulang entri lama (koreksi = entri baru).

- 2026-11-11 | Archive OP | Hasil verifikasi harus datang dari file asli, bukan dari `RINGKASAN` sesi lain; angka dan isi ternyata cocok, tetapi baru bisa dinyatakan setelah dicek.
- 2026-11-11 | Top-100 | "100 SKU terlaris" = 100 grup kode; satu kode mewakili beberapa nama mobil. Saya sempat menyebut "109 model" sebagai salah catat; keliru, itu hitungan nama mobil (110 di sheet UA, tanpa Land Cruiser jadi 109).
- 2026-11-11 | Top-100 | Daftar stok (`daftar-urutan.js`) bukan acuan archive: STP tidak memuat Land Cruiser (#51). Acuan = file RANKING.
- 2026-11-11 | Archive | Export live SP dan UA di Downloads menunjukkan keadaan setelah mereka dirampingkan: model kembar di luar top-100 (Avega Hatchback, Feroza Long, Mazda 2 Sedan, Aerio Sedan, Mazda 3, BMW M3) tidak ada; Land Cruiser dan MG S5 EV ada. User memutuskan model kembar tidak ikut dipertahankan.
- 2026-11-11 | Listing campuran | Hilux (`HLR/HLX`), HiAce (`HAC/HAL`), Grand Vitara memang satu listing yang dipertahankan; bukan anomali.
- 2026-11-11 | MG S5 EV | Produk top-100 (#88) dengan SKU kosong di OP dan SP (TikTok dan Shopee). Master SKU sheet MG kosong. SKU dibuat dengan kode SP, pola warna dari SKU yang sudah ada (cocok 100%).
- 2026-11-11 | Total Formula | Saya menyebut SKU Land Cruiser "salah" (75 varian -> 15 SKU) berdasar master G1-G5. Salah: Total Formula = 1, satu SKU untuk semua generasi memang benar; yang belum sesuai hanya kode `J60` (harusnya `G1`). **Selalu buka file formula sebelum melabeli SKU kembar sebagai bug.**
- 2026-11-11 | Corolla | Gen 1-2 satu formula: Gen 2 harus `G1` (sama dengan SKU Transparan SP). Draft pertama saya meniru OP (`G2`) dan salah; OP Reguler Corolla Gen 2 sendiri masih `G2` (belum sesuai formula).
- 2026-11-11 | TikTok | Upload file archive dulu, baru file SKU: file archive membawa `seller_sku` kosong untuk produk yang belum diisi.
- 2026-11-11 | Harga | User memastikan tidak ada perubahan harga sejak export 10 Nov, sehingga file SKU Smartpro yang dibuat dari export lama boleh diupload. Selalu tanyakan/jelaskan karena template membawa kolom harga.
- 2026-11-12 | Shopee | Export Info Penjualan OP: 483 produk, sama dengan basic info; variasi Shopee tanpa spasi setelah koma ("Strip 1 Biru,Gen 1 : 2025-Now"); produk tanpa variasi (Santa Fe Transparan) menyimpan SKU legacy di SKU Induk dan kolom SKU kosong.
- 2026-11-12 | Teknis | openpyxl gagal membuka export Shopee (`activePane`); pakai pembaca zip+XML. Mengubah sel dengan edit XML mentah menjaga template tetap valid; verifikasi dengan membaca ulang dan membandingkan sel per sel.
- 2026-11-12 | Pengingat | Saya tidak bisa mengirim pengingat di luar sesi kecuali ada tugas terjadwal yang dipasang atas persetujuan user; saat user kembali, ingatkan dari TODO catatan vault.
- 2026-11-12 | Skill | Sesi lain menambah sub-project (foto marketplace) tanpa memperbarui skill. Saat memakai skill ini, buka `00 Home.md` vault dan tambahkan sub-project yang belum ada di `project-map.md`.
- 2026-11-12 | Upload Shopee OP | Upload file archive (483 baris) menghasilkan 182 gagal: 90 produk yang di-archive dan 92 produk yang tidak berubah, semuanya "karakter tidak valid [➤]/[✔]" di deskripsi lama. Berhasil: 174 dari 264. Perbaikan: file ulang 90 produk dengan karakter itu dibuang. Selalu minta file Result dan hitung ulang sebelum menyatakan selesai.
- 2026-11-12 | Baris bolong | Catatan sesi foto: baris bolong = 0 diproses. File SKU saya (TikTok MG/SP, Shopee MG/Santa Fe) awalnya berisi nomor baris asli (mis. 4318) -> direnumerasi sebelum diupload; skrip pengisi SKU kini memanggil `compact_rows` otomatis. **Baca `00 Home`/catatan lessons sub-project lain (foto) sebelum membuat file mass-upload.**
- Preferensi user: Bahasa Indonesia; jawab setiap pertanyaan yang dikutip satu per satu; bukti nyata di atas dugaan; tidak mau diminta konfirmasi untuk hal yang sudah jelas; hemat token.
- 2026-11-12 | TikTok atribut wajib | **Seluruh upload TikTok OP gagal (file archive 8.058 baris, file Golf, file SKU MG S5 EV): "atribut produk is missing ... Imported goods (ID 102254)" / "Tahun (100530)" / "Model (100177)".** TikTok menolak semua baris bila produk di file belum punya atribut wajib kategorinya. Kasus yang sama sudah tercatat di vault 10 Nov (foto Smartpro, `project-undercover-foto-smartprotection-marketplace`); saya tidak membaca catatan itu sebelum membuat file TikTok. Perbaikan: `scripts/tiktok_isi_atribut_wajib.py` (Imported goods=Tidak; Tahun=2026 untuk kategori 931592/813968; Model dari dropdown) dan file archive TikTok hanya berisi produk "(Archive)". **Sebelum menyerahkan file TikTok apa pun: jalankan skrip itu / pastikan atribut wajib terisi, dan baca catatan lessons sub-project lain.**
- 2026-11-12 | TikTok kategori | Produk Mercedes Transparan (8 produk) nyasar di kategori "Radiator, Pendinginan Mesin, & Kontrol Suhu (813968)" (Sarung Setir 1, Bantal Alas Kursi 1 juga). Tiap kategori punya atribut wajib sendiri; error hanya menyebut SATU atribut per baris (urutan ID: Model, Tahun, Imported goods), jadi setelah satu diperbaiki bisa muncul yang lain. Sheet `HiddenStyle` (Mandatory/Forbid) TIDAK cukup untuk menebak; patokan = pesan error di file Result.
- 2026-11-12 | TikTok kolom | Posisi kolom atribut berubah antar versi template (export UA 12 Nov punya kolom tambahan "Contains dangerous goods", Imported goods bergeser 43 -> 44). Cari kolom lewat kunci baris 1 (`product_property/<id>`), jangan nomor kolom. File Result TikTok punya kolom A `err_info` tambahan (semua kolom +1).
- 2026-11-12 | Verifikasi | `verify_archive_top100.py` memasangkan baris per NOMOR baris; export baru dari marketplace urutannya berubah sehingga hasilnya palsu ("483 di-rename"). Pakai `--by-id` untuk membandingkan dengan export baru. Hasil nyata Shopee OP 12 Nov 14:33: 264 "(Archive)" = 264 rencana, 219 utuh, 90 deskripsi berbeda hanya karena `➤`/`✔` dibuang.
- 2026-11-12 | Folder hasil | User ingin SEMUA file siap upload dalam satu folder yang jelas: `Documents\Undercover Siap Upload\`, nama `<no> <Marketplace> <Toko> - <isi>.xlsx` + `0 BACA DULU - urutan upload.txt` (urutan, jenis template, kekurangan). Yang sudah sukses dikeluarkan dari folder.
- 2026-11-12 | Imported goods | **Keputusan user (dikonfirmasi 2026-11-12): Imported goods = "Tidak" (produksi lokal) untuk produk OP dan SP.** Default `--imported Tidak` di `tiktok_isi_atribut_wajib.py` sudah benar; tidak perlu bertanya lagi, kecuali user menyebut produk impor.
## Kasus terbuka (per 2026-11-12)
- Land Cruiser `J60` -> `G1` (OP dan SP) menunggu SKU gudang `G1` di BigSeller.
- Taft GT memakai `F70` (formula TF=1, ranking: satu SKU dengan Feroza `G1`); Corolla OP Reguler Gen 2 `G2` vs formula `G1`.
- Shopee Smartpro dan Undercover belum dicek untuk SKU kosong (butuh export Info Penjualan); SKU gudang BigSeller untuk kode baru belum dicek; MG S5 EV belum di master.

- 2026-11-12: Saran iklan dinilai dengan margin riil (ROAS impas = 1/margin sebelum iklan), bukan hanya ROAS. File iklan marketplace harian cukup untuk analisa per iklan (Shopee Data Keseluruhan) dan per produk (TikTok Product data); skrip `Documents\Undercover\tools\ads_optimizer.py` + `ads_plan_report.py`. Shop+ di toko kecil terbukti rugi.
- 2026-11-13 | TikTok varian tidak boleh dibuang | **File TikTok untuk produk yang diedit HARUS memuat SEMUA varian produk itu, bukan hanya baris yang berubah.** Corolla SP (180 varian) saya kirim hanya 60 baris (SKU kosong) -> 60 baris gagal "sku not allow delete" (varian yang tidak ada di file dianggap dihapus). Skrip pengisi SKU TikTok harus mempertahankan semua baris per produk. Cek sebelum menyerahkan: jumlah baris per produk di file = di export.
- 2026-11-13 | Archive TikTok OP | Setelah upload file 267 produk: 167 sukses (dan sudah dihapus user) + Golf 1; 100 produk belum ter-rename (penyebab belum diketahui, isi file sama persis dgn yang sukses; file ulang 100 produk dibuat). Penyebab selisih jumlah produk: TikTok 318 = 218 dipertahankan + 100 archive tersisa; Shopee 219 = benar (483-264). Selisih Shopee 219 vs TikTok 218 = Harrier Transparan hanya ada di Shopee. 216/218 produk TikTok yang dipertahankan belum punya Imported goods: isi dulu bila nanti ikut mass-upload.
- 2026-11-13 | TikTok atribut wajib ke-2 | Upload ulang 100 produk archive gagal lagi: atribut 102755 (kolom "Bile..", opsi 16:9/4:3) wajib di kategori Cover & Shelter Mobil (94 produk); 102752 Compatible brands + 102765 Lithium volume density wajib di Radiator (6 produk Mercedes). 167 produk lain lolos karena sudah punya nilai itu. Ditambahkan ke `EXTRA` di tiktok_isi_atribut_wajib.py (16:9, Mercedes-Benz, <400Wh or l). TikTok hanya melaporkan satu atribut per baris: setelah lolos satu, bisa muncul yang lain, jadi selalu baca file Result.

## 2026-11-13: iklan marketplace tanpa batas biaya
- Iklan Shopee (GMV Max ROAS) dan TikTok (GMV Max) di toko Undercover dipasang tanpa batas biaya. Jangan merekomendasikan "budget/hari" per iklan; beri **target ROAS** (lantai dari ROAS impas/target 10%), langkah maks. 20% per 3-4 hari, plus pengaman iklan % penjualan bersih mingguan. Belanja harian = hasil, bukan input.

## 2026-11-14: target iklan per toko dan diagnosis omzet
- Target user: iklan ±8% penjualan / ROAS 13-15x; Undercover pita 12-15x; Smartpro & Otoprotection sampai BEP (target ROAS = impas). Jangan pakai satu aturan iklan untuk semua toko.
- Saat omzet turun, cek dulu harga per unit dan unit per model (margin-data.json `orders`: combo, day, status, net, money, cost, hppState, product, units, no) dan corong iklan bulanan (`ads` harian: [tayangan, klik, pesanan, unit, omzet iklan, biaya]). Kenaikan harga Agt 2026 menjelaskan turunnya volume UC; jangan langsung salahkan iklan.
- PDF Chrome headless: `.page` dengan min-height + `.foot` absolute bottom negatif membuat halaman ekstra; pakai min-height 182mm + padding-bottom dan foot bottom 0. Ukur tinggi tiap section dengan --dump-dom + skrip kecil sebelum print.

## 2026-11-18 — Audit selisih stok sheet vs BigSeller
- Selisih stok datang dari **stok masuk**, bukan OUT (OUT sheet vs penjualan BigSeller 98% cocok). Cek dulu layout sheet: kolom IN sudah dihapus user (STOK | OUT | OUT HARI INI), restock = KOREKSI.
- Banyak "koreksi minus" = pembatalan salah input restock (kelipatan 5/10), bukan barang hilang. Bandingkan per hari DAN per SKU-warna; snapshot di jam berbeda menyesatkan (jeda scan pagi vs input sore).
- Riwayat mutasi BigSeller: `inventory/inout/record/pageList.json` (form-urlencoded); detail di vault `bigseller-pull-snippets`. Google Sheet bisa dibaca dari tab BigSeller via JSONP gviz.
- BigSeller login ada di Chrome user, bukan browser pane.

## 2026-11-27: kelengkapan file iklan dicek per jenis file dan per kampanye
- Dashboard menandai satu hari TikTok "ada" bila minimal satu kampanye ada. Di v19 saya melaporkan TikTok Undercover lengkap, padahal kampanye 1881995424867714 tidak ada 18-22 Nov (±Rp0,9 jt belanja). Cek kelengkapan per kampanye (dan per jenis file Shopee), jangan per hari.
- File yang "tidak ada" belum tentu hari tanpa belanja: Shop+ UC 11 Nov dan kampanye TikTok di atas ternyata ada belanjanya.

## 2026-11-27: cek kelengkapan harus dari isi file, bukan nama
- Nama file Shopee/TikTok sama antar toko: file Smartprotection di folder Otoprotection terhitung "ada". Cek `Nama Toko` di CSV Shopee (peringatan `manual_to_data.scan_ads`), merek di nama produk TikTok, dan `Seller Info` laporan Lazada.
- `YYYY-MM-DD--YYYY-MM-DDHH_MM.xlsx` di folder Ads = laporan iklan Lazada (Promoted Product). Sebelumnya salah disimpulkan "Lazada tidak punya file iklan".
- Income Shopee bisa terbaca dari Downloads (`shopee_income_paths`) padahal belum disalin ke Drive.

## 2026-11-27: unduh iklan Shopee lewat Claude in Chrome
- Profil Chrome per toko tersambung sebagai browser terpisah di Claude in Chrome; cek nama toko di pojok kanan atas Seller Centre sebelum mengunduh.
- Tanggal bisa diatur lewat URL (`from`/`to` unix WIB + `group=custom`), tidak perlu klik kalender. Laporan masuk daftar "Laporan Terakhir" dulu, tunggu tombol Download.
- Nama file sama antar toko: selalu cek `Username` dan `Periode` di dalam CSV sebelum menyalin ke folder toko.
- Sumber data dashboard margin: sebelum Okt 2026 BigSeller, mulai Okt marketplace langsung (keputusan 10 Nov, dikonfirmasi 27 Nov). Tanya dulu sebelum memindahkan file.
- File TikTok Product data tidak memuat nama toko; bila nama produk tanpa merek, buktikan pemilik dengan membandingkan biaya harian dengan sumber lain.


## 2026-11-28: cek batas harga campaign Shopee (nominasi)
- Batas per variasi = `pricing_application_info.max_campaign_entry_price`; daftar draf lewat `POST /api/mkt/cmt/preview/preview_list` `{session_id, entity_type:[2]}`, nominasi lama lewat `/api/mkt/cmt/nominated/nominated_entity_list` (`entity_tab:0, page_num, page_size:10`). Harga x100.000. Hanya baca.
- "Syarat naik?" dijawab dengan membandingkan batas per variasi dengan nominasi sesi sebelumnya, bukan dari persen di kolom Diskon (pembulatan ke bawah dari Harga Awal).
- Bandingkan juga harga di draf dengan batas: bisa ada isian jauh di bawah batas yang tidak diberi tanda merah.
- Browser bawaan tidak login Shopee; nama profil Chrome berubah-ubah (28 Nov: Browser 7 = undercoverautocare, Browser 3 = otoprotection). Minta izin pakai Claude in Chrome lalu cek nama toko di halaman.

## 2026-12-02: unduh lewat Claude in Chrome
- Klik unduh harus klik mouse asli (klik lewat JavaScript tidak menghasilkan file). Siapkan laporan dengan JavaScript, lalu sebelum klik cek `document.elementFromPoint` = tombol Download baris laporan yang dituju; jika bukan, lempar error supaya batch berhenti.
- Klik koordinat buta pernah membuka panel "Voucher Spesial Toko" yang punya tombol Konfirmasi pengaturan iklan. Jangan klik tanpa cek; setelah salah klik periksa Riwayat Pengaturan Iklan.
- Shopee hanya mau membuat satu laporan per muat halaman lewat JavaScript: satu laporan per navigasi. Popup promo (saldo habis, misi hadiah) tutup lewat tombol X, jangan klik tombol aksinya.
- Koneksi ekstensi Chrome bisa putus di tengah batch panjang; simpan hasil ke Drive (salin.py) sebelum lanjut dan periksa halaman sebelum mengulang.
- Lazada tidak bisa diunduh bila belum login; minta user login.

## 2026-12-02: unduh penjualan bulanan dan iklan Lazada lewat Claude in Chrome
- Tentukan toko tiap file unduhan dari ISI (nama produk/ID pesanan cocok dengan file bulan lalu, merek di judul produk Lazada), bukan dari urutan atau nama file. Lazada hex/`S...xlsx` tidak membawa nama toko di nama file.
- Income Shopee (Keuangan > Penghasilan Saya) meminta verifikasi password Shopee: berhenti dan minta user; jangan isi password.
- Lazada: pesanan = Pesanan > Atur Periode > Ekspor > Export All (unduh otomatis). Income = Keuangan > Pendapatan Saya > Detail Pendapatan > Unduh > Detail pesanan (excel), lalu "Download Result File" di Riwayat Ekspor. Iklan = Promosi Berbayar > Laporan > Promosi Max > Rincian > Produk Promosi (bukan Solusi Di Platform).
- Kalender Lazada/TikTok: pakai "<" untuk mundur bulan, hitung baris kalender dari tangkapan layar penuh (baris keenam untuk 30 Nov), cek rentang dengan zoom sebelum OK.
- Popup chat LISA Lazada menutupi kolom tanggal: tutup lewat X.
- Loader margin: file Onhold TikTok kini digabung semua (terbaru menang per pesanan), jadi file Okt dan Nov boleh hidup berdampingan.
- Income Shopee (Penghasilan Saya > Sudah Dilepas): setelah user verifikasi password, pakai URL `finance/income?type=2&dateRange=YYYYMMDDYYYYMMDD` untuk rentang; tunggu tabel termuat sebelum klik Export; popover laporan dibuka lewat ikon kecil di kanan Export (toggle). File besar (Undercover) butuh ~1,5 menit.
- Laporan iklan Lazada (Promosi Max > Rincian > Produk Promosi, sheet Adgroup): satu file bisa memuat banyak hari; laporan yang dibuat di hari yang sama dengan tanggal datanya masih parsial. Untuk tiap hari pakai laporan terbaru yang dibuat setelah hari itu berakhir (`scan_lazada_ads`). Hari sebelum laporan pertama dihitung 0 dan harus ditandai Sebagian, jangan dibilang Lengkap.
- Rasio iklan gabungan (CPC, CPM, CR): pembilang dan penyebut harus dari platform yang sama. TikTok GMV Max tidak punya klik/impresi di laporan kampanye (hanya di tab Materi iklan), jadi biaya dan order TikTok jangan ikut dibagi klik Shopee/Lazada.

## 2026-12-03: cek porsi iklan Shopee
- Porsi iklan = belanja / penjualan "siap dikirim" (Seller Center `/api/mydata/v3/dashboard/key-metrics/`), bukan penjualan yang diklaim iklan (bisa melebihi total toko).
- Read-only iklan: `/api/pas/v1/homepage/query/` (daftar per iklan, campaign_type new_cpc_homepage), `report/get_time_graph/` (agg_interval 96 = harian), `operation_log/query/` (campaign_id), kata kunci Iklan Toko: `report/get/` agg_type keyword + `shop/manual/list_keyword_with_recommended_price/`.
- Menurunkan target ROAS menaikkan belanja belum tentu menambah penjualan.
