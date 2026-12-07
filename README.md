[README.md](https://github.com/user-attachments/files/35971427/README.md)
# Arduino Vehicle Motor Control with LED Command Indicators

A Proteus simulation of how an Arduino Uno turns push-button commands into motor-drive signals for a vehicle. No real motors are attached. Four LEDs stand in for the four motor-drive lines, so you can watch a command travel from a button to the outputs as a pattern of lights.

The same four commands (Move, Left, Right, Stop) are built two ways: with **one Arduino** doing everything, and with **two Arduinos** where one reads the buttons and the other drives the outputs over a serial link. Comparing the two is the point of the project.

| | |
|---|---|
| Institution | Air Force Institute of Technology (AFIT), Kaduna |
| Course | MCT423 ARTIFICIAL INTELLIGENCE |
| Author | DAUDA EPAPHRAS|
| Department / Faculty |MECHATRONICS ENGINEERING / AIR ENGINEERING |
| Tools | Proteus (schematic capture and simulation), Arduino IDE, Arduino Uno (ATmega328P) |

## Contents

- [How the LEDs represent the motors](#how-the-leds-represent-the-motors)
- [The four commands](#the-four-commands)
- [Design 1: one Arduino](#design-1-one-arduino)
- [Design 2: two Arduinos](#design-2-two-arduinos)
- [What the simulations showed](#what-the-simulations-showed)
- [Run it yourself](#run-it-yourself)
- [One Arduino or two?](#one-arduino-or-two)
- [Limitations and next steps](#limitations-and-next-steps)
- [Repository layout](#repository-layout)

## How the LEDs represent the motors

An Arduino pin cannot drive a motor directly. A real vehicle puts a motor driver (an L293D or another H-bridge, for example) between the Arduino and the motors. The Arduino only switches the driver's inputs, and the driver switches the motor current.

In this project the driver and motors are left out, and each LED sits where a driver input would be. A lit LED means that line would be driven. A dark LED means it would be idle.

![Command path in a vehicle compared with the simulation](images/command-path-vehicle-vs-simulation.png)

## The four commands

| Command | Meaning | Outputs driven (Arduino pins 2 to 5) |
|---|---|---|
| **M** | Move | All four: pins 2, 3, 4 and 5 |
| **L** | Left | Pins 3 and 5 |
| **R** | Right | Pins 2 and 4 |
| **S** | Stop | None |

Read as vehicle commands: Move drives every line, so a vehicle with drive on both sides goes forward. Left and Right drive complementary pairs, so the two sides get unequal drive and the vehicle turns. Stop drives nothing. Which pair belongs to which wheel depends on how the motor driver is wired in a finished vehicle; the simulation fixes the logic, not the mechanics.

If several buttons are held at once, the firmware acts on only one, in this priority order: **S, then M, then L, then R**.

All buttons are wired between a pin and ground and read with `INPUT_PULLUP`, so a press reads `LOW` (active-low). Every LED has its own 220 Ω series resistor.

## Design 1: one Arduino

One Arduino Uno (`ARD1`) reads the four buttons and drives the four LEDs directly.

![Single-Arduino schematic, idle](images/single-arduino-idle.png)

**Wiring**

| Signal | Arduino pin | Mode | Connected to |
|---|---|---|---|
| Move button (M) | D6 | `INPUT_PULLUP` | Push button to ground |
| Left button (L) | D7 | `INPUT_PULLUP` | Push button to ground |
| Right button (R) | D8 | `INPUT_PULLUP` | Push button to ground |
| Stop button (S) | D9 | `INPUT_PULLUP` | Push button to ground |
| Outputs 1 to 4 | D2, D3, D4, D5 | `OUTPUT` | 220 Ω resistor, then LED, then ground |

**How it works.** `loop()` reads the four buttons and runs an `if / else if` chain in priority order. The last `else` sets all four outputs low. Nothing is remembered between passes, so an output stays on only while its button is held. Release the button and the LEDs go dark.

![Command flow, single Arduino](images/single-arduino-command-flow.png)

Sketch: [`sketches/single_arduino/single_arduino.ino`](sketches/single_arduino/single_arduino.ino)

## Design 2: two Arduinos

The work is split between two Uno boards.

- **ARD1, the command unit,** reads the four buttons and sends one character (`'S'`, `'M'`, `'L'` or `'R'`) over a serial link. It sends nothing when no button is pressed, and it waits 100 ms at the end of each pass.
- **ARD2, the motor-control unit,** listens for characters and sets the four outputs. The LEDs are connected only to ARD2.

![Two-Arduino schematic, idle](images/two-arduino-idle.png)

**ARD1 wiring**

| Signal | Arduino pin | Mode | Connected to |
|---|---|---|---|
| Move button (M) | D2 | `INPUT_PULLUP` | Push button to ground |
| Left button (L) | D3 | `INPUT_PULLUP` | Push button to ground |
| Right button (R) | D4 | `INPUT_PULLUP` | Push button to ground |
| Stop button (S) | D5 | `INPUT_PULLUP` | Push button to ground |
| Serial TX | D11 | `SoftwareSerial` | ARD2 pin D10 |

**ARD2 wiring**

| Signal | Arduino pin | Mode | Connected to |
|---|---|---|---|
| Output A | D2 | `OUTPUT` | R1 (220 Ω), then LED D1 |
| Output B | D3 | `OUTPUT` | R2 (220 Ω), then LED D2 |
| Output C | D4 | `OUTPUT` | R3 (220 Ω), then LED D3 |
| Output D | D5 | `OUTPUT` | R4 (220 Ω), then LED D4 |
| Serial RX | D10 | `SoftwareSerial` | ARD1 pin D11 |

**Serial link.** Both sketches use `SoftwareSerial mySerial(10, 11)` at 9600 baud, so the link runs from **D11 on ARD1 to D10 on ARD2**, and the two boards share a common ground. If your Proteus drawing uses the hardware TX and RX pins (D1 and D0) instead, change both sketches to use `Serial` rather than `SoftwareSerial`. The pins in the drawing and in the code must match, or ARD2 will never receive a command.

**Command table**

| Character received | D1 (pin 2) | D2 (pin 3) | D3 (pin 4) | D4 (pin 5) |
|---|---|---|---|---|
| `'S'` Stop | off | off | off | off |
| `'M'` Move | on | on | on | on |
| `'L'` Left | off | on | off | on |
| `'R'` Right | on | off | on | off |
| anything else | unchanged | unchanged | unchanged | unchanged |

**Latching.** ARD2 has no branch that clears the outputs when nothing arrives. Once a command is received, the LEDs keep that pattern until another command comes in, and Stop is the only way to turn them off.

![Command flow, two Arduinos](images/two-arduino-command-flow.png)

Sketches: [`arduino1_command.ino`](sketches/two_arduino/arduino1_command/arduino1_command.ino) (load onto ARD1) and [`arduino2_motor.ino`](sketches/two_arduino/arduino2_motor/arduino2_motor.ino) (load onto ARD2).

## What the simulations showed

Both designs produced the intended patterns: all four LEDs for Move, one complementary pair for Left, the other pair for Right, and none for Stop.

**One Arduino.** The LEDs followed the button. They lit while it was held and went dark as soon as it was released.

![Single-Arduino LED states](images/single-arduino-led-states.png)

**Two Arduinos.** The LEDs kept their pattern after the mouse pointer left the button. For example, the Left pattern stayed lit with the pointer away from every button, and only a Stop command cleared it.

![Two-Arduino LED states](images/two-arduino-led-states.png)

Screen recordings of both runs:

- [Single-Arduino simulation](videos/single-arduino-demo.mp4) (about 34 seconds)
- [Two-Arduino simulation](videos/two-arduino-demo.mp4) (about 23 seconds)

Times in the recordings are simulation and mouse-click timings. They are not hardware timings.

## Run it yourself

You need Proteus with an Arduino Uno part in its library, and the Arduino IDE.

1. **Compile the sketches.** In the Arduino IDE, open a sketch, choose *Sketch, then Export Compiled Binary*, and note the `.hex` file it produces.
2. **Draw or open the schematic.** Place an `ARDUINO UNO`, four `BUTTON` parts, four `RESISTOR` parts (220 Ω) and four `LED` parts, and wire them using the tables above. For the two-board design, place a second Arduino and wire the serial link.
3. **Load the firmware.** Double-click each Arduino part in Proteus and set *Program File* to the matching `.hex`. In the two-board design, `arduino1_command` goes on ARD1 and `arduino2_motor` on ARD2.
4. **Run.** Press the play button in Proteus and click the buttons with the mouse. A button stays closed only while the mouse button is held down.

## One Arduino or two?

| Aspect | One Arduino | Two Arduinos |
|---|---|---|
| Boards | 1 | 2 |
| Link between units | None | One-way serial line, one character per command, 9600 baud |
| After a button is released | Outputs return to low at once | Outputs hold the last pattern until the next command |
| How outputs are switched off | Release the button, or press Stop | Only a Stop command |
| If the command side fails | Outputs fall to low | Receiver keeps the last command unless a timeout is added |
| Command unit and motor unit | The same device | Separate, so they can sit in different places |
| Extending it | Add a branch to the one sketch | Add a character and a branch in ARD2; ARD1 can be swapped for another source |

The single-board design is simpler and fails safe. The two-board design separates deciding from doing and is easier to extend, but its latching receiver needs a protective timeout before it could be trusted with a real vehicle.

## Limitations and next steps

An LED shows a logic level and nothing else. It says nothing about motor current, speed, torque or direction. The simulated buttons are ideal and do not bounce, and the project covers four commands only (no reverse, no speed control).

Steps towards a working vehicle:

1. Put a motor driver (L293D or an equivalent H-bridge module) between the Arduino outputs and the motors, with a separate battery supply for the motors and a common ground shared with the Arduino.
2. Add button debouncing.
3. In the two-board design, have ARD1 send the current command continuously and have ARD2 stop the motors if no valid character arrives within a short time, so a lost link cannot leave the vehicle running.
4. Add a reverse command and speed control using the PWM-capable pins.
5. Replace the wired link with a wireless module once the wired link is proven.
6. Check timing and pin allocations on real hardware.

## Repository layout

```
.
├── README.md
├── sketches/
│   ├── single_arduino/
│   │   └── single_arduino.ino
│   └── two_arduino/
│       ├── arduino1_command/
│       │   └── arduino1_command.ino
│       └── arduino2_motor/
│           └── arduino2_motor.ino
├── images/        schematics, LED-state captures and diagrams used above
├── videos/        screen recordings of both simulations
├── proteus/       add your Proteus project files (.pdsprj) here
└── docs/          add the full project report here
```

## Author

DAUDA EPAPHRAS, Department of MECHATRONICS ENGINEERING, Faculty of AIR ENGINEERING, Air Force Institute of Technology, Kaduna.
