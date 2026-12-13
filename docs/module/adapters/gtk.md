# adapters/gtk

|||
|---|---|
| Kode | `crates/adapters/src/gtk.rs` |
| Menu | Appearance → Colors, Fonts (sisi GTK), Icons, Application Style |
| Target | GTK 3, GTK 4, aplikasi libadwaita |
| Dependensi runtime | `glib2` (`libgio-2.so.0`), `dconf`, `gsettings-desktop-schemas`, `xdg-desktop-portal-gtk`, `gtk3` |
| Dependensi rust | `gio-sys` raw binding FFI `libgio-2.so.0` |

## 1. Tujuan dan batas

Menerjemahkan config kanonik (`model.md`: colors, fonts, icons, application_style) menjadi semua mekanisme yang dipakai GTK.

Bukan tanggung jawab modul ini:

- rendering/hinting font dan daftar font → `adapters/fontconfig.md`
- cursor di compositor dan XWayland (env `XCURSOR_*`, `index.theme`) → `adapters/cursor.md`
- Qt → `adapters/qt.md`
- window decoration yang digambar compositor → `adapters/wm/*.md`

## 2. Mekanisme target

GTK tidak punya satu tempat penyimpanan. Ada enam sumber:

| # | Mekanisme | Lokasi / antarmuka | Dibaca oleh |
|---|---|---|---|
| A | `settings.ini` | `$XDG_CONFIG_HOME/gtk-{3,4}.0/settings.ini`; sistem: `/etc/gtk-{3,4}.0/` | GTK3, GTK4 (cadangan) |
| B | GSettings | schema `org.gnome.desktop.interface` | GTK3 (Wayland), sumber nilai untuk portal |
| C | Settings portal | D-Bus `org.freedesktop.portal.Settings` | GTK4 (Wayland), libadwaita |
| D | XSettings | manajer XSettings (`xsettingsd`) | GTK3/GTK4 di X11/XWayland |
| E | CSS pengguna | `~/.config/gtk-{3,4}.0/gtk.css`, `gtk-dark.css` | semua aplikasi GTK, termasuk libadwaita |
| F | Tema | folder tema berisi `gtk-{3,4}.0/gtk.css` (+ `gtk-dark.css`) | GTK saat memuat tema |

Variabel lingkungan yang dapat menimpa semuanya (hanya **diperingatkan** di ui, tidak pernah ditulis modul ini):

| Variabel | Efek |
|---|---|
| `GTK_THEME` | memaksa tema (mis. `Adwaita:dark`) per proses; mengalahkan setting lain |
| `GDK_WAYLAND_USE_GTKSETTINGS` | membuat GTK3 Wayland memakai `settings.ini` alih-alih GSettings |
| `ADW_DISABLE_PORTAL` | libadwaita tidak memakai portal; tema dari GSettings bisa tidak terbaca bila portal tidak ada |

Urutan pencarian CSS tema oleh GTK: `$XDG_DATA_HOME/themes/<tema>/gtk-<versi>/`, `~/.themes/...`, `$XDG_DATA_DIRS/themes/...`, lalu `DATADIR/share/themes/...`; file pertama yang ada dipakai.

Tidak ada satu jalur yang berlaku di semua kombinasi, modul ini **menulis ke A, B, dan E sekaligus**. Portal (C) tidak ditulis langsung: `xdg-desktop-portal-gtk` mengambil nilainya dari GSettings (B), jadi menulis B otomatis mengubah C.

## 3. Pemetaan field

Nama field final ada di `model.md`.

| Field kanonik | `settings.ini` (A) | GSettings (B) | Catatan |
|---|---|---|---|
| color.color_scheme | `gtk-application-prefer-dark-theme` (bool) | `color-scheme` (`prefer-dark` / `prefer-light`) | GTK ≥ 4.20: key di A deprecated; nilai efektif datang dari portal → `gtk-interface-color-scheme` |
| theme.theme  | `gtk-theme-name` | `gtk-theme` | tidak berefek di libadwaita |
| icons.icon_theme | `gtk-icon-theme-name` | `icon-theme` ||
| icons.cursor_theme | `gtk-cursor-theme-name` | `cursor-theme` | sisi compositor/XWayland → `cursor.md` |
| icons.cursor_size | `gtk-cursor-theme-size` | `cursor-size` (int) ||
| icons.cursor_blink | `gtk-cursor-blink` | `cursor-blink` (bool) ||
| icons.cursor_blink_time | `gtk-cursor-blink-time` | `cursor-blink-time` (int) ||
| icons.cursor_blink_timeout || `cursor-blink-timeout` (int) ||
| fonts.font | `gtk-font-name` (format Pango, `"Sans 10"`) | `font-name` | berlaku juga GSettings: `monospace-font-name`, `document-font-name` |
| fonts.font_antialiasing | `gtk-xft-antialias` (`1`/`0`) | `font-antialiasing` | `setting.ini` memakai bool; none = 0; selain none maka 1 |
| fonts.font_hinting | `gtk-xft-hinting` (`1`/`0`), `gtk-xft-hintstyle` | `font-hinting` | `gtk-xft-hintstyle` + prefix `hint`; contoh `hintfull` |
| fonts.font_sub_pixel | `gtk-xft-rgba` | `font-rgba-order` ||
| fonts.font_rendering || `font-rendering` ||
| color_palette.* | [PLANNED] | [PLANNED] | via file CSS (E) |

