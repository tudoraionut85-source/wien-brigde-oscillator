# Wien Bridge Oscillator Design

A complete analog circuit design project for a stable sinusoidal signal generator. This repository includes the full hardware development lifecycle, from theoretical calculations and SPICE simulations to PCB layout and manufacturing documentation.

## Technical Specifications
* **Architecture:** Wien Bridge Feedback Network
* **Output Signal:** Sinusoidal (Low THD)
* **Design Environment:** Cadence OrCAD 17.2
* **Simulation Engine:** PSpice / LTspice

## Design Overview
The project implements a Wien Bridge Oscillator utilizing an operational amplifier to provide the necessary gain and a lead-lag RC network to define the oscillation frequency. The design focuses on stability and frequency precision.

## Project Structure
The repository is organized according to standard hardware design workflows:

* **/Schematics**: Electrical diagrams and OrCAD Capture projects.
* **/Layout**: PCB design files, including footprint assignments and routing.
* **/Simulations**: PSpice simulation profiles and transient analysis plots.
* **/Documentation**: Technical report (PDF), block diagrams, and design calculations.
* **/Datasheets**: Component reference manuals for the active and passive devices used.
* **[Bill of Materials](./Bill%20of%20Materials)**: Detailed component list with manufacturer part numbers.

## Implementation Details
1. **Simulation:** Frequency response and stability analysis performed via SPICE to verify the oscillation condition ($A\beta = 1$).
2. **PCB Design:** 2-layer board layout optimized for signal integrity and minimal noise.
3. **Manufacturing:** Includes a dedicated table for PCB fabrication parameters.

