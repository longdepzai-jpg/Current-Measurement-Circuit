# Precision Current Measurement using LEM & Signal Conditioning Board

## Overview

Accurate phase current feedback is the backbone of any Field-Oriented Control (FOC) system. This project involves a custom-engineered signal conditioning PCB designed to capture phase currents from a high-power inverter.

Interfacing sensitive analog circuits with high-voltage power electronics presents several challenges:
* Galvanic isolation between power and control stages
* Filtering out high-frequency PWM switching noise
* Accurate signal amplification for ADC reading
* Sourcing stable bipolar power rails ($\pm$15V) in a compact form factor

This repository details the schematic, layout, and debugging of the current sensing board.

## Objectives

The main goals of this project are:
* Design an accurate current acquisition stage utilizing LEM sensors
* Implement signal conditioning using INA128 instrumentation amplifiers
* Design multi-stage active filters and isolation boundaries to ensure signal integrity
* Manage complex PCB routing constraints for physical size demands and EMI reduction
* Resolve hardware bring-up issues systematically

*This project focuses on analog hardware design, signal integrity, and PCB layout techniques.*

## Methodology

The board development process follows several key steps:
1. Define signal bandwidth requirements based on the motor's switching frequency
2. Design the schematic, including sensing, filtering, and A2415S-2W power regulation stages
3. Simulate the analog filter response and amplifier gain
4. Execute the 2-layer PCB layout with strict attention to analog/digital ground separation
5. Fabricate the board and populate components
6. Perform prototype bring-up and systematically troubleshoot power and signal paths

The design and validation are carried out using:
* **Altium Designer:** Schematic capture and PCB layout
* **TINA-TI:** Analog circuit simulation and filter validation
* **Multimeters & Lab Instruments:** Identifying and resolving power supply issues and soldering defects
  
