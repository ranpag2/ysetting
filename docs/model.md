# model.md

Dokumen ini mendefinisikan **data** yang dikelola aplikasi: bentuk, nilai default, dan aturan validasinya. Cara data ini diterapkan ke sistem (GTK, Qt, WM, dst.) tidak dibahas di sini; lihat dokumen per adapter di `module/adapters/index.md`.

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
| Nama folder aplikasi | konstanta `APP_NAME = "ysetting"` di `ysettings_core` |
| Nilai awal bawaan | `data/defaults/default_settings.toml` |
| Penulisan | atomik (`fsutil::write_atomic`: file sementara, fsync, rename) |

`config_home` (folder dasar) selalu bisa diganti lewat parameter, sehingga model dapat dimuat/disimpan di lokasi lain untuk keperluan test.

## 3. Struktur

### 3.1 Modul dan tabel

| Modul (`config/`) | Tabel TOML | Tipe Rust | Cakupan |
|---|---|---|---|
| `theme.rs` | `[theme]` | `ThemeConfig` | color scheme, theme |
| `theme.rs` | `[color_palette]` | `ColorPaletteConfig` | [PLANNED] |
| `fonts.rs` | `[fonts]` | `FontsConfig` | font ui (sans), dokumen (serif), dan monospace, masing-masing berupa daftar famili berkoma + ukuran; fallback global (famili tambahan untuk semua font); antialiasing, hinting, rendering, subpiksel |
| `icons.rs` | `[icons]` | `IconsConfig` | tema ikon; tema cursor, ukuran, dan kedip |
| `mod.rs` | (root) | `Config` | menggabungkan semua tabel; muat/simpan; lokasi file |

Tabel TOML berada di tingkat atas file, bukan di bawah tabel induk.

### 3.2 Contoh file dan nilai default

```toml
[theme]
color_scheme = "light"
gtk_theme = "Adwaita"
qt_style = "Fusion"

[fonts]
font = "Adwaita Sans 11"
document_font = "Adwaita Sans 12"
monospace_font = "Adwaita Mono 11"
font_fallback_global = "Noto Fonts Emoji"
font_antialias = "grayscale"
font_hinting = "slight"
font_rendering = "automatic"
font_sub_pixel = "rgb"
font_lcd_filter = "none"

[icons]
icon_theme = "Adwaita"
cursor_theme = "Adwaita"
cursor_size = 24
cursor_blink = true
cursor_blink_time = 1200
cursor_blink_timeout = 10

[color_palette]
# [PLANNED]
```

### 3.3 Tipe Rust (`crates/core/src/config/`)

```rust
// mod.rs
#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct Config {
    pub theme: ThemeConfig,
    pub fonts: FontsConfig,
    pub icons: IconsConfig,
}

// theme.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum ColorScheme { Light, Dark }

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct ThemeConfig {
    pub color_scheme: ColorScheme,
    pub gtk_theme: String,
    pub qt_style: String,
}

// fonts.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontAntialias { Grayscale, Rgba, None }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontHinting { Full, Medium, Slight, None }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontRendering { Automatic, Manual }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontSubPixel { Rgb, Bgr, Vrgb, Vbgr, None }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum FontLcdFilter { Default, Legacy, Light, None }

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct FontsConfig {
    pub font: String,                  // "Famili[, Famili...] Ukuran"
    pub document_font: String,
    pub monospace_font: String,
    pub font_fallback_global: String,  // "Famili[, Famili...]" (boleh kosong)
    pub font_antialias: FontAntialias,
    pub font_hinting: FontHinting,
    pub font_rendering: FontRendering,
    pub font_sub_pixel: FontSubPixel,
    pub font_lcd_filter: FontLcdFilter,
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
```

Setiap tipe kategori mengimplementasikan `Default` dan `validate(&self) -> Result<()>`.

## 4. Validasi

`Config::validate()` memanggil `validate()` tiap kategori. Validasi dijalankan:
- setelah memuat file (`load_from`),
- sebelum menyimpan (`save_to`),
- sebelum menerapkan ke target mana pun (setiap adapter memanggilnya lagi).

Kegagalan selalu berupa `Error::InvalidValue { field, reason }`; tidak ada `panic`. Nama `field` adalah nama field persis seperti di tabel §3.1.

### 4.1 Aturan teks

Berlaku untuk semua field bertipe `String` atau `Vec<String>` atau . Aturannya diterapkan seragam lewat satu fungsi validasi bersama, bukan disalin per modul.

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
- Memperlebar atau mempersempit rentang adalah perubahan validasi

### 4.3 Field enum

`ColorScheme`, `FontAntialias`, ... divalidasi di `validate()`: nilai di luar daftar varian diganti default saat membaca TOML.

### 4.4 Field daftar font

Field ini tetap `String` di config; hasil parse-nya (`FontSpec`, `Vec<String>`) hanya ada di memori.

| Field | Format | Aturan |
|---|---|---|
| `font`, `document_font`, `monospace_font` | `Famili[, Famili...] Ukuran` | 1 sampai 8 famili; **ukuran wajib** di akhir, 1 ≤ n ≤ 144 (titik desimal boleh) |
| `font_fallback_global` | `Famili[, Famili...]` | 0 sampai 8 famili; tanpa ukuran; kosong = tidak ada aturan |

Aturan parse:

- Ukuran adalah token terakhir (dipisah spasi) dari seluruh string. Sisanya dipecah di koma.
- Tiap famili dipangkas spasi di kedua sisi. Famili kosong (`"A,,B"`) ditolak. Duplikat dibuang.
- Hasil ditulis kembali dengan pemisah `", "`.
- Kata gaya Pango (`Bold`, `Italic`) belum dipetakan (lihat `qt.md`).
- Batas 255 byte dan aturan karakter kontrol di §4.1 berlaku untuk seluruh string.

Keterbatasan: famili yang namanya berakhir angka (mis. `Source Sans 3`) hanya aman bila ukuran ada. `"Source Sans 3"` tanpa ukuran terbaca sebagai famili `Source Sans` ukuran 3. UI selalu menulis ukuran, jadi ini hanya risiko pada edit manual.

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
| Gagal baca file | `Error::Io { path, source }` | Backup file lama lalu timpa dengan default |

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
| Memperketat validasi | nilai lama yang melanggar diganti default saat dimuat | tidak perlu langkah tambahan |

Checklist menambah field:

1. Tentukan modul yang tepat berdasarkan cakupannya (§3.1). Bila belum ada modul yang cocok, buat file baru di `config/` dengan tabel bernama sama.
2. Tambahkan field di struct modul dengan tipe yang cocok.
3. Tentukan default; perbarui `impl Default` **dan** `data/defaults/default_settings.toml`.
4. Tambahkan aturan di `validate()` modul itu.
5. Tambahkan test untuk nilai tidak valid dan nilai batas.
6. Perbarui tabel/field di §3 (bila ada modul baru).

## 8. Kontrak yang bergantung pada model ini

- Setiap adapter menerima tipe kategori yang relevan (mis. `&ThemeConfig`, `&IconsConfig`) yang sudah divalidasi, dan memanggil `validate()` lagi sebelum menulis ke target.
- Model tidak menyimpan rahasia (password, token). Data semacam itu tidak boleh ditambahkan ke file config kanonik.
