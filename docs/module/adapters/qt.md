# adapters/qt

| | |
|---|---|
| Kode | `crates/adapters/src/qt.rs` |
| Menu | Appearance → Colors, Fonts (sisi Qt), Icons, Application Style |
| Target | Qt 6 lewat platform theme **qt6ct**; style **Kvantum** (opsional). Qt 5 (qt5ct) di luar cakupan |
| Dependensi runtime | `qt6-base`; `qt6ct` (platform theme); `kvantum` (opsional) |

## 1. Tujuan dan batas

Menerjemahkan config kanonik (`model.md`: color, fonts, icons, application_style) menjadi konfigurasi **qt6ct** dan **Kvantum**, sehingga satu pilihan yang sama berlaku ke GTK dan Qt (lihat `gtk.md` untuk sisi GTK).

Bukan tanggung jawab modul ini:

- Mengatur variabel lingkungan sesi (`QT_QPA_PLATFORMTHEME`, `QT_STYLE_OVERRIDE`, `QT_QPA_PLATFORM`) → `adapters/wm/*.md` (config compositor) atau `helper` (file sistem). Modul ini hanya **mendeteksi dan memperingatkan**.
- Cursor (`XCURSOR_THEME`, `XCURSOR_SIZE`) → `adapters/cursor.md`. qt6ct tidak mengelola cursor.
- Daftar dan rendering font → `adapters/fontconfig.md`.

## 2. Mekanisme target

| # | Mekanisme | Lokasi | Dibaca oleh |
|---|---|---|---|
| A | Config qt6ct | `~/.config/qt6ct/qt6ct.conf`; bawaan sistem `/etc/xdg/qt6ct/qt6ct.conf` | plugin platform theme qt6ct |
| B | Skema warna (palet) | `~/.config/qt6ct/colors/*.conf`; juga `~/.local/share/qt6ct/colors`, `/usr/share/qt6ct/colors` | qt6ct, dirujuk lewat `color_scheme_path` |
| C | Style sheet (QSS) | `~/.config/qt6ct/qss/*.qss`; juga `~/.local/share/qt6ct/qss`, `/usr/share/qt6ct/qss` | qt6ct, dirujuk lewat `stylesheets` |
| D | Config Kvantum | `~/.config/Kvantum/kvantum.kvconfig` (`[General]` → `theme=`) | style Kvantum |
| E | Tema Kvantum | `~/.config/Kvantum/<T>/`, `~/.themes/<T>/Kvantum/`, `~/.local/share/themes/<T>/Kvantum/` (prioritas menurun), lalu instalasi sistem | style Kvantum |
| F | Variabel lingkungan | `QT_QPA_PLATFORMTHEME`, `QT_STYLE_OVERRIDE`, `QT_QPA_PLATFORM` | Qt saat aplikasi mulai |
| G | Plugin style Qt | folder plugin `styles/` milik Qt | Qt (sumber nama style yang valid) |

Syarat kerja (dari F, **tidak ditulis modul ini**):

| Variabel | Nilai | Akibat bila tidak ada |
|---|---|---|
| `QT_QPA_PLATFORMTHEME` | `qt6ct` | seluruh isi A, B, C diabaikan |
| `QT_QPA_PLATFORM` | `wayland` (bila ingin Qt native Wayland) | Qt dapat jatuh ke XWayland |
| `QT_STYLE_OVERRIDE` | `kvantum` (alternatif dari memilih Kvantum di qt6ct) | tidak perlu bila style dipilih lewat A |

Format `qt6ct.conf` (INI gaya QSettings):

```ini
[Appearance]
color_scheme_path=/home/user/.config/qt6ct/colors/ysetting.conf
custom_palette=true
icon_theme=Papirus
standard_dialogs=default
style=Fusion

[Fonts]
fixed="Adwaita Sans Mono,11,-1,5,400,0,0,0,0,0,0,0,0,0,0,1"
general="Adwaita Sans,11,-1,5,400,0,0,0,0,0,0,0,0,0,0,1"

[Interface]
stylesheets=/home/user/.config/qt6ct/qss/ysetting.qss
...
```

Kekhasan format yang harus ditangani:

- Nilai string yang mengandung koma **diberi tanda kutip** (font); daftar string (`stylesheets`) digabung koma tanpa kutip.
- Nilai kosong untuk daftar dapat tertulis `@Invalid()`.
- Versi lama menyimpan font sebagai `@Variant(...)` (biner QDataStream). Versi baru memakai string QFont.
- qt6ct dapat menulis ulang file ini sendiri (dari GUI-nya) dengan urutan/format berbeda.

## 3. Prioritas efektif

