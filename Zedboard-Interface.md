# Interfacing with a Zedboard

This page describes the connections for interfacing the crane with a Zedboard.
All the signals are routed to the PL fabric through the EPP MIO pins, so they can be directly connected to IP Cores.

## Physical Layout

The recommended way of connecting the interface board to the Zedboard is the following connection:

| Interface Board | Zedboard |
| --------------- | -------- |
| J1              | JA       |
| J2              | JB       |
| J3              | JC       |
| J4              | JD       |

This can be physically arranged as follows:
<img src="https://raw.githubusercontent.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/master/5-Documentation/Pictures/ZedboardAttachment.jpg" width="1000">

**Note: For the Zedboard, the power jumper P2 should be selecting the +3.3v power rail.**

## Pin Mapping

Using the connection scheme shown above, the pin mapping into the Zedboard is contained in the following tables. The xdc constraint file that can be included in Vivado to map these pins can be found [here](https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/blob/master/3-Software/zedboardCranePorts.xdc).

### Angular Encoders:

| Function               | Zedboard PMOD Pin | Zynq EPP Pin |
| ---------------------- | ----------------- | ------------ |
| Angle X Encoder A wave | JA1               | Y11          |
| Angle X Encoder B Wave | JA2               | AA11         |
| Angle Y Encoder A wave | JA3               | Y19          |
| Angle Y Encoder B Wave | JA4               | AA9          |

### Z Axis Motor & Encoder:

| Function                      | Zedboard PMOD Pin | Zynq EPP Pin |
| ----------------------------- | ----------------- | ------------ |
| Z Axis Overtemperature Flag   | JB1               | W12          |
| Z Axis Motor PWM              | JB2               | W11          |
| Z Axis Motor Brake Signal     | JB3               | V10          |
| Z Axis Motor Direction Signal | JB4               | W8           |
| Z Axis Encoder B Wave         | JB7               | V12          |
| Z Axis Encoder A Wave         | JB8               | W10          |
| Z Axis Limit Switch           | JB9               | V9           |

### Y Axis Motor & Encoder:

| Function                      | Zedboard PMOD Pin | Zynq EPP Pin |
| ----------------------------- | ----------------- | ------------ |
| Y Axis Overtemperature Flag   | JC1_P             | AB7          |
| Y Axis Motor PWM              | JC1_N             | AB6          |
| Y Axis Motor Brake Signal     | JC2_P             | Y4           |
| Y Axis Motor Direction Signal | JC2_N             | AA4          |
| Y Axis Encoder B Wave         | JC3_P             | R6           |
| Y Axis Encoder A Wave         | JC3_N             | T6           |
| Y Axis Limit Switch           | JC4_P             | T4           |

### X Axis Motor & Encoder:

| Function                      | Zedboard PMOD Pin | Zynq EPP Pin |
| ----------------------------- | ----------------- | ------------ |
| X Axis Overtemperature Flag   | JD1_P             | V7           |
| X Axis Motor PWM              | JD1_N             | W7           |
| X Axis Motor Brake Signal     | JD2_P             | V5           |
| X Axis Motor Direction Signal | JD2_N             | V4           |
| X Axis Encoder B Wave         | JD3_P             | W6           |
| X Axis Encoder A Wave         | JD3_N             | W5           |
| X Axis Limit Switch           | JD4_P             | U6           |