---
name: project-undercover-margin
description: "Analisa margin per pesanan (income Shopee/TikTok vs HPP, setelah iklan) dibangun 2-3 Nov 2026; hasil Okt, keputusan HPP per toko, skrip dan artifact"
type: project
tags: [margin, hpp, dashboard, analisa]
updated: 2026-11-19
---

# Analisa margin Undercover (mulai 2026-11-02)

Tujuan user: tahu margin riil per pesanan = income yang cair dari marketplace dikurangi HPP, lalu dikurangi iklan; dan income sebagai % dari harga jual Shopee untuk melihat biaya Shopee sebenarnya. Detail teknis lengkap (kolom file, rumus yang diverifikasi) ada di [[manual-export-to-dashboard-mapping]]; cara tarik data BigSeller di [[bigseller-dashboard-refresh]]. Induk: [[project-undercover-dashboard]].

## Hasil Oktober 2026 (laporan 2 Nov, Undercover saja)
- Margin setelah iklan: **Shopee Rp164,5 jt (15,6%)**, **TikTok Rp58,1 jt (18,8%)**.
- 6–7% penjualan bersih tanpa HPP (cover motor, Exclusive, custom), diestimasi dengan rasio sama; bisa diisi di sheet HPP.
- Pesanan belum cair memakai estimasi (TikTok Onhold; Shopee = rasio yang sudah cair) → **jalankan ulang setelah income November**.

## Keputusan user
- **HPP per toko (3 Nov):** Undercover & Otonation memakai file HPP UC (`G:\My Drive\E-commerce\DATA UC HPP Top 100 Terlaris.xlsx`, sheet `Top 100 Terlaris`); Smartpro & Otoprotection memakai Google Sheet "HPP STP OTP" (sheet "Harga jual 7%", HPP = 715000/pcs + 39500, cache `data\hpp_stp_otp.json`).
- Varian Signature Waterproof, Transparan, Semi Outdoor memakai HPP yang sama (asumsi). Exclusive/Premium/motor/custom sengaja tidak dicocokkan ke HPP Reguler.
- Agya, Ayla, Jazz, Ignis: 6 pcs/roll (Rp158.667), sesuai sheet `Top 100 Terlaris` (keputusan 2 Nov).
- "Biaya Isi Saldo Otomatis" = top-up saldo iklan, bukan biaya Shopee → dikeluarkan agar iklan tidak terhitung dua kali.

## Skrip dan keluaran (di `C:\Users\OWNER\Documents\Undercover`, bukan repo git)
- `tools\margin_report.py` → `out\Margin_Undercover_Okt2026.xlsx` (2 Nov)
- `tools\margin_all.py` → `out\margin_data.json` (semua toko); `tools\dashboard_datasets.py` → `out\ds\*.json`
- `tools\manual_to_data.py` → `out\dashboard_data.manual.json` + `out\laporan_manual.md`
- Artifact dashboard margin (private): https://claude.ai/artifact/2KpyFjMqox3MkUyXf16Mcj. Artifact penjualan & iklan 2W18… **tidak diubah** oleh pekerjaan ini.

## Hasil Oktober 2026, semua toko (jalankan 5 Nov, setelah iklan Otoprotection/Otonation masuk)
Margin setelah iklan (pesanan dibuat 1–31 Okt, HPP per toko di atas): Undercover Shopee Rp164,8 jt (15,6%), Undercover TikTok Rp58,0 jt (18,7%), Smartpro Shopee Rp3,6 jt (7,6%), Smartpro TikTok Rp1,1 jt (7,1%), Otoprotection TikTok Rp4,3 jt (17,2%), Otonation Shopee Rp1,4 jt (10,0%). Total enam baris lengkap Rp233 jt (15,9%). Otoprotection Shopee belum bisa (iklan Shop+ belum ada; CPC sudah lengkap). Lazada tanpa data iklan.
- Dana cair di file Income disusun menurut **tanggal cair**: pesanan Oktober yang belum cair (Shopee 606 pesanan UC) baru muncul di file Income **November**; angka Oktober memakai estimasi sampai itu. Tab Pending Shopee hanya memperbaiki estimasi, tidak wajib.

## Dashboard React (5 Nov 2026)
- Permintaan user: tampilan seperti komponen shadcn `app-dashboard-shell` (Tailwind 4 + TypeScript), tanpa bagian workspace, metrik disesuaikan data, plus kalender rentang tanggal "Dari / Sampai" dan kolom **biaya iklan** per toko & marketplace.
- Proyek: `C:\Users\OWNER\Documents\Undercover\dashboard-app` (Vite + React 19 + Tailwind 4, struktur shadcn `src/components/ui`, `components.json`). Komponen: `app-dashboard-shell.tsx`, `date-range-picker.tsx`, `app-dashboard-shell-utils/{app-block-kit,views}.tsx` (kit ditulis sendiri karena file aslinya tidak ikut dikirim).
- Data: `tools\dashboard_export.py` → `dashboard-app\src\data\margin-data.json` (per pesanan, iklan harian, potongan harian; semua angka dihitung ulang di browser untuk rentang tanggal/toko/marketplace apa pun).
- Build: `npm run build` → `dist\fragment.html` (satu file) → publish ke artifact **https://claude.ai/artifact/LPAmvucR6uaSEVGvQADh66** (private, "Margin Undercover Group"). Artifact lama bertipe Dashboard (2KpyFj…) sudah tidak ditemukan per 2026-11-05 (dihapus atau tidak dibagikan).
- Refresh: `py -3 -I tools\margin_all.py; py -3 -I tools\dashboard_datasets.py; py -3 -I tools\dashboard_export.py; cd dashboard-app; npm run build`, lalu publish ulang `dist\fragment.html` ke URL yang sama.

