# EXPERIMENT 8: Arduino Digital and Analog I/O Programming

## Aim
To read a digital push button, control an LED, read an analog potentiometer, and generate a variable LED brightness signal.

## Learning Objectives
- Use `pinMode()`, `digitalRead()`, and `digitalWrite()`.
- Read an ADC channel using `analogRead()`.
- Use PWM through `analogWrite()` on a supported board and pin.

## Required Components / Software
- Arduino Uno / Nano
- LED and 220 Ω resistor (2)
- Push button
- 10 kΩ potentiometer
- Breadboard and jumper wires
- USB cable
- Arduino IDE

## Connection / Pin Configuration

| Component | Arduino Pin | Purpose |
|---|---|---|
| Indicator LED | D8 | Digital output |
| Push Button | D2 | Digital input (`INPUT_PULLUP`) |
| Potentiometer wiper | A0 | Analog input |
| PWM LED | D9 | PWM output |

### Circuit Connections
1. Connect D8 through a 220 Ω resistor to the indicator LED anode. Connect its cathode to GND.
2. Connect the push button between D2 and GND.
3. Connect the potentiometer's outer terminals to 5V and GND.
4. Connect the potentiometer's middle terminal (wiper) to A0.
5. Connect D9 through a 220 Ω resistor to the PWM LED anode. Connect its cathode to GND.

## Theory
Digital I/O uses discrete HIGH and LOW states. Analog input is converted by the ADC into a digital count. PWM can approximate an analog output by changing its duty cycle.

Arduino provides built-in examples for Blink, button input, and analog reading, making this experiment suitable as an introductory embedded programming exercise.

## Program

```cpp
const int LED_PIN = 8;
const int BUTTON_PIN = 2;
const int PWM_LED = 9;
const int POT_PIN = A0;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(PWM_LED, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  Serial.begin(115200);
}

void loop() {
  int button = digitalRead(BUTTON_PIN);
  int raw = analogRead(POT_PIN);
  int pwm = map(raw, 0, 1023, 0, 255);

  digitalWrite(LED_PIN, button == LOW ? HIGH : LOW);
  analogWrite(PWM_LED, pwm);

  Serial.print("ADC=");
  Serial.print(raw);
  Serial.print(" PWM=");
  Serial.println(pwm);

  delay(200);
}
```

## Procedure
1. Connect the LED, push button, and potentiometer according to the connection table.
2. Open Arduino IDE and select the appropriate Arduino Uno/Nano board and COM port.
3. Upload the program to the Arduino board.
4. Open the Serial Monitor and set the baud rate to **115200**.
5. Press the push button and observe the indicator LED.
6. Rotate the potentiometer and observe the ADC value and PWM LED brightness.
7. Record the minimum, midpoint, and maximum readings.

## Expected Output

| Input Condition | Expected Observation |
|---|---|
| Button released | Indicator LED OFF |
| Button pressed | Indicator LED ON |
| Potentiometer at minimum | ADC near 0; PWM near 0 |
| Potentiometer at midpoint | ADC near 512; PWM near 127 |
| Potentiometer at maximum | ADC near 1023; PWM near 255 |

### Sample Serial Monitor Output

```text
ADC=0 PWM=0
ADC=256 PWM=63
ADC=512 PWM=127
ADC=768 PWM=191
ADC=1023 PWM=255
```

*Note: These are illustrative readings; actual values may vary.*

## Working Principle
- The push button provides a digital input to pin D2.
- `INPUT_PULLUP` makes the input active LOW when the button is pressed.
- The indicator LED connected to D8 turns ON when the button is pressed.
- The potentiometer provides a variable analog voltage to A0.
- `analogRead()` converts the voltage into a 10-bit ADC value (0–1023).
- `map()` converts the ADC value into a PWM range (0–255).
- `analogWrite()` controls the brightness of the LED connected to D9.

## Result
The student successfully demonstrates digital input/output, ADC reading using a potentiometer, and PWM-based LED brightness control using an Arduino Uno/Nano.


<img width="2007" height="1086" alt="image" src="https://github.com/user-attachments/assets/e4cab3d8-1d4a-4f07-a412-fdcdb9178f4a" />
