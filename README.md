# Verilog_Logic_Gates


A collection of fundamental digital logic gates implemented in **Verilog HDL**. This repository is designed for beginners learning Digital Electronics, Verilog HDL, FPGA design, and VLSI design. Each logic gate is implemented using Verilog and verified through an individual testbench.

---

## 📌 Description

Logic gates are the fundamental building blocks of digital electronic systems. They perform basic logical operations on one or more binary inputs to produce a binary output. Every digital circuit, from simple combinational circuits to complex processors, is built using combinations of these logic gates.

This repository contains Verilog implementations of the following basic logic gates:

- AND Gate
- OR Gate
- NAND Gate
- NOR Gate
- XOR Gate
- XNOR Gate

---

# Logic Gates

## 1. AND Gate

### Description
The AND gate produces a HIGH output only when **all inputs are HIGH**.

**Boolean Expression**

```
Y = A · B
```

### Truth Table

| A | B | Y |
|:-:|:-:|:-:|
|0|0|0|
|0|1|0|
|1|0|0|
|1|1|1|

---

### Waveform 

<img width="877" height="172" alt="Image" src="https://github.com/user-attachments/assets/4dd86968-78fa-4878-8822-404c52d7fc59" />

---

## 2. OR Gate

### Description

The OR gate produces a HIGH output if **at least one input is HIGH**.

**Boolean Expression**

```
Y = A + B
```

### Truth Table

| A | B | Y |
|:-:|:-:|:-:|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|1|

---

### Waveform

<img width="877" height="177" alt="Image" src="https://github.com/user-attachments/assets/cd02dc13-d908-4709-9dd9-9b5bbf011df8" />

---

## 3. NAND Gate

### Description

The NAND gate is the complement of the AND gate. It produces a LOW output only when **both inputs are HIGH**.

**Boolean Expression**

```
Y = (A · B)'
```

### Truth Table

| A | B | Y |
|:-:|:-:|:-:|
|0|0|1|
|0|1|1|
|1|0|1|
|1|1|0|

---

### Waveform

<img width="877" height="187" alt="Image" src="https://github.com/user-attachments/assets/5ad67f27-2f21-492f-88e1-8f922a230e13" />

---

## 4. NOR Gate

### Description

The NOR gate is the complement of the OR gate. It produces a HIGH output only when **all inputs are LOW**.

**Boolean Expression**

```
Y = (A + B)'
```

### Truth Table

| A | B | Y |
|:-:|:-:|:-:|
|0|0|1|
|0|1|0|
|1|0|0|
|1|1|0|

---

### Waveform

<img width="873" height="175" alt="Image" src="https://github.com/user-attachments/assets/22d9dd74-1431-4ac1-8965-fdc5a5073550" />

---


## 5. XOR Gate

### Description

The XOR (Exclusive OR) gate produces a HIGH output when the inputs are **different**.

**Boolean Expression**

```
Y = A ⊕ B
```

### Truth Table

| A | B | Y |
|:-:|:-:|:-:|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|0|

---

### Waveform

<img width="870" height="176" alt="Image" src="https://github.com/user-attachments/assets/e5b91f91-3502-4a7a-99aa-57453c4e86a3" />

---

## 6. XNOR Gate

### Description

The XNOR (Exclusive NOR) gate produces a HIGH output when the inputs are **the same**.

**Boolean Expression**

```
Y = (A ⊕ B)'
```

### Truth Table

| A | B | Y |
|:-:|:-:|:-:|
|0|0|1|
|0|1|0|
|1|0|0|
|1|1|1|

---

### Waveform

<img width="877" height="177" alt="Image" src="https://github.com/user-attachments/assets/b672ef71-5b6b-4731-91e0-25fc44b200c1" />

---

# Applications

- Digital Logic Design
- FPGA Development
- ASIC Design Flow
- Combinational Logic Circuits
- Arithmetic Logic Units (ALU)
- Control Logic
- Embedded Hardware Design

---

# Tools Used

- Verilog HDL
- EDA Playground
- ModelSim / QuestaSim
- Quartus Prime 
- Xilinx Vivado

---

# Learning Outcomes

After completing this repository, you will understand:

- Fundamental logic gate operations
- Boolean algebra implementation
- Verilog HDL syntax
- Combinational circuit design
- Testbench creation and simulation
- Digital design fundamentals for FPGA and VLSI

---

## ⭐ Support

If you found this repository helpful, consider giving it a **Star ⭐** to support the project.
