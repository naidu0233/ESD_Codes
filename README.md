# Embedded Systems Laboratory – ARM7 (LPC2138 & LPC2148)

## 📌 Overview

This repository contains a collection of Embedded Systems Laboratory experiments implemented using **NXP LPC2138 and LPC2148 ARM7-based microcontrollers**.

The primary objective of these experiments is to understand the fundamentals of embedded system development, microcontroller peripheral interfacing, analog and digital signal processing, and serial communication protocols.

All programs were developed and verified using **Keil µVision IDE**, and their hardware functionality was tested through circuit simulation using **Proteus Design Suite**.

These experiments provide practical exposure to ARM7 microcontroller programming, peripheral configuration, sensor interfacing, display interfacing, and communication between embedded devices.

## 🎯 Objectives

- Understand ARM7 microcontroller architecture and embedded C programming.
- Configure and interface GPIO peripherals.
- Understand Analog-to-Digital Conversion (ADC) and Digital-to-Analog Conversion (DAC).
- Interface external devices such as LM35 temperature sensors, potentiometers, and 16x2 LCD displays.
- Implement serial communication protocols such as UART, SPI, and I2C.
- Develop, compile, debug, and simulate embedded applications using Keil µVision and Proteus.

## 🛠️ Hardware and Software Requirements

### Hardware Components

| Component | Purpose |
|---|---|
| NXP LPC2138 | ARM7 microcontroller development |
| NXP LPC2148 | ARM7 microcontroller development |
| LM35 Temperature Sensor | Analog temperature measurement |
| Potentiometer | Variable analog input |
| 16x2 LCD Display | Displaying sensor readings and messages |
| Supporting components | Peripheral interfacing and circuit connections |

### Software Tools

| Software | Application |
|---|---|
| Keil µVision IDE | Embedded C programming, compilation and debugging |
| Proteus Design Suite | Circuit design and hardware simulation |

## 📂 Experiments

### 1. LED Blinking – GPIO Interfacing

**Objective:** To understand General Purpose Input/Output (GPIO) configuration and control an LED using the ARM7 microcontroller.

**Working Principle:**
- Configure a microcontroller GPIO pin as an output.
- Set the output pin HIGH to turn ON the LED.
- Set the output pin LOW to turn OFF the LED.
- Introduce a software delay to generate a periodic blinking pattern.

**What You Will Learn:**
- GPIO configuration.
- Digital output control.
- Basic embedded C programming.
- Software delay implementation.

**Practical Applications:** Status indicators, system monitoring LEDs, and basic hardware control.

### 2. ADC – LM35 Temperature Sensor Interfacing

**Objective:** To interface an LM35 temperature sensor with the LPC2138/LPC2148 microcontroller and convert its analog output into a real-world temperature value.

**Working Principle:**
- The LM35 generates an analog voltage proportional to the surrounding temperature.
- The microcontroller's ADC reads this analog voltage and converts it into a digital value.
- The ADC result is processed using the reference voltage and ADC resolution.
- The corresponding temperature is calculated and expressed in degrees Celsius.

**What You Will Learn:**
- Analog-to-Digital Conversion.
- LM35 sensor interfacing.
- ADC configuration and data acquisition.
- Conversion of digital ADC readings into physical temperature values.

**Practical Applications:** Digital thermometers, environmental monitoring, industrial temperature monitoring, and embedded sensor systems.

### 3. DAC – Analog Value Generation and LCD Display

**Objective:** To understand Digital-to-Analog Conversion and analog signal generation using a digital input value obtained from a potentiometer.

**Working Principle:**
- A potentiometer provides a variable voltage corresponding to its position.
- The analog input is converted into a digital value using the ADC.
- The digital value is processed and used to generate the corresponding analog output through the DAC.
- The converted digital reading is also displayed on a 16x2 LCD.

**What You Will Learn:**
- ADC and DAC fundamentals.
- Potentiometer interfacing.
- Analog signal generation.
- Digital value processing.
- LCD interfacing.

**Practical Applications:** Analog signal generation, voltage control systems, embedded instrumentation, and control applications.

### 4. LCD Interfacing – 16x2 Character Display

**Objective:** To interface a 16x2 character LCD with the ARM7 microcontroller and display user-defined messages.

