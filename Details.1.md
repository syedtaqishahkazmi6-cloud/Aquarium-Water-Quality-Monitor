


> Written with [StackEdit](https://stackedit.io/).
> Project Component List
 1. NodeMCU ESP8266 (Lolin V3)
2. Micro Servo Motor (SG90)
3. DHT11 Humidity & Temperature Sensor
4. Analog pH Meter Module V1.0
5. Turbidity Sensor Module V1.0
6. 5mm Red LED
7. MB-102 Breadboard
8. Male-to-Male Jumper Wires
### **1. NodeMCU V3 (ESP8266 Microcontroller)**

-   **Function:** The "brain" of the project. It reads data from the sensors, processes it, and controls the actuators (Servo/LED).
    
-   **Working Principle:** It uses the ESP8266 Wi-Fi chip to allow the project to connect to the internet (IoT). It runs code written in C++ (Arduino) or MicroPython to toggle GPIO pins and read analog voltages.
    
-   **Key Feature:** Built-in Wi-Fi and 10-bit ADC (Analog-to-Digital Converter).
### **2. DHT11 (Temperature & Humidity Sensor)**

-   **Function:** Measures the ambient temperature and air moisture level.
    
-   **Working Principle:** It contains a capacitive humidity sensing element and a thermistor. A small onboard IC converts these physical changes into a digital signal that the NodeMCU reads via a single data pin.
    
-   **Range:** 20-90% Humidity; 0-50°C Temperature.
### **3. Analog pH Meter V1.0**

-   **Function:** Measures the acidity or alkalinity of a liquid.
    
-   **Working Principle:** It uses a glass electrode that generates a tiny voltage (millivolts) based on the hydrogen ion activity in the water. The black "driver" board in your image amplifies this tiny voltage so the NodeMCU can read it as an analog value.
    
-   **Scale:** 0 (Very Acidic) to 14 (Very Alkaline).
### **4. Turbidity Sensor V1.0**

-   **Function:** Measures water "cloudiness" or the amount of suspended particles.
    
-   **Working Principle:** It uses an infrared (IR) transmitter and receiver. It shines light through the water; if the water is dirty, the light is scattered and less light reaches the receiver. The sensor outputs a lower voltage as the water gets dirtier.
    
-   **Application:** Commonly used in washing machines and water quality monitoring.
### **5. Micro Servo Motor (SG90)**

-   **Function:** A small actuator capable of precise rotational movement (usually 0° to 180°).
    
-   **Working Principle:** It receives a Pulse Width Modulation (PWM) signal from the NodeMCU. The width of the pulse tells the internal control circuit exactly which angle to turn the gears to.
    
-   **Usage:** Often used in this setup to open/close a valve or trigger a feeder.
### **6. Red LED (Light Emitting Diode)**

-   **Function:** A simple visual indicator.
    
-   **Working Principle:** A semiconductor that emits light when current flows through it in the correct direction (anode to cathode).
    
-   **Usage:** Typically used here as an "Alert" light (e.g., if pH levels are too high).
### **7. MB-102 Breadboard & Jumpers**

-   **Function:** The physical foundation for the circuit.
    
-   **Working Principle:** The breadboard has internal metal strips that connect the holes in columns and rows, allowing you to connect components without soldering. Jumper wires act as the "vessels" for electricity and data signals.
### **Summary Table for Documentation**

**Component**

**Signal Type**

**Primary Use Case**

**NodeMCU**

Logic/Control

IoT Processing

**DHT11**

Digital

Environmental Monitoring

**pH Sensor**

Analog

Water Quality (Acidity)

**Turbidity**

Analog

Water Quality (Clarity)

**Servo**

PWM

Mechanical Actuation

**LED**

Digital Output

Status/Alarm
