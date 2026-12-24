# esp32wifijammer

<p align="center">
  <img src="images/banner.png" alt="esp32wifijammer — ESP32-WROOM-32 Wi-Fi Penetration Testing Tool" width="100%">
</p>

ESP32 mikrokontrolleri asosidagi Wi-Fi penetration testing vositasi — faqat o‘quv va tadqiqot maqsadida.
ESP32-based Wi-Fi penetration testing tool — for educational and research purposes only.

> ⚠️ **OGOHLANTIRISH / WARNING**
>
> Ushbu qurilma faqat ta’lim va o‘rganish maqsadida yaratilgan. Faqat o‘zingizga tegishli yoki ruxsat berilgan Wi-Fi tarmoqlarida foydalaning. Har qanday noqonuniy foydalanish yoki buzish uchun javobgarlik foydalanuvchining o‘z zimmasida; biz hech qanday javobgarlikni o‘z zimmamizga olmaymiz.
>
> This device is intended solely for educational and learning purposes. Use it only on networks you own or have explicit permission to test. Any illegal use or tampering is your own responsibility; we bear no liability!

⭐ **Agar loyiha sizga foydali bo‘lsa, GitHub’da yulduzcha (Star) qo‘yib qo‘ying — bu loyihaning rivojlanishiga va boshqalarga topilishiga yordam beradi!**
⭐ **If you find this project useful, please consider starring the repo — it helps the project grow and reach more people!**

---

## 🇺🇿 O‘zbekcha

### Qurilma haqida

Ushbu loyiha uchun faqat bitta mikrokontroller kerak — **ESP32**:

<p align="center">
  <img src="images/esp32.png" alt="ESP32-WROOM-32 development board" width="360">
</p>

**Plata to‘liq nomi:** ESP32-WROOM-32 Development Board (ESP32-DevKit V1, 38-pin, CP2102 USB-UART, Wi-Fi 802.11 b/g/n + Bluetooth, 2.4 GHz).

Boshqa qismlar **kerak emas** — faqat ESP32 platasi va micro-USB kabel.

<p align="center">
  <img src="images/esp32-usb.png" alt="ESP32 micro-USB kabel bilan ulangan" width="360">
</p>

### Repozitoriya tuzilishi

```text
esp32wifijammer/
├── README.md
├── images/
│   ├── banner.png       # Loyiha banneri
│   ├── esp32.png        # ESP32 platasi
│   └── esp32-usb.png    # USB kabel ulangan ESP32
└── code/
    ├── bootloader.bin
    ├── partition-table.bin
    ├── esp32-wifi-penetration-tool.bin
    └── flash_download_tool_3.9.3.exe
```

### ESP32 ga yuklash (Flash Download Tool)

**Windows** uchun:

1. `code/flash_download_tool_3.9.3.exe` dasturini ishga tushiring.
2. **ChipType:** `ESP32`, **LoadMode:** `Developer` ni tanlab **OK** bosing.
3. **SPIDownload** bo‘limida 3 ta `.bin` faylni quyidagi manzillar bilan qo‘shing:

   | Fayl | Manzil |
   |------|--------|
   | `code/bootloader.bin` | `0x1000` |
   | `code/partition-table.bin` | `0x8000` |
   | `code/esp32-wifi-penetration-tool.bin` | `0x10000` |

4. Sozlamalar: **SPI SPEED** `40MHz`, **SPI MODE** `DIO`, **Flash Size** `32Mbit (4MB)` yoki `Detect`, **BAUD** `115200`.
5. ESP32 ni micro-USB kabel orqali kompyuterga ulang va **COM** portni tanlang.
6. **START** tugmasini bosing.
7. Agar `Connecting...` da turib qolsa: ESP32 dagi **BOOT** tugmasini bosib ushlab turing, **EN (RST)** tugmasini qisqa bosing, so‘ng **BOOT** ni qo‘yib yuboring.
8. **FINISH** chiqqach, **EN (RST)** tugmasini bosing — qurilma qayta ishga tushadi.

**esptool orqali (muqobil usul):**

```bash
esptool.py --port COMx --baud 115200 write_flash \
  --flash_mode dio --flash_freq 40m --flash_size detect \
  0x1000  code/bootloader.bin \
  0x8000  code/partition-table.bin \
  0x10000 code/esp32-wifi-penetration-tool.bin
```

### Foydalanish

