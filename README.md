# Two-Way Intercom Device

### Half-Duplex Voice Communication System Using LM386 Audio Amplifiers

## 1. Project Overview

This project involves the hardware implementation of a low-cost, half-duplex two-way intercom communication system using LM386 audio amplifier ICs.
The system consists of two identical communication stations that enable voice transmission in both directions through a wired connection. Each station uses an electret condenser microphone and an 8-ohm speaker for voice input and output.

## 2. Hardware Components

- LM386 Audio Amplifier IC
- Electret Condenser Microphone
- 8-ohm Speaker
- Resistors (30kΩ, 680Ω, 10Ω)
- Capacitors (0.47µF, 0.047µF, 100µF, 1µF)
- 9V Battery
- ON/OFF Switch
- LED Indicators

## 3. Circuit Diagram

The circuit consists of two identical LM386-based amplifier units connected to establish communication between two stations.

![Circuit Diagram](Circuit_diagram/CD.png)

## 4. Working Principle

1. The microphone converts the user's voice into an electrical audio signal.
2. The LM386 amplifier amplifies the weak audio signal.
3. The amplified signal is transmitted through a three-core shielded cable.
4. The receiving station's speaker converts the electrical signal back into sound.
5. Switches control the direction of communication between the two stations.

## 5. Hardware Implementation

The intercom system was implemented and tested using breadboard-based hardware.

### Intercom Station 1
![Intercom Station 1](Hardware_Images/Intercom_Station1.jpeg)

### Intercom Station 2
![Intercom Station 2](Hardware_Images/Intercom_Station2.jpeg)

## 6. Results

The hardware prototype was successfully implemented and tested. Voice communication was established between the two stations with audible audio output.

## 7. Individual Contribution

- Implemented circuit connections on the breadboard based on the reference circuit diagram.
- Participated in hardware testing and troubleshooting.
- Verified the operation of the intercom system.

## 8. References

- [Circuit Digest](https://circuitdigest.com/electronic-circuits/two-way-intercom-circuit-diagram)
- [ElecCircuit](https://www.eleccircuit.com/mini-intercom-by-one-ic-op-amp/)

## Documentation

Refer to the [Documentation](Documentation/) folder for the academic project report.
