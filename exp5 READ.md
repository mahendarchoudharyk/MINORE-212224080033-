# EXPERIMENT 5: Servo Motor Control Using ESP32

## Aim
To interface a servo motor with ESP32 and control its angular position using PWM signals.

## Components / Tools Used
- ESP32 Development Board
- SG90 Servo Motor
- Wokwi Simulator
- Arduino IDE
- ESP32Servo Library

## Pin Connections

| Servo Pin | ESP32 Connection |
|---|---|
| VCC (Red) | VIN (5V) |
| GND (Brown/Black) | GND |
| Signal (Orange/Yellow) | GPIO 18 |

## Procedure
1. Create a new ESP32 project in Wokwi.
2. Add an SG90 servo motor.
3. Connect the servo signal pin to GPIO 18.
4. Connect the servo VCC to VIN (5V) and GND to GND.
5. Install the ESP32Servo library.
6. Upload the program to the ESP32.
7. Start the simulation.
8. Observe the servo motor moving through different angular positions.
9. Verify the positions at 0°, 45°, 90°, 135°, and 180°.

## Working Principle
A servo motor operates using PWM control signals. The pulse width determines the angular position of the servo shaft. The ESP32 generates the required PWM signals to rotate the servo motor to the programmed positions.

## Expected Output
- The servo moves to 0°.
- The servo moves to 45°.
- The servo moves to 90°.
- The servo moves to 135°.
- The servo moves to 180°.
- The movement repeats continuously.

- ##output
  <img width="1366" height="768" alt="Screenshot (126)" src="https://github.com/user-attachments/assets/729c875e-bca6-4cf4-ac89-6a9041933e02" />


## Result
Successfully interfaced and controlled an SG90 servo motor using ESP32 by generating PWM signals for different angular positions in the Wokwi simulation environment.
