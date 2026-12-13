# model.md

Dokumen ini mendefinisikan **data** yang dikelola aplikasi: bentuk, nilai default, dan aturan validasinya. Cara data ini diterapkan ke sistem (GTK, Qt, WM, dst.) tidak dibahas di sini; lihat dokumen per module di `module/`.

## 1. Prinsip

1. **Satu sumber kebenaran.** Seluruh pengaturan yang dikelola aplikasi disimpan di satu file config kanonik. File milik aplikasi lain (mis. `settings.ini`) adalah **turunan** yang dihasilkan dari model ini, bukan sumber.
2. **Model bebas dari target.** Nama field dan tipe tidak mengacu pada format GTK, Qt, atau compositor tertentu. Penerjemahan dilakukan adapter `module/adapters/index.md`.
3. **Selalu valid.** Config yang berhasil dimuat atau disimpan sudah lolos `validate()`. Kode di luar `core` boleh mengandalkan ini.
4. **Toleran terhadap file yang tidak lengkap.** Field yang hilang diisi default, sehingga menambah field baru tidak merusak file lama.
5. **Satu modul, satu topik.** Tiap file di `crates/core/src/config/` memiliki satu tipe config, satu tabel TOML dengan nama yang sama dengan file, dan `validate()` sendiri.

## 2. Lokasi dan format

| Hal | Nilai |
|---|---|
| File | `$XDG_CONFIG_HOME/ysetting/config.toml` (fallback `$HOME/.config/ysetting/config.toml`) |
| Format | TOML |
| Nama folder aplikasi | konstanta `APP_NAME = "ysetting"` di `settings_core` |
| Nilai awal bawaan | `data/defaults/default_settings.toml` |
| Penulisan | atomik (`fsutil::write_atomic`: file sementara, fsync, rename) |

`config_home` (folder dasar) selalu bisa diganti lewat parameter, sehingga model dapat dimuat/disimpan di lokasi lain untuk keperluan test.

## 3. Struktur

### 3.1 Modul dan tabel

| Modul (`config/`) | Tabel TOML | Tipe Rust | Cakupan |
|---|---|---|---|
| `color.rs` | `[color]` | `ColorConfig` | color scheme, color_theme |
| `color.rs` | `[color_palette]` | `ColorPaletteConfig` | [PLANNED] |
| `fonts.rs` | `[fonts]` | `FontsConfig` | font ui (sans), dokumen (sans-serif), dan monospace; antialiasing, hinting, rendering, subpiksel |
| `icons.rs` | `[icons]` | `IconsConfig` | tema ikon; tema cursor, ukuran, dan kedip |
| `application_style.rs` | `[application_style]` | `ApplicationStyleConfig` | widget style, window decoration style |
| `mod.rs` | (root) | `Config` | menggabungkan semua tabel; muat/simpan; lokasi file |

Tabel TOML berada di tingkat atas file, bukan di bawah tabel induk.

### 3.2 Contoh file dan nilai default

```toml
[color]
color_scheme = "light"
color_theme = "Adwaita"

[fonts]
font = "Adwaita Sans 11"
document_font = "Adwaita Sans 12"
monospace_font = "Adwaita Mono 11"
font_antialiasing = "grayscale"
font_hinting = "slight"
font_rendering = "automatic"
font_sub_pixel = "rgb"

[icons]
icon_theme = "Adwaita"
cursor_theme = "Adwaita"
cursor_size = 24
cursor_blink = true
cursor_blink_time = 1200
cursor_blink_timeout = 10

[application_style]
widget_style = "Adwaita"
window_decoration_style = "Adwaita"

[color_palette]
# [PLANNED]
```

### 3.3 Tipe Rust (`crates/core/src/config/`)

```rust
// mod.rs
#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct Config {
    pub color: ColorConfig,
    pub fonts: FontsConfig,
    pub icons: IconsConfig,
    pub application_style: ApplicationStyleConfig,
}

// color.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum ColorScheme { Light, Dark }

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct ColorConfig {
    pub color_scheme: ColorScheme,
    pub color_theme: String,
}

// fonts.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontAntialiasing { Grayscale, Rgba, None }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontHinting { Full, Medium, Slight, None }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontRendering { Automatic, Manual }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontSubPixel { Rgb, Bgr, Vrgb, Vbgr, None }

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct FontsConfig {
    pub font: String,
    pub document_font: String,
    pub monospace_font: String,
    pub font_antialiasing: FontAntialiasing,
    pub font_hinting: FontHinting,
    pub font_rendering: FontRendering,
    pub font_sub_pixel: FontSubPixel,
}

// icons.rs
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct IconsConfig {
    pub icon_theme: String,
    pub cursor_theme: String,
    pub cursor_size: u32,
    pub cursor_blink: bool,
    pub cursor_blink_time: u16,
    pub cursor_blink_timeout: u32,
}

// application_style.rs
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct ApplicationStyleConfig {
    pub widget_style: String,
    pub window_decoration_style: String,
}
```

Setiap tipe kategori mengimplementasikan `Default` dan `validate(&self) -> Result<()>`.