**Working Principle:**
- Configure the microcontroller GPIO pins for LCD interfacing.
- Send the required initialization commands to configure the LCD.
- Transmit character data through the LCD data pins.
- Display messages on the LCD screen.

**What You Will Learn:**
- LCD interfacing.
- Command and data transmission.
- GPIO configuration.
- Display initialization and control.

**Practical Applications:** Embedded user interfaces, sensor monitoring systems, measurement instruments, and industrial control panels.

### 5. Serial Communication Protocols – UART, SPI and I2C

**Objective:** To understand and implement commonly used serial communication protocols in embedded systems using the ARM7 microcontroller.

#### 5.1 UART – Universal Asynchronous Receiver/Transmitter

**Working Principle:**
- UART enables asynchronous serial communication between two devices.
- Data is transmitted and received serially using TX and RX lines.
- Communication is configured using parameters such as baud rate, data bits, parity, and stop bits.

**Applications:** Serial debugging, GPS modules, Bluetooth modules, and communication between microcontrollers and computers.

#### 5.2 SPI – Serial Peripheral Interface

**Working Principle:**
- SPI is a synchronous serial communication protocol.
- It uses four primary signals: MOSI, MISO, SCLK, and SS/CS.
- Data is transferred between a master and one or more slave devices using a shared clock.

**Applications:** Flash memory, sensors, ADC/DAC devices, and display modules.

#### 5.3 I2C – Inter-Integrated Circuit

**Working Principle:**
- I2C is a synchronous serial communication protocol.
- It uses two communication lines: SDA (Serial Data) and SCL (Serial Clock).
- Devices communicate using unique addresses on a shared bus.

**Applications:** EEPROM, RTC modules, temperature sensors, and other peripheral devices.

**What You Will Learn:**
- Serial communication fundamentals.
- Synchronous and asynchronous communication.
- Peripheral configuration.
- Data transmission and reception.
- Interfacing external devices with microcontrollers.

## 🔄 Development and Simulation Workflow

The experiments follow a systematic embedded software development process:

1. **Requirement Analysis:** Understand the objective and functionality of each experiment.
2. **Program Development:** Write embedded C programs using Keil µVision.
3. **Compilation and Debugging:** Compile the source code and resolve errors.
4. **Circuit Design:** Develop the corresponding hardware circuit in Proteus.
5. **Simulation:** Load the compiled program into the simulated microcontroller and verify its operation.
6. **Functional Verification:** Observe the output and validate the expected behavior.

## 📚 Concepts Covered

Through these experiments, the following embedded systems concepts are explored:

- ARM7 Microcontroller Programming.
- Embedded C Programming.
- GPIO Interfacing.
- ADC and DAC Peripherals.
- Temperature Sensor Interfacing.
- 16x2 LCD Interfacing.
- UART Communication.
- SPI Communication.
- I2C Communication.
- Hardware Circuit Simulation.
- Embedded Software Development and Debugging.

## 🎓 Learning Outcomes

After completing these experiments, students will gain practical knowledge of:

- Developing embedded applications using ARM7-based microcontrollers.
- Configuring and controlling microcontroller peripherals.
- Interfacing analog sensors and external display devices.
- Understanding and implementing serial communication protocols.
- Converting analog sensor measurements into meaningful physical values.
- Developing and verifying embedded applications using Keil µVision and Proteus.

## 🚀 Future Scope

These fundamental experiments can be extended into more advanced embedded applications, including:

- Real-time temperature monitoring systems.
- Sensor-based automation systems.
- Digital measurement and instrumentation systems.
- Microcontroller-based data acquisition systems.
- Industrial monitoring and control applications.
- Multi-peripheral embedded systems.

## 👨‍💻 Development Environment

- **Programming Language:** Embedded C
- **Microcontroller Family:** ARM7
- **Microcontrollers:** NXP LPC2138 / LPC2148
- **IDE:** Keil µVision
- **Simulation:** Proteus Design Suite

---

**Note:** This repository is intended for educational and practical learning purposes as part of Embedded Systems Laboratory coursework.

If you find this repository useful for learning ARM7 microcontroller programming and peripheral interfacing, feel free to explore the experiments and use them as a reference for your embedded systems projects.
