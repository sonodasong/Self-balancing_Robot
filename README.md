# Self-balancing Robot

A two-wheeled robot that balances on its own and is driven from a PC with an Xbox 360 controller. The balance is maintained by three cascaded control loops running on an ATmega2560 microcontroller.

The hardware still exists but needs repair. The firmware is the original version, and its [known issues](#known-issues) are listed below.

**[Watch the demonstration video](https://www.youtube.com/watch?v=CnfftP7SnFE)**

## Overview

| Part | Platform | Function |
| --- | --- | --- |
| Robot firmware | Arduino Mega 2560 (ATmega2560), bare metal C | Measures the tilt angle and the wheel speeds, runs the control loops, and drives the two motors. |
| PC console | Windows, MFC application | Reads the controller through DirectInput and sends turn and speed commands to the robot over a serial port. |

```mermaid
flowchart LR
    subgraph PC["PC"]
        PAD["Xbox 360 controller"] -- "DirectInput" --> APP["Console"]
    end
    subgraph Robot["Robot (ATmega2560)"]
        RX["Command receiver"] --> CTRL["Control loops"]
        IMU["MPU-6050 IMU"] -- "I2C" --> CTRL
        ENC["2 wheel encoders"] --> CTRL
        CTRL -- "PWM and direction" --> DRV["Motor driver"]
        DRV --> MOT["2 DC motors"]
    end
    APP -- "Serial, 38400 baud" --> RX
```

## Principle of Operation

### Tilt Angle

The Digital Motion Processor (DMP) of the MPU-6050 delivers a packet of sensor data every 5 ms and signals it with an interrupt. A complementary filter combines two readings from each packet: the Y-axis gyroscope rate is integrated, and 1/16 of the difference from the X-axis accelerometer reading is added as a correction. The result is in raw sensor units, not degrees.

### Control Loops

```mermaid
flowchart LR
    SPD["Speed command"] --> VEL["Velocity loop"]
    VEL -- "target angle" --> ANG["Angle loop"]
    IMU["Tilt angle"] --> ANG
    ANG -- "wheel speed" --> MIX["Add and subtract"]
    ANG -- "wheel speed" --> VEL
    TURN["Turn command"] --> MIX
    MIX -- "target speeds" --> WHEEL["Wheel speed loops"]
    ENC["Encoder speeds"] --> WHEEL
    WHEEL --> PWM["PWM"]
```

| Loop | Rate | Setpoint | Feedback | Output |
| --- | --- | --- | --- | --- |
| Velocity (outer) | 200 Hz | Speed command, −128 to 127 | Output of the angle loop | Target angle, limited to ±2000 |
| Angle (middle) | 200 Hz | Target angle | Filtered tilt angle | Wheel speed, limited to ±336 |
| Wheel speed (inner, one per wheel) | 1 kHz | Angle loop output plus or minus the turn command | Encoder speed | PWM duty, limited to ±499 of 500 |

Wheel speeds are in encoder counts per millisecond multiplied by 16. The outputs of the velocity and angle loops pass through a first-order low-pass filter. The velocity loop uses the wheel speed requested by the angle loop as its feedback, not the speed measured by the encoders.

The velocity and wheel speed loops are PI controllers. The angle loop changes its behaviour with the size of the angle error:

| Angle error | Proportional gain | Integral term |
| --- | --- | --- |
| Up to 100 | 80 | Decays by 1/32 in each cycle |
| 100 to 400 | 20 | Decays by 1/32 in each cycle |
| Above 400 | 30 | Accumulates the error |

Two measures keep the transitions smooth. Constant offsets make the proportional term continuous at 100 and 400, and the integral term is shared by all regions, so it fades out instead of being reset. The velocity loop integrates only while the angle error is within 400, and ignores speed errors of up to 50 in its integral term.

## PC Console

A game controller must be connected before the console is started, otherwise the program closes immediately. Enter the number of the COM port and click **Connect**. The right stick then controls the robot: the horizontal axis turns it, and the vertical axis sets its speed.

The controller is read only while the console window is in the foreground. The firmware has no command timeout, so the robot keeps following the last command if the window loses the focus or the link is interrupted.

### Serial Protocol

The console sends one frame for each axis about every 20 ms, at 38400 baud, 8N1. Each frame has 10 bytes.

| Bytes | Content |
| --- | --- |
| 0–7 | 32-bit value, most significant four bits first. Each byte carries four bits and is sent as `0x20` plus their value. |
| 8 | Command: `0x30` for turn, `0x31` for speed |
| 9 | Frame terminator, `0x0D` |

The value 32768 is neutral. The firmware subtracts it from the received value, then divides the result by 512 for the turn command and by 256 for the speed command.

Both programs also contain code for a 24-byte telemetry frame from the robot, holding six little-endian 32-bit integers, but the firmware does not send it.

## Hardware

The wheels are driven by two JGA25-371 geared DC motors (12 V, 201 RPM) with 334-line optical encoders, through an L298N dual H-bridge module. PC817 optocouplers separate the microcontroller from the module. The gear ratio was not measured; supplier data for this motor version gives 1:21.3.

| Component | Interface | Arduino pins (ATmega2560 port) |
| --- | --- | --- |
| MPU-6050 IMU, address `0x68` | I2C at 400 kHz, INT2 | SDA 20 (PD1), SCL 21 (PD0), INT 19 (PD2) |
| Left motor driver | GPIO, Timer 1 PWM | Direction 8 (PH5) and 9 (PH6), PWM 11 (PB5) |
| Right motor driver | GPIO, Timer 1 PWM | Direction 10 (PB4) and 13 (PB7), PWM 12 (PB6) |
| Left wheel encoder | INT4, GPIO | A 2 (PE4), B 4 (PG5) |
| Right wheel encoder | INT5, GPIO | A 3 (PE5), B 5 (PE3) |
| Serial link to the PC | USART2 | TXD 16 (PH1), RXD 17 (PH0) |

The PWM frequency is 4 kHz. The firmware drives the PWM outputs active low, while the enable inputs of the L298N are active high. The optocouplers must therefore invert the PWM signals. No schematic is available, and the model of the serial adapter is not recorded.

## Repository Structure

```
ATmega2560_balance_robot_2/       Robot firmware (Atmel Studio solution)
└── ATmega2560_balance_robot_2/
    └── src/
        ├── library/              Drivers, filters and controllers
        └── user/                 Main program and control tasks

balance_robot_0/                  PC console (Visual Studio 2010 solution)
├── balance_robot_0/              Dialog, controller input and serial communication
│   └── res/                      Icon and resources
└── Debug/                        Prebuilt console program
```

## Building

The project files date from 2015 and may need to be converted for current versions of the tools.

**Firmware.** Open `ATmega2560_balance_robot_2/ATmega2560_balance_robot_2.atsln` in Atmel Studio and build the Debug configuration. The Release configuration lacks the include path `../src/library`. The resulting `.hex` file can be uploaded through the Arduino bootloader, for example with XLoader.

The firmware can also be built with avr-gcc alone. In `ATmega2560_balance_robot_2/ATmega2560_balance_robot_2`, run:

```sh
avr-gcc -mmcu=atmega2560 -O1 -std=gnu99 -Wall -funsigned-char -Isrc/library src/user/*.c src/library/*.c -o robot.elf
avr-objcopy -O ihex -R .eeprom robot.elf robot.hex
```

**Console.** Open `balance_robot_0/balance_robot_0.sln` in Visual Studio 2010 with MFC and build the Debug configuration. The following are also required:

- DirectX SDK (June 2010). Its library path is set only in the Debug configuration.
- Microsoft Communications Control (`MSCOMM32.OCX`), registered on the PC.

A prebuilt program from 2015 is provided as [`balance_robot_0.exe`](balance_robot_0/Debug/balance_robot_0.exe). It is a Debug build, so it needs the debug libraries `mfc100ud.dll` and `MSVCR100D.dll`, which come with Visual Studio 2010, as well as `MSCOMM32.OCX`.

### Configuration

The sensor offsets in `mpu6050DMPInitFromTask()`, in `src/library/mpu6050_6_axis.c`, belong to the original sensor and must be measured again for another one. The controller gains and limits are in `src/library/pid.c` and depend on the motors, the wheels and the weight of the robot.

## Known Issues

These problems were found by reading the code and have not been corrected. The suggested changes have not been tested on the robot.

| File | Problem | Suggested change |
| --- | --- | --- |
| `src/user/task.c` | `mpu6050Task()` reads 48 bytes from the sensor FIFO into a 42-byte buffer. A DMP packet has only 42 bytes. | Read 42 bytes. |
| `src/library/usart2.c` | The receive interrupt uses any byte of 48 or above as an index into the two-element array `rxBit32`, so a corrupted byte can overwrite other memory. | Ignore bytes of 50 and above. |
| `src/library/pid.c` | The sum in `pidLSpd()` and `pidRSpd()` can exceed 16 bits. With a target speed of 336 and a stalled wheel, the output changes from full forward to full reverse. | Calculate the sum in 32 bits. |

## Third-Party Software

| Software | Used for | Terms |
| --- | --- | --- |
| [i2cdevlib](https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050), Jeff Rowberg | Basis of the MPU-6050 driver, including the DMP image | MIT License, see [`LICENSE-i2cdevlib.txt`](ATmega2560_balance_robot_2/ATmega2560_balance_robot_2/src/library/LICENSE-i2cdevlib.txt) |
| MFC application template and MSComm wrapper class, Microsoft | Framework of the console, generated by Visual Studio | See the Visual Studio licence terms |