| Situasi | Hasil |
|---|---|
| `QT_QPA_PLATFORMTHEME≠qt6ct` | config qt6ct tidak berlaku sama sekali |
| `style=kvantum*` di qt6ct | tampilan widget ditentukan Kvantum; `theme=` di D menentukan temanya |
| `custom_palette=true` | palet dari `color_scheme_path` dipakai; `false` → palet bawaan style |
| `stylesheets` terisi | QSS ditumpuk di atas style dan palet |
| `QT_STYLE_OVERRIDE` diset | dapat mengalahkan `style` di qt6ct (sebaiknya tidak diset bersamaan) |

Tidak ada tumpang tindih antar-file seperti pada GTK: tiap field punya **satu** rumah (§4).

## 4. Pemetaan field

Nama field final ada di `model.md`; kolom pertama indikatif.

| Field kanonik | Target | Key / berkas |
|---|---|---|
| application_style.widget_style | A | `[Appearance] style` (mis. `Fusion`, `Breeze`, `kvantum`, `kvantum-dark`) |
| application_style.kvantum_theme | D | `[General] theme` di `kvantum.kvconfig` (hanya bila `style` = `kvantum*`) |
| icons.icon_theme | A | `[Appearance] icon_theme` |
| icons.cursor_* | – | bukan di Qt (lihat `cursor.md`) |
| fonts.font | A | `[Fonts] general` (string QFont) |
| fonts.monospace (jika ada) | A | `[Fonts] fixed` |
| color.color_scheme + color.palette [PLANNED] | B, A | berkas `colors/ysetting.conf` + `[Appearance] custom_palette=true` + `color_scheme_path` |
| color (penyesuaian tambahan) [PLANNED] | C, A | `qss/ysetting.qss` + entri di `[Interface] stylesheets` |

Pemetaan `color_scheme`: `light` dan `dark` menghasilkan **isi palet berbeda** pada berkas B (qt6ct tidak punya sakelar terang/gelap sendiri; yang berubah adalah palet yang dirujuk). Palet diturunkan dari palet kanonik di `model.md`.

Format berkas B:

```ini
[ColorScheme]
active_colors=#ffRRGGBB, ...
inactive_colors=...
disabled_colors=...
```

Tiap daftar berisi `#AARRGGBB` berurutan menurut `QPalette::ColorRole`:

| Slot | Peran | Slot | Peran |
|---|---|---|---|
| 0 | WindowText | 11 | Shadow |
| 1 | Button | 12 | Highlight |
| 2 | Light | 13 | HighlightedText |
| 3 | Midlight | 14 | Link |
| 4 | Dark | 15 | LinkVisited |
| 5 | Mid | 16 | AlternateBase |
| 6 | Text | 17 | NoRole |
| 7 | BrightText | 18 | ToolTipBase |
| 8 | ButtonText | 19 | ToolTipText |
| 9 | Base | 20 | PlaceholderText |
| 10 | Window | 21 | Accent |

Jumlah slot bergantung versi (qt6ct/Qt lama: 20; Qt ≥ 6.6 menambah `Accent` → 22). **Jangan hardcode**: tentukan jumlah slot dari berkas skema bawaan di `/usr/share/qt6ct/colors/*.conf`.

Konversi font Pango → string QFont: `"Sans 10"` → `"Sans,10,-1,5,400,0,0,0,0,0,0,0,0,0,0,1"` (famili, ukuran titik, lalu kolom tetap). Kata gaya dalam string Pango (`Bold`, `Italic`) belum dipetakan (§11).

## 5. Membaca dari sistem

### 5.1 Deteksi runtime

| Target | Kondisi tulis | Cara deteksi |
|---|---|---|
| A, B, C (qt6ct) | runtime Qt 6 terpasang | cek `libQt6Core.so.6` di direktori library standar |
| Peringatan "platform theme tidak ada" | `qt6ct` tidak terpasang | cek `libqt6ct.so` di folder plugin `platformthemes/` |
| D, E (Kvantum) | style Kvantum terpasang **dan** style yang dipilih `kvantum*` | cek plugin `styles/` berisi Kvantum |

Runtime Qt 6 tidak ada → seluruh target Qt dilewati dan dilaporkan. Runtime ada tapi qt6ct tidak → file tetap ditulis (siap dipakai) dengan peringatan.

### 5.2 Nilai efektif

Urutan baca: `qt6ct.conf` milik user → `/etc/xdg/qt6ct/qt6ct.conf` → default. Peringatan untuk UI:

- `QT_QPA_PLATFORMTHEME` tidak berisi `qt6ct` pada lingkungan proses (konfig Qt tidak akan berlaku untuk aplikasi baru)
- `QT_STYLE_OVERRIDE` terdeteksi (dapat mengalahkan `style`)
- nilai efektif ≠ config kanonik
- `stylesheets` berisi entri milik user selain milik modul (informasi)

