# EXPERIMENT 3: Ultrasonic Distance Measurement and Proximity Detection Using ESP32

## Aim
To interface an ultrasonic sensor with ESP32 to measure the distance of an object and detect nearby obstacles.

## Components / Tools Used
- ESP32 Development Board
- HC-SR04 Ultrasonic Sensor
- LED
- Buzzer
- 220Ω Resistor
- Wokwi Simulator
- Arduino IDE

## Pin Connections

| Component | ESP32 Pin |
|---|---|
| HC-SR04 TRIG | GPIO 5 |
| HC-SR04 ECHO | GPIO 18 |
| HC-SR04 VCC | VIN (5V) |
| HC-SR04 GND | GND |
| LED | GPIO 2 |
| Buzzer | GPIO 4 |

## Procedure
1. Create a new ESP32 project in Wokwi.
2. Add the HC-SR04 ultrasonic sensor, LED, and buzzer.
3. Connect the TRIG pin to GPIO 5 and ECHO pin to GPIO 18.
4. Connect the LED to GPIO 2 through a 220Ω resistor.
5. Connect the buzzer to GPIO 4.
6. Upload the program to the ESP32.
7. Start the simulation and adjust the simulated object distance.
8. Observe the distance readings in the Serial Monitor.
9. Verify the LED and buzzer alert when an object comes within the programmed threshold of 20 cm.

## Working Principle
The HC-SR04 sensor emits ultrasonic waves and receives the reflected waves from an object. The ESP32 measures the time taken by the waves to travel to the object and return.

Distance = (Time × Speed of Sound) / 2

When the measured distance is 20 cm or less, the ESP32 activates the LED and buzzer to indicate that an object is nearby.

## Expected Output
- The measured distance is displayed in centimetres in the Serial Monitor.
- The LED and buzzer remain OFF when the object is farther than 20 cm.
- The LED and buzzer turn ON when the object is within 20 cm.
- The readings change as the simulated object distance changes.

##output
<img width="1366" height="768" alt="Screenshot (124)" src="https://github.com/user-attachments/assets/6f2dfedb-afc8-4056-ac43-0d4249d82316" />

## Result
Successfully interfaced the HC-SR04 ultrasonic sensor with ESP32 to measure object distance and implement proximity detection with LED and buzzer alerts using Wokwi simulation.
