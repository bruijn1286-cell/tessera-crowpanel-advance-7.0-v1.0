# Tessera on Elecrow CrowPanel Advance 7.0 (v1.0)

Ready-to-use firmware and ESPHome override configuration to run **Tessera** (4×4 grid layout) on the **Elecrow CrowPanel Advance 7.0 v1.0 (ESP32-S3, 800×480)**.

*[Nederlandse uitleg hieronder / Dutch instructions below](#nederlands)*

---

## English

### What is configured for v1.0?
- **Display:** 800×480 RGB (`mipi_rgb`, model `RPI`, 16MHz, `invert_colors: true`).
- **Touchscreen:** GT911 on `0x5D` (`sda: 15`, `scl: 16`) with touch-reset via PCA9554 pin 0 and calibration (`x_max: 815`, `y_max: 480`).
- **Standby / Bedroom Mode:** Backlight (PCA9554 pin 1) completely turns off when standby brightness drops below **10%**, and wakes up on touch. *(Note: v1.0 hardware only supports on/off switching, no PWM dimming).*

### Quick Install (No compiling required)
1. Go to **Releases** on the right side of this page and download `firmware.factory.bin`.
2. Put your CrowPanel into flash mode: connect via USB-C to your PC, hold **BOOT** → press and release **RESET** → release **BOOT**.
3. Open [ESPHome Web](https://esphome.io) in Chrome or Edge, click **Connect**, select the USB port, and install `firmware.factory.bin`.
4. Connect your phone to the Wi-Fi hotspot **`Tessera CrowPanel Setup`** and enter your own Wi-Fi credentials.
5. Add the discovered ESPHome device (`crowpanel-7`) in Home Assistant under **Settings → Devices & Services**, and under **Configure** enable: *"Allow the device to perform Home Assistant actions"*.
6. Open **Tessera Screen Manager** in Home Assistant to design your dashboard!

### Building from source
Use `public-crowpanel.yaml` together with `crowpanel-advance-7-v1.0.yaml` and compile with **ESPHome 2026.11.1**. *(Tip: If your Home Assistant host has less than 1.5 GB of free RAM, compile on a PC or via GitHub Actions).*

---

## Nederlands

### Wat is aangepast voor v1.0?
- **Beeldscherm:** 800×480 RGB (`mipi_rgb`, model `RPI`, 16MHz, `invert_colors: true`).
- **Touchscreen:** GT911 op `0x5D` (`sda: 15`, `scl: 16`) met touch-reset via PCA9554 pin 0 en kalibratie (`x_max: 815`, `y_max: 480`).
- **Stand-by / Slaapkamer-modus:** Achtergrondverlichting (PCA9554 pin 1) schakelt volledig uit zodra de helderheid in stand-by onder de **10%** komt, en springt weer aan bij aanraking. *(Let op: v1.0 hardware ondersteunt alleen aan/uit, niet traploos dimmen).*

### Snelste installatie (zonder zelf te bouwen)
1. Ga rechts op deze pagina naar **Releases** en download `firmware.factory.bin`.
2. Zet de CrowPanel in flash-modus: sluit via USB-C aan op je pc, houd **BOOT** ingedrukt → druk kort op **RESET** → laat **BOOT** los.
3. Open [ESPHome Web](https://esphome.io) in Chrome of Edge, klik op **Connect**, kies je USB-poort en installeer `firmware.factory.bin`.
4. Verbind met je telefoon met het wifi-netwerk **`Tessera CrowPanel Setup`** en vul je eigen wifi-gegevens in.
5. Voeg het scherm toe in Home Assistant onder **Instellingen → Apparaten & Diensten**, en vink bij **Configureren** aan: *"Sta het apparaat toe om acties van Home Assistant uit te voeren"*.
6. Open **Tessera Screen Manager** in Home Assistant om je tegels op het scherm te slepen!

### Zelf compileren
Gebruik `public-crowpanel.yaml` samen met `crowpanel-advance-7-v1.0.yaml` en compileer met **ESPHome 2026.11.1**. *(Tip: heeft je Home Assistant minder dan 1,5 GB vrije RAM, compileer dan op een pc of via GitHub Actions).*