Catatan: yang dapat dibaca hanya lingkungan **proses ini**, bukan lingkungan sesi aplikasi lain; perlakukan sebagai petunjuk, bukan kepastian.

### 5.3 Penemuan (discovery)

| Jenis | Sumber | Sah jika |
|---|---|---|
| Style Qt | nama bawaan (`Fusion`, `Windows`) + berkas di folder plugin `styles/` + `kvantum`, `kvantum-dark` bila Kvantum ada | nama bawaan selalu; plugin: berkas `.so` berisi style |
| Tema Kvantum | folder E | berisi `<T>.kvconfig` dan `<T>.svg`; nama sama → prioritas terbaik menang |
| Skema warna qt6ct | folder B (urutan prioritas) | berkas `.conf` dengan `[ColorScheme]` |
| Tema ikon | sama dengan `gtk.md` §5.3 (berkas `index.theme`) | |

## 6. Menerapkan

Urutan `apply` (tiap langkah independen; hasil dikumpulkan dalam `ApplyReport` yang sama dengan `gtk.md`):

1. Validasi config.
2. Deteksi runtime (§5.1).
3. Tulis palet `colors/ysetting.conf` (B).
4. Tulis QSS `qss/ysetting.qss` (C), bila ada penyesuaian warna tambahan.
5. Merge `qt6ct.conf` (A).
6. Merge `kvantum.kvconfig` (D), hanya bila `style` = `kvantum*`.

### 6.1 `qt6ct.conf` (A)

- Merge **per baris**, tidak membaca-lalu-menulis-ulang seluruh file lewat parser: format, urutan, dan section lain (`[Interface]`, `[PaletteEditor]`, dst.) milik user/qt6ct harus utuh.
- Key terkelola: `[Appearance]` `style`, `icon_theme`, `custom_palette`, `color_scheme_path`; `[Fonts]` `general`, `fixed`; `[Interface]` `stylesheets` (hanya entri milik modul, lihat §6.3).
- Key lain (mis. `standard_dialogs`, `toolbutton_style`, `wheel_scroll_lines`) tidak disentuh.
- Nilai yang mengandung koma ditulis dengan tanda kutip; nilai dibaca dengan melepas kutip.
- Bila font di berkas lama berformat `@Variant(...)`, ia diganti ke format string (versi qt6ct terpasang yang tidak membaca format string belum diverifikasi, §11).
- File belum ada → dibuat lengkap (semua section dasar), jangan membuat file parsial.
- Tulis atomik, dan hanya bila isi berubah.

### 6.2 Palet (B) [PLANNED]

- `ysetting.conf` dimiliki penuh oleh modul (boleh ditimpa).
- Dihasilkan dari palet kanonik sesuai `light`/`dark`; ketiga state (`active`, `inactive`, `disabled`) diturunkan dengan aturan tetap (inactive = active; disabled = active dengan kontras turun) yang didefinisikan di `model.md`.
- `custom_palette=true` dan `color_scheme_path` menunjuk ke berkas ini.
- Bila warna kustom dimatikan: `custom_palette=false`, `color_scheme_path` dikosongkan; berkas `ysetting.conf` dibiarkan.

### 6.3 QSS (C) [PLANNED]

- `ysetting.qss` dimiliki penuh oleh modul.
- `[Interface] stylesheets` adalah **daftar** yang dapat berisi entri milik user. Modul hanya memastikan path `ysetting.qss` **ada** (atau **tidak ada** bila fitur dimatikan); entri lain dipertahankan urutannya.
- Daftar kosong ditulis `@Invalid()` bila format berkas yang ada memakainya.
- QSS tidak mengubah `QPalette`; aplikasi yang tidak menata widgetnya lewat style sheet tetap memakai palet B. Karena itu QSS hanya untuk penyesuaian tambahan, bukan pengganti palet (§11).

### 6.4 Kvantum (D)

- Merge `[General] theme=<nama>`; section lain (mis. daftar tema per-aplikasi) tidak disentuh.
- Tema harus ada di folder E; bila tidak ditemukan → dilaporkan, tidak ditulis.
- Varian gelap dipilih lewat nama style `kvantum-dark` di A, bukan lewat file D.

## 7. Kegagalan dan kasus tepi

