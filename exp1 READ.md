# EXPERIMENT 1: Digital and Analog I/O Programming Using ESP32

## Aim
To read a digital push button, control an LED, read an analog potentiometer, and generate a variable LED brightness signal using ESP32.

## Components / Tools Used
- ESP32 Development Board
- Push Button
- LEDs
- 220Ω Resistors
- 10kΩ Potentiometer
- Wokwi Simulator
- Arduino IDE

## Pin Connections

| Component | ESP32 Pin |
|---|---|
| Push Button | GPIO 18 |
| Digital LED | GPIO 2 |
| PWM LED | GPIO 4 |
| Potentiometer Signal | GPIO 34 |
| Potentiometer VCC | 3.3V |
| Potentiometer GND | GND |

## Procedure
1. Create a new ESP32 project in Wokwi.
2. Connect the push button to GPIO 18.
3. Connect the digital LED to GPIO 2 through a 220Ω resistor.
4. Connect the potentiometer output to GPIO 34.
5. Connect the PWM LED to GPIO 4 through a 220Ω resistor.
6. Configure the push button as an input with internal pull-up.
7. Read the potentiometer value using the ESP32 ADC.
8. Convert the analog reading into a PWM value.
9. Upload the program and run the simulation.
10. Observe the LED response and Serial Monitor readings.

## Working Principle
The push button provides a digital input signal to the ESP32. The potentiometer provides a variable analog voltage, which is converted into a digital value using the ADC. The ESP32 maps this value to a PWM signal to control the brightness of the LED.

## Expected Output
- Pressing the push button turns ON the digital LED.
- Releasing the push button turns OFF the digital LED.
- Rotating the potentiometer changes the analog reading.
- The PWM LED brightness varies according to the potentiometer position.
- The Serial Monitor displays button status, analog readings, and brightness values.

##output
<img width="1366" height="768" alt="Screenshot (129)" src="https://github.com/user-attachments/assets/bf724404-012c-478a-9784-6f2859d7bdf5" />


## Result
Successfully implemented digital input/output, analog input reading, and PWM-based LED brightness control using ESP32 in the Wokwi simulation environment.
