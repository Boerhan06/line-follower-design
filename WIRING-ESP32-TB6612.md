# Panduan Wiring ESP32 (Pin ke Atas) ↔ TB6612FNG (Pin ke Bawah)

Dokumen ini menjelaskan cara menyambungkan **ESP32** (yang pin header-nya menghadap **ke atas**) dengan **Driver Motor TB6612FNG** (yang pin header-nya menghadap **ke bawah**) secara rapi menggunakan 3 slot kabel yang sudah dibuat di dek atas `AeroCowl`.

---

## 1. Konsep Jalur Kabel di Dek Atas `AeroCowl`

Di dek atas `AeroCowl`, tata letaknya dibuat khusus untuk kondisi orientasi pin yang berlawanan ini:

```text
           [ Kipas 20x20 ]
        (Depan / +Y ke sensor)

  ┌──────────────────┐
  │ ESP32FrontWireSlot│  <-- Kabel ke Sensor IR, Flame, Kipas
  │   (22 x 8 mm)    │
  └──────────────────┘
  ┌──────────────────┐   ┌──────────┐   ┌──────────────────┐
  │    ESP32Tray     │   │ Center   │   │    TB6612Tray    │
  │  (Pin ke ATAS)   │───│ WireSlot │───│  (Pin ke BAWAH)  │
  │                  │   │(10x18 mm)│   │ [TB6612PinSlot]  │
  └──────────────────┘   └──────────┘   └──────────────────┘
```

### Cara kerjanya:
1. **Driver TB6612FNG** diletakkan di `TB6612Tray` (kanan) dengan **pin header menghadap ke BAWAH**. Kedua baris pin-nya langsung tembus melalui **`TB6612PinSlot` (`18.4 × 19.1 mm`)** ke dalam ruang `ElectronicsBatteryBay` di bawah `AeroCowl`.
2. **ESP32** diletakkan di `ESP32Tray` (kiri) dengan **pin header menghadap ke ATAS** (port USB tetap terbuka di `ESP32USBCutout` sisi kiri untuk upload program kapan saja).
3. Gunakan kabel jumper **Female-to-Female (F-F) sepanjang `10 cm`** (jangan terlalu panjang agar tidak menumpuk):
   - Colok ujung pertama ke **pin atas ESP32**.
   - Masukkan kabel turun ke bawah melalui **`CenterWireSlot` (`10 × 18 mm`)** yang berada persis di antara tray ESP32 dan TB6612FNG.
   - Dari sisi bawah `AeroCowl` (sebelum dipasang ke `BaseChassis`), colok ujung kedua langsung ke **pin bawah TB6612FNG**!
4. Untuk kabel dari ESP32 menuju **Sensor IR 8-ch**, **Flame Sensor**, **Kipas 20×20**, dan **Step-down 5V**, masukkan kabel turun melalui **`ESP32FrontWireSlot` (`22 × 8 mm`)** tepat di depan `ESP32Tray`.

> **Tips Rapi:** Pasang semua jumper ke pin bawah TB6612FNG terlebih dahulu saat `AeroCowl` dalam posisi terbalik, tarik ujung lainnya naik ke atas lewat `CenterWireSlot`, lalu colok ke pin atas ESP32. Setelah itu baru tekan `AeroCowl` ke `BaseChassis` lewat konektor Lego-nya.

---

## 2. Diagram Alur Daya & Sinyal

```mermaid
flowchart LR
    BATT["Baterai 2S (7.4-8.4V)"] --> SW["Saklar Power"]
    SW --> VM["TB6612FNG VM (Motor Power)"]
    SW --> BUCK["Step-Down Buck 5V"]
    SW --> MOSFET["MOSFET / Relay Kipas"]

    BUCK -->|"5V & GND"| ESP["ESP32 (Pin ke Atas)"]
    ESP -->|"3.3V / VCC"| TB_VCC["TB6612FNG VCC & STBY"]
    ESP -->|"PWM & AIN/BIN (via CenterWireSlot)"| TB["TB6612FNG (Pin ke Bawah)"]
    ESP -->|"GPIO Kipas (via ESP32FrontWireSlot)"| MOSFET

    TB -->|"AO1, AO2 (via MotorWireCut_L)"| ML["Motor TT Kiri"]
    TB -->|"BO1, BO2 (via MotorWireCut_R)"| MR["Motor TT Kanan"]
    MOSFET --> FAN["Kipas 20x20 mm"]

    IR["Sensor IR 8-ch (via FrontWireTunnel)"] -->|"ESP32FrontWireSlot"| ESP
    FLAME["Flame Sensor (via FrontWireTunnel)"] -->|"ESP32FrontWireSlot"| ESP
```

