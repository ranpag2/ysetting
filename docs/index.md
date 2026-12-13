# index.md

Pintu masuk dokumentasi. Isinya hanya peta: dokumen mana membahas apa, dan urutan membacanya.

## 1. Peta dokumen
Tabel: dokumen | membahas | tidak membahas | status.
- `structure.md`: letak file, nama, arah dependensi; tidak membahas skema atau gaya kode
- `model.md`: skema config, default, validasi, aturan perubahan
- `conventions.md`: aturan menulis kode (lint, error, unsafe/FFI, test)
- `module/adapters/index.md`: kontrak dan aturan bersama semua adapter
- Belum ada [PLANNED]: `packaging.md`, dokumen `sys-ipc`, `helper`, `wm`, `ui`

## 2. Urutan baca
Per tujuan, bukan per nama file:
- Ingin paham proyek: README → `structure.md` → `model.md`
- Menambah field config: `model.md §7` → adapter terkait
- Menambah adapter: `module/adapters/index.md` (§ template)
- Menulis atau me-review kode: `conventions.md`

## 3. Satu fakta, satu rumah
Tabel: topik | dokumen pemilik | dokumen lain.
Dokumen lain hanya menautkan, tidak menyalin.
- skema dan default → `model.md`
- aturan teks, tulis atomik, merge, symlink → `module/adapters/index.md`
- unsafe/FFI, env, error → `conventions.md`
- lokasi runtime dan nama package → `structure.md`

## 4. Cara menulis dan merujuk
- format rujukan: `file.md §N.M`; nomor bagian tidak boleh loncat
- tag `[PLANNED]`: masih dalam perencanaan, belum ada keputusan
- nama field: `tabel.field` sesuai TOML
- "tanda tangan indikatif": yang final ada di kode
- bahasa: dokumen Indonesia, identifier Inggris

## 5. Memperbarui dokumen
Checklist singkat:
- mengubah model → `default_settings.toml`, `model.md §3`, pemetaan di tiap adapter
- me-rename sesuatu → `grep -rn` seluruh `docs/` dan README
- menambah dokumen → daftarkan di §1