# conventions.md

Aturan teknis penulisan kode. Tidak memuat keputusan desain.

## 1. Toolchain

- Edition 2024, `rust-version = "1.85"` di `[workspace.package]`.
- Format memakai `rustfmt` bawaan, tanpa `rustfmt.toml`.
- Peringatan compiler dan clippy diperlakukan sebagai error di CI dan sebelum commit (lihat §12).

## 2. Lint

Dipusatkan di workspace, dipakai tiap crate lewat `[lints] workspace = true`.

```toml
[workspace.lints.rust]
unsafe_code = "deny"

[workspace.lints.clippy]
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
dbg_macro = "deny"
print_stdout = "deny"
print_stderr = "deny"
cast_possible_truncation = "deny"
cast_possible_wrap = "deny"
cast_sign_loss = "deny"
```

```toml
# clippy.toml
allow-unwrap-in-tests = true
allow-expect-in-tests = true
```

- `deny`, bukan `forbid`, supaya modul FFI bisa mengizinkan `unsafe` secara lokal (§4).
- Crate binary `ui` boleh mencetak: `#![allow(clippy::print_stdout, clippy::print_stderr)]` hanya di `main.rs`.
- Mengecualikan sebuah lint dilakukan sesempit mungkin (`#[allow(...)]` pada satu item, disertai komentar alasan), bukan di tingkat crate.

## 3. Error

- Fungsi yang bisa gagal mengembalikan `Result`; propagasi dengan `?`. Tidak ada `unwrap`/`expect`/`panic!` di luar test (ditegakkan lint §2).
- Jangan menambah `impl From<io::Error>` (atau error library lain) tanpa konteks. Konversi dilakukan eksplisit di titik kegagalan lewat `map_err`, supaya path atau nama operasi ikut terbawa.
- Error dari library eksternal (D-Bus, FFI, parser) disimpan sebagai `#[source]`, bukan di-`to_string()`, agar rantai penyebabnya tidak hilang.
- Teks `Display` sebuah varian tidak mengulang teks `source`-nya. Rantai dicetak di titik masuk binary:

  ```rust
  fn report(e: &dyn std::error::Error) {
      eprintln!("error: {e}");
      let mut cause = e.source();
      while let Some(c) = cause {
          eprintln!("  disebabkan oleh: {c}");
          cause = c.source();
      }
  }
  ```

- Varian error baru hanya ditambah bila pemanggil perlu menanganinya berbeda; kalau tidak, pakai varian yang sudah ada.
- Hanya titik masuk binary yang mengubah `Err` menjadi exit code.

## 4. `unsafe` dan FFI

- `unsafe` hanya boleh ada di dalam folder `src/ffi/` pada crate yang membutuhkannya. Folder itu dideklarasikan sebagai `#[allow(unsafe_code)] mod ffi;` (privat, tidak pernah `pub mod`), sehingga izin berlaku untuk semua file di dalamnya. Satu file per library C (mis. `ffi/gio.rs`, `ffi/fontconfig.rs`).
- Isi `ffi/` adalah wrapper aman: tipe Rust dengan `Drop`, error yang sudah dipetakan ke `Error`, dan fungsi tanpa `unsafe` di tanda tangannya, yang diekspos sebagai `pub(crate)` ke modul lain di crate yang sama. Crate `*-sys` hanya boleh di-`use` dari dalam `ffi/`. Modul seperti `gtk.rs` dan `fontconfig.rs` tidak berisi `unsafe` sama sekali.
- Setiap resource C dibungkus tipe Rust dengan `Drop` yang memanggil fungsi pelepas yang tepat (`g_object_unref`, `g_free`, `FcPatternDestroy`, dan sejenisnya). Tidak ada pelepasan manual di luar `Drop`.
- Pointer hasil panggilan C diperiksa NULL sebelum dipakai, lalu diubah menjadi `Error`.
- String ke C: `CString::new(s)` dapat gagal bila ada NUL; kegagalan itu dipetakan ke `Error`.
- String dari C: salin ke `String`/`PathBuf` segera. Jangan menyimpan pointer milik C melewati panggilan lain yang bisa membebaskannya.
- API publik crate tidak mengekspos pointer mentah maupun tipe dari crate `*-sys`.
- Panic tidak boleh melintasi batas FFI. Callback `extern "C"` tidak boleh panic (bungkus dengan `catch_unwind` bila memanggil kode yang tidak terjamin).
- Tidak ada `unsafe impl Send/Sync` tanpa komentar `// SAFETY:` yang merujuk jaminan thread dari library C tersebut. Bawaannya, handle library tidak dibagi antar thread.
- `ffi/` ditaruh di crate yang memakainya. Crate `core` tidak memuat `ffi/` kecuali sangat perlu; binding library desktop (`gio`, `fontconfig`) berada di `adapters/src/ffi/`.
- Bila `ffi/` terpaksa ada di `core`, seluruhnya berada di balik feature Cargo `desktop-ffi` (`#[cfg(feature = "desktop-ffi")] mod ffi;`). Feature ini tidak aktif secara default, dan crate `*-sys` yang terkait dideklarasikan `optional = true`.
- `helper` tidak boleh mengaktifkan feature FFI desktop (`desktop-ffi`) maupun bergantung pada crate yang menautkan `libgio`/`libfontconfig`. Binary yang berjalan sebagai root hanya menautkan library yang memang ia butuhkan (mis. `libalpm`).
- Tiap feature yang mengaktifkan FFI didokumentasikan di `Cargo.toml` (komentar: library C yang ditautkan dan crate pemakainya).
- CI membangun `helper` tanpa feature FFI desktop dan memeriksa bahwa binary hasilnya tidak menautkan library tersebut (mis. `ldd` atau `cargo tree -p ysettings-helper -e features`).

