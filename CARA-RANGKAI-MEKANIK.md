# Panduan Perakitan Mekanik — Line Follower Fire Fighter V3

Dokumen ini menjelaskan urutan pemasangan seluruh part mekanik agar posisi roda, ball caster, dan konektor Lego `AeroCowl` pas dan sejajar (level).

---

## 1. Pasang Ball Caster Logam (CY-15A) ke `RailBridge`

1. Posisikan ball caster logam CY-15A di bagian **bawah** `CasterPad` secara **memanjang depan-belakang (sumbu Y)**.
2. Sejajarkan kedua lubang flange CY-15A dengan 2 lubang **M4 (`Ø4.2 mm`)** berjarak `39.5 mm` di `CasterPad`.
3. Kencangkan dengan **2× baut M4×12 + mur** (kepala baut di bawah, mur di atas `CasterPad` — area mur bebas dari `FlameCradle`).
4. Geser `RailBridge` ke kedua rel depan `BaseChassis` hingga posisi yang diinginkan.

> **Info Kesejajaran (Leveling):** Permukaan bawah `CasterPad` berada di `Z = 2.5 mm`. Dengan tinggi CY-15A `~20 mm`, titik terbawah bola berada di `Z = -17.5 mm` — sejajar dengan roda TT 65 mm (`Z = -17.25 mm`).

---

## 2. Pasang Motor TT Kuning & Roda 65 mm (Di Atas `BaseChassis`)

1. Letakkan **Motor TT Kanan** dan **Motor TT Kiri** di atas plat samping `MotorTabExtend_R/L` (`BaseChassis`):
   - **Bagian gearbox menghadap ke DEPAN (`+Y`)**, ujung depan gearbox menempel stopper di `Y = 0`.
   - **Bagian dinamo silinder + terminal kabel menghadap ke BELAKANG (`-Y`)** agar mudah disolder/dicolok kabel jumper.
   - As roda berada di `Y = -12 mm`, dengan **as dalam (dual-shaft)** masuk ke ruang bebas `MotorWireCut_R/L` pada dinding samping `AeroCowl`.
2. Turunkan `MotorClamp_R` dan `MotorClamp_L` **lurus dari atas** menutupi gearbox TT (slot as `13 × 18.5 mm` otomatis memberi ruang untuk kedua ujung as).
3. Kunci gearbox ke klem menggunakan **2× baut M3×30 + mur** per sisi lewat 2 lubang horizontal di dinding samping klem (`MotorTTMountHole`, jarak `17.5 mm`).
4. Kunci klem ke `BaseChassis` menggunakan **2× baut M3×10 + mur** per sisi di flange depan klem (`X = ±52 mm` & `±64 mm`, `Y = +4 mm`).
5. Pasang **roda 65 mm** ke as luar masing-masing motor TT.

---

## 3. Pasang Baterai, Sensor IR, & Sensor Api

1. **Baterai 2S:** Letakkan di tengah `BaseChassis` (di dalam area `ElectronicsBatteryBay`), lalu ikat menggunakan 2 buah kabel ties lewat 4 slot `BattZipSlot` di plat bawah.
2. **Sensor IR 8-Channel:** Pasang di bawah `SensorBar` depan (gunakan standoff M3 jika ingin mengatur tinggi sensor `5–10 mm` dari lantai). Masukkan kabel pita sensor lewat `SensorWireSlot` → lanjut ke `FrontWireTunnel` di depan `AeroCowl`.
3. **Sensor Api (Flame Sensor):** Selipkan ke `FlameCradle` di atas `RailBridge`, arahkan kabel ke belakang menuju `FrontWireTunnel`.

---

## 4. Pasang Kipas 20×20 mm & Saklar Power di `AeroCowl`

1. **Kipas 20×20 mm:** Pasang di `FanShroudOuter` (bagian atas depan `AeroCowl`) dengan arah tiupan **ke depan (`+Y`)** menuju sensor api. Kunci pakai **4× baut M2×14** (pitch `16 × 16 mm`).
2. **Saklar Power:** Tekan masuk (snap-in) ke `PowerSwitchSlot` di sisi kanan `AeroCowl`.

---

## 5. Pasang ESP32 & Driver TB6612FNG (Sebelum Menutup `AeroCowl`)

> **Penting:** Pasang dan sambungkan kabel **ESP32 ↔ TB6612FNG** terlebih dahulu sebelum menekan `AeroCowl` ke `BaseChassis`, supaya tangan masih leluasa mencolok kabel jumper di bagian bawah `AeroCowl`. Lihat panduan lengkapnya di [`WIRING-ESP32-TB6612.md`](./WIRING-ESP32-TB6612.md).

---

## 6. Pasang `AeroCowl` ke `BaseChassis` (Sistem Snap-Fit Lego)

`AeroCowl` (merah) sekarang dilengkapi **6 titik konektor sistem Lego** yang langsung mengunci ke 6 stud di `BaseChassis` (abu-abu):

| Posisi Konektor | Koordinat `(X, Y)` | Diameter Stud (`BaseChassis`) | Diameter Socket (`AeroCowl`) |
| :--- | :---: | :---: | :---: |
| Depan Kanan (`FR`) | `(+26.0, +25.5)` | `3.4 mm` | `3.8 mm` |
| Depan Kiri (`FL`) | `(-26.0, +25.5)` | `3.4 mm` | `3.8 mm` |
| Tengah Kanan (`MR`) | `(+43.5, +12.0)` | `3.4 mm` | `3.8 mm` |
| Tengah Kiri (`ML`) | `(-43.5, +12.0)` | `3.4 mm` | `3.8 mm` |
| Belakang Kanan (`RR`) | `(+26.0, -61.5)` | `3.4 mm` | `3.8 mm` |
| Belakang Kiri (`RL`) | `(-26.0, -61.5)` | `3.4 mm` | `3.8 mm` |

**Cara pasang:**
1. Pastikan semua kabel baterai, motor, dan sensor rapi di dalam `ElectronicsBatteryBay` (tidak terjepit di tepi dinding `AeroCowl`).
2. Sejajarkan ke-6 lubang socket di bagian bawah `AeroCowl` dengan 6 stud pada `BaseChassis`.
3. Tekan merata ke bawah sampai `AeroCowl` menempel rapat (*flush*) di permukaan `BaseChassis` (`Z = 4 mm`).
4. Untuk membuka kembali (misal ganti baterai / perbaikan wiring), cukup tarik `AeroCowl` lurus ke atas — **tidak perlu melepas baut apa pun**.

---

## 7. Pasang `RearSpoiler`

Pasang kaki `RearSpoiler` di bagian belakang atas `AeroCowl` (di atas `SideAeroFin_R/L`). Bisa diberi sedikit lem CA/double-tape jika ingin permanen, atau biarkan lepas-pasang.