## Dashboard React v2 (5 Nov 2026, permintaan user)
- Angka utama diganti **Pendapatan Kotor** (sisi penjual, ≈ harga setelah diskon penjual dan refund); ada **ROAS Riil** (Pendapatan Kotor ÷ biaya iklan) dan **ROAS Platform**, ACOS, CTR, CPC, CR (Shopee).
- Menu: Ringkasan, **Iklan** (matriks iklan per toko), **Biaya Marketplace** (diskon penjual, diskon marketplace, biaya per kelompok), Produk, Pesanan, **Pelacak data** (apa yang kurang per toko dan marketplace, plus apa yang harus diunduh).
- Warna utama biru (#0f62d6 terang, #3d9bff gelap, dari dashboard lama); dropdown toko/marketplace dibuat sendiri (select bawaan tidak terbaca di mode gelap). **Logo Undercover belum ada**: tidak ditemukan di Drive, Documents, Downloads; sementara monogram "UC". Perlu file logo dari user, taruh di `dashboard-app\src\assets` lalu ganti `BrandMark`.
- Data Jun–Okt 2026 (153 hari). Okt dari file ekspor marketplace. **Jun–Sep dari data BigSeller lama** (`data\dashboard_data.base_2026-11-01.json`), uang masuk, HPP, diskon dan biaya marketplace diperkirakan dengan rasio Oktober per toko dan HPP per produk. Atas permintaan user, dashboard **tidak boleh menulis keterangan estimasi** untuk bulan sebelum Oktober. Daftar pesanan per nomor hanya ada mulai 1 Okt.
- Skrip: `tools\dashboard_export.py` (data v2 + pelacak), `tools\margin_all.py` (bidang diskon ditambah). Default rentang = Oktober.

## Kapasitas diskon penjual (konsultasi 5 Nov 2026)
Skrip `tools\discount_capacity.py`. Syarat user: margin minimal 5% **setelah iklan**. Model per pesanan: p(1−v−refund) − biaya tetap − HPP − iklan per pesanan ≥ 5% p. Data Undercover Okt (pesanan cair satu unit).
- Shopee (harga rata-rata → diskon tambahan maks dari harga sekarang; normal / affiliate penuh / semua potongan aktif P95): HPP 158.667 (Rp328.794) 13,8% / 6,2% / tidak ada ruang (butuh naik ±1%); HPP 182.500 (Rp378.679) 15,7% / 8,2% / 1,1%; HPP 218.250 (Rp438.568) 15,0% / 7,5% / 0,3%.
- TikTok: HPP 158.667 (Rp335.726) 17,0% / 12,9% / 12,5%; 182.500 (Rp380.699) 17,7% / 13,7% / 13,3%; 218.250 (Rp448.594) 18,6% / 14,6% / 14,2%.
- Asumsi: iklan tetap per pesanan (Rp27 rb Shopee, Rp28 rb TikTok), volume tidak naik karena diskon, HPP sama untuk semua varian. Smartpro/Otopro/Otonation margin lebih tipis (7–17%), ruang diskon jauh lebih kecil (Smartpro Shopee ±3–4%).

## Pembaruan HPP dan dashboard v3 (5 Nov)
- Tabel HPP: `Documents\Undercover\data\hpp_models.json` (316 model → pcs/roll; HPP Reguler = 715.000/pcs + 24.500 + 15.000; motor Regular 99.083, Jumbo 118.944). Dibaca oleh `tools\margin_all.py` (`build_hpp`). Model di luar dua sheet dicari ukurannya di web dan disamakan dengan model terdekat; daftar + catatan ada di kunci `research` pada JSON.
- Belum jelas: sheet Transparan (MPV 1 pcs → Rp306.500 terlihat janggal) tidak dipakai; HPP motor masih asumsi; Exclusive/Premium/Custom tanpa HPP.
- Dashboard v3 (artifact LPAmvu…): kartu KPI menampilkan delta vs periode sebelumnya (bulan penuh vs bulan sebelumnya, ≤1 bulan vs tanggal sama bulan lalu, lebih panjang vs periode sama panjang sebelumnya); perbandingan hanya memakai toko yang ada di kedua periode. Font judul Fraunces dibuang.
- Margin Okt setelah iklan (HPP baru): UC Shopee 154,9 jt, UC TikTok 53,9 jt, Smartpro Shopee 3,26 jt, Smartpro TikTok 1,12 jt, Otopro TikTok 4,37 jt, Otonation 1,36 jt.

## Pembaruan 5 Nov (sore): HPP Transparan/motor, biaya per toko, keaktifan potongan
- HPP dihitung **per model/varian** (pcs/roll per model): mis. Avanza 5 pcs → Rp182.500, Brio 6 pcs → Rp158.667. Motor Regular dan Motor Strip Rp99.083, Motor Jumbo Rp118.944 (dikonfirmasi user dari sheet Motor, HPP atas).
- Transparan (sheet Transparan, HPP atas): setara/di atas Innova Rp306.500 (1 pcs/roll); di bawahnya (Avanza, Brio, dst.) Rp121.833 (3 pcs/roll). Diterapkan sebagai varian "Model (Transparan)" di `margin_all.py`; model dengan pcs ≤4 otomatis besar, model Midsize yang sebanding Innova didaftar di `data\hpp_models.json` kunci `transparan.big_models` (perkiraan panjang ≥ ~4,6 m, perlu dikoreksi user). Hanya 63 dari 4.266 unit Okt yang Transparan.
- Koreksi: kelompok "7 pcs/roll" di analisa diskon sebelumnya sebenarnya cover **motor** (HPP Rp99.083, harga rata-rata ±Rp117 rb), bukan mobil 7 pcs. `discount_capacity.py` kini mengelompokkan per nilai HPP persis. Cover motor rugi setelah iklan (−38% Shopee, −32% TikTok) dengan asumsi iklan rata-rata per pesanan.
- Skrip baru `tools\fee_report.py`: biaya per toko×marketplace dan keaktifan potongan opsional (Okt, pesanan cair). Biaya admin Shopee: Undercover 10,3%, Smartpro/Otopro/Otonation ±8,2%. Komisi platform TikTok: Undercover 11,6%, lainnya 7,4%.
- Keaktifan Undercover Shopee (Okt, 2.368 cair): affiliate 40,8% pesanan, voucher/koin penjual 58,4%, promo XTRA tinggi (>7,5%) 20,1%; ketiganya bersamaan 5,4%; total potongan ≥33% 5,3%, ≥35% 1,3%. TikTok: affiliate 38,3% pesanan; total potongan tidak pernah ≥30%. Data biaya nyata hanya ada untuk Oktober (Jun–Sep estimasi).

## Koreksi Transparan dan margin menurut total potongan (5 Nov, malam)
- Batas Transparan besar/kecil dipastikan dari harga listing Smartpro Shopee (`Downloads\mass_update_sales_info_473932094_20261105145144.xlsx`): ±Rp431–434rb = besar (HPP Rp306.500, 1 pcs/roll), ±Rp196–199rb = kecil (HPP Rp121.833, 3 pcs/roll). Besar = setara/di atas Innova, panjang ≥ ~4,73 m (Innova, Fortuner, Pajero Sport, Triton, Hilux, HiAce, Alphard, Vellfire, Odyssey, Everest, Santa Fe, Palisade, Land Cruiser, Camry, Accord, BMW Seri 5, E Class). Voxy, Serena, Captiva, Destinator, Harrier, Almaz, Kijang kecil. Model tanpa listing besar ditambah menurut panjang (`transparan.extra_by_length`). Aturan "pcs ≤4 otomatis besar" dicabut.
- `tools\fee_margin.py`: margin per pesanan menurut total potongan persen (Undercover Okt, 1 unit, ber-HPP). Shopee semua 14,8% setelah iklan; potongan ≥35% (1,3% pesanan) margin 7,0% setelah iklan (14,6% sebelum iklan), 33–35% 9,3%. Hampir semua pesanan punya diskon penjual (Shopee 93%, rata-rata 3,7% dari harga list; TikTok 58%, 2,1%). TikTok semua 17,2%, total potongan tidak pernah ≥30%.
- Diskon tambahan maks berlaku untuk Shopee (13,9–15,6%) dan TikTok (17,3–18,7%) pada potongan normal; Shopee turun ke ±0–1,5% bila semua potongan aktif. Cover motor tidak boleh didiskon (sudah rugi).

## Affiliate riil dan pelacak data (6 Nov)
- Affiliate Undercover Shopee Okt: komisi 1,63% dari seluruh harga jual cair; hanya 40,8% pesanan kena affiliate dengan tarif rata-rata 3,8% (P50 2,8%, P90 7,2%, maks 9,2%; kelompok 2,5–3% dan 5,5–7,5%). Komisi dihitung dari harga jual setelah diskon penjual. TikTok: 1,41% total, 38,3% pesanan, tarif rata-rata 3,7% (2–2,5% dan 4–5%, maks 5%). Margin setelah iklan pesanan affiliate 13,3% vs non-affiliate 15,8% (Shopee); 16,4% vs 17,9% (TikTok).
- Skenario Shopee (margin rata-rata, kasus buruk: pesanan non-affiliate pindah jadi affiliate, tanpa tambahan volume): tarif +3 poin dengan porsi affiliate 60% → ±12,3%; +5 poin dengan porsi 70% → ±10,2% (dari 14,8%). TikTok +5 poin porsi 70% → ±12,7% (dari 17,2%). Skrip ad-hoc `scratchpad\aff.py`.
- Definisi margin sheet user = uang cair − HPP (iklan sudah dihitung sebagai % dalam tumpukan biaya); sama dengan definisi dashboard (margin setelah iklan). Sheet Avanza: 23.750 / 479.094 = ±5% memang desain harga. Keterangan "asal angka 5%" di catatan sebelumnya hanyalah dugaan, bukan konfirmasi user.
- Pelacak data diperbarui (65 baris): ditambah baris "Jun-Sep (data historis)" (estimasi) dan "November (1-6 Nov)" (belum ada) per toko×marketplace; baris HPP menyebut produk tanpa HPP terbanyak. Drive berisi CSV iklan Shopee harian 1 Okt–4 Nov (satu toko, belum dipetakan) dan file `Analisis_Koreksi_Agu_Okt.xlsx` (5 Nov) yang belum diperiksa; Downloads tidak punya Order/Income baru sejak 3 Nov.

## Data Jul–Sep riil dan pesanan batal salah penjual (9 Nov)
- User mengunggah file Sales Jul–Sep (Order.all, Income Shopee, Semua pesanan + income TikTok, Lazada) untuk 4 toko di `G:\My Drive\E-commerce\E-commerce Data\Sales\<toko>\` (satu file per bulan). Loader `tools\margin_all.py` kini menggabung semua file per toko (file terbaru menang bila nomor pesanan sama; baris income TikTok/Lazada ganda dibuang). Pesanan Jul–Sep 100% sudah cair; Pendapatan Kotor cocok dengan BigSeller (selisih <0,5%).
- `tools\dashboard_export.py`: default `--start 2026-07-01`; Jul–Okt dari file marketplace, Juni tetap dari BigSeller dengan rasio Jul–Okt. Iklan Jul–Sep tetap dari BigSeller (file iklan marketplace hanya mulai 1 Okt; `--ads-from`). Tracker: baris "Jun-Sep" diganti "Iklan Jul-Sep" dan "Juni (data historis)".
- Hasil riil (semua toko, margin = uang masuk − HPP): Jul 13,4% sebelum iklan / 7,3% setelah iklan; Agu 17,3% / 10,4%; Sep 22,6% / 15,2%; Okt 22,7% / ±14,5%. Penyebab margin Jun–Agu rendah: **harga jual naik**, bukan salah HPP. Undercover Shopee harga rata-rata per unit Rp289rb (Jun) → Rp294rb (Jul) → Rp315rb (Agu) → Rp343rb (Sep–Okt); HPP per unit stabil ±Rp175rb (HPP/harga 60% → 50%). Avanza Rp296rb → Rp382rb.
- Rasio uang masuk riil lebih tinggi dari rasio Okt yang dipakai sebelumnya: Undercover Shopee 73–74% (Okt 71%), TikTok 74,5–75%.
- **Pesanan batal salah penjual** (menu Ringkasan, 6 kartu + tabel alasan): kategori Pengiriman gagal (termasuk COD ditolak; di TikTok belum dibayar tetap dihitung), Penjual terlambat/tidak atur kirim, Paket hilang/rusak, Dibatalkan penjual, Sistem (lainnya). Tidak dihitung: dibatalkan pembeli, belum dibayar. Aturan ada di `cancel_cat_shopee` dan `cancel_cat_tiktok` (`margin_all.py`); pembeli "penjual tidak responsif" dianggap batal pembeli. Nilai = harga setelah diskon penjual; laba kotor potensi = nilai × rasio uang masuk toko − HPP barang batal. Data di `margin-data.json` kunci `cancels`, `cancelCats`, `cancelFrom` (mulai 1 Jul; Juni tidak ada). Lazada tanpa alasan batal, tidak dihitung.
- Besaran: Jul 113 pesanan batal salah penjual (Rp36,6 jt), Agu 83 (Rp26,7 jt), Sep 98 (Rp36,0 jt), Okt 61 (Rp21,4 jt; laba kotor hilang Rp5,0 jt).
- Dashboard v10 dipublikasi; tampilan awal kini bulan terakhir (Okt), bukan seluruh rentang detail.

## Optimasi dashboard v11 (10 Nov)
- Iklan kini diambil per hari dari file marketplace bila ada; hari tanpa file sebelum `--ads-from` (1 Okt) memakai BigSeller. Begitu user mengunggah iklan Jul–Sep ke `Ads\<toko>\`, cukup jalankan ulang `py -3 -I tools\dashboard_export.py`, tanpa ubah kode. Cek 10 Nov: belum ada file iklan Jul–Sep (Drive hanya sampai iklan November ±8 Nov).
- Ringkasan: tabel "Per bulan" (Jun–Okt: pendapatan, uang masuk, HPP, iklan, margin sebelum/setelah iklan, pesanan batal), tidak terpengaruh filter tanggal.
- Pelacak data diringkas dari 74 ke 56 baris: baris Juni dan November dijadikan satu per "Semua toko"; baris "Iklan Jul-Sep" menghitung hari yang sudah dari file marketplace. November: file iklan sudah ada, pesanan dan income November diunduh awal Desember (jalankan ekspor dengan `--end 2026-11-30`).

## Iklan November di dashboard v12 (10 Nov)
- Keputusan user 10 Nov: iklan sebelum Oktober TIDAK diunduh dari marketplace; Jul-Sep tetap dari BigSeller. Pelacak: "Iklan Jul-Sep" = Lengkap (sumber BigSeller), "Juni (data historis)" = Lengkap (tidak ditagih lagi).
- `tools\dashboard_export.py`: `--end` = hari terakhir penjualan (31 Okt), `--ads-end auto` = hari terbaru yang punya file iklan (kini 9 Nov). Hari setelah `--end` hanya berisi iklan; kunci JSON `salesTo`. Pelacak baru: "Iklan November" per toko (hari yang kurang tercantum) dan baris global "November (bulan berjalan)".
- Dashboard: halaman Iklan menampilkan sampai 9 Nov. Halaman lain dibatasi sampai 31 Okt (ada catatan bila rentang melewati itu; rentang murni November menampilkan "Penjualan belum ada" dengan tombol ke menu Iklan). ROAS Riil dan margin tidak dihitung untuk rentang yang melewati hari penjualan terakhir. Tampilan awal tetap Oktober; preset 7/30 hari terakhir relatif ke 31 Okt.
- Data iklan November 1-9 Nov: Undercover Shopee/TikTok dan Smartpro sampai 8 Nov (Smartpro TikTok tanpa 2 Nov), Otoprotection sampai 3 Nov, Otonation sampai 9 Nov.
- Awal Desember: unduh Order dan Income November per toko, lalu `py -3 -I tools\dashboard_export.py --end 2026-11-30`.

## Ringkasan format laba rugi, dashboard v13 (10 Nov)
- Permintaan user: dashboard rapi siap untuk klien, urutan dari penjualan termasuk pembatalan penjual, istilah keuangan. Ringkasan dirombak menjadi alur laporan laba rugi:
  Penjualan bruto (pesanan dibayar setelah diskon penjual) − Pembatalan oleh penjual − Retur dan refund = **Penjualan bersih** (= Pendapatan Kotor sisi penjual) − HPP = **Laba kotor** − Biaya marketplace (penjualan bersih − dana diterima: komisi, layanan, selisih ongkir, voucher penjual) − Biaya iklan = **Laba kontribusi** (sebelum biaya operasional dan pajak). Memo: Dana diterima dari marketplace.
- Catatan istilah: "Laba kotor" di dashboard kini = penjualan bersih − HPP (standar akuntansi). Angka lama "margin sebelum iklan" (uang masuk − HPP) tidak lagi ditampilkan; "margin setelah iklan" = laba kontribusi. "Uang masuk" diganti "Dana diterima" di semua halaman.
- Laba kontribusi kini dihitung untuk semua toko walau file iklan belum lengkap (ditandai oranye "+", catatan "belum final"); sebelumnya margin setelah iklan disembunyikan bila iklan tidak lengkap.
- Susunan Ringkasan: 6 kartu (bruto, bersih, laba kotor, biaya marketplace, biaya iklan, laba kontribusi) → pita angka pendukung (pesanan, rata-rata per pesanan, dana diterima, ROAS Riil, pembatalan penjual, retur) → tabel Laporan laba rugi (nilai, % penjualan bersih, periode lalu, perubahan; potongan ditulis dalam kurung) + penjualan bersih per toko → grafik → Laba rugi per toko → Laba rugi per bulan → Pembatalan oleh penjual.
- Data: kolom harian baru `refund` (negatif) di `margin-data.json`; retur Jul–Okt ±0,8–1,1% penjualan bersih. Okt: bruto Rp1,522 M, bersih Rp1,489 M, laba kotor Rp741 jt (49,7%), biaya marketplace Rp403 jt (27,1%), iklan Rp121 jt (8,1%), laba kontribusi Rp217 jt (14,6%).

## Filter multi-pilih (v14) dan saran optimasi Undercover & Smartpro (10 Nov)
- Dashboard v14: filter Toko dan Marketplace bisa pilih beberapa sekaligus (`MultiSelectMenu` di `select-menu.tsx`; `Filter.store`/`platform` kini `string[]`, kosong = semua).
- Temuan data Jul–Okt (laba kontribusi = penjualan bersih − HPP − biaya marketplace − iklan):
  - Undercover Shopee: pesanan 4.070 → 2.974 (−27%), rata-rata per pesanan Rp302rb → Rp354rb; laba kontribusi Rp92 jt (7,5%) → Rp179 jt (Sep, 15,5%) → Rp150 jt (Okt, 14,2%). Kenaikan harga terbukti menaikkan laba. Okt turun karena biaya Layanan Promo XTRA+ naik 4,8% → 6,9% harga (±Rp22 jt/bulan; juga naik di Smartpro 4,5 → 5,9%) dan iklan naik Rp72 → Rp80 jt sementara ROAS Riil turun 17,1 → 13,1.
  - Undercover TikTok: kontribusi 6,8% → 16,4%; komisi platform & Mall 11,6% vs Smartpro 7,4% (selisih ±4 poin ≈ Rp13 jt/bulan, kemungkinan biaya layanan Mall). Pengiriman gagal (COD) 83 pesanan Jul–Okt.
  - Cover Motor Regular rugi sebelum iklan: Shopee −13% (146 unit Okt, harga Rp117rb, HPP Rp101rb), TikTok −6,4%. Titik impas ±Rp138rb; untuk 10% sebelum iklan ±Rp160rb.
  - Smartpro Shopee: iklan 15,5% penjualan (Sep 20,6%, kontribusi −1,1%); impas ROAS Riil ±4,3x, Sep 4,9x. Biaya marketplace 22,9% (lebih murah dari Undercover 28,1%). Smartpro TikTok iklan 13,4%, pesanan turun 144 → 51.
  - PPh 22 0,5% mulai Okt di semua toko: pajak dipungut di muka, bisa dikreditkan.
- Saran yang diberikan ke user: lihat percakapan 10 Nov (prioritas: harga/iklan motor, cek Promo XTRA+, batas anggaran iklan per toko, SOP kirim tepat waktu dan konfirmasi COD, isi HPP Exclusive/Premium).

## Istilah Revenue dan penjelasan istilah (v15, 10 Nov)
- Atas permintaan user, "Penjualan bruto" diganti **Revenue** (pesanan dibayar setelah diskon penjual, sebelum pembatalan penjual dan retur). Istilah lain tetap: Penjualan bersih (= Pendapatan Kotor sisi penjual), Laba kotor (penjualan bersih − HPP), Biaya marketplace, Laba kontribusi, Dana diterima (uang cair dari marketplace = penjualan bersih − biaya marketplace; pesanan belum cair = perkiraan).
- Setiap kartu utama dan angka pendukung di Ringkasan punya ikon info (ⓘ) berisi definisinya; baris Penjualan bersih dan Laba kotor di tabel laba rugi diberi keterangan rumus. Tooltip grafik harian dilebarkan agar angka tidak terpotong.

## Istilah bahasa Inggris (v16, 11 Nov)
- Keputusan user: semua istilah/label dashboard bahasa Inggris. Menu: Overview, Ads, Marketplace Fees, Products, Orders, Data Tracker. Laba rugi: Revenue → Seller Cancellations → Returns & Refunds → Net Sales (= Pendapatan Kotor) → COGS (HPP) → Gross Profit → Marketplace Fees → Ad Spend → Contribution Margin; memo Marketplace Payout (dana diterima). Lainnya: Average Order Value, Real ROAS, Platform ROAS, Ad GMV (omzet iklan).
- Catatan penjelasan panjang, isi ikon ⓘ, dan tanggal tetap bahasa Indonesia. Nama alasan batal dan kelompok biaya diterjemahkan di `dashboard_export.py` (`CAT_EN`, `FEE_EN`); status/item pelacak diterjemahkan di tampilan (`STATUS_EN`, `ITEM_EN` di views.tsx), data tetap Indonesia.
- HPP Okt Rp748 jt = Rp721 jt dari HPP sheet user (96,4%) + Rp27 jt perkiraan untuk 3,7% penjualan tanpa HPP (Exclusive/Premium/custom).

## Rencana optimasi iklan + diskon semua toko (12 Nov)
- File: `Documents\Undercover\Optimasi_Iklan_Diskon_Semua_Toko_20261112.pdf` (5 hal.), menggantikan `Optimasi_Iklan_Undercover_Nov2026.pdf` (2 Nov, BigSeller, tanpa HPP). Skrip: `tools\ads_optimizer.py` (per iklan Shopee dari Data Keseluruhan/Shop+, per produk TikTok dari Product data; Okt dan 1–8 Nov; margin produk Okt) dan `tools\ads_plan_report.py` (aturan tindakan + HTML ke PDF lewat Chrome headless).
- Patokan Okt: ROAS impas = 1/margin sebelum iklan; target = laba kontribusi 10%. Undercover Shopee impas 4,6x/target 8,5x; TikTok 4,1x/7,0x; Smartpro Shopee 4,3x/7,6x; Smartpro TikTok 3,7x/5,8x; Otoprotection 3,4x/5,1–5,2x; Otonation 3,8x/6,1x.
- Temuan: semua iklan produk Undercover Shopee ROAS 11–20x (untung); Shop+ di Smartpro (ROAS 0,9–2,1x), Otoprotection (0,4x), Otonation (1,8x) rugi, saran hentikan. Undercover TikTok belanja naik ±30% awal Nov, ROAS 16x ke 13x. Rencana 2 Nov: Avanza/Innova sudah dipatuhi; Brio, Agya, HRV, Rush, Fortuner justru naik belanjanya; Ayla turun terlalu jauh.
- Budget: 4.071 rb/hari ke 3.822 rb/hari (Undercover Shopee 2.523 ke 2.503; TikTok 1.068 ke 1.017; Smartpro Shopee 223 ke 102; Otonation 71 ke 45).
- Diskon tambahan aman (laba kontribusi tetap >=10%): Undercover Shopee 6,7% (saran 5%), Undercover TikTok 10% (7%), Otoprotection Shopee 12,8% (8%), Otoprotection TikTok 15,4% (10%), Smartpro TikTok 5,6% (3–5%), Smartpro Shopee dan Otonation 0% (rapikan iklan dulu). Voucher toko 3–5% min. belanja Rp600rb, paket beli 2 hemat 3–5%, affiliate 5–8%. Kalender: Payday 25 Nov–1 Des, 12.12.

## HPP motor terbaru dan rencana harga motor (12 Nov)
- Sumber: sheet `Motor ` di `G:\My Drive\Finance\Copy of DATA UC HPP Top 100 Terlaris.xlsx` (Google Drive id 1k3Ng-5Sz7gcyvuc0WNiwHdB5sPErXrjZ, gid 1374462676), **blok 3 baris terbawah** = angka yang dipakai (komponen tali/rit/lain Rp14.000, sebelumnya Rp15.000).
- HPP: **Motor Regular Rp98.083** (kain 715.000 ÷ 12 pcs = 59.583 + SDM 24.500 + komponen 14.000); **Motor Strip Rp98.083**; **Motor Jumbo Rp117.944** (715.000 ÷ 9 = 79.444 + 24.500 + 14.000). `data\hpp_models.json` bagian `motor` sudah diperbarui (berlaku di ekspor dashboard berikutnya).
- Harga jual sekarang (sheet): Regular Rp110.000, Strip Rp120.000, Jumbo Rp230.000. Dengan tumpukan biaya sheet 42,95% (iklan 7,5%, admin 10,45%, GOE 5,5%, Promo XTRA 6,5%, SPaylater 2,5%, affiliate 8%, event toko 2,5%) margin Regular −Rp35rb dan Strip −Rp30rb per unit; Jumbo +Rp13rb.
- **Rencana user: ubah harga motor.** Harga jual terbaru di sheet: Regular dan Strip **Rp195.370**, Jumbo **Rp234.930** (margin bersih Rp13.375 / Rp16.083 = 6,85%). Data riil Okt: Motor Regular Shopee terjual 146 unit di harga rata-rata Rp117rb, margin −13% sebelum iklan; titik impas riil ±Rp138rb, margin 10% sebelum iklan ±Rp160rb. Kenaikan ke Rp195rb (+67%) kemungkinan besar menurunkan volume; pertimbangkan bertahap (Rp150–160rb dulu).

## Target toko Smartpro dan Otoprotection: kejar omzet (12 Nov)
- Keputusan user: untuk Smartprotection dan Otoprotection (Shopee dan TikTok) prioritas menaikkan omzet; boleh "sedikit bakar iklan" asal masuk akal, laba kontribusi sampai ±0% masih boleh. Undercover dan Otonation tetap target laba kontribusi ≥10%.
- Diterapkan di `tools\ads_plan_report.py` (`GROWTH`, `GROWTH_ADS` = 15% penjualan): patokan iklan = ROAS impas; hentikan < 0,8× impas, turunkan < impas, naikkan 30% ≥ 1,5× impas, budget diisi sampai ±15% penjualan Okt. Budget/hari: Smartpro Shopee 223 → 232 rb (Shop+ dipindah ke iklan produk), Smartpro TikTok 49 → 76 rb, Otoprotection Shopee 47 → 97 rb, Otoprotection TikTok 90 → 128 rb.
- Diskon mode omzet (iklan 15%, laba 0%): saran Smartpro Shopee diskon 5% + voucher 2%, Smartpro TikTok 8% + voucher 4%, Otoprotection Shopee dan TikTok 10% + voucher 5%; affiliate 5–10%. PDF `Optimasi_Iklan_Diskon_Semua_Toko_20261112.pdf` diperbarui.

## Hitungan harga dan diskon motor (12 Nov)
- Rumus: harga minimal = HPP / (1 − tumpukan biaya − margin). Tumpukan sheet 42,95% (termasuk iklan 7,5%); riil Okt Shopee 35,7% (biaya 28,1% + iklan 7,6%), TikTok 33,6%.
- Regular/Strip (HPP Rp98.083): harga minimal laba 0% / 5% / 10% = sheet Rp171,9rb / Rp188,4rb / Rp208,5rb; riil Shopee Rp152,5rb / Rp165,4rb / Rp180,6rb; riil TikTok Rp147,7rb / Rp159,7rb / Rp173,9rb.
- Di harga Rp195.370 (biaya sheet): diskon maks 12,0% (laba 0%, harga Rp171,9rb), 7,1% (laba 3%), 3,5% (laba 5%). Dengan biaya riil: 21,9% (Shopee) / 24,4% (TikTok) untuk laba 0%, 15,3% / 18,2% untuk laba 5%.
- Jumbo (HPP Rp117.944) di Rp234.930: persen diskon sama (12,0% / 7,1% / 3,5% biaya sheet); harga minimal laba 0% sheet Rp206,7rb, riil Shopee Rp183,4rb.
- Saran: tampilkan harga Rp195rb dengan diskon penjual 10% (harga bayar ±Rp176rb, laba ±1,3% di biaya sheet, ±8,6% di biaya riil Shopee); hindari voucher/flash sale tambahan di motor.

## Keputusan harga motor: Rp195rb + diskon 10% (12 Nov)
- Rencana: Motor Regular/Strip harga coret Rp195.370 (boleh dibulatkan Rp195.000-196.000), diskon penjual 10%, harga bayar ±Rp175.800-176.400. Belum diterapkan di marketplace (per 12 Nov hanya hitungan).
- Laba di harga bayar Rp175.833 (HPP Rp98.083): biaya sheet 42,95% (sudah termasuk iklan 7,5% = ROAS ±13,3x dan affiliate 8%) +1,3%; stack riil Shopee 35,7% +8,5%; TikTok 33,6% +10,6%. Tanpa affiliate (sheet) +9,3%. Jika affiliate 8% ditambah penuh di atas stack riil: ±+0,5% Shopee, ±+2,6% TikTok.
- Aturan: tanpa voucher/flash sale tambahan di motor; total potongan maks ±15% (bayar ±Rp166rb). Kalau penjualan turun: naikkan diskon produk bertahap 10 -> 12 -> 15% (tunggu ±1 minggu), harga coret tetap. Diskon >12% bersama affiliate 8% rugi di stack sheet; saran affiliate motor 3-5%. Untuk 12.12 ubah harga sekarang (riwayat harga bisa membuat pendaftaran campaign ditolak). Atur masa berlaku diskon panjang.
- ROAS iklan motor riil (klaim platform): Undercover Shopee Okt 17,4x (belanja Rp0,18 jt), 1-8 Nov 15,6x; Undercover TikTok Okt 15,8x (Rp0,81 jt), 1-8 Nov 10,1x. ROAS impas motor di harga baru ±9x (perkiraan, margin riil ±11-12% sebelum iklan). Di harga lama iklan motor rugi walau ROAS 15x+. Jangan naikkan belanja iklan motor dulu; cek ROAS riil 1-2 minggu setelah harga baru.

## Koreksi optimasi iklan: biaya iklan tanpa batas, kendali = target ROAS (13 Nov)
- Fakta dari user: iklan di Shopee dan TikTok dipasang **tanpa batas biaya** (budget unlimited), jadi rencana "budget/hari per iklan" di PDF 12 Nov tidak relevan. Yang diatur adalah **target ROAS** (GMV Max ROAS Shopee, ROI target GMV Max TikTok); belanja harian adalah hasil.
- PDF baru: `Documents\Undercover\Optimasi_Iklan_Diskon_Semua_Toko_20261113.pdf` (5 hal.; menggantikan versi 12 Nov). Skrip `tools\ads_plan_report.py` ditulis ulang (cadangan versi lama di temp).
- Aturan: toko laba (Undercover, Otonation) lantai target T = max(ROAS target 10%, 1,2x impas); ROAS < 1,2x impas matikan; < T naikkan target ke T; >= 1,3 T turunkan target ke max(T, 0,8 x ROAS, maks 20x); selain itu tahan. Toko omzet (Smartpro, Otoprotection) T = 1,15x impas; matikan < 0,8x impas; naikkan target bila ROAS < impas; turunkan target (0,7 x ROAS) bila >= 1,5x impas.
- Turunkan target = platform belanja lebih banyak; ubah maks. 20% per langkah, tunggu 3-4 hari. Target dasar toko: Undercover Shopee 8,5x, TikTok 7,5x, Smartpro Shopee 5,0x, Smartpro TikTok 4,5x, Otoprotection 4,0x, Otonation 6,5x.
- Pengaman pengganti batas biaya: pantau iklan % penjualan bersih mingguan (toko laba: laba kontribusi tetap >=10%, yaitu Undercover Shopee ±11,8%; toko omzet 15%); lewat batas naikkan target 20%; iklan ROAS 3 hari di bawah impas dimatikan. Shop+ bidding otomatis tanpa opsi target ROAS: matikan.
- Iklan merah (matikan) total ±Rp123rb/hari dari belanja Rp4.071rb/hari. Kalender 12.12: turunkan target ROAS iklan hijau ±30% hanya di hari H. Iklan uji produk tanpa iklan: mulai target ROAS 15x lalu turunkan.

## Target iklan per toko + diagnosis turunnya omzet + campaign/foto/SEO (14 Nov)
- Keputusan user: iklan keseluruhan ±8% penjualan, ROAS ±13-15x. **Undercover** (Shopee, TikTok): ubah sedikit, pertahankan pita ROAS 12-15x per iklan; tujuan omzet minimal bertahan/naik sedikit. **Smartprotection & Otoprotection**: iklan didorong untuk omzet, batas = BEP (target ROAS = ROAS impas, laba kontribusi ±0). Otonation tetap mode laba (target 10%). Biaya iklan tetap tanpa batas; kendali = target ROAS.
- PDF: `Documents\Undercover\Optimasi_Iklan_Diskon_Semua_Toko_20261114.pdf` (7 hal.: ringkasan, UC Shopee per iklan, UC TikTok + produk tanpa iklan, toko kecil, diskon & campaign, produk yang turun + corong iklan, foto/judul/SEO). Menggantikan versi 13 Nov. Skrip `tools\ads_plan_report.py` ditulis ulang (decide_uc / decide_growth / decide_profit).
- Aturan UC: ROAS < 1,2 impas matikan; < 12 naikkan target ke 12; > 15 turunkan target ke 15; selain itu tahan. UC Shopee: 17 iklan turunkan ke 15x, 5 naikkan ke 12x (termasuk Brio 10,8x dan Shop+ 7x), 15 tahan, 1 hentikan. TikTok (semua toko) memakai iklan otomatis GMV Max untuk semua produk (info user 14 Nov): satu-satunya pengaturan = ROI target kampanye (UC 13x, Smartpro ≥4,0x, Otoprotection ≥3,5x); tabel per produk hanya diagnosis -> tindakan konten (produk < 12x perbaiki video/harga, > 15x tambah video/creator).
- Aturan toko omzet: target = impas (Smartpro Shopee ≥4,5x, Smartpro TikTok ≥4,0x, Otoprotection ≥3,5x); batas iklan = margin sebelum iklan (23-30% penjualan). BEP = tanpa ruang diskon: saat diskon 5%/10% dipasang, naikkan target ROAS (Smartpro Shopee 4,3 -> 4,9 / 5,8x).
- **Diagnosis omzet turun** (data Order Jul-Okt): UC Shopee penjualan bersih Rp1.231 jt (Jul) -> Rp1.053 jt (Okt, −14%); UC TikTok Rp388 jt (Agt) -> Rp310 jt (Okt). Harga per unit naik ±20-28% sejak harga baru Agt (Rp295rb -> Rp355rb rata-rata), unit −29%. Model naik ±25%+ kehilangan 40-70% unit (Avanza, Ertiga, HR-V, Calya, Livina, Vios, Civic, APV, Corolla, Terios); mobil kecil naik ±12-14% (Brio, Agya, Jazz) bertahan/tumbuh. Corong iklan Shopee UC Jun -> Okt: CTR 4,46% -> 3,68%, konversi klik 7,6% -> 5,5%, biaya/klik +19%. Laba kontribusi justru naik (lihat bagian Jul-Okt), jadi ini trade-off harga vs volume.
- Saran: diskon terarah 5% hanya di model yang turun (laba kontribusi produk itu ±11% dengan iklan 8%), judul SEO (model di depan, sinonim sarung/selimut/body cover, merek di belakang), foto utama mobil terpasang cover + teks model/manfaat, video 20-30 dtk, voucher ulasan; kerjakan 10 model dulu, ukur 14 hari. Kalender: 14-24 Nov setup, Payday 25 Nov-1 Des, 12.12 (UC target boleh 11x hanya hari H), akhir tahun.
- Belum diterapkan di marketplace (per 14 Nov hanya rencana).
- Dashboard artifact `LPAmvucR6uaSEVGvQADh66` dipublish ulang 14 Nov (v18): ekspor ulang dengan HPP motor baru (rata-rata HPP motor per unit Rp101.444 -> Rp100.447), data iklan s.d. 11 Nov; angka toko lain tidak berubah.

## Dashboard v19: iklan sampai 25 Nov (26 Nov)
- Artifact `LPAmvucR6uaSEVGvQADh66` dipublish ulang (v19): iklan Nov sampai 25 Nov (Undercover lengkap; Smartpro Shopee tanpa 18, 23-25 Nov; Smartpro TikTok tanpa 23-25; Otoprotection Shopee tanpa 4-5, 24-25; Otonation tanpa 24-25; Otoprotection TikTok hanya 4 hari Nov). Penjualan (Order/Income/Onhold) masih sampai 31 Okt, November diunduh awal Desember.
- Masalah file: TikTok Smartpro 18 Nov (kampanye 1881805369878546) salah folder di Ads\Otoprotection, jadi biayanya terhitung ke Otoprotection TikTok; TikTok UC kampanye 1881995424867714 tidak ada 18-22 Nov; TikTok Otoprotection tidak ada file sejak 4 Nov (cek apakah iklan dimatikan).

## Cek kelengkapan file (27 Nov 15.16, data s.d. 26 Nov)
- Lengkap: Shopee Undercover, Smartpro, Otonation; TikTok Undercover.
- Belum ada: Lazada ads UC 16 Okt, 17-21 & 26 Nov; Smartpro Lazada ads 23-26 Nov; Smartpro TikTok 23-26 Nov; Otoprotection Shopee 18 & 24-26 Nov (Shop+ juga 5, 13-15, 23-25 Okt, 4-5 Nov); Otoprotection TikTok 4-26 Nov; Income Shopee Okt Undercover hanya di Downloads (belum di Drive); penjualan Nov semua toko.
- Enam file 18 Nov di `Ads\Otoprotection` sebenarnya milik Smartprotection (3 Shopee, 2 TikTok, 1 Lazada). Dashboard v19 menghitung data Shopee/TikTok-nya sebagai Otoprotection. Pindahkan ke Smartpro: TikTok 1881805369878546 dan Lazada; sisanya sudah ada di Smartpro.

## Unduh iklan Shopee lewat Claude in Chrome (uji 27 Nov, berhasil)
- User sudah login di profil Chrome per toko; data mulai Oktober diambil langsung dari marketplace. Per 27 Nov profil Otoprotection = "Browser 3" di Claude in Chrome.
- URL: `https://seller.shopee.co.id/portal/marketing/pas/index?from=<unix 00:00 WIB>&to=<unix 23:59:59 WIB>&group=custom&view_mode=classic` (Iklan Produk: `type=new_cpc_homepage`; Shop+: `type=shop_homepage`). Download Data: "Data Keseluruhan Iklan" dan "Rincian Data Iklan Produk Otomatis" (konfirmasi), Shop+: "Shop+ Ads Data"; lalu klik Download di "Laporan Terakhir". File masuk Downloads, cek `Username`/`Periode`, salin ke `E-commerce Data\Ads\<toko>` tanpa menimpa.
- Otoprotection Shopee 24-26 Nov (9 file) sudah diunduh dan disalin. Shop+ 24-26 Nov belanja Rp117.667, omzet Rp0.
- Dari cek isi semua file: hanya 6 file salah toko (18 Nov, di `Ads\Otoprotection`, milik Smartprotection). Income Shopee Okt Undercover dan laporan Lazada UC 1-31 Okt (memuat 16 Okt) hanya ada di Downloads. Pemindahan menunggu persetujuan user.
- Menurut user iklan seharusnya ada tiap hari, jadi tanggal kosong = file belum diunduh.
- **Sumber data dashboard (dikonfirmasi user 27 Nov, sama dengan keputusan 10 Nov):** kombinasi. Sebelum Oktober dari BigSeller (Juni semua; iklan Jul-Sep), mulai Oktober dari marketplace. Penjualan Jul-Sep sudah dari file marketplace sejak 9 Nov. Jangan usulkan mengunduh ulang periode sebelum Oktober.
- 27 Nov (disetujui user): 6 file 18 Nov salah toko dipindah (TikTok 1881 dan Lazada ke `Ads\Smartpro`; 4 file lain ke `E-commerce Data\_Salah folder 27 Nov`); Income Shopee Okt UC dan Lazada UC 1-31 Okt disalin dari Downloads ke Drive. Cek ulang: 0 file salah toko. Kampanye TikTok 1837152461746177 terbukti milik Otoprotection (biaya harian Okt cocok dengan BigSeller toko itu 26/31 hari, total beda 1%); `merchant_statement_profit_loss_...` = laporan TikTok Undercover Okt.

## Unduh iklan Shopee dan TikTok lewat Claude in Chrome (30 Nov - 2 Des)
- Hasil: file iklan Shopee (Data Keseluruhan, Shop+, Rincian) dan TikTok (Product data per kampanye) untuk 4 toko sudah lengkap 1 Okt - 1 Des di Drive. Masih kurang: laporan iklan **Lazada** (Smartpro 23-26 Nov dan 1 Des; Undercover 17-21 Nov, 26, 28, 30 Nov, 1 Des) karena Lazada Seller Center belum login di profil Chrome mana pun (login tidak boleh diisi Claude). Penjualan November (Order/Income/Onhold) belum diunduh. **Diselesaikan 2 Des, lihat bagian di bawah.**
- Profil Chrome (deviceId Claude in Chrome tetap, nama "Browser N" berganti): Undercover b7c711c4, Smartpro 9ffc61bc, Otoprotection aa0555ec, Otonation e81216bb; 5b9870e3 profil lain (bukan toko).
- TikTok: `seller-id.tokopedia.com/ads-creation/dashboard?...&reporting_level=2&campaign_id=<id>`, tab Produk, pilih tanggal 1 hari, Ekspor > Diagregasi. Menu bergeser tiap ada riwayat ekspor, cek posisi. Kampanye: UC 1840233946721393 dan 1881995424867714; Smartpro 1854373158164497 dan 1881805369878546; Otoprotection 1837152461746177.
- Insiden: klik koordinat tanpa cek di Otonation membuka panel "Voucher Spesial Toko" (ada tombol Konfirmasi ubah target ROAS). Ditutup lewat Tutup, tidak ada yang dikonfirmasi; Riwayat Pengaturan Iklan hari itu kosong. Sejak itu tiap klik unduh diawali cek elementFromPoint = tombol baris laporan yang dituju.
- Peringatan akun yang terlihat (tidak disentuh): Smartprotection Shopee **saldo iklan Rp0, semua iklan dijeda** (2 Des); Smartprotection TikTok ada **tagihan iklan belum dibayar IDR20.475** (30 Nov); Otoprotection TikTok saldo makin menipis.

## Iklan Lazada, penjualan November lewat Chrome, dashboard v21 (2 Des)
- Lazada sudah login (profil Undercover dan Smartpro). Laporan iklan Lazada: Seller Center > Promosi Berbayar > Laporan > Promosi Max > Rincian > tab Produk Promosi > pilih tanggal > Unduh (`YYYY-MM-DD--YYYY-MM-DDHH_MM.xlsx`, ReportType Promoted Product, toko di `Seller Info`). Jangan pakai Unduh di tampilan "Solusi Di Platform" (isinya Storewide Overview). Hasil: iklan Lazada Undercover lengkap 1 Okt-1 Des, Smartpro 27 Okt-1 Des. Cek isi semua file iklan 4 toko: 0 tanggal kurang, 0 file salah toko.
- Penjualan November (1-30 Nov) diunduh untuk 4 toko dan disalin ke `Sales\<toko>` (akhiran " (n)" dibuang, tanpa menimpa): Shopee Order.all semua toko; TikTok Semua pesanan + income + Onhold untuk Undercover, Smartpro, Otoprotection; Lazada pesanan + income untuk Undercover (5 pesanan) dan Smartpro (15 pesanan). Toko tiap file dipastikan dari isi (kecocokan nama produk dan ID pesanan dengan file Okt), bukan dari nama file.
- Cara unduh. Shopee pesanan: Pesanan Saya > Ekspor > Download Semua Pesanan, periode 1-30 Nov. TikTok pesanan: URL order dengan filter `time_order_created[]` > Ekspor > Excel. TikTok income: Keuangan > Transaksi tab Selesai > Unduh > rentang 1-30 Nov > Ekspor > Riwayat ekspor > Unduh (kadang klik dua kali); Onhold: tab "Untuk Dibayar", sama. Lazada pesanan: Pesanan > Atur Periode 1-30 Nov > Ekspor > Export All > OK (unduh otomatis, nama hex). Lazada income: Keuangan > Pendapatan Saya > Detail Pendapatan, rentang 1-30 Nov > Unduh > Detail pesanan (excel) > "Download Result File" di Riwayat Ekspor (nama `S...xlsx`).
- (Diselesaikan siang 2 Des, lihat bagian berikutnya.) **Income Shopee November belum ada.** Halaman Keuangan > Penghasilan Saya meminta verifikasi password Shopee di tiap profil; password tidak boleh diisi Claude. Akibatnya uang cair Shopee November (dan Okt yang cair di November) masih estimasi memakai rasio pesanan cair. Langkah user: verifikasi password, unduh "Income Sudah Dilepas" November untuk 4 toko, taruh di `Sales\<toko>`, lalu ekspor ulang dashboard.
- Skrip: `tools\margin_all.py` kini membaca semua file Onhold TikTok (urut tua ke baru, file terbaru menang per pesanan; dulu hanya satu file terbaru). `tools\dashboard_export.py` memakai teks pelacak sesuai `--end` (Jul-Nov, celah Income Shopee November).
- Dashboard v21 (artifact `LPAmvucR6uaSEVGvQADh66`): penjualan sampai 30 Nov, iklan sampai 1 Des. Omzet net penjual (harga setelah diskon penjual dan refund): Okt Rp1.480,8 jt, Nov Rp1.421,8 jt (-4%). November per toko-marketplace (jt): UC Shopee 987,3; UC TikTok 299,8; UC Lazada 0,4; Smartpro Shopee 40,1; Smartpro TikTok 32,0; Smartpro Lazada 4,1; Otoprotection Shopee 24,0; Otoprotection TikTok 17,8; Otonation Shopee 16,3. Angka Shopee November belum final sampai Income November masuk.

## Income Shopee November masuk (2 Des, dashboard v22)
- User memverifikasi password Shopee di keempat profil; Claude tidak mengisi password. Income diunduh lewat Keuangan > Penghasilan Saya > tab Sudah Dilepas. Trik: URL `https://seller.shopee.co.id/portal/finance/income?type=2&dateRange=2026110120261130` langsung mengatur rentang 1-30 Nov. Tunggu data tabel termuat dulu (klik Export terlalu cepat tidak membuat laporan), klik Export, tunggu status "Sedang Diproses" jadi tombol Download (Undercover butuh sekitar 1,5 menit, toko kecil beberapa detik). Popover "Laporan Terakhir" dibuka lewat ikon di kanan tombol Export (klik bergantian buka/tutup); klik Download pada baris `Income.sudah dilepas.id.20261101_20261130.xlsx`.
- Disalin ke `Sales\<toko>` menurut `Username (Penjual)` di sheet Summary (akhiran " (n)" dibuang): Undercover 2.796 order (Rp690,6 jt), Smartpro 130 (Rp31,9 jt), Otoprotection 56 (Rp15,9 jt), Otonation 44 (Rp11,56 jt; sama dengan "Bulan ini" di Shopee). Dana dilepas sampai 29-30 Nov; pelepasan 1-2 Des belum masuk file, jadi pesanan itu tetap estimasi.
- Dashboard v22: pelacak Shopee "Dana cair" Lengkap, baris "November" Lengkap. Uang masuk November (jt, estimasi = pesanan belum cair): UC Shopee 695,8 (143,5 estimasi; 2.196 dari 2.744 pesanan cair); UC TikTok 215,7 (49,3); Smartpro Shopee 30,2 (5,9); Smartpro TikTok 25,1 (13,0); Otoprotection Shopee 19,2 (6,2); Otoprotection TikTok 14,1 (3,1); Otonation Shopee 11,8 (2,4). Rasio Juni (BigSeller) kini dihitung dari Jul-Nov. Angka Okt Shopee sedikit bergeser karena Income November memuat refund pesanan Oktober.
- Sisa estimasi akan final setelah dana cair: unduh Income Shopee (Sudah Dilepas) Des awal Januari, serta Onhold dan income TikTok, income Lazada.

## Iklan Lazada masuk dashboard (2 Des, dashboard v23)
- `tools\manual_to_data.py` punya `scan_lazada_ads(root)`: membaca laporan Promosi Max > Rincian > Produk Promosi (sheet "Adgroup"; baris header memuat Seller Info, CreateTime, Duration; tabel mulai di baris dengan sel pertama "Tanggal"). Kolom dipakai: Impresi, Klik, Order Toko, Unit Terjual Toko, Pendapatan Toko, Pengeluaran. Toko dikenali dari Seller Info (salah folder diberi peringatan). Per hari dipilih laporan terbaru yang dibuat SETELAH hari itu berakhir (laporan di hari yang sama masih parsial; contoh UC 27 Okt Rp467.996 parsial vs Rp473.083 final). Hari dalam rentang Duration tanpa baris = 0.
- `dashboard_export.py`: cabang iklan Lazada mengisi vektor `[imp, klik, order, unit, gmv, biaya]` per kombinasi/hari; `hasAds=True, adsKind="lazada"`. Sebelum laporan pertama dihitung Rp0 (tidak ada sumber): UC sebelum 1 Okt, Smartpro sebelum 27 Okt (kampanye dibuat 26 Okt). Pelacak: baris "Iklan sebelum laporan pertama" berstatus Sebagian, "Iklan November" Lengkap bila tanpa celah.
- Frontend: `adsKind` menerima "lazada"; label "Shopee, TikTok and Lazada Ads", CPC "(Shopee, Lazada)", catatan tabel Ads "hanya tersedia untuk Shopee Ads dan Lazada Ads", ITEM_EN "Ads before first report" dan "Lazada Ads".
- Biaya iklan Lazada: November UC Rp176.678 (46,1% dari net sales Lazada UC), Smartpro Rp516.223 (ROAS platform 10,0x, ROAS riil 7,9x); Oktober UC Rp473.083, Smartpro Rp41 rb. Total iklan semua toko Nov Rp132,24 jt; Contribution Margin Nov Rp177 jt (Revenue Rp1,44 M, Net Sales Rp1,41 M, Gross Profit Rp706 jt); "Data complete" 55/67.
- Catatan: CPC agregat membagi total biaya iklan (termasuk TikTok) dengan klik (Shopee + Lazada saja), jadi angkanya terlalu tinggi (sudah ada sebelumnya).
- Opsional: unduh laporan iklan Lazada Jul-Sep (UC) dan sebelum 27 Okt (Smartpro) bila ingin baris "Iklan sebelum laporan pertama" jadi Lengkap.

## Revenue memuat pembatalan pembeli, CPC/CPM/CR tanpa TikTok (2 Des, dashboard v24)
- Revenue memuat pembatalan pembeli (permintaan user): Revenue = Net Sales + retur + pembatalan penjual + pembatalan pembeli. Baris baru "Buyer Cancellations" di P&L (sebelum Seller Cancellations) mengurangkannya lagi, jadi Net Sales tidak berubah. Hanya pesanan yang sudah dibayar yang dihitung (belum dibayar tidak). November: Revenue Rp1.507,66 jt = Net Rp1.412,08 jt + batal pembeli Rp68,23 jt (185 pesanan; Undercover Shopee Rp59,7 jt) + batal penjual Rp15,07 jt (38 pesanan) + retur Rp12,28 jt. Tambahan +4,7% dibanding definisi lama (Rp1.439,4 jt). Kode: `CancelAgg.buyerValue` di `margin.ts`, `plOf` di `app-dashboard-shell.tsx`, Monthly P&L di `views.tsx`. Data di `margin_all.py` tidak berubah (kategori "Buyer cancellation (excluded)" sudah menyimpan nilainya).
- CPC, CPM, CR di baris total dan KPI kini hanya dari platform yang punya impresi/klik (Shopee, Lazada): `AdsAgg.trafficCost` dan `trafficConv` (biaya dan order iklan dari kombinasi dengan traffic). Sebelumnya biaya dan order TikTok ikut dibagi klik Shopee+Lazada, jadi terlalu tinggi. November: CPC Rp1.886 jadi Rp1.370; CPM Rp73.790 jadi Rp53.596; CR 6,0% jadi 4,52%. Angka per toko tidak berubah. Label KPI "CPC (Shopee, Lazada)" dengan keterangan.
- Cek TikTok (2 Des, profil Undercover, Seller Center > Pemasaran > Iklan Toko): tabel kampanye GMV Max (23 kolom pilihan) dan ekspor "Product data" TIDAK punya impresi/klik/CPC (hanya Biaya, Biaya bersih, Pesanan SKU, Pendapatan kotor, ROI, dll). Tab "Materi iklan" (level kreatif) punya Impresi iklan produk, Jumlah klik, Tingkat klik, Rasio konversi; belum dipakai karena belum terbukti totalnya sama dengan total kampanye dan butuh ekspor baru per toko. Opsi untuk nanti.

## Belum lengkap (per 5 Nov)
- Logo Undercover untuk dashboard.
- Otoprotection Shopee: file iklan Shop+ 2–31 Okt (Rp50.000 di 1 Okt, jadi memang jalan).
- TikTok Onhold untuk Smartpro dan Otoprotection (estimasi memakai rasio).
- Tab Pending Shopee (opsional), file Income November untuk finalisasi, penjualan 1 Nov semua toko.
- Koreksi 27 Nov: file iklan Lazada **ada** (Undercover dan Smartprotection), yaitu xlsx bernama `YYYY-MM-DD--YYYY-MM-DDHH_MM.xlsx` (ReportType Promoted Product, toko dibaca dari `Seller Info`). Belum dibaca converter; dashboard belum punya blok iklan Lazada.

## Tindak lanjut
- [ ] Jalankan ulang margin setelah income November dan iklan Shop+ Otoprotection lengkap, lalu publish ulang dashboard React.
- [ ] Skrip di `Documents\Undercover\tools` dan `dashboard-app` belum di git/Drive — pertimbangkan dipindah ke `Undercover-Repo`.

## Selisih asumsi sheet harga vs biaya riil (5 Nov, malam)
- Sheet `Detail Harga Terbaru HPP 12%` memasang tumpukan biaya ±57% dari harga (iklan 7,5, admin 10,45, GOE 5,5, promo XTRA 6,5, SPaylater 2,5, affiliate 8, event toko 5,5, **PPN 11%**) dan menyisakan margin 5% (Avanza: harga Rp479.094, cair Rp206.250, HPP Rp182.500). Riil Undercover Shopee Okt: admin 10,4, GOE 5,4, promo 6,9, pembayaran 1,8, affiliate rata-rata 1,6 (aktif di 41% pesanan), voucher/koin 0,65, PPh 22 0,5, iklan 7,9, refund 0,9 → ±37%. Selisih ±20 poin = affiliate penuh, event toko, PPN.
- Analisa diskon dihitung dari harga jual riil di e-commerce saat ini (rata-rata Okt, setelah diskon penjual ±3,7%), bukan dari harga di sheet. **User memutuskan: abaikan baris PPN 11% di sheet** (jangan dipotong; 5 Nov).
- Rekonsiliasi: tumpukan biaya sheet tanpa PPN = ±46% (termasuk iklan 7,5%), memakai affiliate 8% dan event toko 5,5% di setiap pesanan. Di harga riil margin = ±5,7% (6 dan 5 pcs) dan ±4,2% (4 pcs), ruang diskon ≈ 0–1%: asal batas "5%" user. Dengan biaya riil rata-rata (±37%) margin ±14–15%, ruang ±14%. Pesanan yang benar-benar menyentuh tumpukan sheet <1%.

## Ruang diskon khusus Reguler polos (6 Nov)
- Skrip `tools\discount_reguler.py` (loader kini membawa kolom variasi: `vars`). Reguler polos = tanpa awalan Epic/Elite/Warrior/Strip, tanpa motor/Exclusive/Premium/Custom. Undercover Okt: Shopee 1.805 pesanan, TikTok 451.
- Shopee: harga rata-rata Rp322–434rb, margin setelah iklan 14,1–15,7%; diskon maks (margin 5%) 12,1% (HPP 158.667), 13,9% (182.500), 14,1% (218.250) pada biaya riil; dengan semua potongan aktif −0,8 s/d −3,1% (harga harus naik); dengan tumpukan sheet tanpa PPN −3 s/d −5%. TikTok: 15,1 / 16,0 / 17,5% normal, 10,5 / 11,4 / 13,0% semua aktif.
- Harga list riil di data Okt: Avanza dan Innova Rp385.000, Brio Rp332.000, Fortuner Rp457.000; harga terjual rata-rata Avanza Shopee Rp371.142 (margin setelah iklan 14,6%, uang cair ±Rp263rb). User menyebut harga awal Avanza seharusnya ±Rp332rb: belum dikonfirmasi (kemungkinan harga baru atau keliru dengan Brio). Jika Avanza Rp332rb: margin setelah iklan ±7,6% Shopee, ±8,9% TikTok biaya riil; −2,4% Shopee bila potongan penuh. Lantai harga Avanza (margin 5%): Shopee Rp319rb normal / Rp375rb semua aktif; TikTok Rp313rb / Rp330rb.
- Sheet user (cair Rp206.250 untuk Avanza) adalah model kasus buruk pada harga Rp479rb, bukan angka yang terjadi di pesanan nyata.
- Dikonfirmasi user (6 Nov): harga list Avanza Reguler = Rp385.000 (Rp332rb itu Brio). Skenario Avanza Rp332rb di atas tidak berlaku; hasil Reguler polos dengan data Okt tetap dipakai.

## Varian Strip dan skenario HPP +11% (6 Nov)
- Strip (user): HPP + Rp21.000, Alphard + Rp27.000, HiAce + Rp31.000. Diterapkan lewat `line_hpp()` di `tools\margin_all.py` untuk nama variasi berawalan "Strip" (dipakai juga `dashboard_export.py`). Varian Strip hanya muncul di Otoprotection dan Otonation (Okt: ±17 + 5 pesanan); Jun–Sep (BigSeller) tidak membawa nama variasi sehingga tidak disesuaikan. Dampak margin sebelum iklan: Otoprotection Shopee −Rp147rb, Otoprotection TikTok −Rp210rb, Otonation Shopee −Rp126rb. Epic/Elite/Warrior masih tanpa HPP.
- "HPP 11%" dari user ditafsirkan dua cara dan dihitung dua-duanya (`discount_reguler.py --hpp-mult 1.11` dan `--margin 0.11`). HPP ×1,11 (Reguler polos, Okt): Avanza Shopee margin setelah iklan 9,2% (dari 14,6%), diskon maks 5,8% (HPP 6 pcs 4,0%); TikTok Avanza 12,7%, diskon maks 8,1%; semua potongan aktif Shopee −10,5% (harga harus naik), TikTok +3,2%. Target margin 11%: Shopee diskon maks 3,4–5,6%, TikTok 7,0–9,6%.
- Koreksi tafsiran (6 Nov): "HPP 11%" dari user = **user berencana membayar PPN 11%** (bukan HPP naik). Skrip `discount_reguler.py --ppn 0.11` (11% dari harga, seperti sheet) dan `--ppn 0.0991` (11/111, harga sudah termasuk PPN). Reguler polos Okt, margin setelah iklan dan PPN: Shopee Avanza 3,6% / 4,7%, Brio 2,7% / 3,8%; TikTok Avanza 7,0% / 8,1%, Brio 4,7% / 5,8%. Ruang diskon (margin 5%, termasuk refund): Shopee HPP 182.500 −3,1% / −1,1% (harga harus naik), 158.667 −5,2% / −3,2%; TikTok 182.500 0% / +1,8%, 158.667 −1,0% / +0,8%. Menghapus diskon penjual rata-rata Shopee (3,1%) ≈ mengembalikan margin ke ±5–6%. Belum dihitung: PPN masukan dari pembelian kain (bila ada faktur pajak, PPN bersih ±6% bukan ±10–11%).

## Epic/Elite/Warrior = Strip (6 Nov, malam)
- User: Epic, Elite, Warrior sama dengan Strip → HPP = Reguler polos + Rp21rb (Alphard +27rb, HiAce +31rb). `line_hpp()` di `tools\margin_all.py` kini menambah untuk variasi berawalan Strip/Epic/Elite/Warrior/Warior. Koreksi: sebelumnya varian itu (dalam produk berjudul Reguler) dihitung dengan HPP polos, bukan "tanpa HPP". Dampak margin Okt setelah iklan: Undercover Shopee 154,9 → 145,1 jt, Undercover TikTok 53,9 → 50,5 jt, Smartpro Shopee 3,98 → 3,47 jt, Smartpro TikTok 2,22 → 2,19 jt; Otoprotection TikTok 4,96 jt, Otonation 1,23 jt (varian Strip sudah dihitung sebelumnya).
- `discount_reguler.py` kini default semua varian mobil (pakai `line_hpp`), `--plain-only` untuk polos saja. Hasil semua varian ≈ polos: Shopee diskon maks 12,1–15,0%, TikTok 10,4–17,8% normal; dengan PPN 11% dari harga Shopee margin setelah iklan dan PPN Avanza 3,6%, Brio 2,9%; TikTok Avanza 6,9%, Brio 5,0%. Dashboard v8 diterbitkan dengan HPP ini (tanpa PPN).
- Dokumen yang masih kurang (per 6 Nov): Onhold TikTok Okt (Smartpro, Otoprotection), iklan Shop+ 2–31 Okt Otoprotection Shopee, tab Pending Shopee (opsional; Undercover 606 pesanan), income November, data November semua toko, data riil Jun–Sep, HPP Exclusive/Premium dan model di luar daftar, file logo.

## Saldo yang disarankan tetap di e-commerce (6 Nov)
- Data Okt per toko×marketplace (iklan/hari rata-rata, P95, maks; refund maks per minggu), skrip ad-hoc `scratchpad\cash.py`. Iklan P95/hari: UC Shopee Rp3,9 jt (maks 6,5 jt), UC TikTok 1,0 jt, Smartpro Shopee 0,40 jt, Smartpro TikTok 0,11 jt, Otopro Shopee 0,08 jt (data Shop+ kurang), Otopro TikTok 0,17 jt, Otonation Shopee 0,11 jt. Refund maks/minggu: UC Shopee 3,1 jt, UC TikTok 2,2 jt, lainnya 0.
- Rumus saran: iklan 3 hari × P95 (hemat) atau 7 hari (aman) + cadangan refund 1,5 × maks mingguan + bantalan Rp1 jt (selisih ongkir/denda). Hemat ≈ UC Shopee 17 jt, UC TikTok 6,5 jt, Smartpro Shopee 2,5 jt, Smartpro TikTok 1,5 jt, Otopro Shopee 1,5 jt, Otopro TikTok 1,5 jt, Otonation 1,5 jt (total ±32 jt); aman ±55 jt. Saat 11.11 naikkan cadangan iklan ×2. Dana belum cair besar (UC Shopee ±156 jt, UC TikTok ±58 jt) memang tidak bisa ditarik. Alasan suspend: tidak bisa dipastikan; sarankan tanya Seller Support.

## Pembaruan data 7 Nov
- Masuk sejak 5 Nov: Onhold TikTok Okt untuk Smartpro dan Otoprotection (6 Nov), Shop+ Otoprotection Shopee kini 24/31 hari Okt (kurang 5 Okt, 13–15 Okt, 23–25 Okt) dan 1–3 Nov. Dashboard v9 diterbitkan dengan data ini.
- Iklan terakhir per toko (cek 7 Nov): Undercover dan Smartpro (Shopee dan TikTok) 1 Nov; Otonation Shopee 2 Nov; Otoprotection Shopee 4 Nov (Data Keseluruhan) dan 5 Nov (Iklan Produk Otomatis), Shop+ 3 Nov; Otoprotection TikTok 3 Nov. Hanya Otoprotection yang tampak otomatis. Data sales November sengaja belum ada (ditarik tiap awal bulan).
- Masih kurang: Shop+ Otoprotection Shopee tanggal di atas (margin setelah iklan toko itu belum bisa dihitung), iklan Nov per toko, tab Pending Shopee (opsional), income November, data riil Jun–Sep, HPP Exclusive/Premium/Custom, logo.

## Cek data 9 Nov dan margin Jun–Sep
- Data baru sejak 7 Nov: iklan Undercover Shopee (Data Keseluruhan, Iklan Produk Otomatis, Shop+) dan TikTok sampai 6 Nov. Lainnya tidak berubah: Smartpro iklan 1 Nov; Otonation 2 Nov; Otoprotection Shopee 4/5 Nov (Shop+ 3 Nov), TikTok 3 Nov. Tidak ada file sales/income baru (folder Sales hanya berisi Okt).
- Jun–Sep **tidak punya data uang cair riil**: uang masuk = Pendapatan Kotor × rasio uang masuk Okt per toko (Undercover Shopee 71,6%, TikTok 74,1%, Smartpro Shopee 76,6%, dll.; total ±72,7%). Iklan Jun–Sep dari data iklan BigSeller. HPP dari nama produk BigSeller.
- Margin setelah iklan per bulan (estimasi, dashboard): Jun 89,5 jt (6,4% dari pendapatan 1.407 jt), Jul 108,9 jt (6,3%), Agu 163,1 jt (9,0%), Sep 238,5 jt (14,4%), Okt 211,6 jt (14,2%). HPP/pendapatan turun dari 61% (Jun) ke 50% (Okt): belum dijelaskan (kemungkinan bauran produk/harga/pemetaan nama); perlu diperiksa sebelum dipercaya. Untuk angka riil perlu Income Shopee/TikTok Jun–Sep.

## Harga motor diterapkan ke file upload (13 Nov)
- Pembulatan keputusan user: Regular Rp196.000, Strip Rp206.000 (+10rb); Jumbo (harga lama ≥Rp200rb) Rp235.000 (234.930 dibulatkan, asumsi) dan Jumbo Strip Rp245.000. Hanya produk "Cover Motor ... Reguler" tier R/S di toko Undercover; Premium (330/240/220rb) tidak diubah.
- File: Shopee UA 2 file (1.427 baris) + TikTok UA 1 file (1.368 baris) di `Documents\Undercover Siap Upload` (no. 5-7), dari export 13 Nov. Lazada UA tidak punya produk motor. Diskon penjual 10% diatur manual di Seller Center. Belum diupload per 13 Nov.
- Koreksi 13 Nov: Jumbo (harga lama ≥Rp200rb) TIDAK diubah, hanya Reguler Rp196rb dan Strip Rp206rb. File diperkecil: Shopee 577 + 280 baris, TikTok 861 baris.
- Koreksi final 13 Nov: Jumbo minimal Rp235.000 (Rp230rb naik jadi 235rb, yang sudah ≥235rb/240rb tetap). File: Shopee 1.122 + 305 baris, TikTok 1.368 baris.

## Campaign TikTok Gajian Sale Nov & 12.12 (dicek 16 Nov, toko Undercover)
- Co-Funded Voucher: voucher untuk pembeli 10-35%, ditanggung platform 40% / penjual 60% (biaya efektif penjual 6-21% harga; tingkat 25% untuk pesanan ≥Rp300rb = 15%, 30% untuk ≥Rp500rb = 18%). Aktif 25 Nov-13 Des 07.00; pendaftaran sampai 13 Des; harga yang disubmit tetap aktif di luar campaign. Syarat harga: ≤ harga 30 hari terakhir (Special Link: ≤ harga terendah 7 hari).
- Ada juga Flash Sale Pasti 50% (diskon 20-50% "ditanggung TikTok Shop") yang belum dibaca syaratnya.
- Perkiraan Avanza Rp385rb tanpa diskon penjual: voucher 25% -> biaya penjual ±Rp58rb, margin setelah iklan ±8%; dengan diskon penjual 7% tambahan ±4%.

### Koreksi 16 Nov: Undercover TikTok ikut Growth Xtra Program Super (XBP), jadi tanggungan voucher lebih kecil
- Program saya: **Growth Xtra Program Super** (disetujui sejak 9 Des 2025; biaya layanan mulai 2%, maks Rp100rb per pesanan, voucher GXP dari TikTok Shop, bisa digabung voucher produk), plus PayLater 0% 11.11. Kategori Otomotif GXP biasa 3,5%.
- Campaign Gajian Sale: versi **[XBP] Co-Funded Voucher = platform 65% / penjual 35%** (status "Diundang", belum didaftarkan produk); versi biasa platform 40% / penjual 60%. Biaya penjual XBP: voucher 20% = 7%, 25% = 8,75% (pesanan ≥Rp300rb, maks Rp105rb), 30% = 10,5%, 35% hari puncak = 12,25%.
- Perkiraan Avanza Rp385rb (biaya riil TikTok ±26% tanpa iklan, iklan Rp28rb): tanpa diskon sendiri margin setelah iklan ±12,9%; diskon sendiri 7% ±8,7%; 10% ±6,8%. Saran: ikut versi XBP, diskon sendiri 5-7%. Syarat harga: ≤ harga terendah 7 hari (Special Link) / 30 hari (Co-Funded).

### Special Link TikTok (campaign ID 7691233037536544519, dicek 16 Nov)
- Undercover sudah mendaftarkan **100 produk cover motor**, semua "Sedang ditinjau". Harga eceran Rp196-206rb / Rp235rb (harga baru sudah tayang di TikTok), harga campaign 5% di bawahnya: Rp186.200 / Rp195.700 / Rp223.250.
- Gratis tanpa biaya tambahan; penjual XBP dapat dukungan voucher platform hingga 20% (non-XBP 6%). Syarat harga: ≤ harga terendah 7 hari (L7D). Kunci harga: 25 Nov-1 Des dan 1-13 Des sampai 07.00.
- Margin setelah iklan (biaya riil TikTok 33,6% incl iklan 7,6%): Regular Rp186,2rb ±13,7%, Strip Rp195,7rb ±16,3%, Jumbo Rp223,25rb ±13,6%. Di diskon 10% (Rp176,4rb) ±10,8%.

## Iklan Shopee Undercover, cek langsung 16 Nov (7 hari terakhir, 9-15 Nov)
- Total: biaya iklan Rp22,06 jt, penjualan iklan Rp281 jt, ROAS 12,74 (ACOS ±7,85%), 773 pesanan, CTR 3,76%. Semua iklan aktif jenis GMV Max ROAS; 35 iklan berbelanja = Rp16,1 jt (73% biaya). Jenis manual/Exclusive/Premium tidak berbelanja.
- Target ROAS yang dipasang 15-20, ROAS nyata 11-13 (35 dari 35 di bawah target) -> diagnosis "ROAS Rendah" dan pembatasan volume. Impas 4,6x, target laba 10% 8,5x: ruang besar. Saran: turunkan target bertahap ke ±10-12x.
- Saldo iklan hanya Rp41.859 vs belanja ±Rp2,05 jt/hari (peringatan "saldo hampir habis") -> isi saldo / isi otomatis. Brio dan Avanza (belanja terbesar) bertanda "Penurunan Jumlah Pesanan".


## Koreksi HPP strip dari sheet STRIP 1 (19 Nov 2026)
- Sumber kolom `HPP` sheet STRIP 1 (`DATA UC HPP Top 100 Terlaris.xlsx`): strip = HPP polos + **Rp20.000** (sebelumnya Rp21.000 dari user 6 Nov; sheet strip memakai komponen lain Rp14rb vs polos Rp15rb), Alphard +**Rp26.000** (sebelumnya 27rb), HiAce +Rp31.000 (tetap). STRIP 2 diabaikan (keputusan user). Aturan ringkas di [[feedback-undercover-hpp-strip-premium]].
- `tools\margin_all.py`: `STRIP_ADD` = 20000 / Alphard 26000 / HiAce 31000; `line_hpp()` tidak lagi menambah untuk label Motor (HPP motor Strip = Regular).
- Celah diperbaiki: `tools\discount_capacity.py` dan `tools\fee_margin.py` memakai `hpp[lab]` (tanpa strip); kini `m.line_hpp(lab, variasi, hpp)`. `discount_reguler.py` hanya diubah teks (Rp21rb -> Rp20rb). `dashboard_export.py` sudah memakai `line_hpp` (otomatis ikut; baris 181 jalur data BigSeller Jan-Jun tanpa nama variasi tetap polos).
- Dampak Undercover Okt (fee_margin): margin sebelum iklan Shopee 22,6% -> 21,8%, TikTok 25,4% -> 24,4%; setelah iklan Shopee 14,8% -> 13,9%, TikTok 17,3% -> 16,3%. `discount_capacity` kini memisahkan kelompok HPP strip (202.500, 178.667, 238.250, dst.). Contoh Shopee HPP 182.500: diskon maks normal 15,6% -> 14,0%, semua potongan aktif 1,5% -> -0,4%.
- Dashboard dan artifact yang dibangun dari `margin_all`/`dashboard_export` sebelum 19 Nov masih memakai angka lama; jalankan ulang saat dashboard berikutnya dibangun. Folder `tools` bukan git, jadi tidak ada commit repo.

## Shopee Live (SMS Live) Undercover, 20 Nov
- Aturan resmi (dibaca 20 Nov): Harga Spesial Live hanya aktif selama sesi live dan berakhir saat live selesai; tidak bisa dipasang pada produk yang sedang ikut promosi lain di periode sama; maks 50 produk. Shopee **tidak menyebut** apakah harga live masuk "harga terendah 30 hari" (dasar VIP) -> belum terverifikasi. Live XTRA: biaya 2% (toko ikut Promo XTRA) maks Rp20rb per produk untuk pesanan dari live; bulan pertama SMS gratis biaya Live XTRA. Paket SMS Live: Basic 2 jam/hari Rp70rb/jam (±Rp4,2 jt/bulan), live mulai tgl 1 bila daftar tgl 11-26; kontrak 30 hari, perpanjang otomatis (berhenti sebelum tgl 26).
- Sampel 5: Brio Reguler Abu-abu, Innova Reguler Hitam, Avanza Reguler Hijau Army (warna Okt: Abu 46%, Hitam 30%, Hijau Army 10%), Brio Exclusive, Innova Exclusive. Harga live: Reguler ±10% dari Harga Awal (Rp299rb / Rp346rb), Exclusive ±12% (Rp1,038 jt / Rp1,057 jt).
- Laba per pcs live (biaya riil tanpa iklan 29% + Live XTRA 2%): Brio Rp299rb ±15,9%, Avanza/Innova Rp346rb ±16,3%, sebelum biaya paket SMS (Rp4,2 jt/bulan dibagi jumlah pesanan live).
- Cek aturan lagi (20 Nov): FAQ Shopee Live hanya menyebut harga kembali normal setelah live dan Voucher Live bisa dipakai di live berikutnya selama masih berlaku; tidak ada aturan harga terendah. Flash Sale Toko Saya: harga harus lebih murah dari harga terendah 7 hari "kecuali dari harga di Flash Sale dan promo Shopee" -> Shopee memang mengecualikan sebagian harga promo, tapi Harga Spesial Live tidak disebut di artikel mana pun. Status: belum terverifikasi.
- Rincian laba live Avanza Rp346rb: biaya marketplace riil 29% Rp100,3rb + Live XTRA 2% Rp6,9rb + HPP Rp182,5rb -> sisa Rp56,3rb (16,3%) = laba kontribusi sebelum paket SMS Live (Rp4,2 jt/bulan Basic), ongkir sampel, dan biaya tetap toko. Impas paket ±75 pcs live/bulan; 100 pcs -> ±Rp14rb/pcs (4%), 200 pcs -> ±Rp35rb (10%).
- Koreksi user 20 Nov: biaya paket SMS Live Rp2,1 jt/bulan, tanpa biaya tetap lain. Laba kontribusi live Avanza Rp346rb Rp56,3rb/pcs; ROAS impas Iklan Live ±6,1x. Dengan iklan live: ROAS 8x Rp13rb (3,8%), 10x Rp21,7rb (6,3%), 15x Rp33,2rb (9,6%). Impas paket Rp2,1 jt: tanpa iklan ±38 pcs/bulan, ROAS 15x ±64, 10x ±97, 8x ±162.
- Gaya teks form (dari koreksi user): "Tersedia untuk seluruh model mobil & Custom semua bentuk mobil", warna basic disebut lengkap, motif strip = strip warna hitam di tengah; tidak menulis klaim awet 1/3 tahun; Reguler diarahkan ke Exclusive (bukan Premium) untuk outdoor.
- Keputusan user 20 Nov (live harian 2 bulan, risiko harga terendah 30 hari): Harga Spesial Live 7% dari Harga Awal untuk 5 sampel (Brio Rp308.800, Innova/Avanza Rp358.000, Brio Ex Rp1.097.400, Innova Ex Rp1.116.900) + Voucher Live toko 3% maks Rp30rb min Rp300rb kuota 20/sesi. Periode voucher belum diisi.
- Jam pesanan Undercover Shopee Jul-Okt (14.061 pesanan): rata 09-21; jendela 2 jam terbaik 10-12 (12,3%) dan 18-20 (11,7%); 19-21 11,6%. Hari tertinggi Sabtu, lalu Minggu; Kamis/Jumat terendah. Data jam trafik/pengunjung belum ada.
- Sampel ke-6 (20 Nov): Brio Reguler motif strip Elite Abu Gen 2 (strip terlaris ke-2 Jul-Okt; Elite Abu terlaris di Brio 47 pcs; stok 59), harga live Rp348.800 (7% dari Rp375.000). Voucher live 3% maks Rp10rb. Form final: `9 Shopee UA - Form SMS Pre-live (6 sampel).xlsx`.

### Paket "Guncang 12.12" TikTok Undercover (dicek 28 Nov, menu Program > Daftar program)
- Tidak ada campaign/program bernama "Shop Tab" (dicari di Campaign & Program). Yang mirip: manfaat **"[Tokopedia] Megatab"** (Campaign Landing Page) di paket Guncang 12.12.
- Periode 1-12 Des 2026, pendaftaran tutup ±30 Nov. Manfaat sama di semua varian: voucher platform, IG Story Tokopedia, banner homepage/search/feedcard, label campaign, carousel, Megatab, traffic support, Brand Rush Hour (berdasar ranking GMV). Semua eksposur di **Tokopedia**, bukan aplikasi TikTok.
- Varian: Lite = komisi 6% per pesanan Tokopedia (min Rp18.500, maks Rp18,5 jt, ditagih 21 hari setelah campaign); Essential Fixed Rp6.125.000 (diskon dari 7,5 jt); Essential+ Fixed Rp18.000.000.
- Hitungan historis (28 Nov): TikTok UC (BigSeller 5216444, termasuk Tokopedia) 1-12 Okt Rp123 jt, 1-12 Nov Rp137 jt. Porsi Tokopedia terakhir diketahui 38,7% unit (Jan-Jun 2026) -> Tokopedia 12 hari ±Rp50-55 jt, jauh di bawah titik impas Essential vs Lite (Rp102 jt). Komisi 6% kena SEMUA pesanan Tokopedia periode itu (bukan hanya tambahan): Lite ±Rp3,2 jt dari omzet dasar saja; dengan margin ±13% setelah iklan, perlu tambahan omzet Tokopedia ±Rp45 jt (naik ±85%) baru impas. Saran: lewati, atau Lite saja kalau yakin.
- Istilah "Shop Tab" (agency): tab Shop/Toko di aplikasi TikTok (etalase belanja), salah satu sumber trafik selain LIVE dan video; di Analitik = trafik "kartu produk". "Campaign Shop Tab" = campaign/promo yang tampil di tab itu (flash sale, voucher co-funded, Mega Deals), bukan livestreaming.
- Koreksi saran 28 Nov: Co-Funded XBP TIDAK mewajibkan diskon sendiri (syaratnya hanya harga <= harga 30 hari). Diskon sendiri 5-7% hanya memotong margin (12,9% -> ±8,7% untuk Avanza Rp385rb). Saran baru: ikut XBP tanpa diskon tambahan. Porsi tanggungan XBP = platform 65% / penjual 35% (bukan 70/30).
- Campaign untuk TikTok + Tokopedia sekaligus (nama "TikTok Shop & Tokopedia"): [XBP] Co-Funded Voucher & Co-Funded Voucher. Tokopedia saja: paket Guncang 12.12, Flash Sale Serba 11rb, Flash Sale Pasti 50%. TikTok saja: [TTS] Mall Mega Deals.
- Dicek ulang 28 Nov di Seller Center (sub-campaign [XBP] Co-Funded, ID 7685436018073585415): tanggungan 65/35 benar; voucher 25% maks Rp300rb (pesanan >=Rp300rb), batas tanggungan penjual Rp105rb. Syarat harga campaign: <= harga ritel, < harga diskon penjual yang aktif, <= harga yang dibayar pembeli 30 hari terakhir (tidak termasuk diskon TikTok selain Flash Sale), dan "kompetitif dibanding platform lain" (ditinjau platform). Jadi diskon sendiri TIDAK wajib secara aturan, tapi harga tidak boleh di atas harga termurah 30 hari & harus bersaing dengan Shopee. Harga campaign tetap berlaku di luar periode sampai produk ditarik.
- Margin Avanza Rp385rb (HPP 182,5rb, biaya TikTok 26% + iklan 7,6%, konservatif: biaya dari harga penuh): tanpa campaign 19,0%; XBP voucher 25% 10,2%; Guncang 6% saja 13,0%; XBP + Guncang 4,2%.
- Penumpukan (dicek 28 Nov): Guncang bukan promo harga, tapi paket eksposur berbayar. Aturan komisi: 6% x jumlah pesanan toko di **Tokopedia** selama 1-12 Des (min Rp18.500, maks Rp18,5 jt), tidak melihat promo/voucher apa yang dipakai -> pesanan Tokopedia yang memakai voucher XBP tetap kena 6%. Pesanan di aplikasi TikTok tidak kena. Paket Lite hanya 4 manfaat (beberapa Prime Assets bertanda tidak termasuk).
- Istilah resmi di Seller Center (Campaign > Aturan penggabungan > Proyeksi harga): "Tab Toko dan pencarian" vs "LIVE dan video pendek" = yang agency sebut "Shop Tab".

### Paket "Gajian Sale Desember 2026 | JOINT Paket Kampanye" (dicek 28 Nov, ID 7680443520083052295)
- Periode 21-23 Des 2026 (3 hari), beli sebelum 14 Des 10.00. Komisi dikenakan per pesanan di **Tokopedia DAN TikTok Shop** (beda dari Guncang yang hanya Tokopedia).
- Ruby 5,5% (min komisi Rp100,6 jt, maks Rp362,3 jt) - satu-satunya yang dapat manfaat "TikTok Shop Tab" (banner utama, banner pusat pesanan, kartu feed, popup). Silver 5% min Rp30,6 jt; Bronze 5% min Rp8,75 jt; Saver 5% min Rp2,625 jt (maks Rp140,9 jt). Silver/Bronze/Saver: Shop Tab TIDAK termasuk, hanya halaman kampanye H5 (rekomendasi algo, carousel, voucher carousel, brand terpilih), voucher platform, boost LIVE/video, aset Tokopedia (label "Bonus").
- Omzet UC TikTok+Tokopedia ±Rp10-11 jt/hari -> 3 hari ±Rp31-34 jt -> 5% = ±Rp1,6 jt < min Saver Rp2,6 jt (efektif ±8%). Omzet minimal agar minimum = 5%: Saver Rp52,5 jt, Bronze Rp175 jt, Silver Rp612 jt, Ruby Rp1,83 M. Saran: lewati; kalau mau coba, hanya Saver.
- KOREKSI 28 Nov: voucher XBP Co-Funded milik main campaign "Gajian Sale November & 12.12" (penjualan resmi 25 Nov - 13 Des 07.00); tanggal sub-campaign s/d 31 Des hanya rentang teknis, voucher aktif hanya di periode campaign. Jadi XBP TIDAK tumpang tindih dengan paket JOINT 21-23 Des (belum ada campaign Gajian Sale Desember di daftar). Margin Avanza paket JOINT tanpa XBP: 12,7% (komisi 5%) / ±9,7% (kena minimum Saver); affiliate -3,7 poin. Yang tumpang tindih dengan XBP hanya Guncang 12.12 (1-12 Des, Tokopedia). Co-funded lain yang berjalan: Growth Xtra Special Deal Program (10-20%, sejak 28 Apr), LIVE Festival Q3 (5-50%, s/d 31 Des) - status pendaftaran UC belum dicek.

- **2026-11-28 - Paket JOINT tier Ruby (5,5%, minimum Rp100,6jt, maks Rp362,3jt, 21-23 Des):** omzet UC normal 3 hari sekitar Rp31,5jt, jadi biaya minimum sekitar 320% omzet dan rugi sekitar Rp95jt. Balik modal (margin historis 17,7%) butuh omzet sekitar Rp568jt per 3 hari (sekitar Rp190jt/hari, 18x normal). Komisi baru murni 5,5% di omzet >= Rp1,83 M. Kesimpulan: tidak layak; maksimal Saver (butuh tambahan omzet sekitar Rp15jt untuk menutup biaya).

## Peta campaign TikTok/Tokopedia untuk UC (dicek 2026-11-28, Seller Center)
**Sudah ikut (25 campaign, 8.920 produk):** Mall Mega Deals TTS Tier 1 (20) + Tier 2&3 (904), Tokopedia Mall Mega Deals Tier 3 (1.131), Voucher Boost (298), Flash Sale reguler TikTok & Tokopedia (subsidi s/d 15%), Brands Crazy Deals General Link (174), Special Link (150, s/d 26 Des), [XBP] Co-Funded Voucher 25 Sep-31 Des (80 produk disetujui), PayLater 11.11 (toko), Flashsale Channel 2027 (19).
**GMV mega campaign 2026 (dasbor Performa campaign tahunan):** Gajian Maret & 4.4 (9 Feb-6 Apr, Ramadan) Rp648,7jt = ±11,4jt/hari; Maret & 4.4 (25 Mar-6 Apr) Rp169,8jt = ±13jt/hari; Aug & 9.9 Rp167,1jt = ±8,8jt/hari; May & 6.6 Rp85,5jt = ±6,1jt/hari; Nov & 12.12 (3 hari pertama) Rp24,4jt = ±8,1jt/hari. Total mega 2026 Rp2,75 M / 9.004 pesanan. Pelajaran: mega campaign tidak menaikkan omzet jauh di atas normal (±10jt/hari); musim Ramadan/mudik yang paling besar.
**Terbuka & layak dicoba:** Brands Crazy Deals Brand of the Day / Brands Super Sale link (diskon 6-12% ditanggung TikTok, daftar <=33 hari), Super Flash Sale lock stock (3-15% ditanggung TikTok), Tokopedia Cart Booster (voucher 12% co-fund, porsi penjual belum dicek), Weekend Sale, New Customer Offer (Tokopedia saja, pembeli baru, harga campaign harus < harga diskon penjual; ada exposure homepage).
**Lewati:** Flash Sale Serba 11rb / Pasti 50% (diskon terlalu dalam), LIVE Festival (UC tidak live), Guncang 12.12, JOINT Ruby. Paket Ramadan Ekstra Seru 2027 (beli s/d 25 Jan 2027) layak dihitung karena Ramadan musim terbaik.
**Belum pasti:** [XBP] Co-Funded Voucher yang SUDAH diikuti berstatus 25 Sep-31 Des 2026 -> mungkin masih aktif 21-23 Des (bertentangan dengan koreksi sebelumnya bahwa XBP selesai 13 Des; yang selesai 13 Des adalah sub-campaign XBP Gajian Nov & 12.12). Cek di Kelola.

## Detail campaign TikTok/Tokopedia (dicek 2026-11-28)
Link: https://seller-id.tokopedia.com/promotion/campaign/detail/<ID>
- **Brands Super Sale link** (7576904831256839952): Tokopedia saja; diskon 6-12% ditanggung TikTok; tayang 10-12 & 19-21 tiap hari; harga <= harga terendah dibayar 30 hari (L30D); stok campaign >= 50. Paling layak.
- **Brand of the Day link** (7576903684601218817): sama, tapi hanya untuk brand pemenang/terpilih.
- **Tokopedia Cart Booster** (7685727122731796231): voucher 12% maks Rp40rb (min belanja Rp120rb); platform 30% / penjual 70%, tanggungan penjual maks Rp28rb (sekitar 7-8% harga cover mobil); harga campaign < harga diskon penjual. Sampai 2028.
- **Weekend Sale** (7597763631224358657): Tokopedia saja, Sabtu-Minggu, harga <= L30D DAN <= harga terendah di platform online lain (Shopee).
- **Super Flash Sale lock stock** (7559846362313967376): 3-15% ditanggung TikTok, stok dikunci (saran >=50), harga < harga diskon penjual dan syarat "kurang dari 25% dari L30D" -> terlalu dalam. Lewati.
- **New Customer Offer** (7665292334422148865): Tokopedia saja, pembeli baru sekali pakai; harga < harga diskon penjual; TIDAK dihitung riwayat harga campaign; exposure homepage.
- **Voucher Boost** (7678903026850629393, sub Gajian Nov & 12.12): gratis; produk DIDAFTARKAN OTOMATIS oleh TikTok Shop (298 produk) dengan harga = L30D; harga dikunci hanya 25 Nov-1 Des 07.00 dan 1-13 Des 07.00; voucher platform s/d 20% untuk penjual XBP. Kalau daftar di beberapa link, harga terendah yang aktif. TEMUAN: 62 produk motor dikunci Rp110-130rb (harga jual 196-206rb sejak 13 Nov) dan 46 produk mobil Reguler 3-42% di bawah harga eceran (28 di antaranya >=20%, mis. HiAce 583->337rb, Vellfire 460->317rb).
- **XBP yang sudah terdaftar** (7685436018073585415, 80 produk) = sub-campaign XBP Gajian Nov & 12.12 yang sama; rentang 25 Sep-31 Des hanya tanggal sistem, voucher aktif 25 Nov-13 Des. Koreksi 28 Nov ("mungkin aktif 21-23 Des") DIBATALKAN: XBP tidak bertumpuk dengan JOINT Desember.
- **Aturan L30D**: diskon penjual/harga campaign yang dibayar pembeli menjadi batas atas harga campaign berikutnya selama 30 hari (diskon yang ditanggung TikTok tidak dihitung, kecuali Flash Sale).

## Ruang diskon penjual Exclusive (2026-11-30, SEMENTARA - HPP belum dikonfirmasi)
- Sumber HPP: GSheet "[Cover Mobil] Produk dan Price" (ID 1xn65KPwe5xs4sSroDoMkv_E3X2oQANDHj71KhDAAi1Y, diubah 14 Mei 2026): Exclusive Brio G2 588rb, Vios G3 660rb, Innova G2/G3 720rb, Fortuner 728rb. Premium Avanza 400rb. HPP Reguler di sheet itu usang (Avanza 108,8rb vs terkini 182,5rb), jadi HPP Exclusive bisa saja juga sudah naik.
- Asumsi biaya + iklan 33,6% (historis TikTok Okt; batas komisi per item untuk barang mahal belum diperhitungkan).
- Harga coret: Vios 1.163rb, Fortuner 1.206rb (Voucher Boost); Brio ~1.180rb, Innova ~1.201rb (turunan dari harga live Shopee 20 Nov, diskon ~12%).
- Margin pada diskon 0/5/10%: Brio 16,6/13,9/11,0; Vios 9,7/6,7/3,3; Innova 6,5/3,3/-0,2; Fortuner 6,0/2,9/-0,7. Diskon maks untuk margin 5%: Brio ~18%, Vios ~7%, Innova ~2%, Fortuner ~1%.
- Saran: mobil kecil 5-10%, sedang maks 5%, besar 0%.

## Exclusive di campaign co-funded TikTok (2026-11-30, HPP belum dikonfirmasi)
- Tier XBP (ID 7685436018073585415), penjual 35%: 10% (s/d 1-1,2jt); 20% maks 250rb (tanggungan 87,5rb); 25% maks 300rb (105rb); 30% maks 500rb min 500rb (175rb); 35% maks 1jt min 1,8jt (peak day). Untuk 1 pcs Exclusive ±1,2jt: 25% = 105rb (8,75%), 30% = ±126rb (10,5%). Cart Booster = 28rb (±2,4%).
- Margin tanpa diskon penjual (biaya + iklan 33,6%): tanpa campaign / Cart Booster / XBP 25% / XBP 30% -> Brio 16,6/14,2/7,8/6,1; Vios 9,7/7,2/0,9/-0,9; Innova 6,5/4,2/-2,3/-4,1; Fortuner 6,0/3,7/-2,7/-4,5.
- TEMUAN: di XBP 80 produk UC ada 3 Exclusive berstatus Disetujui: Pajero Sport (harga campaign 1.212rb), Fortuner (1.205rb), Innova (1.200rb) -> rugi di voucher 25-30% menurut asumsi ini. Saran: tarik ketiganya (belum dilakukan; keputusan user).
- Catatan: teks detail sub-campaign masih menulis periode voucher lama (23-29 Okt, 2-12 Nov), sedangkan campaign induk 25 Nov-13 Des.

## KOREKSI 2026-11-30: HPP Exclusive = Rp500rb (menggantikan dua bagian Exclusive di atas)
- HPP kasar dari user Rp500rb/pcs, lihat [[feedback-undercover-hpp-strip-premium]]. Angka 588-728rb (sheet Mei) TIDAK dipakai; kesimpulan "mobil besar rugi / tarik 3 Exclusive dari XBP" DICABUT.
- Biaya + iklan 33,6%, tanpa affiliate (-3,7 poin). Margin tanpa campaign / Cart Booster / XBP 25% / XBP 30%: harga 1.009rb 16,8/14,1/8,1/6,3; 1.163rb 23,4/21,0/14,7/12,9; 1.200rb 24,7/22,4/16,0/14,2; 1.212rb 25,1/22,8/16,5/14,6.
- Diskon penjual maks (margin 5%) tanpa voucher: 1.009rb ±19%, 1.163rb ±30%, 1.200rb ±32%; bersamaan XBP 30%: ±2%, ±15%, ±18%.

## 2026-12-03: porsi biaya aktual SP & OP (Shopee)
Tanpa voucher: SP Okt 38,1% / Nov 42,5%; OP Okt 30,7% / Nov 29,7% (sheet harga: 37,25%). Pembeda terbesar: iklan (SP 19%), affiliate dan SPayLater jauh di bawah asumsi. Tabel: [[project-undercover-harga-referensi]].

## Batas diskon motor Undercover, margin minimal 5% (2026-12-08)
- Harga: dasar 196rb, strip 206rb, Jumbo 235rb / Jumbo strip 245rb; HPP 99.083 / 118.944.
- Terburuk (biaya sheet 40,95% termasuk iklan + affiliate 8%): 6,5 / 11,0 / 6,4 / 10,2%. Dengan Event Toko (42,95%): 2,9 / 7,6 / 2,8 / 6,7%.
- Biaya riil: Shopee (34,3%) 16,7 / 20,8 / 16,6 / 20,0%; TikTok (33,6%) 17,7 / 21,7 / 17,6 / 20,9%.
- Saran: dasar dan Jumbo 6%, strip 10%, tanpa voucher/flash sale tambahan. Keputusan 12 Nov (diskon 10%) di kasus terburuk hanya margin 2,9% untuk dasar.
- Voucher co-funded di TikTok mengurangi ruang: XBP 20% -> diskon maks ~7%; Cart Booster -> ~4,5%.
- Belum dicek: apakah produk motor masih terkunci 110-130rb di Voucher Boost UC s/d 13 Des (browser saat itu login Smartprotection). Di 110rb rugi ~24%.

- **2026-12-08 cek Voucher Boost UC:** 197 produk motor Terjadwal; 195 di diskon 6% (didaftarkan Penjual), Ducati Diavel Reguler 230rb (2%), Premium Ninja ZX-6R 330rb (0%). Tidak ada lagi harga 110-130rb yang aktif (1 produk lama berstatus Berakhir). Total campaign 430 produk (349 Terjadwal).
