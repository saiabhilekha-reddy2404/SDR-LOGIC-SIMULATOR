# SDR Logic Simulator

## Description

SDR Logic Simulator is a C++ project that
demonstrates the basic working principles of
Software Defined Radio systems.

It simulates digital modulation, signal
transmission, noise addition, reception,
demodulation, and signal analysis.

## Features

- BPSK modulation
- QPSK modulation
- Binary data processing
- I/Q signal representation
- Noise channel simulation
- Signal power calculation
- Bit error detection
- Transmitter and receiver simulation

## Technologies Used

- C++
- C++ Standard Library
- Complex Number Processing
- Digital Signal Processing
- Makefile
- Git and GitHub

## Repository Structure
SDR-Logic-Simulator/
│
├── src/
│   ├── main.cpp
│   ├── algorithm.cpp
│   └── utilities.cpp
│
├── include/
│   └── project.h
│
├── tests/
│   └── test.cpp
│
├── data/
│   ├── sample_input.txt
│   └── sample_output.txt
│
├── docs/
│   └── working_principle.md
│
├── README.md
├── Makefile
├── .gitignore
└── LICENSE

## Compilation
Step 1: Compile the project
</> Bash

make

Step 2: Execute the simulator
</> Bash

./sdr_simulator

Step 3: Run the testbench
</> Bash

make test

Step 4: Clean compiled files
</> Bash

make clean

Sample Input
modulation=BPSK
bits=10110010
noise_amplitude=0.00

sample output
================================
      SDR LOGIC SIMULATOR
================================
Modulation       : BPSK
Original Bits    : 10110010
Recovered Bits   : 10110010
Noise Amplitude  : 0.00
Received Power   : 1.0000
Bit Errors       : 0
================================

Testbench output
================================
       SDR TEST RESULTS
================================

Test 1: BPSK Modulation       - PASSED
Test 2: BPSK Demodulation     - PASSED
Test 3: QPSK Modulation       - PASSED
Test 4: QPSK Demodulation     - PASSED
Test 5: Signal Power          - PASSED
Test 6: Bit Error Calculation- PASSED
Test 7: Noise Addition        - PASSED

All SDR Simulator Tests Passed!

## Applications
- Learning Software Defined Radio concepts.
-  Digital modulation and demodulation analysis.
- Basic communication system simulation.
- Understanding I/Q signal representation.
- Educational digital signal processing experiments.

## Scope

- The project focuses on simulating SDR baseband operations, including BPSK and QPSK modulation, signal reception, and demodulation using C++.
- It provides basic signal power and bit error analysis to help understand digital communication processes and evaluate simulated signal performance.

## Limitations
- Supports only BPSK and QPSK modulation.
- Uses a simplified deterministic noise model.
- Does not process real SDR hardware signals.
- Does not implement RF front-end operations.
- Does not simulate advanced synchronization
   or channel estimation techniques.

## Author
Sainath Reddy

## Language
C++ Programming language

## Domain
Electronics and Communication Engineering(ECE)

## License
Released under the MIT License.see LICENSE
