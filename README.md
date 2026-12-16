# dsPIC33CK-Educational-Boost-Converter
Design and firmware development of a digitally controlled DC-DC Boost Converter using the dsPIC33CK. Steps up a low input voltage to a stable output voltage using PWM and ADC closed-loop control, with real-time telemetry on an ST7789 display.

### 1. Basic Schematic Design
The basic topology of the Boost converter was designed to validate the energy transfer. The circuit consists of an inductor, a switch (push-button), a diode, and an output capacitor.


![Basic Boost Schematic](Images/phase1-schematic-basic.png)


*Figure 1: Basic open-loop Boost converter schematic.*

![Cirkit Designer Schematic](Images/phase1-schematic-cirkit.png)


*Figure 2: Didactic schematic created in Cirkit Designer.*


**How the spike is generated:**
When the button is pressed, the inductor stores energy. When released, the inductor resists the sudden current drop, generating a high-voltage spike (flyback). This spike forces current through the diode, charging the capacitor to a higher voltage than the input.

### 2. Flyback Validation (Oscilloscope Measurement)

To prove the theory, the switching node was measured with a DSO338 oscilloscope while using the relay coil (high inductance) and a manual push-button.

![Flyback Measurement](Images/Flyback.png)
*Figure 3: Oscilloscope capture (left) and the exact measurement setup (right).*



