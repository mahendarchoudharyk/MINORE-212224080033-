# EXPERIMENT 2: Temperature and Humidity Monitoring Using DHT Sensor

## Aim
To interface a temperature and humidity sensor with ESP32 and monitor environmental conditions.

## Components / Tools Used
- ESP32 Development Board
- DHT22 Sensor (used as a substitute for DHT11 in Wokwi)
- LED
- Buzzer
- 220Ω Resistor
- Wokwi Simulator
- Arduino IDE
- Adafruit DHT Library

## Pin Connections

| Component | ESP32 Pin |
|---|---|
| DHT22 DATA | GPIO 15 |
| DHT22 VCC | 3.3V |
| DHT22 GND | GND |
| LED | GPIO 2 |
| Buzzer | GPIO 4 |

## Procedure
1. Create a new ESP32 project in Wokwi.
2. Add the DHT22 sensor, LED, and buzzer.
3. Connect the sensor DATA pin to GPIO 15.
4. Connect the LED to GPIO 2 through a 220Ω resistor.
5. Connect the buzzer to GPIO 4.
6. Install the Adafruit DHT library.
7. Upload the program to the ESP32.
8. Start the simulation and observe temperature and humidity readings.
9. Change the sensor values and verify the alert response.

## Working Principle
The DHT22 sensor measures the surrounding temperature and relative humidity and sends digital data to the ESP32. The ESP32 processes the readings and displays them on the Serial Monitor. When the temperature reaches or exceeds the programmed threshold of 35°C, the LED and buzzer are activated.

## Expected Output
- Temperature readings are displayed in °C.
- Humidity readings are displayed in percentage.
- The LED and buzzer remain OFF below the temperature threshold.
- The LED and buzzer turn ON when the temperature reaches or exceeds 35°C.

##output
<img width="1366" height="768" alt="Screenshot (123)" src="https://github.com/user-attachments/assets/81547089-216f-4ae3-b362-cadab1d8c6b2" />


## Result
Successfully interfaced the DHT22 sensor with ESP32 to monitor temperature and humidity and generate an alert when the temperature exceeds the specified threshold using Wokwi simulation.
