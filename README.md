# Smart Locking System 🔐

An Arduino-based Smart Locking System using **RFID + Keypad + Servo Motor + Buzzer + LCD**.

The system provides two authentication methods:
1. RFID card/tag authentication
2. PIN/password authentication

If authentication is successful, the servo unlocks the door for a few seconds. Invalid attempts trigger the buzzer.

## Features

- RFID-based access
- 4x4 keypad PIN authentication
- Servo motor door lock
- LCD status display
- Buzzer alert for invalid access
- Easy to expand with IoT/GSM/Wi-Fi
- Suitable for ECE mini/final-year demonstration

## Hardware Required

| Component | Quantity |
|---|---:|
| Arduino UNO | 1 |
| RC522 RFID Module | 1 |
| RFID Card/Tag | 1 or more |
| 4x4 Keypad | 1 |
| SG90 Servo Motor | 1 |
| 16x2 I2C LCD | 1 |
| Buzzer | 1 |
| LED | 2 |
| 220Ω Resistor | 2 |
| Jumper Wires | As required |
| Breadboard | 1 |

## Connections

### RC522 RFID → Arduino UNO

| RC522 | Arduino |
|---|---|
| SDA/SS | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| RST | D9 |
| 3.3V | 3.3V |
| GND | GND |

**Important:** RC522 should be powered from 3.3V.

### Servo

| Servo | Arduino |
|---|---|
| Signal | D6 |
| VCC | 5V/external 5V |
| GND | GND |

### Buzzer

- Positive → D7
- Negative → GND

### LEDs

- Green LED → D5 through 220Ω resistor
- Red LED → D4 through 220Ω resistor

### I2C LCD

| LCD | Arduino UNO |
|---|---|
| VCC | 5V |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

### 4x4 Keypad

| Keypad | Arduino |
|---|---|
| R1 | D8 |
| R2 | A0 |
| R3 | A1 |
| R4 | A2 |
| C1 | A3 |
| C2 | A4 |
| C3 | A5 |
| C4 | D2 |

> If your LCD uses I2C on A4/A5, avoid sharing those pins with the keypad. For a physical build, remap the keypad pins or use a different I/O arrangement. The example sketch below uses a simplified 4x3 keypad configuration to avoid this conflict.

## Software

Install these Arduino libraries from Library Manager:

- MFRC522
- Keypad
- Servo
- LiquidCrystal_I2C

## How It Works

```text
Start
  ↓
Initialize RFID, Keypad, LCD and Servo
  ↓
Wait for RFID or PIN
  ↓
Authentication
  ├── Valid → Unlock Servo → Green LED → Auto Lock
  │
  └── Invalid → Buzzer → Red LED → Access Denied
```

## Upload

Open:

```text
src/smart_locking_system.ino
```

in Arduino IDE.

Select:

```text
Board: Arduino UNO
Port: Your Arduino COM Port
```

Then upload.

## Customization

Change the authorized RFID UID in the sketch:

```cpp
byte authorizedUID[4] = {0xDE, 0xAD, 0xBE, 0xEF};
```

Change the PIN:

```cpp
const char correctPIN[] = "1234";
```

## Future Enhancements

- ESP32 Wi-Fi control
- Mobile application
- OTP authentication
- Fingerprint sensor
- Face recognition
- Cloud access logs
- Telegram/email alerts
- Battery backup
- Real-time door status monitoring

## Project Title

**SMART LOCKING SYSTEM USING RFID AND PASSWORD AUTHENTICATION**

## Author

Add your name, register number, department and college here.

## License

MIT License
