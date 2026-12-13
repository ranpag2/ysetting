# adapters

Kontrak dan aturan bersama untuk crate `ysettings-adapters`. Dokumen per adapter hanya memuat hal khusus untuk target itu.

## 1. Daftar adapter
|||||
|---|---|---|---|
| adapter | dokumen | kode | target |
| fontconfig | `fontconfig.md` | `crates/adapters/src/fontconfig.rs` | fontconfig |
| gtk | `gtk.md` | `crates/adapters/src/gtk.rs` | GTK 3, GTK 4, aplikasi libadwaita |
| qt | `qt.md` | `crates/adapters/src/qt.rs` | Qt 6 lewat platform theme `qt6ct` |

## 2. Kontrak umum
- input: tipe kategori yang sudah divalidasi; `validate()` dipanggil lagi sebelum menulis
- semua fungsi file menerima `config_home` / direktori dasar sebagai parameter
- tidak membaca environment; `Environment` dibangun oleh titik masuk
- definisi `apply`, `ApplyReport`, `TargetResult`, `Target` (satu kali di sini, adapter hanya merujuk)
- kegagalan satu target tidak menghentikan target lain

## 3. Dua pola menulis file
- A. File milik modul (ditimpa penuh, ada komentar penanda): `fonts.conf`, `ysetting-gtk.css`, `colors/ysetting.conf`, `ysetting.qss`
- B. File milik user (merge, bukan timpa): `settings.ini`, `qt6ct.conf`, blok terkelola di `gtk.css`
- aturan merge: key terkelola saja, komentar dan section lain utuh, duplikat dibuang, idempoten
- tulis atomik dan hanya bila isi berubah

## 4. Keamanan teks
- rujuk `model.md §4.1`
- tabel escape per format: INI, CSS, XML, QSettings
- penolakan newline dan karakter kontrol: satu kali di sini

## 5. Deteksi runtime
- pola: runtime ada → tulis; tidak ada → dilewati dan dilaporkan, bukan error
- cara deteksi library di direktori standar

## 6. Nilai efektif dan konflik
- urutan baca umum: sistem → file user → kanonik → default
- peringatan untuk UI vs perubahan config kanonik
- keputusan yang harus ditulis eksplisit: kapan sistem menang atas kanonik (lihat konflik dengan `model.md §1`)
- Saat memuat, nilai efektif dari sistem menggantikan config kanonik. Alasannya, user bisa mengubah pengaturan di luar ysetting, sehingga sumber kebenaran adalah kondisi sistem saat ini. Adapter hanya melaporkan perbedaan ke UI.

## 7. Discovery
- urutan direktori XDG, nama sama → yang pertama menang, `Hidden=true`
- hasil: daftar `{ nama, path, ... }`

## 8. Kegagalan umum
Tabel: kasus | perilaku.
- file tidak terbaca atau bukan UTF-8 → error target itu, tidak ditimpa
- symlink → resolve path dulu, lalu rename atomik
- nilai tidak valid ketika tulis → ditolak validasi

## 9. Batas FFI dan pengujian
- wrapper di `ffi/`, trait di atasnya agar bisa dipalsukan (rujuk `conventions.md §4`)
- pengujian umum: property test merge (idempoten, key terkelola satu kali, baris user tidak hilang), folder sementara, fake trait
- test yang butuh library asli: `#[ignore]`

## 10. Template dokumen adapter baru
Urutan bagian baku, supaya nomor § konsisten di semua adapter:
1. Mekanisme target
2. Pemetaan field
3. Membaca dari sistem (deteksi, nilai efektif, discovery)
4. Menerapkan
5. Kegagalan khusus
6. Antarmuka kode
7. Pengujian khusus
8. Informasi tambahan

## 11. Ketergantungan antar adapter
- `FontSpec` / `parse_pango`: di `fontconfig.rs`, dipakai `gtk.rs` dan `qt.rs`