# 🚦 4-Way Traffic Light Controller
### Digital Logic Design & Hardware Implementation

A four-way traffic light control system designed using **Digital Logic ICs**, without using any microcontroller or programming code.

The project demonstrates the practical application of sequential logic, combinational logic, binary counters, Boolean algebra, and hardware interfacing.

<p align="center">
  <img src="images/hardware.jpeg" alt="Traffic Light Controller Hardware" width="500">
</p>

---

## 📌 Project Overview

The system controls traffic lights at a four-way intersection using an automatic 8-state sequence.

An **NE555 Timer** generates clock pulses, which drive a **74LS191 Binary Counter**. The counter outputs are decoded using logic gates to control the Red, Yellow, and Green LEDs for the four roads.

Each road receives:
- Green signal.
- Yellow signal.
- Red signal while the other roads are active.

Only one road receives a Green or Yellow signal at a time.

## 🎯 Project Objectives

- Design an automatic four-way traffic light controller.
- Implement an 8-state sequential control system.
- Apply Boolean Algebra and logic gate design.
- Develop truth tables and Karnaugh Maps (K-Maps).
- Understand binary counting and state decoding.
- Implement the design using physical digital logic ICs.
- Simulate and analyze the circuit using Proteus.

## ⚙️ Hardware Components

| Component | Quantity | Function |
|---|---:|---|
| NE555 Timer | 1 | Clock pulse generation |
| 74LS191 | 1 | 4-bit binary counter |
| 74LS04 | 1 | NOT Gates (Inverters) |
| 74LS11 | 3 | 3-input AND Gates |
| 74LS32 | 1 | OR Gates |
| 2N2222 Transistors | 8 | LED driving circuits |
| Red LEDs | 4 | Red traffic signals |
| Yellow LEDs | 4 | Yellow traffic signals |
| Green LEDs | 4 | Green traffic signals |
| Resistors & Capacitors | Various | Timing and current limiting |
| Breadboards & Wires | — | Hardware implementation |

## 🧠 System Architecture

The controller consists of the following stages:

1. **Clock Generation:** The NE555 operates in Astable Mode to generate periodic clock pulses.
2. **Binary Counting:** The 74LS191 counter generates the binary sequence.
3. **Signal Inversion:** The 74LS04 generates the complemented inputs.
4. **State Decoding:** Three 74LS11 ICs decode the eight binary states.
5. **Red Signal Control:** The 74LS32 combines the corresponding state signals to control the red LEDs.
6. **LED Driving:** 2N2222 transistors drive the Green and Yellow LEDs.

## 🔄 Traffic Light Sequence

The system operates through eight states, with each road receiving Green followed by Yellow.

| State | Binary (CBA) | Road 1 | Road 2 | Road 3 | Road 4 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| S0 | 000 | 🟢 Green | 🔴 Red | 🔴 Red | 🔴 Red |
| S1 | 001 | 🟡 Yellow | 🔴 Red | 🔴 Red | 🔴 Red |
| S2 | 010 | 🔴 Red | 🟢 Green | 🔴 Red | 🔴 Red |
| S3 | 011 | 🔴 Red | 🟡 Yellow | 🔴 Red | 🔴 Red |
| S4 | 100 | 🔴 Red | 🔴 Red | 🟢 Green | 🔴 Red |
| S5 | 101 | 🔴 Red | 🔴 Red | 🟡 Yellow | 🔴 Red |
| S6 | 110 | 🔴 Red | 🔴 Red | 🔴 Red | 🟢 Green |
| S7 | 111 | 🔴 Red | 🔴 Red | 🔴 Red | 🟡 Yellow |

After S7, the counter returns to S0 and repeats the sequence.

## 📐 Digital Logic Design

The project applies several important concepts from Digital Logic Design:

### 1. Boolean Algebra
Each state is represented by a three-variable minterm.

Let:
- A = QA
- B = QB
- C = QC

The state equations are:

| State | Boolean Expression |
|---|---|
| S0 | A'B'C' |
| S1 | AB'C' |
| S2 | A'BC' |
| S3 | ABC' |
| S4 | A'B'C |
| S5 | AB'C |
| S6 | A'BC |
| S7 | ABC |

### 2. Truth Tables
Truth tables were developed to define the output of each traffic signal for all eight input combinations.

### 3. Karnaugh Maps (K-Maps)
K-Maps were used to analyze and simplify the Boolean expressions, including the road-active functions.

### 4. Logic Gates
The design uses:
- AND Gates
- OR Gates
- NOT Gates

## 🔌 Circuit Implementation

### Hardware Assembly
The circuit was assembled using breadboards, digital logic ICs, LEDs, transistors, and passive components.

![Hardware Implementation](images/hardware.jpeg)

### Circuit Flowchart
![System Flowchart](images/flowchart.png)

### Proteus Simulation
![Proteus Schematic](images/schematic.jpeg)

## 🖥️ Simulation

The project includes Proteus design files.

To explore the simulation:

1. Navigate to the project files.
2. Open the Proteus project file (`.pdsprj`).
3. Run the simulation using the Play button.
4. Observe the traffic light sequence.

## 📚 Documentation

The detailed engineering report includes:

- Circuit design and wiring diagrams.
- IC pin configurations.
- Boolean equations.
- Truth tables.
- Karnaugh Maps.
- Timing calculations.
- Component selection.
- Testing and troubleshooting guidance.

📄 [View Detailed Project Report](docs/report.pdf)

## 🚀 Future Improvements

- Implement different Green and Yellow timing durations.
- Add an All-Red clearance interval between road transitions.
- Introduce pedestrian crossing control.
- Add emergency vehicle priority.
- Improve the system's timing and control flexibility.


## ⚠️ Limitations

This project is an educational low-voltage demonstrator. It does not include safety-certified traffic control features and must not be used to control real road traffic.

## 👨‍💻 Author

**Hamdy Fayed**

Mechatronics Engineering Student  
Badr University in Cairo (BUC)

GitHub: [HAMDYFAYED](https://github.com/HAMDYFAYED)

---

⭐ If you find this project interesting, feel free to explore the repository and its documentation.

**Built with Digital Logic – No Microcontroller, No Code, Just Hardware Logic.**