1. ESP32 ishga tushgach, avtomatik ravishda **ManagementAP** nomli Wi-Fi tarmog‘ini ochadi.
2. Parol: **`mgmtadmin`**
3. Telefon yoki kompyuterdan shu tarmoqqa ulanadigan qilib ulaning.
4. Brauzerda **`http://192.168.4.1`** manzilini oching — boshqaruv paneli paydo bo‘ladi.
5. Panel orqali kerakli test rejimini tanlab ishga tushiring.

### Imkoniyatlar

- PMKID ushlash
- WPA/WPA2 handshake ushlash va tahlil qilish
- Deauthentication hujumlari (turli usullar bilan)
- DoS testlari
- Ushlangan trafikni PCAP formatida saqlash
- Handshake’larni HCCAPX formatiga o‘tkazish (Hashcat uchun)
- Passiv handshake sniffing
- Boshqaruv AP (Management AP) va veb-interfeys

### Litsenziya va mualliflik

Loyiha MIT litsenziyasi asosida tarqatiladi (batafsil: [LICENSE](LICENSE)). Asl loyiha: [esp32-wifi-penetration-tool](https://github.com/risinek/esp32-wifi-penetration-tool) — © 2021 risinek.

---

## 🇬🇧 English

### About the device

This project requires only a single microcontroller — **ESP32**:

<p align="center">
  <img src="images/esp32.png" alt="ESP32-WROOM-32 development board" width="360">
</p>

**Full board name:** ESP32-WROOM-32 Development Board (ESP32-DevKit V1, 38-pin, CP2102 USB-UART, Wi-Fi 802.11 b/g/n + Bluetooth, 2.4 GHz).

No other components are required — just the ESP32 board and a micro-USB cable.

<p align="center">
  <img src="images/esp32-usb.png" alt="ESP32 connected with a micro-USB cable" width="360">
</p>

### Repository structure

```text
esp32wifijammer/
├── README.md
├── images/
│   ├── banner.png       # Project banner
│   ├── esp32.png        # ESP32 board
│   └── esp32-usb.png    # ESP32 with USB cable plugged in
└── code/
    ├── bootloader.bin
    ├── partition-table.bin
    ├── esp32-wifi-penetration-tool.bin
    └── flash_download_tool_3.9.3.exe
```

### Flashing the ESP32 (Flash Download Tool)

**On Windows:**

1. Run `code/flash_download_tool_3.9.3.exe`.
2. Select **ChipType:** `ESP32`, **LoadMode:** `Developer` and click **OK**.
3. In the **SPIDownload** tab, add the three `.bin` files with these addresses:

   | File | Address |
   |------|---------|
   | `code/bootloader.bin` | `0x1000` |
   | `code/partition-table.bin` | `0x8000` |
   | `code/esp32-wifi-penetration-tool.bin` | `0x10000` |

4. Settings: **SPI SPEED** `40MHz`, **SPI MODE** `DIO`, **Flash Size** `32Mbit (4MB)` or `Detect`, **BAUD** `115200`.
5. Connect the ESP32 to your computer with a micro-USB cable and select the **COM** port.
6. Click **START**.
7. If it stays on `Connecting...`: hold the **BOOT** button on the ESP32, press **EN (RST)** briefly, then release **BOOT**.
8. Once **FINISH** appears, press **EN (RST)** — the device will reboot.

**Alternative with esptool:**

```bash
esptool.py --port COMx --baud 115200 write_flash \
  --flash_mode dio --flash_freq 40m --flash_size detect \
  0x1000  code/bootloader.bin \
  0x8000  code/partition-table.bin \
  0x10000 code/esp32-wifi-penetration-tool.bin
```

### Usage

1. After boot, the ESP32 starts a Wi-Fi access point named **ManagementAP**.
2. Password: **`mgmtadmin`**
3. Connect your phone or computer to this network.
4. Open **`http://192.168.4.1`** in a browser — the control panel will appear.
5. Choose the desired test mode and start it from the panel.

### Features

- PMKID capture
- WPA/WPA2 handshake capture and parsing
- Deauthentication attacks (using various methods)
- Denial-of-Service tests
- Saving captured traffic in PCAP format
- Converting handshakes to HCCAPX format (for Hashcat)
- Passive handshake sniffing
- Management AP with a web UI

### License and credits

This project is distributed under the MIT License (see [LICENSE](LICENSE) for details). Original project: [esp32-wifi-penetration-tool](https://github.com/risinek/esp32-wifi-penetration-tool) — © 2021 risinek.