Pemetaan `color_scheme`:

| Kanonik | GSettings | `settings.ini` |
|---|---|---|
| `light` | `prefer-light` (jika ditolak schema: `default`) | `gtk-application-prefer-dark-theme=false` |
| `dark` | `prefer-dark` | `gtk-application-prefer-dark-theme=true` |

## 4. Membaca dari sistem

### 4.1 Deteksi runtime

Target ditulis hanya jika runtime-nya ada:

| Target | Kondisi tulis | Cara deteksi |
|---|---|---|
| `gtk-3.0/*` (A, E) | `libgtk-3.so.0` terpasang | cek keberadaan library di direktori library standar |
| `gtk-4.0/*` (A, E) | `libgtk-4.so.1` terpasang ||

Tidak terpenuhi → target dilewati; bukan error.

### 4.2 Nilai efektif

Untuk menampilkan nilai di UI dan mendeteksi perbedaan dengan config kanonik. Urutan baca (yang pertama ada dipakai):

1. GSettings (B) lewat libgio
2. `settings.ini` (A) milik user
3. nilai config kakonik
4. nilai default

Peringatan yang dihasilkan modul (informasi untuk UI, bukan penghalang):

- `GTK_THEME` terdeteksi di lingkungan proses → tema dipaksa env
- nilai GSettings ≠ `settings.ini` ≠ config kanonik → ubah (diam diam) semua menjadi nilai seperti GSettings 
- nilai dari sistem diluar aturan → ubah (diam diam) semua menjadi nilai default

### 4.3 Penemuan tema dan ikon (discovery)

Pemindaian direktori (hanya baca file, tanpa shell):

| Jenis | Direktori (urutan prioritas; nama sama → yang pertama menang) | Sah jika |
|---|---|---|
| Tema GTK | `$XDG_DATA_HOME/themes`, `~/.themes`, `$XDG_DATA_DIRS/themes` | ada `gtk-3.0/gtk.css` dan/atau `gtk-4.0/gtk.css` |
| Varian gelap | folder tema yang sama | ada `gtk-dark.css`; atau tema terpisah bernama `*-dark` |
| Tema ikon | `$XDG_DATA_HOME/icons`, `~/.icons`, `$XDG_DATA_DIRS/icons` | ada `index.theme` dengan `[Icon Theme]`; sembunyikan jika `Hidden=true` |
| Tema cursor | folder yang sama dengan tema ikon | ada subfolder `cursors/` |

Hasil: daftar `{ nama, path, dukung gtk3, dukung gtk4, ada varian gelap }`. Daftar font bukan di sini (→ `fontconfig.md`).

Nama tema yang dipilih tapi tidak ditemukan menjadi error validasi; UI menampilkan peringatan.

## 5. Menerapkan

Urutan `apply` (tiap langkah independen, hasilnya dikumpulkan dalam laporan per target):

1. Validasi config (nilai teks: tidak kosong, tanpa karakter kontrol, panjang terbatas).
2. Deteksi runtime (§4.1).
3. Tulis `settings.ini` (A) bila runtime GTK ada.
4. Tulis GSettings (B).
5. Tulis file CSS (E) bila diperlukan. [PLANNED]

### 5.1 `settings.ini` (A)

- Tulis ke `gtk-3.0/settings.ini` dan `gtk-4.0/settings.ini` (masing-masing hanya jika runtime versinya ada).
- Section `[Settings]`. Hanya key yang dikelola diubah: lihat §3.
- Merge, bukan timpa: komentar, section lain, dan key lain dibiarkan; key terkelola yang duplikat dibuang; key yang belum ada disisipkan di akhir `[Settings]`; section dibuat bila tidak ada.
- Idempoten: menerapkan dua kali menghasilkan isi file yang sama; file tidak ditulis ulang bila isinya tidak berubah.
- Tulis atomik (file sementara → fsync → rename).

### 5.2 GSettings (B)

- Akses lewat libgio (`g_settings_*`), bukan CLI.
- **Cek schema dulu** sebelum membuat objek `Settings`: membuat `Settings` untuk schema yang tidak terpasang membuat proses abort, bukan mengembalikan error.
- Baca nilai sekarang; **tulis hanya yang berbeda** (menghindari sinyal perubahan yang tidak perlu).

### 5.3 File CSS (E) [PLANNED]

Prinsip: `gtk.css` milik user **tidak pernah ditimpa**. Modul memiliki file sendiri dan menyambungkannya lewat satu blok terkelola.

