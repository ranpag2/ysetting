# model.md

Dokumen ini mendefinisikan **data** yang dikelola aplikasi: bentuk, nilai default, dan aturan validasinya. Cara data ini diterapkan ke sistem (GTK, Qt, WM, dst.) tidak dibahas di sini; lihat dokumen per module di `module/`.

## 1. Prinsip

1. **Satu sumber kebenaran.** Seluruh pengaturan yang dikelola aplikasi disimpan di satu file config kanonik. File milik aplikasi lain (mis. `settings.ini`) adalah **turunan** yang dihasilkan dari model ini, bukan sumber.
2. **Model bebas dari target.** Nama field dan tipe tidak mengacu pada format GTK, Qt, atau compositor tertentu. Penerjemahan dilakukan adapter.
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
| `color.rs` | `[color]` | `ColorConfig` | color scheme, tema warna |
| `fonts.rs` | `[fonts]` | `FontsConfig` | font antarmuka, dokumen, dan monospace; antialiasing, hinting, rendering, urutan subpiksel |
| `icons.rs` | `[icons]` | `IconsConfig` | tema ikon; tema, ukuran, dan perilaku kedip kursor |
| `application_style.rs` | `[application_style]` | `ApplicationStyleConfig` | widget style, window decoration style |
| `mod.rs` | (root) | `Config` | menggabungkan semua tabel; muat/simpan; lokasi file |

Tabel TOML berada di tingkat atas file, bukan di bawah tabel induk.

