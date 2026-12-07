---
name: project-undercover-banner-1212-dekorasi-toko
description: Pasang banner campaign 12.12 di Dekorasi Toko semua marketplace (7 Des 2026): status per toko, cara kerja Shopee Seller Centre, jebakan, dan sisa pekerjaan
type: project
tags: [project, undercover, dekorasi-toko, banner, shopee, lazada, tiktok, 12-12]
updated: 2026-12-07
---

# Banner 12.12 di Dekorasi Toko (mulai 7 Des 2026)

## Aturan dari user
- Pakai layout dekorasi yang sudah ada, **jangan buat layout baru**.
- Banner toko lama **jangan diganti/dihapus**. Banner campaign = komponen **Banner Toko baru di atas** (seperti layout UC / Undercover Autocare).
- Rekomendasi layout/desain: konsultasikan dulu, kecuali perubahannya kecil (user: "nanti sekalian dikonfirmasi aja kalau tidak banyak perubahan layout, kecuali ada inisiatif dari kamu").
- Kerjakan semua: Shopee **Aplikasi dan Situs**, TikTok (termasuk Tokopedia), Lazada.
- Shopee Otonation login-nya ada di **profil Chrome "otonation"** (belum dicek; Browser 1/5 di Claude in Chrome tidak login).
- Tayang: untuk Shopee SP Aplikasi user bilang **biarkan tayang**; Situs SP user menyetujui simpan ke draft yang sedang tayang.

## File banner
- Asli (3600x1798): `C:\Users\OWNER\Downloads\*12.12.jpg` (UA, SP, OP, OT) - jangan diubah.
- Versi upload (2000x1000, JPG, <2 MB): `C:\Users\OWNER\Documents\Undercover\Banner 12.12 (2000px)\` (dibuat dengan ffmpeg `scale=2000:1000:flags=lanczos`). Batas Shopee: rasio 2:1, maks 2 MB, maks 2000x2000 px.

## Status per toko (7 Des 2026)
| Toko | Aplikasi | Situs |
|---|---|---|
| Shopee Smartprotection | SELESAI, tayang (draft "REVIEW 12.12 - belum tayang") | SELESAI, disimpan ke draft yang sedang tayang |
| Shopee Undercover Autocare | belum (user bilang sudah punya layout acuan UC; cek) | belum |
| Shopee OTO Protection | belum (Browser 2) | belum |
| Shopee Otonation | belum (profil Chrome otonation) | belum |
| Lazada SP, UA | belum; cek fitur dekorasi & ukuran banner | - |
| TikTok SP, UA, OP | belum; cek fitur dekorasi & ukuran | - |

## Cara kerja Shopee Seller Centre (Dekorasi Toko)
- Menu: Toko > Dekorasi Toko (`seller.shopee.co.id/portal/decoration/?tab=homepage`; tab Situs: `tab=pc-homepage`). Draft Aplikasi dan Situs terpisah.
- Komponen "Banner Toko" (maks 10). Urutan atas terkunci: Latar Belakang, Voucher, Flash Sale, Kamu Mungkin Suka, Hadiah Toko tidak bisa dilewati; banner baru paling atas = tepat setelah komponen itu (di atas Satu Foto/banner lama).
- **Drag-and-drop dari palette gagal dengan klik biasa/left_click_drag.** Yang berhasil: `javascript_tool` kirim DragEvent (dragstart di elemen palette -> dragenter/dragover bertahap -> drop pada elemen di titik target -> dragend) dengan `DataTransfer` baru; elemen palette = `span` kelas `component-name-info-content` bernama "Banner Toko" (naik ke `li`). Koordinat CSS = koordinat screenshot x `innerWidth/958` (skala 1.5 di sesi ini).
- Upload gambar: klik kotak "Upload Foto atau Video", lalu `find` "file-input (hidden)" dan `file_upload` dengan path JPG. Dialog crop 2:1 -> Konfirmasi (area 2000x1000 penuh). Lalu **Simpan** di panel, lalu Simpan/atau cek status.
- **JEBAKAN: menyimpan draft yang sedang "Ditampilkan" langsung mengubah toko live.** Draft hasil Duplikat ("REVIEW 12.12") ternyata langsung berstatus Ditampilkan, sehingga banner SP Aplikasi tayang tanpa sengaja (user menerima). Cek kolom Status di daftar draft setelah setiap simpan.
- Insiden: Simpan panel di draft live SP sempat menyimpan banner ke draft yang tampil; dihapus & disimpan ulang, lalu draft "Dekorasi Toko Saat Ini" (07-12 09:46) kembali ke isi asli (status Belum Ditampilkan).

## Peta browser Claude in Chrome (device)
Browser 2 = Shopee OP + TikTok; Browser 3 = Shopee SP + Lazada + TikTok; Browser 4 = Shopee UA + Lazada + TikTok; Browser 1 & 5 tidak login (Otonation ada di profil Chrome otonation). Verifikasi identitas toko (nama di pojok kanan atas) sebelum edit. Tab/akses bisa berubah antar sesi.

## Sisa pekerjaan
1. Shopee UA, OP, OT (Aplikasi + Situs): tambah Banner Toko baru di posisi teratas dengan banner 2000px masing-masing.
2. Lazada (SP, UA) dan TikTok (SP, UA, OP): cek menu dekorasi, ukuran banner yang diminta, lalu pasang.
3. Catat ke vault setelah selesai; pastikan penamaan banner sesuai toko (UA/SP/OP/OT).
4. Bila banner dipasang di draft live, laporkan ke user toko mana yang jadi tayang.

Terkait: [[toko-dan-id-bigseller]], [[project-undercover-overview]].