---

## 3. Tabel Pinout Rekomendasi (ESP32 ↔ TB6612FNG)

> **Catatan Penting:**
> - **GND wajib disatukan (Common Ground)** antara Baterai, Buck 5V, ESP32, dan TB6612FNG.
> - **VCC** pada TB6612FNG dihubungkan ke **`3V3` ESP32** (bukan `VM` baterai!), karena level logika ESP32 adalah `3.3 V`.
> - **VM** pada TB6612FNG dihubungkan ke **`+` Baterai 2S (setelah saklar)** untuk suplai tenaga kedua Motor TT.

| Pin TB6612FNG (Bawah) | Sambungkan Ke | Fungsi | Jalur Kabel |
| :--- | :--- | :--- | :--- |
| `VM` | `+` Baterai 2S (setelah Saklar) | Daya motor (`6–9 V`) | Di dalam `ElectronicsBatteryBay` |
| `VCC` | `3V3` ESP32 | Daya logika IC TB6612 | Via `CenterWireSlot` |
| `GND` | `GND` Baterai + `GND` ESP32 | Ground bersama | Di dalam `ElectronicsBatteryBay` |
| `STBY` | `3V3` ESP32 (atau GPIO khusus) | Aktifkan driver (`HIGH` = aktif) | Jumper pendek di bawah TB6612 ke `VCC` |
| `PWMA` | `GPIO 25` (atau pin PWM ESP32) | Kecepatan Motor Kiri | Via `CenterWireSlot` |
| `AIN1` | `GPIO 26` | Arah 1 Motor Kiri | Via `CenterWireSlot` |
| `AIN2` | `GPIO 27` | Arah 2 Motor Kiri | Via `CenterWireSlot` |
| `PWMB` | `GPIO 14` (atau pin PWM ESP32) | Kecepatan Motor Kanan | Via `CenterWireSlot` |
| `BIN1` | `GPIO 12` | Arah 1 Motor Kanan | Via `CenterWireSlot` |
| `BIN2` | `GPIO 13` | Arah 2 Motor Kanan | Via `CenterWireSlot` |
| `AO1`, `AO2` | 2 Kabel Motor TT Kiri | Output Motor Kiri | Lewat `MotorWireCut_L` |
| `BO1`, `BO2` | 2 Kabel Motor TT Kanan | Output Motor Kanan | Lewat `MotorWireCut_R` |

*(Jika memakai ESP32 SuperMini / C3 yang nomor GPIO-nya berbeda, cukup sesuaikan nomor GPIO di kode dengan pin digital/PWM yang tersedia.)*

---

## 4. Checklist Sebelum Menyalakan Robot

- [ ] Pastikan kabel `VM` (baterai 7.4V) **TIDAK** tertukar dengan `VCC` (3.3V) atau pin ESP32.
- [ ] Pastikan `GND` ESP32, TB6612FNG, dan baterai sudah tersambung jadi satu.
- [ ] Uji putaran roda dulu tanpa menempelkan robot ke lantai — jika salah satu motor berputar terbalik, cukup tukar kabel `AO1`/`AO2` (atau `BO1`/`BO2`) atau balik di kode.
- [ ] Cek apakah ujung as dalam (dual-shaft) Motor TT berputar bebas di dalam `MotorWireCut_R/L` tanpa mengenai kabel.
- [ ] Tutup `AeroCowl` ke `BaseChassis` lewat 6 konektor Lego hingga klik rapat.