### 3.2 Contoh file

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
font_rgba_order = "rgb"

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
pub enum FontRgbaOrder { Rgba, Rgb, Bgr, Vrgb, Vbgr }

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(default)]
pub struct FontsConfig {
    pub font: String,
    pub document_font: String,
    pub monospace_font: String,
    pub font_antialiasing: FontAntialiasing,
    pub font_hinting: FontHinting,
    pub font_rendering: FontRendering,
    pub font_rgba_order: FontRgbaOrder,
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

## 4. Field

### 4.1 `[color]`

| Field | Tipe | Default | Aturan validasi | Arti |
|---|---|---|---|---|
| `color_scheme` | `ColorScheme` | `"light"` | `"light"` atau `"dark"` | Preferensi terang/gelap global |
| `color_theme` | `String` | `"Adwaita"` | teks (§5.1) | Nama tema warna |

Catatan `ColorScheme`:
- Serialisasi di TOML: huruf kecil (`"light"`, `"dark"`).
- Parsing dari string (`FromStr`): mengabaikan spasi di tepi dan perbedaan huruf besar/kecil (`" Dark "` → `Dark`). Nilai lain menghasilkan `Error::InvalidValue { field: "color_scheme", .. }`.
- `Display` menghasilkan `"light"` atau `"dark"`.

### 4.2 `[fonts]`

| Field | Tipe | Default | Aturan validasi | Arti |
|---|---|---|---|---|
| `font` | `String` | `"Adwaita Sans 11"` | teks (§5.1) | Font antarmuka, format deskripsi font Pango (`<famili> <ukuran>`) |
| `document_font` | `String` | `"Adwaita Sans 12"` | teks (§5.1) | Font untuk dokumen |
| `monospace_font` | `String` | `"Adwaita Mono 11"` | teks (§5.1) | Font lebar tetap |
| `font_antialiasing` | `FontAntialiasing` | `"grayscale"` | `none`, `grayscale`, `rgba` | Jenis antialiasing; `rgba` = subpiksel (layar LCD) |
| `font_hinting` | `FontHinting` | `"slight"` | `none`, `slight`, `medium`, `full` | Tingkat hinting |
| `font_rendering` | `FontRendering` | `"automatic"` | `automatic`, `manual` | Mode pengaturan render font |
| `font_rgba_order` | `FontRgbaOrder` | `"rgb"` | `rgba`, `rgb`, `bgr`, `vrgb`, `vbgr` | Urutan subpiksel layar; hanya berpengaruh bila `font_antialiasing = "rgba"` |

### 4.3 `[icons]`

| Field | Tipe | Default | Aturan validasi | Arti |
|---|---|---|---|---|
| `icon_theme` | `String` | `"Adwaita"` | teks (§5.1) | Nama tema ikon |
| `cursor_theme` | `String` | `"Adwaita"` | teks (§5.1) | Nama tema kursor |
| `cursor_size` | `u32` | `24` | 8 sampai 128 (inklusif) | Ukuran kursor dalam piksel |
| `cursor_blink` | `bool` | `true` | (tidak ada) | Apakah kursor teks berkedip |
| `cursor_blink_time` | `u16` | `1200` | 100 sampai 2500 (inklusif) | Panjang satu siklus kedip, dalam milidetik |
| `cursor_blink_timeout` | `u32` | `10` | 1 sampai 3600 (inklusif) | Detik sampai kursor berhenti berkedip |

### 4.4 `[application_style]`

| Field | Tipe | Default | Aturan validasi | Arti |
|---|---|---|---|---|
| `widget_style` | `String` | `"Adwaita"` | teks (§5.1) | Nama tema/gaya widget |
| `window_decoration_style` | `String` | `"Adwaita"` | teks (§5.1) | Nama gaya dekorasi jendela |

## 5. Validasi

`Config::validate()` memanggil `validate()` tiap kategori. Validasi dijalankan:
- setelah memuat file (`load_from`),
- sebelum menyimpan (`save_to`),
- sebelum menerapkan ke target mana pun (setiap adapter memanggilnya lagi).

Kegagalan selalu berupa `Error::InvalidValue { field, reason }`; tidak ada `panic`. Nama `field` adalah nama field persis seperti di tabel §4.

### 5.1 Aturan field teks

Berlaku untuk semua field bertipe `String`: `color_theme`, `font`, `document_font`, `monospace_font`, `icon_theme`, `cursor_theme`, `widget_style`, `window_decoration_style`. Aturannya diterapkan seragam lewat satu fungsi validasi bersama, bukan disalin per modul.

| Aturan | Alasan |
|---|---|
| Tidak boleh kosong atau hanya spasi | nilai kosong tidak bermakna bagi target |
| Maksimal 128 byte | membatasi ukuran dan permukaan input |
| Tidak boleh mengandung karakter kontrol (`char::is_control`, termasuk `\n`, `\r`, `\t`, NUL) | nilai ini akhirnya ditulis ke format berbasis baris (INI dan sejenisnya); newline dapat menyisipkan key lain (injeksi) |

Aturan ini adalah syarat keamanan, bukan sekadar kerapian. Field teks baru yang nilainya akan ditulis ke file lain **wajib** memakai aturan yang sama.

### 5.2 Aturan numerik

| Field | Rentang |
|---|---|
| `icons.cursor_size` | 8 ≤ n ≤ 128 |
| `icons.cursor_blink_time` | 100 ≤ n ≤ 2500 |
| `icons.cursor_blink_timeout` | 1 ≤ n ≤ 2147483647 |

Aturan:

- Semua rentang ditegakkan oleh `validate()`.
- Memperlebar atau mempersempit rentang adalah perubahan validasi (lihat §8: memperketat validasi dapat membuat file lama gagal dimuat).

### 5.3 Field enum

`ColorScheme`, `FontAntialiasing`, `FontHinting`, `FontRendering`, dan `FontRgbaOrder` tidak punya aturan di `validate()`: nilai di luar daftar varian sudah ditolak saat membaca TOML (menghasilkan `Error::Parse`, lihat §6). Daftar nilai valid ada di §4.

## 6. Perilaku muat dan simpan

### 6.1 Dari file config kanonik

| Situasi | Hasil |
|---|---|
| File config tidak ada | `Config::default()`; bukan error |
| File ada, sebagian field hilang | field yang hilang diisi default |
| File ada, satu tabel hilang | seluruh tabel itu memakai default |
| Key atau tabel yang tidak dikenal (termasuk key salah nama, lihat §3.4) | diabaikan |
| TOML tidak valid, atau tipe/nilai enum salah (mis. `color_scheme = "biru"`, `cursor_size = "besar"`) | `Error::Parse { path, source }` |
| Angka negatif, di atas jangkauan `u32`, atau bukan bilangan bulat (mis. `cursor_size = -1`, `cursor_size = 24.5`) | `Error::Parse { path, source }`; ditolak saat membaca, sebelum `validate()` |
| Angka muat di `u32` tapi di luar rentang aturan (mis. `cursor_size = 300`, `cursor_blink_time = 0`) | `Error::InvalidValue { field, reason }` |
| TOML valid tapi melanggar aturan lain (mis. tema berisi newline) | `Error::InvalidValue { field, reason }` |
| Gagal baca/tulis file | `Error::Io { path, source }` |
| Simpan config yang tidak valid | ditolak; file di disk tidak diubah |

`save_to` menulis seluruh model (`toml::to_string_pretty`) dan menimpa file kanonik secara atomik. Tidak ada tulis sebagian: file lama tetap utuh bila proses gagal di tengah.

### 6.2 Dari sistem (nilai integer bertanda 32-bit, mis. GSettings)

Tipe integer di model adalah `u32`, sedangkan sumber dari sistem bertipe `i32`. Setiap nilai integer yang dibaca dari sistem diproses berurutan:

1. **Konversi tipe**: `i32` → `u32`/`u16` dengan konversi yang memeriksa batas (`u32::try_from`, bukan cast). Konversi ini hanya gagal untuk nilai **negatif**.
   - Gagal → nilai **diabaikan**: tidak ada error dan tidak ada peringatan. Field mempertahankan nilainya saat ini (nilai dari file config bila ada, atau default).
2. **Pembatasan ke rentang**: hasil konversi dipaksa masuk ke rentang validasi field (§5.2) dengan `clamp(nilai, min, maks)` pada `u32`. Nilai di bawah `min` menjadi `min`, nilai di atas `maks` menjadi `maks`, nilai di dalam rentang tidak berubah. Dilakukan **secara diam-diam**: tidak ada error dan tidak ada peringatan.

Hasil langkah 2 selalu lolos `validate()`, sehingga jalur ini tidak pernah menghasilkan `Error::InvalidValue`.

Contoh (`cursor_size`, rentang 8..=128):

| Nilai dari sistem | Hasil |
|---|---|
| `-1` | diabaikan; field tidak berubah |
| `0` | `8` |
| `24` | `24` |
| `200` | `128` |
| `2147483647` | `128` |

Contoh lain: `cursor_blink_time` (100..=2500): `50` → `100`, `9000` → `2500`. `cursor_blink_timeout` (1..=3600): `0` → `1`, `100000` → `3600`.

Aturan tambahan:

- **Rentang didefinisikan sekali** (satu konstanta `min` dan `maks` per field) dan dipakai bersama oleh `validate()` dan pembatasan nilai dari sistem, sehingga keduanya tidak bisa berbeda.
- **Arah sebaliknya (model → sistem)**: model yang sudah divalidasi selalu muat di `i32` (nilai maksimum yang diizinkan jauh di bawah `i32::MAX`), sehingga konversi `u32` → `i32` tidak gagal untuk config yang valid.
- Bagian ini hanya berlaku untuk field integer. Field `String`, `bool`, dan enum dari sistem diperiksa dengan aturan di §5.1 dan §5.3.

## 7. Nilai default

Default didefinisikan di dua tempat yang **harus identik**:
1. `impl Default` pada tiap tipe kategori (kode).
2. `data/defaults/default_settings.toml` (data), isinya persis contoh di §3.2.

Test `shipped_defaults_file_matches_code_defaults` memastikan keduanya sama. Mengubah salah satu tanpa yang lain membuat test gagal.

## 8. Aturan mengubah model

| Perubahan | Dampak ke file config user lama | Cara aman |
|---|---|---|
| Menambah field baru di tabel yang ada | tidak merusak | beri nilai default; pastikan struct memakai `#[serde(default)]` |
| Menambah modul/tabel baru | tidak merusak | buat file di `config/`, daftarkan field di `Config`; tabel itu otomatis memakai default |
| Memindahkan field ke tabel lain | **merusak**: nilai lama di tabel lama diabaikan | sediakan migrasi, atau terima bahwa nilai kembali ke default |
| Menambah varian enum | tidak merusak | pilih nama serde yang stabil |
| Mengubah nilai default | tidak mengubah file yang sudah menyimpan nilai eksplisit | perbarui `default_settings.toml` |
| Mengganti nama field/varian, atau mengubah tipe | **merusak** file lama (field lama diabaikan, atau `Error::Parse`) | pertahankan nama lama dengan `#[serde(alias = "...")]` atau sediakan migrasi |
| Menghapus field | key lama di file diabaikan (tidak error) | aman, tetapi nilai user hilang secara diam-diam |
| Memperketat validasi | file lama yang melanggar akan gagal dimuat | pertimbangkan apakah nilai lama masih mungkin ada |

Checklist menambah field:

1. Tentukan modul yang tepat berdasarkan cakupannya (§3.1). Bila belum ada modul yang cocok, buat file baru di `config/` dengan tabel bernama sama.
2. Tambahkan field di struct modul dengan tipe yang cocok.
3. Tentukan default; perbarui `impl Default` **dan** `data/defaults/default_settings.toml`.
4. Tambahkan aturan di `validate()` modul itu. Field teks memakai aturan §5.1.
5. Tambahkan test untuk nilai tidak valid dan nilai batas.
6. Perbarui tabel di §3.1 (bila ada modul baru) dan §4 dokumen ini.

## 9. Kontrak yang bergantung pada model ini

- Setiap adapter menerima tipe kategori yang relevan (mis. `&ColorConfig`, `&IconsConfig`) yang sudah divalidasi, dan memanggil `validate()` lagi sebelum menulis ke target.
- Proses berhak istimewa (`helper`) tidak membaca file config user. Nilai yang ia butuhkan diterima lewat pesan IPC sempit dan divalidasi ulang di sisi helper (lihat `ipc.md`).
- Model tidak menyimpan rahasia (password, token). Data semacam itu tidak boleh ditambahkan ke file config kanonik.
