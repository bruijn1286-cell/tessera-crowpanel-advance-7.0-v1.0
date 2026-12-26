# Tessera on Elecrow CrowPanel Advance 7.0 (v1.0)

Ready-to-use firmware and ESPHome override configuration to run **Tessera** (4×4 grid layout) on the **Elecrow CrowPanel Advance 7.0 v1.0 (ESP32-S3, 800×480)**.

*[Nederlandse uitleg hieronder / Dutch instructions below](#nederlands)*

---

## English

### What is configured for v1.0?
- **Display:** 800×480 RGB (`mipi_rgb`, model `RPI`, 16MHz, `invert_colors: true`).
- **Touchscreen:** GT911 on `0x5D` (`sda: 15`, `scl: 16`) with touch-reset via PCA9554 pin 0 and calibration (`x_max: 815`, `y_max: 480`).
- **Bedroom Standby & Wake-on-Touch:** Includes native Home Assistant controls (**`Automatisch uitschakelen`** switch and **`Scherm Time-out`** slider from 10 to 600 seconds, default 60s). When the timer expires, the backlight (PCA9554 pin 1) turns completely off and wakes up immediately on touch.

### Step 1: Install Tessera on Home Assistant
1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**.
2. Click the three dots (`⋮`) in the top right corner → **Repositories**.
3. Add the official Tessera repository URL (`https://github.com`).
4. Refresh the page, search for **Tessera Screen Manager**, install it, toggle **Show in sidebar**, and click **Start**.

### Step 2: Flash the CrowPanel & Connect to Wi-Fi
1. Go to **Releases** on the right side of this page, download the `.zip` file, and extract `firmware.factory.bin`.
2. Put your CrowPanel into flash mode: connect via USB-C to your PC, hold **BOOT** → press and release **RESET** → release **BOOT**.
3. Open [ESPHome Web](https://esphome.io "ESPHome Web Flasher") in Chrome or Edge, click **Connect**, select the USB port, and install `firmware.factory.bin`.
4. **Connect to your Wi-Fi:**
   - Have your **2.4 GHz Wi-Fi password** ready *(the ESP32-S3 only supports 2.4 GHz Wi-Fi, not 5 GHz)*.
   - After flashing, the panel boots up and shows a **QR code** on the screen. Scan this QR code with your phone to connect to the Tessera setup Wi-Fi.
   - If the setup page does not open automatically, go to your phone's **Wi-Fi settings**, tap the **gear icon (⚙️)** next to the **`Tessera CrowPanel Setup`** Wi-Fi network, and tap **Manage router** (*Router beheren*).
   - Select your own **2.4 GHz Wi-Fi network** from the list, enter your Wi-Fi password, and save.

### Step 3: Connect & Configure in Home Assistant
1. Go to **Settings → Devices & Services**, add the discovered ESPHome device (`crowpanel-7`), and under **Configure** enable: *"Allow the device to perform Home Assistant actions"*.
2. Open the device page in Home Assistant to adjust **`Scherm Time-out`** (seconds) or toggle **`Automatisch uitschakelen`**.
3. Open **Tessera** in your Home Assistant sidebar, drag and drop your tiles onto the 800×480 canvas, and click **Save & send**.

### Building from source
Use `public-crowpanel.yaml` together with `crowpanel-advance-7-v1.0.yaml` and compile with **ESPHome 2026.11.1**. *(Tip: If your Home Assistant host has less than 1.5 GB of free RAM, compile on a PC or via GitHub Actions).*

---

## Nederlands

### Wat is aangepast voor v1.0?
- **Beeldscherm:** 800×480 RGB (`mipi_rgb`, model `RPI`, 16MHz, `invert_colors: true`).
- **Touchscreen:** GT911 op `0x5D` (`sda: 15`, `scl: 16`) met touch-reset via PCA9554 pin 0 en kalibratie (`x_max: 815`, `y_max: 480`).
- **Slaapkamer Time-out & Wakker worden bij aanraking:** Bevat directe regelaars in Home Assistant (**`Automatisch uitschakelen`** schakelaar en **`Scherm Time-out`** schuifregelaar van 10 tot 600 seconden, standaard 60s). Zodra de tijd om is, gaat de achtergrondverlichting (PCA9554 pin 1) helemaal uit en springt hij direct weer aan bij aanraking.

### Stap 1: Tessera installeren op Home Assistant
1. Ga in Home Assistant naar **Instellingen → Add-ons → Add-on winkel**.
2. Klik rechtsboven op de drie puntjes (`⋮`) → **Repositories**.
3. Voeg de officiële Tessera repository-link toe (`https://github.com`).
4. Ververs de pagina, zoek naar **Tessera Screen Manager**, klik op **Installeren**, zet **Tonen in zijbalk** aan en klik op **Start**.

### Stap 2: Het scherm flashen & verbinden met wifi
1. Ga rechts op deze pagina naar **Releases**, download het `.zip`-bestand en pak `firmware.factory.bin` uit.
2. Zet de CrowPanel in flash-modus: sluit via USB-C aan op je pc, houd **BOOT** ingedrukt → druk kort op **RESET** → laat **BOOT** los.
3. Open [ESPHome Web](https://esphome.io "ESPHome Web Flasher") in Chrome of Edge, klik op **Connect**, kies je USB-poort en installeer `firmware.factory.bin`.
4. **Verbinden met je eigen wifi:**
   - Houd het wachtwoord van je **2.4 GHz wifi-netwerk** bij de hand *(het paneel ondersteunt alleen 2.4 GHz wifi, geen 5 GHz)*.
   - Na het flashen start het paneel op en verschijnt er een **QR-code** op het scherm. Scan deze QR-code met je telefoon om te verbinden met de wifi van Tessera.
   - Opent de instellingenpagina niet vanzelf? Ga dan op je telefoon naar je **wifi-instellingen**, druk op het **tandwieltje (⚙️)** achter het wifi-netwerk van Tessera en kies voor **Router beheren**.
   - Je ziet nu een lijst met beschikbare wifi-netwerken/routers: kies hier je eigen **2.4 GHz netwerk**, vul je eigen wifi-wachtwoord in en sla op.

### Stap 3: Koppelen & Instellen in Home Assistant
1. Ga naar **Instellingen → Apparaten & Diensten**, voeg het ontdekte ESPHome-apparaat (`crowpanel-7`) toe en vink bij **Configureren** aan: *"Sta het apparaat toe om acties van Home Assistant uit te voeren"*.
2. Open de apparaatpagina in Home Assistant om **`Scherm Time-out`** (in seconden) aan te passen of **`Automatisch uitschakelen`** aan/uit te zetten.
3. Open **Tessera** in je Home Assistant-zijbalk, sleep je tegels op het 800×480 scherm en klik op **Save & send**.

### Zelf compileren
Gebruik `public-crowpanel.yaml` samen met `crowpanel-advance-7-v1.0.yaml` en compileer met **ESPHome 2026.11.1**. *(Tip: heeft je Home Assistant minder dan 1,5 GB vrije RAM, compileer dan op een pc of via GitHub Actions).*
