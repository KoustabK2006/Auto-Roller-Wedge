# 🛝 Auto-Roller Wedge

**An Arduino UNO R4 WiFi rig that tilts a wedge until a block slips and shows the friction coefficient μ = tan(θ) live on an OLED.**

---

## ✨ Features

- Automatic 1° per second wedge tilt using two servos
- Slip detection with an HC-SR04 ultrasonic sensor
- 1.3" SH1106 OLED showing μ = tan(θ), angle and status
- Built-in LED matrix showing the live angle
- Green LED while running, red LED and buzzer on slip
- Touch sensor to reset and run again
- WiFi REST API (`/status`, `/reset`) with CORS enabled
- Non-blocking state machine for smooth, responsive operation

## 🚀 Getting Started

1. Clone the repository:
    ```
    git clone https://github.com/KoustabK2006/auto-roller-wedge.git
    ```
2. Install these libraries from the Arduino Library Manager:
    - ArduinoGraphics
    - U8g2 (by olikraus)
3. Open `auto_roller_wedge/auto_roller_wedge.ino` in the Arduino IDE.
4. Copy `arduino_secrets.h.example` to `arduino_secrets.h` in the same folder and enter your 2.4 GHz WiFi credentials:
    ```
    #define SECRET_SSID "your-wifi-ssid"
    #define SECRET_PASS "your-wifi-password"
    ```
5. Select **Arduino UNO R4 WiFi** as the board and upload.
6. Open the Serial Monitor at 115200 baud to see the board's IP address.

## 🧩 Usage

1. Power the rig. The wedge returns to 0° and the OLED shows **Place block**.
2. Place the block on the wedge within 3 seconds.
3. The wedge tilts 1° every second while the ultrasonic sensor watches the block.
4. When the block slips, the wedge freezes, the red LED lights, the buzzer sounds, and the OLED shows the slip angle and μ = tan(θ).
5. Touch the sensor, or call `/reset`, to start a new run.

**REST API**

| Method     | Endpoint  | Description                                              |
| ---------- | --------- | -------------------------------------------------------- |
| GET        | `/status` | Angle, distance, baseline, phase, slip state, slip angle |
| GET / POST | `/reset`  | Starts a new run (returns `busy` if already resetting)   |

## 🎨 Customization

| Setting         | Default | Description                                 |
| --------------- | ------- | ------------------------------------------- |
| `maxAngle`      | 60      | Maximum wedge tilt in degrees               |
| `slipTolerance` | 25      | Distance change in mm that counts as a slip |
| `autoStepMs`    | 1000    | Time per 1° step in ms                      |
| `returnStepMs`  | 25      | Time per 1° during reset in ms              |
| `placeBlockMs`  | 3000    | Time given to place the block in ms         |

For a true SSD1306 OLED, replace `U8G2_SH1106_128X64_NONAME_F_HW_I2C` with `U8G2_SSD1306_128X64_NONAME_F_HW_I2C`.

## 📁 Project Structure

```
auto-roller-wedge/
├── auto_roller_wedge/
│   ├── auto_roller_wedge.ino
│   └── arduino_secrets.h.example
├── .gitignore
├── LICENSE
└── README.md
```

## 🛠️ Built With

- Arduino UNO R4 WiFi
- C++ (Arduino framework)
- WiFiS3, Servo, Arduino_LED_Matrix
- ArduinoGraphics, U8g2
- HC-SR04 ultrasonic sensor, SH1106 OLED, servos, buzzer, LEDs

## 📸 Preview

Add a photo or GIF of the rig here:

```
![Auto-Roller Wedge](images/rig.jpg)
```

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 👤 Author

Designed by **Koustab Koley**, 2026