```
~/.config/gtk-4.0/ysetting-gtk.css  ← dimiliki penuh oleh modul (ditimpa bebas)
~/.config/gtk-4.0/gtk.css           ← milik user; modul hanya mengelola blok di bawah
```

Blok terkelola di `gtk.css` (isi di luar penanda tidak disentuh):

```css
/* >>> ysetting (jangan edit di dalam blok) >>> */
@import url("sysconfig.css");
/* <<< ysetting <<< */
```

`ysetting-gtk.css` berisi definisi warna bernama (`@define-color ...`) dari palet kanonik. Efeknya bergantung tema: hanya tema/libadwaita yang memakai warna bernama itu yang berubah. Daftar nama warna ada di `model.md` (color).

Hal yang sama berlaku untuk `gtk-3.0/`. Penulisan blok mengikuti aturan merge yang sama dengan §6.1 (buat file bila belum ada, ganti blok bila sudah ada, atomik).

## 6. Kegagalan dan kasus tepi

| Kasus | Perilaku |
|---|---|
| `settings.ini` tidak terbaca / bukan UTF-8 | error untuk target itu; file **tidak** ditimpa |
| Nilai mengandung newline/karakter kontrol | ditolak validasi (mencegah penyisipan key ke INI/CSS); peringatan di UI |
| `settings.ini` atau `gtk.css` adalah symlink (dotfiles manager) | perilaku rename atomik menggantikan symlink, resolv pathnya dahulu |
| `gtk.css` milik user ada tanpa blok terkelola | blok ditambahkan di akhir file; isi lama utuh |
| Beberapa section `[Settings]` | key terkelola ditulis di yang pertama; duplikat di berikutnya dibuang |
| `GTK_THEME` di lingkungan | peringatan di UI; tidak diubah |
| Format key GTK3-only dibaca GTK4 | diabaikan GTK4, tidak berbahaya |

## 7. Antarmuka kode

Tanda tangan indikatif; yang final ada di kode.

```rust
// Pemetaan murni (mudah dites)
pub fn managed_keys(cfg: &…) -> Vec<(&'static str, String)>;
pub fn merge_settings_ini(existing: &str, keys: &[(&str, String)]) -> String;
pub fn merge_css_block(existing: &str, block_body: &str) -> String;

// Efek ke sistem
pub fn apply(cfg: &…, env: &Environment) -> Result<ApplyReport>;

// Batas ke GSettings, agar dapat diganti di test
pub trait InterfaceSettings {
    fn schema_available(&self) -> bool;
    fn get_string(&self, key: &str) -> Result<Option<String>>;
    fn set_string(&self, key: &str, value: &str) -> Result<()>;
    fn get_int(&self, key: &str) -> Result<Option<i32>>;
    fn set_int(&self, key: &str, value: i32) -> Result<()>;
}

pub fn discover_gtk_themes(dirs: &SearchDirs) -> Vec<ThemeInfo>;
pub fn discover_icon_themes(dirs: &SearchDirs) -> Vec<IconThemeInfo>;
pub fn read_effective(settings: &dyn InterfaceSettings, config_home: &Path) -> Effective;

pub struct ApplyReport { pub targets: Vec<TargetResult> }
pub enum TargetResult { Written(PathBuf), AppliedGSettings(Vec<String>),
                        Skipped { target: Target, reason: String },
                        Failed { target: Target, error: Error } }
```

Semua fungsi yang menyentuh filesystem menerima direktori dasar sebagai parameter (`config_home`, `SearchDirs`), tidak pernah mengasumsikan `~`.

## 8. Pengujian

Otomatis (tanpa sistem asli):

- `merge_settings_ini`: file kosong, key ada/tidak, key duplikat, section lain dan komentar utuh, section `[Settings]` tidak ada, idempoten. Cocok ditambah property test: idempoten, key terkelola tepat satu per `[Settings]`, baris user tidak hilang.
- `merge_css_block`: file kosong, tanpa blok, blok sudah ada, isi user di luar blok utuh, idempoten.
- Pemetaan `color_scheme` → nilai GSettings dan `settings.ini`.
- `apply` dengan implementasi palsu `InterfaceSettings`: schema tidak ada → dilewati; hanya nilai berbeda yang ditulis; kegagalan satu target tidak menghentikan yang lain.
- Discovery dengan folder sementara: tema sah/tidak sah, nama ganda lintas direktori (yang pertama menang), `Hidden=true`, cursor tanpa `cursors/`.
- Validasi menolak newline di semua field teks.

Manual (matriks):

| Aplikasi | Sesi | Yang diperiksa |
|---|---|---|
| aplikasi GTK3 | Wayland | tema, ikon, font, dark/light |
| aplikasi GTK4 | Wayland | idem |
| aplikasi libadwaita | Wayland | `color-scheme`, warna dari `ysetting-gtk.css` |
| aplikasi GTK3 | XWayland | nilai dari `settings.ini` |

Verifikasi nilai di sisi sistem lewat dconf editor atau pembacaan GSettings.
