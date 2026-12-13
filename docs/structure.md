# structure.md

Dokumen ini hanya membahas **letak file, nama, dan arah dependensi**. Skema config ada di `model.md`, aturan menulis kode di `conventions.md`, rincian per module di `module.md`.

---

## 1. Ringkasan

- Cargo workspace dengan satu crate per tanggung jawab.
- Dua artefak yang dijalankan: `ui` (user biasa), `helper` (root via Polkit).
- Aplikasi seminimal mungkin berinteraksi dengan shell. Satu-satunya jalur ke sistem adalah **file**, **D-Bus**, dan **API library (ABI/FFI)**. Jangan menjalankan perintah shell (`Command::new("nmcli")` dan sejenisnya) untuk fitur yang sudah punya jalur di atas.

## 2. Pohon repo

```
ysetting/
├── Cargo.toml
├── Cargo.lock
├── .gitignore
├── README.md
├── docs/                              dokumentasi per topik (lihat docs/index.md)
├── data/
│   ├── defaults/
│   │   └── default_settings.toml      nilai awal kanonik; disinkronkan dengan kode lewat test
│   └── polkit/
│       └── org.local.ysetting.policy  satu action per aksi helper
├── packaging/
│   └── artix/
│       └── PKGBUILD
└── crates/
    ├── core/                          package ysettings-core          (library)
    │   └── src/
    │       ├── lib.rs                 re-export Config/Error/Result, const APP_NAME
    │       ├── error.rs               Error, Result (error terpusat, tanpa panic)
    │       ├── fsutil.rs              operasi filesystem; write, read
    │       ├── ipc.rs                 HelperRequest / HelperResponse (varian sempit)
    │       ├── ffi/                   unsafe code ffi binding
    │       │   ├──gio.rs
    │       │   └──fonconfig.rs
    │       └── config/                userspace configuration
    │           ├── mod.rs             Config, load_from/save_to, config_home, config_file
    │           ├── media_theme.rs     [PLANNED] wallpaper, splashscreen
    │           ├── theme.rs           color-scheme, theme
    │           ├── fonts.rs           fonts
    │           └── icons.rs           theme: icon, cursor
    │
    ├── adapters/                      package ysettings-adapters      (library, tanpa root)
    │   └── src/
    │       ├── lib.rs
    │       ├── gtk.rs                 settings.ini GTK3+GTK4 (merge), gsettings via libgio, ysetting-gtk.css, cek runtime GTK
    │       ├── qt.rs                  qt6ct.conf + .qss, cek runtime Qt6
    │       ├── fontconfig.rs          libfontconfig via FFI
    │       └── wm/
    │           ├── mod.rs             trait WMPresetAdapter (agnostik WM)
    │           ├── niri.rs
    │           └── labwc.rs
    │
    ├── sys-ipc/                       package ysettings-sys-ipc       (library, tanpa root)
    │   └── src/
    │       ├── network/
    │       │   ├── nm.rs              wifi, plane mode, VPN profil (NetworkManager via D-Bus)
    │       │   └── bluez.rs           bluetooth (BlueZ via D-Bus)
    │       ├── hardware/
    │       │   ├── audio.rs           libpipewire / libpulse
    │       │   ├── power.rs           upower / libupower-glib + file
    │       │   ├── printer.rs         libcups
    │       │   └── storage.rs         libudisks2
    │       └── general/
    │           └── apps.rs            .desktop, mimeapps.list (file)
    │
    ├── helper/                        package ysettings-helper        (binary root)
    │   └── src/
    │       ├── main.rs                entry point; baca request, balas response
    │       ├── dispatch.rs            HelperRequest → action
    │       ├── validate.rs            validasi argumen/path terpusat
    │       └── actions/               satu file per aksi ber-root (zram, locale, timezone, account, update via libalpm, display manager, ...)
    │
    └── ui/                            package ysettings-ui            (binary ysettings)
        └── src/
            ├── main.rs                CLI sementara (clap); akan diganti GUI
            ├── app_state.rs
            ├── search.rs              indeks pencarian lintas halaman
            ├── backend.rs             fasad: sys-ipc langsung atau helper via pkexec
            └── pages/                 mod.rs (registry) + satu folder per kategori menu
                ├── appearance/        media_theme, color_scheme, fonts, icons, app_style
                ├── network/           wifi (+plane mode), hotspot, vpn, dns, firewall, bluetooth
                ├── hardware/          input, display, audio, power, printer, storage
                └── general/           account, regional, applications, update, about
```

