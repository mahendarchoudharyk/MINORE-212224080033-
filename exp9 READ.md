# EXPERIMENT 9: UART, I2C and SPI Communication Practical

## Aim
To demonstrate three common embedded communication buses and identify where each is useful in automation and IoT applications.

## Learning Objectives
- Transmit a serial message using UART.
- Read a shared sensor/display using I2C.
- Exchange bytes using SPI.
- Compare wiring, addressing, and speed characteristics qualitatively.

## Required Components / Software
- Arduino Uno / ESP32 development board
- I2C LCD or I2C sensor
- SPI device such as microSD module or SPI display
- USB-UART or second development board
- Jumper wires
- Breadboard
- Arduino IDE

## Theory

### 1. UART (Universal Asynchronous Receiver-Transmitter)
UART is a point-to-point asynchronous serial communication interface. It uses two main signal lines:
- TX – Transmit data
- RX – Receive data

The TX pin of one device is connected to the RX pin of the other device, and vice versa. Both devices must share a common GND.

### 2. I2C (Inter-Integrated Circuit)
I2C is a two-wire communication protocol commonly used for connecting sensors, displays, and other peripherals.

It uses:
- SDA – Serial Data
- SCL – Serial Clock

Each connected device generally has a unique address, allowing multiple devices to communicate over the same bus.

### 3. SPI (Serial Peripheral Interface)
SPI is a synchronous serial communication protocol commonly used for high-speed communication with local peripherals.

It uses:
- MOSI – Master Out Slave In
- MISO – Master In Slave Out
- SCK – Serial Clock
- CS/SS – Chip Select

The master selects the intended slave device using its chip-select line.

## Connection / Pin Configuration

| Communication | Signal | Arduino Uno Pin | Purpose |
|---|---|---|---|
| UART | TX | D1 (TX) | Transmit data |
| UART | RX | D0 (RX) | Receive data |
| I2C | SDA | A4 | Serial data |
| I2C | SCL | A5 | Serial clock |
| SPI | MOSI | D11 | Master-to-slave data |
| SPI | MISO | D12 | Slave-to-master data |
| SPI | SCK | D13 | Clock signal |
| SPI | CS/SS | D10 | Slave selection |

**Note:** These pin assignments are for Arduino Uno. ESP32 pin assignments depend on the selected board and configuration. Avoid using D0/D1 for UART peripherals while uploading sketches or using USB serial monitoring if they conflict.

## Part A: UART Echo Test

### Program

```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  if (Serial.available()) {
    String s = Serial.readStringUntil('\n');
    Serial.print("RX: ");
    Serial.println(s);
  }
}
```

### Procedure
1. Connect the Arduino board to the computer using a USB cable.
2. Upload the UART echo program.
3. Open the Serial Monitor.
4. Set the baud rate to 115200.
5. Select the newline line-ending option.
6. Type a message and click Send.
7. Observe the echoed message in the Serial Monitor.

### Expected Output

```text
Hello Arduino
RX: Hello Arduino

UART Communication Test
RX: UART Communication Test
```

## Part B: I2C Scanner

### Program

```cpp
#include <Wire.h>

void setup() {
  Wire.begin();
  Serial.begin(115200);

  Serial.println("I2C Scanner Started");

  for (byte a = 1; a < 127; a++) {
    Wire.beginTransmission(a);

    if (Wire.endTransmission() == 0) {
      Serial.print("I2C device at 0x");
      Serial.println(a, HEX);
    }
  }
}

void loop() {
}
```

### Procedure
1. Connect the I2C LCD or sensor to the Arduino.
2. Connect SDA to A4 and SCL to A5 on Arduino Uno.
3. Connect VCC and GND according to the module requirements.
4. Upload the I2C scanner program.
5. Open the Serial Monitor at 115200 baud.
6. Observe the hexadecimal address of the connected I2C device.

### Expected Output

```text
I2C Scanner Started
I2C device at 0x27
```

*Note: `0x27` is an illustrative address. The actual address depends on the connected I2C device.*

## Part C: SPI Communication

### Program

```cpp
#include <SPI.h>

void setup() {
  Serial.begin(115200);

  pinMode(SS, OUTPUT);
  digitalWrite(SS, HIGH);

  SPI.begin();

  Serial.println("SPI Communication Started");
}

void loop() {
  digitalWrite(SS, LOW);

  SPI.beginTransaction(
    SPISettings(1000000, MSBFIRST, SPI_MODE0)
  );

  byte rx = SPI.transfer(0x55);

  SPI.endTransaction();

  digitalWrite(SS, HIGH);

  Serial.print("Received Data: 0x");
  Serial.println(rx, HEX);

  delay(1000);
}
```

### Procedure
1. Connect a compatible SPI slave device or set up a supported loopback test.
2. Connect MOSI, MISO, SCK, and CS to the corresponding device pins.
3. Upload the SPI program.
4. Open the Serial Monitor at 115200 baud.
5. Observe the received byte.

**Important:** The SPI program requires a compatible SPI slave that responds to the transmitted byte. Without a connected slave or correctly wired loopback, the received value may not be `0x55`.

### Expected Output

```text
SPI Communication Started
Received Data: 0x55
Received Data: 0x55
Received Data: 0x55
```

*Note: This is an illustrative output for a working loopback or responding slave setup.*

## Comparison of Communication Protocols

| Feature | UART | I2C | SPI |
|---|---|---|---|
| Communication type | Asynchronous | Synchronous | Synchronous |
| Main signal wires | 2 | 2 | 4 |
| Clock line | No | Yes | Yes |
| Device selection | Point-to-point | Device address | Chip Select |
| Typical speed | Moderate | Moderate | High |
| Common applications | Serial terminals, GPS, modules | Sensors, LCDs, RTC | SD cards, displays, memory |

## Working Principle
- UART transfers serial data between two devices using TX and RX lines without a shared clock.
- I2C transfers data using SDA and SCL, identifying devices through their addresses.
- SPI transfers data synchronously using a clock, separate data lines, and a chip-select signal.
- These communication protocols allow microcontrollers to exchange information with sensors, displays, storage devices, and other controllers.

## Result
The student successfully demonstrates and compares UART, I2C, and SPI communication protocols and understands their wiring, addressing methods, and applications in embedded systems and IoT.

## output 


<img width="838" height="708" alt="image" src="https://github.com/user-attachments/assets/14268bda-512b-4a78-93da-7bd73fdabb6e" />


<img width="812" height="647" alt="image" src="https://github.com/user-attachments/assets/d95b057d-d916-4cb6-811b-7934c250cda3" />


<img width="1482" height="1170" alt="image" src="https://github.com/user-attachments/assets/51534e0b-ba1e-4022-b98d-ae1e5d12db3d" />
