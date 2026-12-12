# adapters/fontconfig

| | |
|---|---|
| Kode | `crates/adapters/src/fontconfig.rs` |
| Menu | Appearance → Fonts (font, font management) |
| Target | fontconfig (dipakai hampir semua toolkit dan aplikasi di Linux) |
| Metode | ABI `libfontconfig` (daftar/pencocokan/validasi) + file konfigurasi XML |
| Dependensi runtime | `fontconfig` (`libfontconfig.so.1`), `freetype2` |
| Dependensi rust | `yeslogic-fontconfig-sys` binding FFI `fontconfig` |

## 1. Tujuan dan batas

Fontconfig adalah **lapisan dasar** untuk font: ia menjawab "font apa yang terpasang", "famili apa yang dipilih untuk `sans-serif`/`monospace`", dan "bagaimana font dirender" (antialias, hinting, subpixel). Modul ini:

- membaca font terpasang dan nilai efektif lewat library;
- mengatur famili bawaan dan opsi render lewat satu berkas konfigurasi milik modul;
- mengelola font **milik user** (pasang/hapus);
- memvalidasi nama font yang dipakai modul lain.

Bukan tanggung jawab modul ini:

| Hal | Dokumen |
|---|---|
| Font aplikasi GTK (`gtk-font-name`, GSettings `font-name`) | `gtk.md` |
| Font aplikasi Qt (`[Fonts]` di `qt6ct.conf`) | `qt.md` |
| Memasang font **sistem** di `/usr/share/fonts` | paket sistem; di luar cakupan |

Modul GTK dan Qt memakai fontconfig untuk menerjemahkan nama famili generik seperti `Sans`; karena itu pemetaan famili bawaan (§4) menentukan hasil akhir di kedua toolkit.

## 2. Mekanisme target

| # | Mekanisme | Lokasi | Catatan |
|---|---|---|---|
| A | Direktori font | `/usr/share/fonts`, `~/.local/share/fonts` (juga `~/.fonts`) | dipindai rekursif |
| B | Konfigurasi user | `$XDG_CONFIG_HOME/fontconfig/fonts.conf` dan `$XDG_CONFIG_HOME/fontconfig/conf.d/NN-nama.conf` (`NN` = dua digit) | hanya berlaku bila preset `50-user.conf` aktif; jalur lama `~/.fonts.conf` deprecated |
| C | Konfigurasi sistem | `/etc/fonts/fonts.conf`, `/etc/fonts/conf.d/`, `/etc/fonts/local.conf` | milik sistem, tidak diubah modul ini |
| D | Preset | `/usr/share/fontconfig/conf.avail/*.conf` (mis. `10-sub-pixel-rgb.conf`, `10-hinting-slight.conf`, `11-lcdfilter-default.conf`) | bila diaktifkan dengan symlink ke `conf.d` (sistem atau user) |
| E | Cache | `$XDG_CACHE_HOME/fontconfig/*.cache-*` | dibangun fontconfig; jalur lama `~/.fontconfig` deprecated |
| F | API library | `FcInit`, `FcFontList`, `FcFontMatch`, `FcConfigSubstitute`, `FcConfigParseAndLoad`, dan lainnya | nama fungsi indikatif |

Struktur berkas XML:

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <!-- aturan -->
</fontconfig>
```

Dua jenis aturan yang dipakai:

- **Alias famili** (famili generik → famili pilihan):

```xml
<alias binding="same">
  <family>sans-serif</family>
  <prefer><family>Noto Sans</family></prefer>
</alias>
```

- **Opsi render** (`match target="font"`):

```xml
<match target="font">
  <edit name="hintstyle" mode="assign"><const>hintslight</const></edit>