| Kasus | Perilaku |
|---|---|
| Runtime Qt 6 tidak ada | semua target Qt dilewati, dilaporkan |
| qt6ct tidak terpasang | file tetap ditulis; peringatan "platform theme tidak ada" |
| `QT_QPA_PLATFORMTHEME` bukan `qt6ct` | peringatan; tidak diubah |
| `qt6ct.conf` rusak / tidak terbaca | error untuk target itu; tidak ditimpa |
| `qt6ct.conf` dengan format font `@Variant` | dikonversi ke string saat font diubah; selain itu tidak disentuh |
| Nilai mengandung newline/karakter kontrol | ditolak validasi (mencegah penyisipan key) |
| Nama font Pango tak terurai (tanpa ukuran) | error validasi; berkas tidak ditulis |
| Tema Kvantum tidak ada | D dilewati, dilaporkan |
| Path berisi koma atau kutip | di-escape sesuai aturan QSettings, atau ditolak bila tak aman |
| Berkas berupa symlink (dotfiles) | sama seperti `gtk.md` §7 |
| Konfigurasi tak lengkap | laporan komunitas menyebut aplikasi Qt dapat crash pada qt6ct versi tertentu bila config rusak; selalu tulis config lengkap dan valid |

## 8. Antarmuka kode

Tanda tangan indikatif.

```rust
// Pemetaan murni (mudah dites)
pub fn pango_to_qfont(pango: &str) -> Result<String>;           // "Sans 10" -> "Sans,10,-1,5,400,..."
pub fn render_color_scheme(p: &Palette, scheme: ColorScheme, slots: usize) -> String;
pub fn merge_qsettings_ini(existing: &str, edits: &[Edit]) -> String;   // Edit { section, key, value }
pub fn merge_stylesheets(existing: &str, ours: &Path, enabled: bool) -> String;
pub fn merge_kvconfig_theme(existing: &str, theme: &str) -> String;

// Deteksi dan discovery
pub fn detect_qt_runtime(dirs: &LibDirs) -> QtRuntime;     // qt6, qt6ct, kvantum
pub fn discover_qt_styles(dirs: &PluginDirs) -> Vec<String>;
pub fn discover_kvantum_themes(dirs: &SearchDirs) -> Vec<ThemeInfo>;
pub fn discover_qt6ct_schemes(dirs: &SearchDirs) -> Vec<SchemeInfo>;
pub fn read_effective(config_home: &Path, etc: &Path) -> QtEffective;

// Efek ke sistem (memakai ApplyReport dan TargetResult dari gtk.md)
pub fn apply(cfg: &…, env: &Environment) -> Result<ApplyReport>;
```

Semua fungsi yang menyentuh filesystem menerima direktori dasar sebagai parameter.

## 9. Pengujian

Otomatis:

- `pango_to_qfont`: ukuran bulat/pecahan, famili dengan spasi, tanpa ukuran → error.
- `merge_qsettings_ini`: file kosong, key ada/tidak, nilai ber-koma dikutip, section lain utuh, format font `@Variant` diganti, idempoten.
- `merge_stylesheets`: kosong/`@Invalid()`, entri user dipertahankan, tambah/hapus entri sendiri, tanpa duplikat, idempoten.
- `render_color_scheme`: jumlah slot sesuai parameter, urutan peran, hasil `light` ≠ `dark`, format `#AARRGGBB`.
- `merge_kvconfig_theme`: section `[Applications]` dan lainnya utuh.
- Round-trip: `render_color_scheme` → baca balik → warna sama.
- Discovery dengan folder sementara: skema/tema sah dan tidak sah, nama ganda lintas direktori.
- `apply` dengan runtime palsu: Qt 6 tidak ada → semua dilewati; Kvantum tidak ada → D dilewati dan A tetap ditulis.
- Property test untuk merge INI: idempoten, key terkelola tepat satu kali per section, baris milik user tidak hilang.

Manual:

| Aplikasi | Sesi | Yang diperiksa |
|---|---|---|
| aplikasi Qt6 (mis. `qt6ct` sendiri, `pavucontrol-qt`) | Wayland (niri/labwc) | style, palet terang/gelap, ikon, font |
| aplikasi Qt6 | XWayland | idem |
| aplikasi Qt6 dengan `style=kvantum` | Wayland | tema Kvantum terbaca |
| aplikasi Qt6 tanpa `QT_QPA_PLATFORMTHEME` | Wayland | peringatan di UI muncul, tampilan tidak berubah |

## 10. Informasi Tambahan 

- **Qt 5**: [PLANNED].
- **Palet warna dan Widget**: `colors/ysetting.conf`, `ysetting.qss` [PLANNED]
- **Aplikasi KDE** (`kdeglobals`/KColorScheme): Aplikasi yang tidak membaca `QT_QPA_PLATFORMTHEME` diabaikan, dalam hal ini qt6ct.
- **Format font**: apakah qt6ct di Artix yang terpasang membaca string QFont (bukan `@Variant`)? Tentukan bedasarkan versi runtime.
