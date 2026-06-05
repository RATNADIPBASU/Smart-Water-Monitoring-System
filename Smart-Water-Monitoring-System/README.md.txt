# Smart Water Quality Monitoring System 🌊

An AI-integrated, IoT-based water quality monitoring and filtration tracking system. This project measures key water parameters in real-time, processes the data, and displays it via an OLED screen / cloud dashboard.

## 🚀 Features
* **Real-time Multiplexing:** Utilizes a **TCA9548A I2C multiplexer** to seamlessly control multiple I2C devices (like OLED displays) without address conflicts.
* **Multi-Sensor Integration:** Monitors **pH, Turbidity, and Temperature** simultaneously.
* **Edge AI / TinyML Ready:** (Optional: Mention if you are using TinyML/Edge Impulse for anomaly detection or filtration lifespan prediction).
* **Automated Alerts:** Built-in buzzer/LED alarm triggers when water quality drops below safe thresholds.

## 🛠️ Hardware Requirements
* **Microcontroller:** Arduino Mega 2560 (or ESP32)
* **Multiplexer:** TCA9548A I2C Multiplexer
* **Sensors:**
  * Analog pH Sensor Kit
  * Turbidity Sensor
  * DS18B20 Waterproof Temperature Sensor
* **Display & Outputs:**
  * 0.96" I2C OLED Displays
  * 5V Active Buzzer Module
  * 5V Relay Module (for filtration/pump control)

## 🔌 Circuit Diagram
*(Add a brief description of how things connect, especially how the sensors and OLEDs route through the TCA9548A multiplexer.)*

> **Note on I2C Multiplexing:** Connect the Arduino `SDA`/`SCL` pins to the main inputs of the TCA9548A. Connect each individual OLED display to its own channel (e.g., SD0/SC0, SD1/SC1) to avoid address clashing.

## 💻 Software & Libraries Required
Ensure you have the following libraries installed in your Arduino IDE:
* `Wire.h` (Built-in for I2C)
* `Adafruit_GFX.h` & `Adafruit_SSD1306.h` (For OLED displays)
* `OneWire.h` & `DallasTemperature.h` (For the DS18B20 temperature sensor)

## ⚙️ Setup Instructions
1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/YOUR-USERNAME/smart-water-monitoring.git](https://github.com/YOUR-USERNAME/smart-water-monitoring.git)