## 5. Proses eksternal

Dipakai hanya bila tidak ada jalur lain. Aturannya:

- `Command::new(<path absolut>)` dengan satu `.arg()` per argumen. Tidak pernah `sh -c` atau string perintah tunggal.
- `.env_clear()` lalu set variabel yang perlu saja. Bila output akan diparse, set `LC_ALL=C`.
- Periksa `status.success()`; tangkap `stderr` dan sertakan ke dalam error.
- Beri batas waktu untuk proses yang bisa menggantung.
- Output yang diparse harus format yang stabil dan terdokumentasi (mis. mode terstruktur/terpisah-null), bukan teks tampilan.

## 6. Lingkungan dan state global

- `std::env::var*` hanya dipanggil di titik masuk binary, dengan satu pengecualian: `core::config::config_home()`. Fungsi itu hanya membungkus `config_home_from(xdg: Option<OsString>, home: Option<OsString>) -> Result<PathBuf>`, fungsi murni yang menerapkan aturan di bawah dan dites tanpa menyentuh environment. Fungsi lain, termasuk semua adapter, menerima hasilnya sebagai parameter dan tidak membaca environment.
- `env::set_var` dan `env::remove_var` bersifat `unsafe` di edition 2024: tidak dipakai, termasuk di test.
- Variabel `XDG_*` yang kosong atau berisi path relatif diperlakukan sebagai tidak diset. `HOME` kosong atau tidak ada menghasilkan error.
- Tidak ada `static mut`. Cache dalam proses disimpan di struct milik pemanggil; bila global tak terhindarkan, pakai `std::sync::OnceLock`.

## 7. Tipe dan konversi

- Himpunan nilai tertutup direpresentasikan sebagai `enum`, bukan `String`. String diurai sekali di batas (`FromStr`), sesudahnya hanya enum yang beredar.
- Path bertipe `Path`/`PathBuf`/`OsStr`. Tidak ada `path.to_str().unwrap()`; `display()` atau `to_string_lossy()` hanya untuk pesan.
- Konversi numerik yang bisa memotong atau mengubah tanda memakai `try_from`/`try_into` dan error dipropagasi, bukan `as` (ditegakkan lint §2). Aritmetika atas nilai dari luar memakai `checked_*` atau `saturating_*`.
- Parameter fungsi menerima bentuk yang paling umum: `&str`, `&Path`, `&[T]`, bukan `&String`, `&PathBuf`, `&Vec<T>`.
- Visibilitas default privat. `pub(crate)` untuk berbagi antar file dalam satu crate; `pub` hanya untuk API yang memang dipakai crate lain.

## 8. Output

- Library tidak memanggil `println!`, `eprintln!`, atau `dbg!`. Temuan dan peringatan dikembalikan sebagai nilai; hanya binary yang memutuskan cara menampilkannya.

## 9. Kode `helper` (berjalan sebagai root)

- Request dibaca dari stdin dengan batas ukuran (`Read::take(LIMIT)`); melebihi batas = ditolak.
- Tipe request memakai `#[serde(deny_unknown_fields)]`.
- Membandingkan path memakai `Path::starts_with` pada path yang sudah dinormalisasi (`canonicalize` atau tolak komponen `..`), bukan perbandingan string.
- Izin file ditetapkan eksplisit saat dibuat (`OpenOptionsExt::mode`), tidak mengandalkan umask yang diwarisi. File yang berisi data sensitif dibuat dengan mode `0o600`.
- Data sensitif (password, isi file akun) tidak boleh masuk pesan error atau log.
- Tidak ada `Command` yang memakai input request sebagai nama program.

## 10. Test

- Unit test: `#[cfg(test)] mod tests` di file yang sama. Test integrasi dan property test: folder `tests/` pada crate, hanya memakai API `pub`.
- Property test dinamai `tests/prop_<topik>.rs`; folder `proptest-regressions/` ikut di-commit.
- Folder sementara dibuat lewat guard RAII (`Drop` menghapus), dengan nama unik per test. Test tidak membaca atau mengubah `HOME`/`XDG_*` dan tidak bergantung pada urutan eksekusi.
- Nama test berupa kalimat `snake_case` yang menyebut kondisi dan hasil, mis. `rejects_newline_injection`.
- Hasil transformasi teks dibandingkan dengan `assert_eq!` terhadap string utuh. `contains` hanya bila memang hanya sebagian yang dijamin.
- Test yang butuh library atau layanan sistem asli diberi `#[ignore = "butuh <apa>"]` dan dijalankan dengan `cargo test -- --ignored`. Jangan melewatinya diam-diam dengan `return` di awal (test tampak lolos padahal tidak jalan).
- Tidak ada `thread::sleep` untuk menunggu hasil.
- Bug yang diperbaiki disertai satu test yang gagal sebelum perbaikan.

## 11. Dependensi dan komentar

Dependensi:

- Ditambah di `[workspace.dependencies]` dengan `default-features = false` dan fitur yang dibutuhkan ditulis eksplisit.
- Versi caret minimum yang sudah diuji; tidak ada `*`. Dependensi git wajib menyertakan `rev`.
- `Cargo.lock` di-commit.

Komentar:

- Identifier memakai bahasa Inggris; komentar, doc comment, dan pesan error memakai bahasa Indonesia.
- `//!` di awal modul untuk tujuan modul; `///` untuk item publik yang perilakunya tidak jelas dari namanya.
- Komentar menjelaskan **kenapa**, bukan **apa**. Alasan keamanan ditulis di dekat kodenya.

## 12. Sebelum commit

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
