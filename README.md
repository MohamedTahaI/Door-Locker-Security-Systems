# Door Locker Security System

A two-microcontroller door lock system for the ATmega32, written in C with a layered driver architecture. The HMI ECU takes the password from a keypad and shows prompts on an LCD. The Control ECU stores the password in an external EEPROM, verifies it, drives a DC motor to open and close the door, and sounds a buzzer alarm. The two ECUs communicate over UART with a small command protocol. The circuit is simulated in Proteus.

## Features

- Set a 5-digit password from the keypad
- Password stored in external EEPROM, so it survives power loss
- Change the password after verifying the current one
- Unlock the door: the motor opens it for 15 s, holds for 3 s, then closes it for 15 s
- Motor speed controlled by PWM on Timer0
- Buzzer alarm for 1 minute after 3 wrong password attempts
- Two independent ECUs connected by UART, each with its own MCU
- Layered architecture: MCAL drivers (GPIO, Timer0 PWM, Timer1, UART, TWI), HAL drivers (LCD, keypad, DC motor, buzzer, external EEPROM), and application

## Circuit Schematic

The HMI ECU (left) has the LCD, keypad, and UART. The Control ECU (right) has the EEPROM, buzzer, and motor driver.

![Circuit Schematic](schematic.png)

## System Architecture

| ECU | Role | Peripherals |
|---|---|---|
| **HMI_ECU** | User interface | LCD, keypad, UART |
| **Control_ECU** | Logic and actuators | External EEPROM (TWI/I2C), DC motor (PWM), buzzer, Timer1, UART |

## Pin Mapping

**HMI_ECU (ATmega32)**

| Signal | Pin |
|---|---|
| Keypad rows ROW0–ROW3 | PB0 – PB3 |
| Keypad columns COL0–COL3 | PB4 – PB7 |
| LCD | PORTA (see `lcd.h` for exact pins) |
| UART TXD / RXD | PD1 / PD0 |

**Control_ECU (ATmega32)**

| Signal | Pin | Connected to |
|---|---|---|
| UART TXD / RXD | PD1 / PD0 | HMI_ECU (crossed) |
| TWI SCL / SDA | PC0 / PC1 | M24C16 EEPROM, with 4.7 kΩ pull-ups |
| Buzzer | PA0 | Buzzer through a 10 kΩ resistor |
| PWM (motor speed) | PB3 (OC0) | L293D EN1 |
| Motor direction IN1 | PD7 | L293D IN1 |
| Motor direction IN2 | PD6 | L293D IN2 |

The L293D drives the DC motor through OUT1 and OUT2.

## Communication Protocol

The HMI sends a step command over UART, then the password. The Control ECU replies with a status byte.

| Byte | Name | Direction | Meaning |
|---|---|---|---|
| `0xE1` | `STEP_1_SAVE_PASSWORD` | HMI → Control | Save a new password |
| `0xE2` | `STEP_3_CHANGE_PASSWORD` | HMI → Control | Verify the old password before setting a new one |
| `0xE3` | `STEP_2_OPEN_DOOR` | HMI → Control | Verify the password and open the door |
| `0xE4` | `STEP_4_BUZZER_ON` | HMI → Control | Turn the alarm on for 1 minute |
| `0xF6` | `START_SEND_PASSWOED_ASK` | HMI → Control | Request to start receiving the password |
| `0xF0` | `START_SEND_PASSWOED` | Control → HMI | Ready to receive the password |
| `0xF1` | `DOOR_OPEN` | Control → HMI | Door is unlocking |
| `0xF2` | `DOOR_CLOSED` | Control → HMI | Door is locking |
| `0xF3` | `SUCCESS_MC` | Control → HMI | Operation succeeded |
| `0xF5` | `ERROR_MC` | Control → HMI | Wrong password |

## Hardware Components

- 2 × ATmega32 microcontrollers
- 4×4 keypad
- 16x2 LCD (HD44780-compatible, LM016L in Proteus)
- External EEPROM (M24C16, over TWI/I2C)
- L293D motor driver with a DC motor
- Buzzer
- 2 × 4.7 kΩ pull-ups (TWI), 10 kΩ resistors (keypad, buzzer)

## Software Architecture

| Layer | Module | Files | Used in |
|---|---|---|---|
| MCAL | GPIO | `gpio.c / .h` | Both |
| MCAL | Timer1 | `timer1.c / .h` | Both |
| MCAL | PWM (Timer0) | `pwm.c / .h` | Control_ECU |
| MCAL | UART | `uart.c / .h` | Both |
| MCAL | TWI (I2C) | `twi.c / .h` | Control_ECU |
| HAL | LCD | `lcd.c / .h` | HMI_ECU |
| HAL | Keypad | `keypad.c / .h` | HMI_ECU |
| HAL | External EEPROM | `external_eeprom.c / .h` | Control_ECU |
| HAL | DC motor | `dc_motor.c / .h` | Control_ECU |
| HAL | Buzzer | `buzzer.c / .h` | Control_ECU |
| Application | Main | `main_HMI_ECU.c`, `main_Control_ECU.c` | Each ECU |

