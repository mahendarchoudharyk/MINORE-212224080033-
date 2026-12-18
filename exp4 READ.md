# EXPERIMENT 4: Gas Leakage Detection Using MQ-2 Sensor and ESP32

## Aim
To interface an MQ-2 gas sensor with ESP32 to detect the presence of combustible gases and generate an alert using an LED and buzzer.

## Components / Tools Used
- ESP32 Development Board
- MQ-2 Gas Sensor
- LED
- Buzzer
- 220Ω Resistor
- Wokwi Simulator
- Arduino IDE

## Pin Connections

| Component | ESP32 Pin |
|---|---|
| MQ-2 Analog Output (AO) | GPIO 34 |
| MQ-2 VCC | VIN (5V) |
| MQ-2 GND | GND |
| LED | GPIO 2 |
| Buzzer | GPIO 4 |

## Procedure
1. Create a new ESP32 project in Wokwi.
2. Add the MQ-2 gas sensor, LED, and buzzer.
3. Connect the sensor analog output to GPIO 34.
4. Connect the LED to GPIO 2 through a 220Ω resistor.
5. Connect the buzzer to GPIO 4.
6. Upload the program to the ESP32.
7. Start the simulation and adjust the gas concentration using the sensor controls.
8. Observe the analog readings in the Serial Monitor.
9. Verify the alert when the sensor reading exceeds the programmed threshold.

## Working Principle
The MQ-2 sensor detects combustible gases and produces an analog output according to the detected gas concentration. The ESP32 reads this analog signal using its ADC and compares it with a predefined threshold value of 1800.

When the sensor reading exceeds the threshold, the ESP32 activates the LED and buzzer to indicate a gas detection alert.

## Expected Output
- The gas sensor analog reading is displayed in the Serial Monitor.
- The LED and buzzer remain OFF when the reading is below the threshold.
- The LED and buzzer turn ON when the reading exceeds the threshold.
- The alert status changes according to the simulated gas concentration.
  
##output
<img width="1366" height="768" alt="Screenshot (125)" src="https://github.com/user-attachments/assets/5e436626-fc17-4546-a2a9-b135236ec442" />


## Result
Successfully interfaced the MQ-2 gas sensor with ESP32 and implemented a simulated gas detection and alert system using Wokwi.