</match>
```

## 3. Prioritas efektif

| Pertanyaan | Jawaban |
|---|---|
| Berkas mana yang dibaca terakhir? | berkas diproses berurutan; nilai `assign` yang belakangan mengalahkan yang lebih awal (umumnya; verifikasi) |
| Konfigurasi user berlaku? | hanya bila `50-user.conf` aktif di `/etc/fonts/conf.d/` |
| Preset (D) vs aturan sendiri? | keduanya berupa aturan biasa; yang diproses belakangan menang |
| Urutan di dalam `conf.d` user | menurut awalan angka `NN` |
| Aplikasi dengan setting render sendiri | dapat mengabaikan fontconfig (mis. nilai `gtk-xft-*` yang diset eksplisit di GTK) |

Karena aturan penutup datang dari berkas dengan nomor tinggi, modul memakai `$XDG_CONFIG_HOME/fontconfig/fonts.conf` supaya mengalahkan preset dan berkas user bernomor.

## 4. Pemetaan field

Nama field final ada di `model.md`; kolom pertama indikatif.

| Field kanonik | Target | Bentuk di fontconfig |
|---|---|---|
| fonts.sans | B | alias `sans-serif` → `<prefer>` famili |
| fonts.serif | B | alias `serif` → `<prefer>` famili |
| fonts.monospace | B | alias `monospace` → `<prefer>` famili |
| fonts.antialias | B | `antialias` (bool) |
| fonts.hinting | B | `hinting` (bool) |
| fonts.hint_style | B | `hintstyle`: `hintnone`, `hintslight`, `hintmedium`, `hintfull` |
| fonts.autohint | B | `autohint` (bool) |
| fonts.subpixel | B | `rgba`: `rgb`, `bgr`, `vrgb`, `vbgr`, `none` |
| fonts.lcd_filter | B | `lcdfilter`: `lcddefault`, `lcdlight`, `lcdlegacy`, `lcdnone` |
| fonts.font (UI) | → `gtk.md`, `qt.md` | modul ini hanya **memvalidasi** keberadaan famili dan menyediakan `FontSpec` |

Tata letak subpixel yang tidak umum (Pentile, RGBY, banyak panel OLED/ponsel/TV) tidak didukung fontconfig; untuk panel seperti itu gunakan `none`. Subpixel hanya berguna bila `antialias` aktif.

## 5. Membaca dari sistem

### 5.1 Deteksi runtime

| Pemeriksaan | Cara | Bila tidak terpenuhi |
|---|---|---|
| Konfigurasi user aktif | `/etc/fonts/conf.d/50-user.conf` ada (atau konfigurasi sistem menyertakan direktori user) | berkas tetap ditulis; peringatan "tidak akan berlaku"; opsi perbaikan root (symlink di `/etc/fonts/conf.d`) lewat `helper`. |
| Direktori user | `~/.local/share/fonts`, `$XDG_CONFIG_HOME/fontconfig/conf.d`, `$XDG_CONFIG_HOME/fontconfig/fonts.conf` | dibuat saat diperlukan |

### 5.2 Daftar font terpasang

Lewat `FcFontList` dengan sekumpulan properti: `family`, `familylang`, `style`, `file`, `index`, `spacing`, `weight`, `slant`, `width`, `fontformat`, `variable`, `lang`, `color`.

Aturan pengolahan:

- Data berupa satu entri **per wajah (face)**; dikelompokkan menjadi `FontFamily { nama, gaya[], berkas[], sumber, monospace }`.
- Satu font dapat membawa banyak nama famili (per bahasa, dengan `familylang`). Nama tampilan memakai bahasa lokal pengguna bila ada, kalau tidak memakai nama Inggris.
- `monospace` bila `spacing` menandakan lebar tetap (mono) .
- `sumber`: `user` bila `file` berada di bawah direktori user, `system` untuk yang lain.
- Font variabel dan font warna (emoji) ditandai; ditampilkan tapi tidak ditawarkan sebagai pilihan famili UI.
- Daftar dapat berisi ribuan entri: dihitung sekali, di-cache dalam proses, dan dihitung ulang setelah perubahan (§6.3).

### 5.3 Nilai efektif

Yang dibaca adalah **hasil pencocokan fontconfig**, bukan isi berkas kita:

| Pertanyaan | Cara |
|---|---|
| Famili apa yang sebenarnya dipakai untuk `sans-serif`/`serif`/`monospace`? | buat pola famili generik, lalu proses substitusi dan pencocokan (`FcConfigSubstitute`, `FcDefaultSubstitute`, `FcFontMatch`) |
| Apakah famili `X` terpasang? | cocokkan `X`; bila famili hasil ≠ `X`, berarti `X` tidak ada dan fontconfig mengganti |
| Opsi render efektif untuk sebuah famili | baca `antialias`, `hintstyle`, `rgba`, dll. dari pola hasil pencocokan |

Peringatan untuk UI:

- famili yang diminta tidak terpasang (akan diganti X)
- `fonts.conf` user mengandung aturan yang mengatur hal yang sama dengan berkas kita (deteksi teks sederhana: `rgba`, `hintstyle`, `sans-serif`, dst.)
- nilai render efektif ≠ nilai kanonik (ada aturan lain yang menimpa)
- konfigurasi user tidak aktif (§5.1)

## 6. Menerapkan

Urutan `apply` (tiap langkah independen; hasil dikumpulkan dalam `ApplyReport` yang sama dengan `gtk.md`):

1. Validasi config dan nama famili (§8).
2. Hasilkan XML konfigurasi.
3. **Validasi XML** dengan memuatnya ke objek konfigurasi fontconfig sementara (bukan yang dipakai proses), sebelum menulis.
4. Tulis berkas (§6.1).
5. Muat ulang konfigurasi proses.

### 6.1 Berkas konfigurasi

- Lokasi: `$XDG_CONFIG_HOME/fontconfig/fonts.conf`.
- **Dimiliki penuh oleh modul** (ditimpa seluruhnya, tidak di-merge) dan diberi komentar penanda di awal.
- Berisi hanya aturan untuk field yang diisi pada config kanonik; field kosong tidak menghasilkan aturan.
- Nama famili di-escape sebagai teks XML (`&`, `<`, `>`, kutip); nama berisi karakter kontrol ditolak.
- Tulis atomik, hanya bila isi berubah.
- Contoh hasil:

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>

  <!-- 1. Pengaturan Global Antialiasing & Hinting -->
  <match target="font">
    <edit name="antialias" mode="assign"><bool>true</bool></edit>
    <edit name="hinting" mode="assign"><bool>true</bool></edit>
    <!-- Pilihan hintstyle: hintnone, hintslight, hintmedium, hintfull -->
    <edit name="hintstyle" mode="assign"><const>hintslight</const></edit>
    <!-- Pilihan rgba: rgb, bgr, vrgb, vbgr, none -->
    <edit name="rgba" mode="assign"><const>rgb</const></edit>
    <edit name="lcdfilter" mode="assign"><const>lcddefault</const></edit>
  </match>

  <!-- 2. Pemetaan Peran: Interface / UI (sans-serif) -->
  <alias>
    <family>sans-serif</family>
    <prefer>
      <family>Inter</family>
      <family>Noto Sans</family>
    </prefer>
  </alias>

  <!-- 3. Pemetaan Peran: Document (serif) -->
  <alias>
    <family>serif</family>
    <prefer>
      <family>Merriweather</family>
      <family>Noto Serif</family>
    </prefer>
  </alias>

  <!-- 4. Pemetaan Peran: Terminal / Kode (monospace) -->
  <alias>
    <family>monospace</family>
    <prefer>
      <family>JetBrains Mono</family>
      <family>Noto Sans Mono</family>
    </prefer>
  </alias>

  <!-- 5. Fallback Global CJK & Emoji -->
  <match target="pattern">
    <edit name="family" mode="append" binding="weak">
      <string>Noto Sans CJK JP</string>
      <string>Noto Color Emoji</string>
    </edit>
  </match>

</fontconfig>
```