## 4. Validasi

`Config::validate()` memanggil `validate()` tiap kategori. Validasi dijalankan:
- setelah memuat file (`load_from`),
- sebelum menyimpan (`save_to`),
- sebelum menerapkan ke target mana pun (setiap adapter memanggilnya lagi).

Kegagalan selalu berupa `Error::InvalidValue { field, reason }`; tidak ada `panic`. Nama `field` adalah nama field persis seperti di tabel §4.

### 4.1 Aturan teks

Berlaku untuk semua field bertipe `String`. Aturannya diterapkan seragam lewat satu fungsi validasi bersama, bukan disalin per modul.

| Aturan | Alasan |
|---|---|
| Maksimal 255 byte | membatasi ukuran dan permukaan input |
| Tidak boleh mengandung karakter kontrol (`char::is_control`, termasuk `\n`, `\r`, `\t`, NUL) | nilai ini akhirnya ditulis ke format berbasis baris (INI dan sejenisnya); newline dapat menyisipkan key lain (injeksi) |

Aturan ini adalah syarat keamanan, bukan sekadar kerapian. Field teks baru yang nilainya akan ditulis ke file lain **wajib** memakai aturan yang sama.

### 4.2 Aturan numerik

| Field | Rentang |
|---|---|
| `icons.cursor_size` | 8 ≤ n ≤ 128 |
| `icons.cursor_blink_time` | 100 ≤ n ≤ 2500 |
| `icons.cursor_blink_timeout` | 1 ≤ n ≤ 2147483647 |

Aturan:

- Semua rentang ditegakkan oleh `validate()`.
- Memperlebar atau mempersempit rentang adalah perubahan validasi (lihat §8: memperketat validasi dapat membuat file lama gagal dimuat).

### 4.3 Field enum

`ColorScheme`, `FontAntialiasing`, `FontHinting`, `FontRendering`, dan `FontRgbaOrder` tidak punya aturan di `validate()`: nilai di luar daftar varian sudah ditolak saat membaca TOML (menghasilkan `Error::Parse`, lihat §5). Daftar nilai valid ada di §3.

## 5. Perilaku muat dan simpan

| Situasi | Hasil Tulis | Hasil Baca |
|---|---|---|
| File config tidak ada | `Config::default()`; bukan error | = |
| File ada, sebagian field/tabel hilang | field/tabel yang hilang diisi default | = |
| Field kosong | isi default | isi default |
| Key atau tabel yang tidak dikenal (termasuk key salah nama) | diabaikan | = |
| TOML tidak valid, atau tipe/nilai enum salah (mis. `color_scheme = "biru"`) | `Error::Parse { field, reason }` | Ubah ke default lalu tulis |
| Angka di luar jangkauan `u32` atau di luar rentang aturan | `Error::InvalidValue { field, reason }` | Ubah ke default lalu tulis |
| TOML valid tapi melanggar aturan lain | `Error::InvalidValue { field, reason }` | Ubah ke default lalu tulis |
| Gagal baca/tulis file | `Error::Io { path, source }` | Timpa dengan default |

`save_to` menulis seluruh model (`toml::to_string_pretty`) dan menimpa file kanonik secara atomik. Tidak ada tulis sebagian: file lama tetap utuh bila proses gagal di tengah.

## 6. Nilai default

Default didefinisikan di dua tempat yang **harus identik**:
1. `impl Default` pada tiap tipe kategori (kode).
2. `data/defaults/default_settings.toml` (data), isinya persis contoh di §3.2.

Test `shipped_defaults_file_matches_code_defaults` memastikan keduanya sama. Mengubah salah satu tanpa yang lain membuat test gagal.

## 7. Aturan mengubah model

| Perubahan | Dampak ke file config user lama | Cara aman |
|---|---|---|
| Memindahkan field ke tabel lain | field lama diabaikan | pindah field lama ke tabel lain |
| Mengganti nama field/varian, atau mengubah tipe | field lama diabaikan | pertahankan nama lama dengan `#[serde(alias = "...")]` |
| Menghapus field | field lama diabaikan | aman  |
| Memperketat validasi | file lama yang melanggar akan gagal dimuat | ubah nilai lama ke default |

Checklist menambah field:

1. Tentukan modul yang tepat berdasarkan cakupannya (§3.1). Bila belum ada modul yang cocok, buat file baru di `config/` dengan tabel bernama sama.
2. Tambahkan field di struct modul dengan tipe yang cocok.
3. Tentukan default; perbarui `impl Default` **dan** `data/defaults/default_settings.toml`.
4. Tambahkan aturan di `validate()` modul itu.
5. Tambahkan test untuk nilai tidak valid dan nilai batas.
6. Perbarui tabel/field di §3 (bila ada modul baru) ini.

## 8. Kontrak yang bergantung pada model ini

- Setiap adapter menerima tipe kategori yang relevan (mis. `&ColorConfig`, `&IconsConfig`) yang sudah divalidasi, dan memanggil `validate()` lagi sebelum menulis ke target.
- Model tidak menyimpan rahasia (password, token). Data semacam itu tidak boleh ditambahkan ke file config kanonik.
