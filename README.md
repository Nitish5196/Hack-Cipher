# Hack Cipher
**What it is**:
A pocket-sized gadget like a Flipper Zero that talks to different wireless and remote signals using an ESP32-S3 brain and a 3D-printed case.

**How it works**:

- ESP32-S3 – the brain that runs everything and shows menus on the screen
- 1.69" LCD – the screen that shows what you're doing
- Buttons & slide switch – to pick options and turn power on/off
- CC1101 + antenna – sends and receives sub-GHz radio waves (like basic remotes)
- PN532 – reads/writes NFC cards and tags
- TSOP1838 + IR LEDs – catches and shoots infrared signals (like TV remotes)
- 2N222 transistors – boost current so the IR LEDs reach farther
- SD card – saves files and recorded signals
- 1000mAh battery + TP4056 – powers it on the go and charges over USB-C
- 3D-printed case – holds the PCB, ports, and buttons in place
- Bruce firmware – the ready-made software base tweaked to match your pins

## PCB Schematic 
<img width="930" height="491" alt="image" src="https://github.com/user-attachments/assets/cd89197e-8ce3-4b76-ab4c-90bd29e8e263" />

## PCB 
<img width="722" height="514" alt="image" src="https://github.com/user-attachments/assets/56adf8b8-d000-48be-bfa0-e8b87006ca59" />
<img width="827" height="528" alt="image" src="https://github.com/user-attachments/assets/0db38673-dfd3-4339-b81a-9bc87c8dea91" />
<img width="676" height="477" alt="image" src="https://github.com/user-attachments/assets/7adef757-8b2e-4103-9156-d06feef558f9" />

## 3D Case
<img width="805" height="487" alt="image" src="https://github.com/user-attachments/assets/02734ee1-f6dc-4e62-adf7-c24334562b88" />
<img width="862" height="494" alt="image" src="https://github.com/user-attachments/assets/76887a9c-77b7-4957-b2fd-96637688e5a3" />
<img width="763" height="500" alt="image" src="https://github.com/user-attachments/assets/10926893-bfb6-481d-8e7a-845687344224" />

## Firmware

For the firmware ill be using the [bruce firmware](https://github.com/BruceDevices/Firmware) since its almost impossible to write the code myself , ill tweak the firmware to work with my project 

## BOM
| Part | Purpose | Qty | Unit Cost | Total | Source |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Custom PCB | Main carrier board | 1 | $10.00 | $10.00 | PCB Fab |
| ESP32 S3 Devkit | Main MCU | 1 | $10.40 | $10.40 | [Amazon](https://www.amazon.in/OceanLabz-ESP32-S3-DevKit-N16R8-MicroPython-Unsoldered/dp/B0F9XB91XG/ref=sr_1_5?crid=1G0OY53KWR6BK&dib=eyJ2IjoiMSJ9.zjUp9SL683q9W3uyF354cuWWZeAE9XPlOSGDfnoeWudk8t3GRA8UuNwYVbu0mKYuyhRK6mLEz3rXj2izIy6QzLVV0bhIhzcQGhPA3Q9-ttGfDcAY80otmx4exqhnPDa8HHlxwS45stbhcj5UdVMDePCQJKNugmUbLa9yzyPOZk_99rDhtOCwfp6EJOdZO-MI5__koZ3nfXhz8uL1eTZt4jcjMVgLrWstaP1U4--AexY2V3qft1FluYwzD-w9p6YX_B52r8EuG64BOw3nBsypi11aW0fe7h8_wH8u3Xna7-w.vhQx7T2ZtLYWMO7Q6XMFm8dWrsnzzQLhLh4NF0P5mYI&dib_tag=se&keywords=esp32+s3+devkit&qid=1791373567&sprefix=ESP32+S3+de%2Caps%2C630&sr=8-5) |
| TP4056 | Charging | 1 | $0.20 | $0.20 | [Quartz Component](https://quartzcomponents.com/products/tp4056-battery-charging-protection-module-type-c?variant=39545849774264) |
| CC1101 SMA antenna and module | Sub-GHz RF / antenna | 1 | $3.63 | $3.63 | [Quartz Components](https://quartzcomponents.com/products/cc1101-sma-antenna-wireless-transceiver-module) |
| TSOP1838 IR receiving head | Captures IR | 1 | $0.10 | $0.10 | [Quartz Components](https://quartzcomponents.com/products/tsop1838-ir-receiving-head?variant=42817121911018) |
| IR LED | Transmits IR | 2 | $0.05 | $0.10 | [Quartz Components](https://quartzcomponents.com/products/l518eir1bc1-s61-940nm-5mm-infrared-ir-transmitter-led) |
| 2N222 NPN | Transistor | 2 | $0.03 | $0.06 | [Quartz Components](https://quartzcomponents.com/products/2n2222-npn-switching-transistor) |
| Push switch | Input | 8 | $0.04 | $0.32 | [Quartz Components](https://quartzcomponents.com/products/6-6-4-3mm-pcb-momentary-tactile-push-button-switch?variant=45647667069162) |
| Slide switch | Power switch | 1 | $0.06 | $0.06 | [Quartz Components](https://quartzcomponents.com/collections/all/products/dpdt-miniature-slide-switch) |
| PN532 NFC Module | NFC reader | 1 | $3.00 | $3.00 | [Robu](https://robu.in/product/pn532-nfc-rfid-read-write-module-v3-kit/) |
| Micro SD Module | Read SD card | 1 | $0.43 | $0.43 | [Robu](https://robu.in/product/micro-sd-card-module/) |
| 3.7V 1000mAh battery | Power | 1 | $3.20 | $3.20 | [Amazon](https://www.amazon.in/SP-802540-Rechargeable-Helicopter-Electronics/dp/B0H6G3K347?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A3C7Z4RVM9A3G1) |
| Display (1.69" LCD) | Display | 1 | $4.90 | $4.90 | [Robu](https://robu.in/product/169-inch-tft-lcd-display-screen-module-240280-st7789-driver-8-pin-spi-interface-with-soldering/) |
| PCB | to connect everything together | 1 | $10 | $10 | [Robu](https://robu.in/product/online-pcb-manufacturing-service/)
| **Total** | | | | **$36.40** | |
