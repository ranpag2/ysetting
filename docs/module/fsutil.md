# core/fsutil

| | |
|---|---|
| Kode | `crates/core/src/fsutil.rs` |
| Peran | satu-satunya pintu ke filesystem untuk seluruh workspace (termasuk `helper`) |
| Dependensi | hanya `std` |

## 1. Tujuan

Semua operasi filesystem (baca, tulis, cek ada atau jenis, buat direktori, daftar isi, hapus, salin, backup) lewat modul ini. Alasannya:

- **Keamanan di satu tempat**: tulis atomik, symlink, izin file, dan pengecekan path ada di satu implementasi yang dites, bukan disalin ke tiap adapter.
- **Error seragam**: setiap kegagalan membawa path dan nama operasi (`conventions.md §3`).
- **Dapat diaudit**: untuk `helper` yang berjalan sebagai root, daftar tempat yang menyentuh disk sama dengan isi satu file.

## 2. Aturan pemakaian

- Tidak ada `std::fs::*`, `File`, `OpenOptions`, atau metode `Path` yang menyentuh disk (`exists`, `is_file`, `is_dir`, `metadata`, `read_dir`, `canonicalize`, `read_link`) di luar `fsutil.rs`. Ditegakkan lint (`conventions.md §7`).
- Semua fungsi menerima path eksplisit. Tidak ada fungsi yang menebak `HOME` atau `XDG_*` (`conventions.md §6`).
- Tidak mencetak dan tidak panic. Hasil dan temuan dikembalikan sebagai nilai.
- `Path::exists()` tidak dipakai karena menelan error (izin ditolak dianggap "tidak ada"). Gunakan `exists`/`kind` di sini yang membedakan keduanya.

## 3. Antarmuka

Tanda tangan indikatif.

```rust
pub const MAX_TEXT_BYTES: u64 = 1 << 20;   // batas baca teks bawaan

pub enum FileKind { File, Dir, Symlink, Other }

pub struct WriteOptions {
    pub mode: Option<u32>,   // None: pertahankan mode file lama; file baru 0o644
}

// Baca
pub fn read_text(path: &Path, isOptional: bool) -> Result<Option<String>>;  // UTF-8 ketat, batas MAX_TEXT_BYTES; tidak ada -> None
pub fn read_bytes(path: &Path, max: u64) -> Result<Vec<u8>>;
pub fn list_dir(path: &Path, withRecursive: bool) -> Result<Vec<PathBuf>>;  // terurut, tidak rekursif

// Cek
pub fn kind(path: &Path) -> Result<Option<FileKind>>;                       // mengikuti symlink; None = tidak ada
pub fn is_file(path: &Path) -> Result<bool>;
pub fn is_dir(path: &Path) -> Result<bool>;

// Tulis
pub fn write_atomic(path: &Path, data: &[u8], opts: &WriteOptions) -> Result<()>;
pub fn write_if_changed(path: &Path, data: &str, opts: &WriteOptions) -> Result<bool>;  // true = berubah
pub fn copy_file(from: &Path, to: &Path, opts: &WriteOptions) -> Result<()>;            // atomik

// Direktori dan hapus
pub fn create_dir_all(path: &Path, mode: u32) -> Result<()>;
pub fn remove_file(path: &Path) -> Result<bool>;                    // false = sudah tidak ada
pub fn backup_file(path: &Path) -> Result<PathBuf>;                 // salin ke <nama>-<stempel>.bak

// Path
pub fn resolve_symlink(path: &Path) -> Result<PathBuf>;
pub fn ensure_within(base: &Path, path: &Path) -> Result<PathBuf>;  // path hasil, atau error bila keluar dari base
```

## 4. Perilaku

### 4.1 Tulis atomik (`write_atomic`)

1. `resolve_symlink(path)`: bila `path` symlink (dotfiles), yang diganti adalah file tujuannya, bukan linknya. Batas 40 tingkat; direktori induk tujuan harus ada.
2. Tentukan mode: `opts.mode`, bila `None` pakai mode file lama, bila tidak ada pakai `0o644`. File berisi data sensitif memakai `0o600` (`conventions.md §9`). Mode selalu ditetapkan eksplisit, tidak mengandalkan umask.
3. Buat file sementara **di direktori yang sama** (agar `rename` atomik), dengan `create_new`. Namanya unik (`.<nama>.tmp-<pid>-<penghitung>`).
4. Tulis seluruh isi, lalu `sync_all`.
5. `rename` ke tujuan.
6. `fsync` direktori induk.

Bila langkah mana pun gagal, file sementara dihapus dan file lama tidak berubah. Tidak ada fallback tulis langsung: bila `rename` gagal (mis. file adalah mount point), hasilnya error.

### 4.2 Hanya bila berubah (`write_if_changed`)

Membaca isi lama (`read_text_optional`), membandingkan dengan isi baru, dan memanggil `write_atomic` hanya bila berbeda. Nilai balik `true` dipakai adapter untuk mengisi `ApplyReport`.

### 4.3 Baca

- Teks harus UTF-8 sah dan tidak melebihi batas ukuran. Bila gagal, hasilnya error dan file **tidak ditimpa** (`adapters/index.md §8`).
- `read_text_optional` hanya mengubah "tidak ada" menjadi `None`; error lain (izin, bukan UTF-8) tetap error.

### 4.4 Path aman (`ensure_within`)

Dipakai untuk operasi yang path-nya berasal dari luar (hapus font user, aksi `helper`). Base dan path dinormalisasi (`canonicalize`; untuk path yang belum ada, induknya), lalu dibandingkan dengan `Path::starts_with` (`conventions.md §9`). Path yang lolos hanya lewat symlink ke luar base ditolak.

### 4.5 Backup

`backup_file` menyalin file ke `<nama>.bak-<stempel>` di direktori yang sama sebelum ditimpa. Dipakai oleh `Config::load_from` saat file kanonik rusak (`model.md §5`).

## 5. Error

Setiap kegagalan menjadi `Error::Io { path, source }` yang dibuat di sini lewat `map_err` pada titik kegagalan, dengan nama operasi di pesan. Pemanggil tidak membungkus ulang `io::Error`.

## 6. Pengujian

Otomatis (folder sementara lewat `fsutil::TempDir`, `conventions.md §10`):

- `write_atomic`: file baru, timpa file lama, mode baru vs mode lama dipertahankan, `0o600`, direktori induk tidak ada, file sementara tidak tertinggal setelah gagal.
- Symlink: tujuan diganti, link tetap link; rantai symlink; loop ditolak.
- `write_if_changed`: isi sama mengembalikan `false` dan mtime tidak berubah.
- `read_text`: bukan UTF-8 ditolak; melebihi batas ditolak; `read_text_optional` untuk file tidak ada.
- `kind`: izin ditolak tidak dilaporkan sebagai "tidak ada".
- `ensure_within`: `..`, symlink keluar base, path absolut lain.
- `backup_file`: nama tidak bentrok pada pemanggilan beruntun.
- Property test: `write_atomic` lalu `read_text` selalu mengembalikan isi yang sama untuk byte UTF-8 sah apa pun.

## 7. Informasi tambahan

- **Penguncian antar-proses** (dua instance menulis bersamaan): tidak ada; atomik mencegah file setengah tertulis, tapi penulisan terakhir yang menang. [PLANNED]