## Communication Settings

- **UART:** 8 data bits, no parity, 1 stop bit, 9600 baud (set in `main_Control_ECU.c`)
- **TWI (I2C):** prescaler 1, Control ECU address `0x01`

## Timer Drivers

- **Timer1 (`TIMER1_init`)**: a 16-bit timer with `NORMAL` and `COMPARE` modes, and prescalers of 1, 8, 64, 256, and 1024. The Control ECU uses it in compare mode to count seconds. Each compare interrupt calls a callback that increments a counter.
- **PWM on Timer0 (`PWM_Timer0_Start`)**: takes a duty cycle from 0 to 100 and sets the DC motor speed.

## How It Works

1. **Save password:** the HMI sends `0xE1` and the new password. The Control ECU writes the 5 digits to EEPROM starting at address `0x0300`.
2. **Open door:** the HMI sends `0xE3` and the entered password. The Control ECU compares it with the EEPROM copy.
   - **Match:** the Control ECU replies `SUCCESS`, rotates the motor clockwise for 15 s while sending `DOOR_OPEN`, holds for 3 s, then rotates counter-clockwise for 15 s while sending `DOOR_CLOSED`.
   - **No match:** the Control ECU replies `ERROR`.
3. **Change password:** the old password is verified first (`0xE2`), then the new one is entered twice and saved (`0xE1`).
4. **Alarm:** after 3 wrong attempts the HMI sends `0xE4`, and the Control ECU turns the buzzer on for 60 s.
5. **Timing:** the Control ECU counts seconds with Timer1 in compare mode, prescaler 256, and compare value 31250.

## Project Structure

```
Door-Locker-Security-Systems/
├── Project_Eclipse_WS/
│   ├── Control_ECU/
│   │   ├── Debug/                    # Build output (generated)
│   │   ├── buzzer.c / buzzer.h
│   │   ├── common_macros.h
│   │   ├── dc_motor.c / dc_motor.h
│   │   ├── external_eeprom.c / .h
│   │   ├── gpio.c / gpio.h
│   │   ├── main_Control_ECU.c        # Control ECU application
│   │   ├── pwm.c / pwm.h             # PWM on Timer0
│   │   ├── std_types.h
│   │   ├── timer1.c / timer1.h
│   │   ├── twi.c / twi.h
│   │   └── uart.c / uart.h
│   └── HMI_ECU/
│       ├── Debug/                    # Build output (generated)
│       ├── common_macros.h
│       ├── gpio.c / gpio.h
│       ├── keypad.c / keypad.h
│       ├── lcd.c / lcd.h
│       ├── main_HMI_ECU.c            # HMI ECU application
│       ├── std_types.h
│       ├── timer1.c / timer1.h
│       └── uart.c / uart.h
└── Proteus/
    └── finalProject.pdsprj           # Proteus simulation project
```

## Getting Started

### Prerequisites

- Eclipse IDE with an AVR toolchain (or `avr-gcc`)
- Proteus (licensed, or the official Demo version)

### Build

1. In Eclipse, create two AVR C projects for the `atmega32`, each with a clock frequency of 8000000 Hz.
2. Add the source files from `Project_Eclipse_WS/Control_ECU/` to one and from `Project_Eclipse_WS/HMI_ECU/` to the other.
3. Build both projects.

### Run the Simulation

1. Open `Door-Locker-Security-Systems/Proteus/finalProject.pdsprj` in Proteus.
2. Both MCUs already point to the prebuilt `.elf` files in each `Debug/` folder, at 8 MHz. To run your own build, double-click each MCU and change its **Program File**.
3. Run the simulation and follow the LCD prompts on the keypad. Enter exactly 5 digits, then press `=`.

## Known Limitations

- The door sequence and the alarm use blocking delays, so the Control ECU does not respond to UART commands while they run.
- The HMI asks for a new password on every power-up, even though the previous one is still in the EEPROM.
- The keypad input does not limit the password length, so enter exactly 5 digits.
- UART receive calls wait without a timeout.

## Credits

- TWI, UART, LCD, keypad, and external EEPROM drivers: Mohamed Tarek
- Timer1 driver: Mohamed Ezzat
- PWM driver and project code: Mohamed Taha
