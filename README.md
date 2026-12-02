# Line Follower Fire Fighter V3 — Panduan Desain & Perakitan

Folder ini berisi dokumentasi lengkap untuk merakit robot **Line Follower Fire Fighter V3** (`LineFollower_FireFighter_V3.sc`) yang sudah disesuaikan dengan komponen fisik: **Motor TT Kuning + Roda 65 mm**, **Ball Caster Logam CY-15A**, **Driver Motor TB6612FNG**, **ESP32**, dan **Kipas 20×20 mm**.

## Daftar Dokumen

- [`CARA-RANGKAI-MEKANIK.md`](./CARA-RANGKAI-MEKANIK.md) — Urutan perakitan mekanik (chassis, motor TT, ball caster, sistem snap-fit Lego `AeroCowl`, kipas 20×20 mm, dan spoiler).
- [`WIRING-ESP32-TB6612.md`](./WIRING-ESP32-TB6612.md) — Panduan pengkabelan **ESP32 (pin ke atas)** ↔ **TB6612FNG (pin ke bawah)** lewat slot kabel `AeroCowl`, tabel pinout lengkap, dan diagram daya.

## Daftar Part 3D Print (`LineFollower_FireFighter_V3.sc`)

| Body | Warna di CAD | Fungsi | Orientasi Cetak | Support? |
| :--- | :--- | :--- | :--- | :--- |
| `BaseChassis` | Abu-abu | Plat utama + rel depan + bar sensor IR 8-ch + **6 stud Lego (`Ø3.4 mm`)** | Flat di bed (`Z = 0`) | Tidak perlu |
| `AeroCowl` | Merah | Penutup baterai & elektronik + tray ESP32 + tray TB6612 + shroud kipas 20×20 mm + **6 socket Lego (`Ø3.8 mm`)** | Flat di bed (`Z = 4`) | Minimal / tidak perlu |
| `MotorClamp_R` & `MotorClamp_L` | Merah | Klem U-arch motor TT kiri & kanan (slot as dual-shaft + lubang baut M3) | Flat di bed (`Z = 4`) | Tidak perlu |
| `RailBridge` | Merah | Jembatan geser rel depan + dudukan ball caster CY-15A + cradle flame sensor | Terbalik (`Z = 10` di bawah) atau tegak | Minimal |
| `RearSpoiler` | Merah | Sayap belakang estetika & pelindung area ESP32/TB6612 | Rebahan di sisi belakang | Minimal |

## Daftar Komponen (BOM)

| No | Komponen | Spesifikasi | Jumlah |
| :--- | :--- | :--- | :---: |
| 1 | Motor DC Gearbox Kuning (TT Motor) | Dual-shaft lurus (`18.8 × 22.5 × 70 mm`) | 2 |
| 2 | Roda Karet TT | Diameter `65 mm`, lebar `~26 mm` | 2 |
| 3 | Ball Caster Logam (CY-15A) | Tinggi `~20 mm`, pitch baut `39–40 mm`, lubang M4 | 1 |
| 4 | Driver Motor TB6612FNG | Breakout merah (`20.3 × 20.3 mm`), pin header mengarah ke bawah | 1 |
| 5 | Mikrokontroler ESP32 | SuperMini / DevKit mini (pin header mengarah ke atas) | 1 |
| 6 | Kipas DC Pemadam Api | `20 × 20 mm` (pitch baut `16 × 16 mm`, lubang `Ø2.4 mm`) | 1 |
| 7 | Sensor Garis IR 8-Channel | Pitch sensor `13 mm` (`ir_pitch`) | 1 |
| 8 | Sensor Api (Flame Sensor) | Modul 1-ch di `FlameCradle` | 1 |
| 9 | Baterai + Step-Down (Buck) | 2S Li-Ion 18650 / 2S LiPo (7.4–8.4 V) + Buck 5V untuk ESP32 | 1 set |
| 10 | Saklar Power (Rocker Switch) | Mini rocker `12 × 9 mm` (di sisi kanan `AeroCowl`) | 1 |
| 11 | Baut & Mur | 4× M3×10 (klem motor), 4× M3×30 (baut gearbox TT), 2× M4×12 (ball caster), 4× M2×14 (kipas), kabel ties kecil (baterai) | 1 set |

## Rekomendasi Setting 3D Print (PLA / PETG)

- **Layer height:** `0.2 mm`
- **Wall / Perimeter:** `3 wall` (`1.2 mm`) agar stud & socket Lego kuat dan tidak mudah patah.
- **Infill:** `20–25%` (Gyroid / Grid).
- **Toleransi Lego Snap-Fit:** Parameter `lego_stud_d = 3.4 mm` dan `lego_socket_d = 3.8 mm` (clearance `0.2 mm` per sisi). Jika hasil print printer kamu terasa terlalu ketat atau longgar, cukup ubah parameter `lego_socket_d` di tabel Parameters SolidCraft (misal `3.7 mm` untuk lebih ketat, `3.9 mm` untuk lebih longgar) — semua 6 socket akan otomatis mengikuti.
