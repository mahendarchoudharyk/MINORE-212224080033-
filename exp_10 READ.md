<img width="1024" height="576" alt="yvw7r46Vc6wbryV4D0NcHvmKM3fk2ueCQrfk7BK8B90VN2y2DLWuz_Kw2e-Utoav746DlxjNazdlSQcUJEZ0l6_kjtXfwBf_inffRUl1ndvEELtmsvRJ1qRvAdZtFMP9xSjCQ2c4bxgTC6hnLa1HROqEBdStq4GKrKDGYIpq1AZOvyUYjvlONLiCTDQxitok" src="https://github.com/user-attachments/assets/139ec683-ecf2-45c5-8511-3876ba680cf5" /># EXPERIMENT 4: PLC–Microcontroller Integration Concept and I/O Handshaking

## Aim
To implement a simple, safe handshake between a PLC-style controller and a microcontroller using digital I/O, with an optional serial communication extension.

## Learning Objectives
- Understand master/worker-style coordination.
- Exchange status and command bits between a PLC and microcontroller.
- Build interlocks to prevent invalid commands.
- Plan an interface before connecting hardware.

## Required Components / Software
- OpenPLC PC / Soft PLC or physical PLC trainer
- ESP32 or Arduino development board
- LEDs
- Push buttons
- 220 Ω resistors
- Breadboard and jumper wires
- Arduino IDE
- Optional opto-isolated I/O modules

## Theory
PLC–microcontroller integration is an interface problem. Both controllers must have clearly defined responsibilities for commands, status signals, valid transactions, and communication failure handling.

A handshake mechanism allows two controllers to coordinate their operations using digital signals.

The four main handshake signals are:

- **PLC_CMD:** Command sent by the PLC to start a process.
- **MCU_READY:** Indicates that the microcontroller is available.
- **MCU_DONE:** Indicates that the microcontroller has completed its task.
- **FAULT:** Indicates an error or abnormal condition.

For this practical, the PLC acts as the command controller, while the microcontroller executes a simulated task and returns its status.

## Connection / Tag Table

| Signal | Direction | Purpose |
|---|---|---|
| PLC_CMD | PLC → MCU | Microcontroller start command |
| MCU_READY | MCU → PLC | Microcontroller available status |
| MCU_DONE | MCU → PLC | Task completion status |
| FAULT | MCU → PLC | Fault indication |
| GND / Isolation | Interface | Common reference or isolated interface, as appropriate |

## ESP32 Pin Configuration

| Signal | ESP32 GPIO | Mode |
|---|---|---|
| PLC_CMD | GPIO 4 | Digital Input |
| MCU_READY | GPIO 16 | Digital Output |
| MCU_DONE | GPIO 17 | Digital Output |
| FAULT | GPIO 18 | Digital Output |

## Program

The following ESP32 program demonstrates the handshake sequence using digital I/O.

```cpp
const int PLC_CMD = 4;
const int MCU_READY = 16;
const int MCU_DONE = 17;
const int FAULT = 18;

bool processing = false;
bool completed = false;

unsigned long startTime = 0;
const unsigned long PROCESS_TIME = 2000;

void setup() {
  Serial.begin(115200);

  pinMode(PLC_CMD, INPUT_PULLDOWN);

  pinMode(MCU_READY, OUTPUT);
  pinMode(MCU_DONE, OUTPUT);
  pinMode(FAULT, OUTPUT);

  digitalWrite(MCU_READY, HIGH);
  digitalWrite(MCU_DONE, LOW);
  digitalWrite(FAULT, LOW);

  Serial.println("PLC-MCU HANDSHAKE STARTED");
}

void loop() {
  bool command = digitalRead(PLC_CMD);

  if (!processing && !completed && command) {
    processing = true;
    startTime = millis();

    digitalWrite(MCU_READY, LOW);

    Serial.println("PLC COMMAND RECEIVED");
    Serial.println("PROCESSING...");
  }

  if (processing && millis() - startTime >= PROCESS_TIME) {
    processing = false;
    completed = true;

    digitalWrite(MCU_DONE, HIGH);

    Serial.println("TASK COMPLETED");
    Serial.println("MCU_DONE = HIGH");
  }

  if (completed && !command) {
    completed = false;

    digitalWrite(MCU_DONE, LOW);
    digitalWrite(MCU_READY, HIGH);

    Serial.println("COMMAND RESET");
    Serial.println("MCU READY");
  }

  delay(10);
}
```

**Note:** This program is written for ESP32, which supports `INPUT_PULLDOWN`. For Arduino Uno, use an external pull-down resistor or change the input arrangement and logic accordingly.

## Procedure
1. Define the PLC and microcontroller signal table before wiring.
2. Connect the PLC command output to the ESP32 command input using a suitable interface.
3. Connect the microcontroller status outputs to the PLC inputs through compatible interface circuitry.
4. Upload the ESP32 handshake program.
5. Open the Serial Monitor at 115200 baud.
6. Set the PLC command signal HIGH.
7. Observe the microcontroller receive the command and execute the simulated task.
8. Observe MCU_DONE become HIGH after the simulated process.
9. Set PLC_CMD LOW and verify that MCU_DONE resets and MCU_READY becomes HIGH.
10. Test the sequence using LEDs before connecting any actual machinery.

## Handshake Sequence

| State | PLC_CMD | MCU_READY | MCU_DONE | Description |
|---|---:|---:|---:|---|
| IDLE | 0 | 1 | 0 | MCU is ready |
| COMMAND | 1 | 0 | 0 | PLC sends command |
| PROCESS | 1 | 0 | 0 | MCU executes task |
| COMPLETE | 1 | 0 | 1 | Task completed |
| RETURN | 0 | 1 | 0 | System returns to idle |

## Expected Serial Monitor Output

```text
PLC-MCU HANDSHAKE STARTED
PLC COMMAND RECEIVED
PROCESSING...
TASK COMPLETED
MCU_DONE = HIGH
COMMAND RESET
MCU READY
```

*Note: Output is illustrative and appears when the command signal follows the required sequence.*

## Working Principle
1. Initially, the microcontroller sets MCU_READY HIGH to indicate availability.
2. The PLC sends a start command by setting PLC_CMD HIGH.
3. The microcontroller detects the command and sets MCU_READY LOW.
4. The microcontroller performs a simulated two-second task.
5. After completing the task, MCU_DONE becomes HIGH.
6. When the PLC removes the command, MCU_DONE resets LOW and MCU_READY becomes HIGH.
7. The system is ready for the next command.

## Safety Precautions
- Never connect a 24 V industrial PLC output directly to an ESP32 or Arduino GPIO.
- Use suitable opto-isolators, signal conditioners, or industrial I/O interface modules.
- Verify voltage levels, current limits, and common-reference requirements before wiring.
- Use LEDs to test the handshake before connecting actual machinery.
- A real industrial system should include fault detection, communication timeout handling, and appropriate safety interlocks.
- The FAULT output is reserved in this basic demonstration and remains LOW; additional fault-detection logic is required to demonstrate fault handling.

## Result
The student successfully demonstrates a basic PLC–microcontroller handshake using digital I/O, including command reception, task execution, completion acknowledgement, and return to the ready state.


## output 

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/d5b6f203-bb1e-4d13-937f-f801e46ee20e" />
