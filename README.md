# Water Quality Monitoring System (ESP32)

An IoT-based real-time water quality monitoring system designed to track pH, Turbidity, Temperature, and Humidity. The system includes an automated alert mechanism using a Servo motor and LED.

## 🛠 Components Used
* **ESP32 DevKit V1**: Dual-core microcontroller with integrated Wi-Fi.
* **DHT22 Sensor**: High-accuracy digital temperature and humidity sensor.
* **Analog pH Sensor (Simulated)**: 10k Potentiometer to simulate pH levels (0-14).
* **Turbidity Sensor (Simulated)**: 10k Potentiometer to simulate water clarity (0-100%).
* **Micro Servo (SG90)**: Represents an automated valve or drainage system.
* **LED (Red)**: Visual alarm indicator.
* **Resistor (220Ω)**: Current limiter for the LED.

## 📌 Pinout Mapping (ESP32)

| Component | Pin Name | ESP32 GPIO | Logic Type |
| :--- | :--- | :--- | :--- |
| **pH Potentiometer** | Signal (Center) | **GPIO 34** | Analog Input (ADC1) |
| **Turbidity Pot** | Signal (Center) | **GPIO 35** | Analog Input (ADC1) |
| **DHT22** | Data Out | **GPIO 4** | Digital I/O |
| **Servo Motor** | Signal (Orange) | **GPIO 18** | PWM Output |
| **Alert LED** | Anode (+) | **GPIO 2** | Digital Output |
| **Power (All)** | VCC | **3V3 / VIN** | 3.3V Logic / 5V Power |
| **Ground (All)** | GND | **GND** | Common Ground |

## ⚙️ System Logic & Working
1.  **Data Acquisition**: The ESP32 continuously polls the DHT22 for environmental data and the two potentiometers for simulated water data.
2.  **Mapping**: 
    * Analog readings from GPIO 34 (0-4095 on ESP32) are mapped to a 0.0 - 14.0 pH scale.
    * Analog readings from GPIO 35 are mapped to a 0 - 100% Turbidity scale.
3.  **Threshold Monitoring**:
    * **Safe pH**: 6.5 to 8.5.
    * **Max Turbidity**: 20%.
4.  **Actuation**: If values exceed safe limits, the ESP32 triggers **GPIO 2 (LED)** to turn ON and rotates the **Servo (GPIO 18)** to 90 degrees to simulate opening a waste-water valve.

## 📚 Required Libraries
Add these to your `diagram.json` or Arduino Library Manager:
* `DHT sensor library` by Adafruit
* `ESP32Servo` by Kevin Harrington (Required for ESP32 PWM compatibility)

## 🚀 Simulation Instructions (Wokwi)
1.  Load the provided `.ino` code into the Wokwi editor.
2.  Connect the components as per the **Pinout Mapping** table above.
3.  Ensure the `ESP32Servo` library is added in the Library Manager tab.
4.  Start the simulation and use the potentiometer knobs to test the alert triggers.