Catatan: rincian metode per menu (siapa memakai file, D-Bus, atau FFI) ada di `module.md`. Menu yang metodenya belum diputuskan: media theme, hotspot, firewall, input device, display & monitor, account.

## 3. Pemetaan nama: folder → package → artefak

| Folder | Package (di `use`, `-` jadi `_`) | Artefak |
|---|---|---|
| `crates/core` | `ysettings-core` → `ysettings_core` | library |
| `crates/adapters` | `ysettings-adapters` → `ysettings_adapters` | library |
| `crates/ui` | `ysettings-ui` | binary `ysettings` |
| `crates/sys-ipc` | `ysettings-sys-ipc` → `ysettings_sys_ipc` | library |
| `crates/helper` | `ysettings-helper` | binary root, di-install ke `/usr/lib/ysetting/` |

- Nama package `ysettings-core`, **bukan** `core`, karena `core` bentrok dengan crate bawaan Rust.
- Dependensi bersama dideklarasikan sekali di `[workspace.dependencies]` (`serde`, `toml`, `thiserror`, `clap`, dan crate internal), lalu dipakai dengan `xxx.workspace = true`.

## 4. Arah dependensi

```
ui ──► adapters ──► core
ui ──► sys-ipc  ──► core
ui ─ ─ ─(pkexec, bukan dependensi kode)─ ─► helper ──► core
```

Aturan:

1. Dependensi tidak boleh melingkar. `core` tidak boleh bergantung ke crate lain di workspace.
2. `helper` **tidak boleh** bergantung ke crate internal selain `ysettings-core` (bukan `adapters`, `sys-ipc`, `ui`). Dependensi eksternal yang memang dibutuhkan (mis. binding `libalpm`) boleh, tapi tiap penambahan harus dipertimbangkan karena binary ini berjalan sebagai root.
3. `ui` ke `helper` hanya lewat proses (`pkexec`) dengan tipe pesan dari `core/ipc.rs`, tidak lewat panggilan fungsi.
4. `adapters` hanya menulis file milik user; `sys-ipc` hanya memakai API tanpa root. Apa pun yang butuh root masuk `helper`.

## 5. Artefak dan lokasi saat runtime

| Apa | Lokasi | Dibuat oleh |
|---|---|---|
| Config kanonik | `$XDG_CONFIG_HOME/ysetting/config.toml` (fallback `~/.config/...`) | `core::Config::save_to` |
| GTK3 / GTK4 | `<config_home>/gtk-3.0/settings.ini`, `gtk-4.0/settings.ini` | `adapters::gtk` |
| GTK CSS | `<config_home>/.../ysetting-gtk.css` | `adapters::gtk` |
| Qt | `qt6ct.conf`, `.qss` | `adapters::qt` |
| Nilai gsettings | dconf | `adapters::gtk` via libgio |
| Binary helper | `/usr/lib/ysetting/ysetting-helper` | `PKGBUILD` |
| Policy Polkit | `/usr/share/polkit-1/actions/org.local.ysetting.policy` | `PKGBUILD` |

Path binary helper di anotasi `exec.path` pada policy harus **persis** sama dengan path hasil install.

## 6. Di mana menaruh kode baru

| Jenis kode | Taruh di | Syarat |
|---|---|---|
| Tipe config dan validasi nilai | `core/src/config/<kategori>.rs` | tanpa I/O sistem |
| Pesan ke helper | `core/src/ipc.rs` | satu varian sempit per aksi |
| Menulis file config user (GTK, Qt, WM, font, cursor) | `adapters/` | `config_home` sebagai parameter; merge, bukan timpa |
| API tanpa root (D-Bus, FFI library, baca `/proc` dan `/sys`) | `sys-ipc/` | tidak dipakai oleh `helper` |
| Menulis `/etc`, mengubah paket, akun, zram, locale/timezone | `helper/src/actions/` | validasi di `validate.rs`; test wajib |
| Tampilan dan interaksi | `ui/src/pages/<kategori>/` | tanpa logika sistem; panggil lewat `backend.rs` |
| Util lintas crate yang benar-benar umum | modul bernama jelas di `core/` (mis. `fsutil.rs`) | hindari `utils.rs` serbaguna |
| Binding library C (`unsafe`) | `<crate>/src/ffi/<library>.rs` | satu file per library; wrapper aman; tidak ada `unsafe` di luar `ffi/` |

Menambah file di sebuah crate selalu butuh dua langkah: buat file, lalu daftarkan `pub mod nama;` di `lib.rs`/`mod.rs` induknya. File yang tidak didaftarkan diabaikan compiler.
