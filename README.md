# STM32 Environmental Data Logger

**Project Status:** Under Active Development

## Project Overview

A bare-metal environmental data logger based on the STM32F446RE microcontroller, designed to periodically acquire, display and store temperature and atmospheric pressure measurements.

The project focuses on register-level peripheral programming, custom device drivers and modular firmware architecture without HAL dependencies.

## Project Objectives

- Develop reusable register-level peripheral drivers.
- Interface with environmental sensors using I2C.
- Display environmental measurements on an OLED display.
- Store measurement data on a microSD card using SPI.
- Provide serial communication and data monitoring through UART.
- Implement communication error handling and system reliability mechanisms.

## Hardware Components

| Component | Description |
|---|---|
| STM32 NUCLEO-F446RE | Main development board |
| BMP280 | Temperature and pressure sensor |
| SSD1306 OLED | Measurement display |
| MicroSD module | Local data storage |
| Breadboard and jumper wires | Hardware prototyping |

## System Architecture

```mermaid
flowchart TD
    A[STM32F446RE] <-->|I2C| B[BMP280 Sensor]
    A -->|I2C| C[OLED Display]
    A <-->|SPI| D[MicroSD Module]
    A -->|UART| E[PC / Serial Monitor]
```

*Target system architecture.*

## Firmware Architecture

The firmware follows a modular design, separating peripheral drivers, device-specific drivers and application logic.

### Current Modules

| Module | Responsibility |
|---|---|
| `clock.c` / `clock.h` | System and peripheral clock frequency calculation |
| `i2c.c` / `i2c.h` | Register-level I2C communication |
| `main.c` | Application entry point and system integration |

## Development Progress

- [x] Bare-metal project setup
- [x] System and peripheral clock frequency calculation
- [x] I2C GPIO and timing configuration
- [x] START, repeated START and STOP generation
- [x] Software polling timeouts
- [x] Communication error detection
- [x] Bus availability polling
- [ ] Complete I2C driver
- [ ] BMP280 sensor driver
- [ ] Temperature and pressure acquisition
- [ ] UART communication
- [ ] OLED display integration
- [ ] SPI driver
- [ ] MicroSD data logging
- [ ] System integration and validation

## Technologies & Tools

- Embedded C
- ARM Cortex-M4
- CMSIS
- Bare-metal register-level programming
- I2C, SPI and UART
- STM32CubeIDE
- Git & GitHub

## Testing & Validation

| Test | Status |
|---|---|
| Default clock frequency calculation | Passed |
| AHB and APB prescaler calculations | Passed |
| I2C timing register configuration | Passed |
| I2C hardware communication | Pending |

## Technical References

- STM32F446xx Reference Manual (RM0390)
- STM32F446RE Datasheet
- STM32 Nucleo-64 User Manual (UM1724)
- Bosch BMP280 Datasheet

## Author

Andreas Koumi

Electrical and Computer Engineering Student  
Aristotle University of Thessaloniki
