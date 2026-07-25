# Neural Network Accelerator using Systolic Array (Verilog)

## Overview

This project implements a **hardware neural network accelerator** in Verilog HDL. The design uses a **Weight-Stationary Systolic Array** for matrix multiplication, followed by **Average Pooling** and **ReLU activation**, demonstrating the fundamental architecture used in modern AI accelerators such as Google's TPU and many FPGA/ASIC inference engines.

The design is completely synthesizable and illustrates how neural network computations can be efficiently mapped to dedicated hardware.

---

# Features

- Weight-Stationary Systolic Array
- Matrix Multiplication Unit (MMU)
- Parameterizable Matrix Size
- Average Pooling Layer
- ReLU Activation Layer
- Modular RTL Design
- Pipelined Data Processing
- Fully Synthesizable Verilog
- FPGA/ASIC Ready Architecture

---

# Architecture

```
                   Input Matrix A
                         │
                         │
                         ▼
              +---------------------+
              |                     |
              | Matrix Multiplication|
              |   Unit (MMU)        |
              |  Weight Stationary  |
              +---------------------+
                         │
                    Matrix Output
                         │
                         ▼
            MMU to Pool Interface Bridge
                         │
                         ▼
              +---------------------+
              | Average Pooling     |
              +---------------------+
                         │
                         ▼
              +---------------------+
              | ReLU Activation     |
              +---------------------+
                         │
                         ▼
                 Neural Network Output
```

---

# Top Level Modules

## 1. Top Module

Acts as the top-level controller for the complete accelerator.

Responsibilities

- Controls execution
- Starts MMU computation
- Transfers MMU output
- Activates Neural Network
- Generates completion signal

---

## 2. Matrix Multiplication Unit (MMU)

Performs matrix multiplication using a **Weight-Stationary Systolic Array** architecture.

Features

- Parameterizable matrix size
- Parallel MAC operations
- Pipeline execution
- Data skewing
- Accumulation
- Output matrix generation

---

## 3. MAC Processing Element

Each Processing Element performs

```
Accumulator = Accumulator + Data × Weight
```

Each MAC stores

- Input data
- Weight
- Partial sum

while forwarding data to neighboring processing elements.

---

## 4. MMU-to-Pooling Bridge

Acts as an interface between the matrix multiplication unit and the neural network.

Responsibilities

- Receives MMU output
- Flattens matrix
- Enables pooling stage
- Transfers data to neural network

---

## 5. Average Pooling

Implements **2×2 Average Pooling**

```
a b
c d

↓

(a+b+c+d)/4
```

Purpose

- Feature map downsampling
- Reduces computation
- Reduces memory requirements

---

## 6. ReLU Activation

Applies

```
ReLU(x)

=

0      if x < 0

x      if x ≥ 0
```

Negative outputs become zero.

Positive values remain unchanged.

---

# Processing Flow

```
Input Matrix

        │

        ▼

Matrix Multiplication

        │

        ▼

Output Feature Map

        │

        ▼

Average Pooling

        │

        ▼

ReLU

        │

        ▼

Final Output
```

---

# Weight-Stationary Systolic Array

The MMU uses a **Weight-Stationary** architecture.

```
             Weight
               │
               ▼

Data ---> MAC ---> MAC ---> MAC

              │
              ▼

         Partial Sum
```

Characteristics

- Weights remain stationary
- Input data streams through the array
- Partial sums accumulate vertically
- High throughput
- Efficient hardware utilization

---

# Matrix Multiplication

The systolic array computes

```
C = A × B
```

where

```
A = Input Matrix

B = Weight Matrix

C = Output Matrix
```

Each Processing Element computes one Multiply-Accumulate (MAC) operation every clock cycle.

---

# Pipeline Stages

Stage 1

```
Load Input Matrices
```

↓

Stage 2

```
Data Skewing
```

↓

Stage 3

```
Parallel MAC Computation
```

↓

Stage 4

```
Matrix Output Collection
```

↓

Stage 5

```
Average Pooling
```

↓

Stage 6

```
ReLU Activation
```

↓

Stage 7

```
Output Ready
```

---

# Module Hierarchy

```
Top

├── Matrix Multiplication Unit
│     ├── MAC Array
│     └── Data Skew Logic
│
├── MMU to Pool Bridge
│
├── Neural Network
│     ├── Average Pooling
│     └── ReLU
│
└── Output Logic
```

---

# Parameters

| Parameter | Description |
|------------|------------|
| N | Matrix Dimension |
| DW | Data Width |
| AW | Accumulator Width |
| IMG_SIZE | Input Feature Map Size |
| POOL_OUT | Pooling Output Size |

---

# Key Design Concepts

- Systolic Array Computing
- Weight Stationary Dataflow
- Multiply-Accumulate (MAC)
- Data Skewing
- Pipeline Processing
- Average Pooling
- ReLU Activation
- Parameterized RTL Design
- Neural Network Inference
- FPGA/ASIC Hardware Acceleration

---

# Simulation

Example using ModelSim

```bash
vlog *.v
vsim top_tb
run -all
```

Example using Vivado

```bash
xvlog *.v
xelab top_tb
xsim top_tb
```

---

# Verification Scenarios

The design should be verified for

- Reset functionality
- Matrix loading
- Matrix multiplication correctness
- MAC accumulation
- Data skew timing
- Pipeline latency
- Average pooling output
- ReLU activation
- Output correctness
- Completion signal generation

---

# Applications

- Neural Network Inference
- Edge AI Accelerators
- FPGA-based AI Systems
- Digital Signal Processing
- Image Processing
- Matrix Computation Engines
- Embedded Machine Learning
- CNN Hardware Accelerators
- ASIC AI Accelerators
- Research on Systolic Architectures

---

# Future Improvements

- Convolution Layer
- Max Pooling
- Fully Connected Layer
- Softmax Layer
- Multiple Input Channels
- Multi-layer Neural Networks
- Quantized INT8/INT16 Inference
- AXI4 Memory Interface
- DMA Support
- Streaming Architecture
- Batch Processing
- SystemVerilog/UVM Verification

---

# Skills Demonstrated

- Verilog RTL Design
- Systolic Array Architecture
- Hardware Neural Networks
- Matrix Multiplication Hardware
- Weight-Stationary Dataflow
- Pipelined Digital Design
- Processing Element Design
- Parameterized Hardware Design
- FPGA/ASIC Design
- Digital System Architecture

---

## Author

Developed as part of Digital Design and RTL Design practice to explore hardware implementation of neural network inference using a systolic array architecture.
