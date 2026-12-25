<img width="1200" height="1600" alt="WhatsApp Image 2026-12-25 at 19 26 53(1)" src="https://github.com/user-attachments/assets/5c947b00-9b8b-4fc6-9dc8-f53d0f4da841" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-25 at 19 26 53(2)" src="https://github.com/user-attachments/assets/4397f984-e85e-4046-8450-a949b3c62e7b" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-25 at 19 26 53" src="https://github.com/user-attachments/assets/03243ea4-e5a5-4b3d-90ea-098c82b53da0" />


OLED;

VCC	3V3
GND	GND
SDA	GPIO21
SCL	GPIO22

Buttons;

GPIO ↔ 10K resistor ↔ 3V3; the other end of the button ↔ GND.

UP	GPIO32
DOWN	GPIO33
OK	GPIO25
BACK	GPIO26
AUX	GPIO27

Before installing

Arduino IDE → Library Manager: ensure only U8g2 is installed
Tools → Board: ESP32 Dev Module.
Tools → Partition Scheme: Huge APP (3MB No OTA).
Tools → Flash Mode: DIO, Upload Speed: 115200.