Mengaktifkan preset dengan symlink dari `conf.avail` **tidak** dipakai: aturan sendiri lebih deterministik dan tidak bergantung pada preset yang terpasang.

### 6.2 Manajemen font user

Direktori sasaran: `~/.local/share/fonts`.

Pasang:

1. Pengguna memilih file atau folder (`.ttf`, `.otf`, `.ttc`, `.otc`).
2. Tiap berkas **divalidasi** dengan membacanya lewat library (kueri FreeType milik fontconfig); yang bukan font sah ditolak.
3. Disalin ke direktori user dengan nama asli; bila nama sudah ada → dilaporkan, **tidak ditimpa**.
4. Cache diperbarui (§6.3).

Hapus:

- Hanya berkas yang `sumber = user` (di bawah direktori font user). Font sistem tidak pernah dihapus.
- Setelah dihapus, cache diperbarui.

Format WOFF/WOFF2 tidak ditawarkan (lihat §11).

### 6.3 Cache dan muat ulang

- Setelah pasang/hapus font atau tulis konfigurasi: konfigurasi proses dimuat ulang dan cache direktori user diperbarui lewat API library . Tanpa itu, fontconfig akan memindai ulang saat aplikasi berikutnya membutuhkan, yang dapat terasa lambat.
- Daftar font di UI dihitung ulang sesudahnya.

## 7. Kegagalan dan kasus tepi

