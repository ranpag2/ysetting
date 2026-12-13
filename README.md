# ysetting

Aplikasi pengaturan sistem (system settings) untuk desktop Linux berbasis Wayland, ditulis dengan Rust. Satu tempat untuk mengatur tampilan, jaringan, perangkat keras, dan pengaturan umum, tanpa harus bergantung pada GNOME Settings atau KDE System Settings.

> **Status: planned.** Semua masih dalam rencana.

### Kenapa ada proyek ini

Pengguna window manager ringan (Niri, Labwc, dan sejenisnya) biasanya tidak punya panel pengaturan terpadu. Mengganti tema, font, atau cursor berarti mengedit beberapa file config terpisah (GTK, Qt, fontconfig, compositor) dan mengatur Wi-Fi, Bluetooth, atau firewall lewat alat yang berbeda-beda.

ysetting menyimpan **satu config**, lalu menerjemahkannya ke semua tempat yang perlu. Contohnya, satu pilihan "Dark" diterapkan ke aplikasi GTK dan Qt sekaligus.

---

### Fitur yang direncanakan

<table>
  <tr>
    <th>Kategori</th>
    <th>Isi</th>
    <th>Cara kerja</th>
  </tr>
  <tr>
    <td><strong>Appearance</strong></td>
    <td>

```text
- Media Theme (Wallpaper, Splash Screen)
- Color
- Fonts (Font, Font Management)
- Icons (Icon Theme, Cursor Theme)
- Application Style (Widget Style, Window Decoration)
```

</td>
    <td>Menulis file config user</td>
  </tr>
  <tr>
    <td><strong>Network</strong></td>
    <td>
      
```text
- Wi-Fi & Plane Mode
- Hotspot
- VPN
- DNS
- Firewall
- Bluetooth
```

</td>
    <td>NetworkManager dan BlueZ lewat D-Bus; firewall lewat helper</td>
  </tr>
  <tr>
    <td><strong>Hardware</strong></td>
    <td>

```text
- Input (keyboard, mouse, touchpad)
- Display & Monitor (ukuran, orientasi, brightness, suhu warna, multi-monitor)
- Audio
- Power
- Printer
- Memory & Storage (RAM, zram, disk internal dan eksternal)
```

</td>
    <td>PipeWire, protokol Wayland, udisks2, CUPS, `/sys`, `/proc`</td>
  </tr>
  <tr>
    <td><strong>General</strong></td>
    <td>

```text
- Account (user, password manager)
- Regional (bahasa, format, zona waktu)
- Aplikasi (default app, asosiasi file)
- Update
- About
```

</td>
    <td>Campuran; sebagian butuh hak root</td>
  </tr>
</table>

---

### Cara kerja

Aplikasi dibagi menjadi beberapa bagian dengan hak akses yang dipisah, supaya bagian yang berhak root sekecil mungkin:

```
┌─────────────────────────────┐
│  Aplikasi settings (user)   │   tampilan dan pencarian
└──────┬───────────┬──────────┘
       │           │ minta aksi berhak istimewa
       │           ▼
       │     ┌────────────────────┐
       │     │ Helper (root)      │   hanya lewat Polkit,
       │     │ firewall, zram,    │   hanya aksi yang didefinisikan sempit,
       │     │ zona waktu, update │   semua input divalidasi
       │     └────────────────────┘
       ▼
 file config user  ·  D-Bus (NetworkManager, BlueZ)  ·  PipeWire  ·  protokol Wayland
```

Prinsip yang dipegang:

1. **Satu sumber kebenaran.** Semua pengaturan disimpan di `~/.config/ysetting/config.toml`. File GTK, Qt, dan lainnya adalah turunan yang dihasilkan.
2. **Tidak menimpa file kamu.** File config yang sudah ada digabung (merge): hanya key yang dikelola yang diubah, komentar dan pengaturan lain dibiarkan.
3. **Hak root seminimal mungkin.** Hanya satu program kecil yang berjalan sebagai root, hanya melayani aksi tertentu, dan setiap aksi punya aturan otorisasi Polkit sendiri.
4. **Tidak bergantung pada systemd.**
5. **Penulisan file atomik.** Config tidak akan tertinggal setengah tertulis kalau proses terhenti.

---

### Dokumen

Baca penjelasan teknis proyek lebih lengkap di [docs/index.md](docs/index.md)