| Kasus | Perilaku |
|---|---|
| `50-user.conf` tidak aktif | berkas ditulis; peringatan "tidak berlaku" |
| XML hasil tidak lolos validasi pemuatan | tidak ditulis; error untuk target itu |
| Nama famili kosong, > 128 byte, atau berisi karakter kontrol | ditolak validasi |
| Nama famili mengandung `<`, `&`, dll. | di-escape; bukan celah injeksi XML |
| Nilai enum di luar daftar (`hintstyle`, `rgba`, `lcdfilter`) | ditolak validasi |
| Famili terpilih tidak terpasang | peringatan (bukan error); fontconfig akan mengganti |
| Berkas font tidak sah / rusak | ditolak saat pasang, tidak disalin |
| Berkas font bernama sama sudah ada | dilaporkan, tidak ditimpa |
| Hapus font di luar direktori user | ditolak |
| Direktori font user tidak dapat ditulis | error untuk operasi itu |
| Berkas konfigurasi berupa symlink (dotfiles) | sama seperti `gtk.md` §7 |
| Font dengan banyak nama famili (per bahasa) | nama tampilan memakai bahasa lokal bila ada; pencocokan memakai semua nama |
| Ribuan font terpasang | daftar dihitung sekali dan di-cache dalam proses |

## 9. Antarmuka kode

Tanda tangan indikatif.

```rust
// Tipe bersama (murni) -- dipakai juga oleh gtk.md dan qt.md
pub struct FontSpec { pub family: String, pub size: f32, pub style: FontStyle }
pub fn parse_pango(s: &str) -> Result<FontSpec>;          // "Sans 10"

// Pembuatan konfigurasi (murni, mudah dites)
pub fn render_conf(cfg: &FontsConfig) -> Result<String>;   // XML lengkap
pub fn xml_escape(s: &str) -> String;

// Pembacaan dari sistem (memakai libfontconfig)
pub fn list_families(fc: &Fontconfig) -> Vec<FontFamily>;
pub fn resolve_family(fc: &Fontconfig, requested: &str) -> Resolved;   // { chosen, substituted: bool }
pub fn effective_generics(fc: &Fontconfig) -> Generics;    // sans/serif/monospace
pub fn effective_render(fc: &Fontconfig, family: &str) -> RenderOptions;
pub fn user_config_active(etc: &Path) -> bool;

// Manajemen font user
pub fn validate_font_file(fc: &Fontconfig, path: &Path) -> Result<FontFileInfo>;
pub fn install_fonts(fc: &Fontconfig, files: &[PathBuf], user_dir: &Path) -> Vec<InstallResult>;
pub fn remove_font(fc: &Fontconfig, file: &Path, user_dir: &Path) -> Result<()>;

// Efek ke sistem
pub fn apply(cfg: &FontsConfig, env: &FcEnvironment) -> Result<ApplyReport>;
```

`Fontconfig` membungkus handle konfigurasi library sehingga bagian yang bergantung library dapat diganti di test (trait atau implementasi palsu). Semua fungsi yang menyentuh filesystem menerima direktori dasar sebagai parameter.

## 10. Pengujian

Otomatis, tanpa library:

- `render_conf`: tiap kombinasi field; field kosong tidak menghasilkan aturan; hasil sama untuk input sama (stabil); idempoten.
- `xml_escape` dan penolakan karakter kontrol: famili berisi `<`, `&`, `"`, newline.
- Validasi enum: `hintstyle`, `rgba`, `lcdfilter`.
- `parse_pango`: `"Sans 10"`, famili dengan spasi, ukuran pecahan, tanpa ukuran → error.
- `user_config_active`: dengan folder `etc` palsu.
- Pasang/hapus dengan implementasi `Fontconfig` palsu: berkas tidak sah ditolak; nama sama tidak ditimpa; hapus di luar direktori user ditolak; berkas lain di direktori font tidak tersentuh.
- Property test: `render_conf` selalu menghasilkan XML yang seimbang untuk nama famili apa pun.

Otomatis, dengan library (dijalankan hanya bila `libfontconfig` tersedia):

- XML hasil `render_conf` lolos pemuatan ke konfigurasi fontconfig sementara.
- Dengan konfigurasi sementara yang menunjuk direktori fixture berisi font kecil: `list_families` dan `resolve_family` mengembalikan hasil yang diharapkan.

Manual:

| Skenario | Yang diperiksa |
|---|---|
| Ganti famili `sans-serif`/`monospace` | aplikasi GTK dan Qt yang baru dijalankan memakai famili baru |
| Ganti `hintstyle`/`rgba` | tampilan teks berubah di aplikasi baru |
| Pasang font user | muncul di daftar, dapat dipilih |
| Hapus font user | hilang dari daftar |
| Tanpa `50-user.conf` | peringatan muncul, tidak ada efek |

## 11. Informasi tambahan

- **Tambahan**: seperti `embeddedbitmap`, famili `emoji`, dan opsi per-famili. [PLANNED]
- **Parser `FontSpec`**: ditaruh di modul ini; dipakai bersama `qt.md` (`pango_to_qfont`) dan `gtk.md`.
- **Xft di X11**: [PLANNED].
