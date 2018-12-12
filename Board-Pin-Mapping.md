# Board Pin Mapping

## Connectors

The interface board connects to the Crane control box utilizing a 40-pin ribbon cable attached to connector P1.
The signal connections to the development board are done via PMOD connectors J1 through J4.
PMODS J2, J3 and J4 have the signals for the Z, Y and X axis motors and encoders respectively (so each axis is on its own PMOD.
PMOD J1 contains the signals for the two angular encoders.
PMOD J4 also contains the power connection for the board, so it must always be connected for proper operation.

<img src="https://raw.githubusercontent.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/master/5-Documentation/Pictures/BoardTop.png" width="1000">

## PMOD Pin Assignments

**J1: Angular Encoder Signals**

| Pin | Function               | Pin | Function |
| --- | ---------------------- | --- | -------- |
| 1   | Angle X Encoder A wave | 7   | Not Used |
| 2   | Angle X Encoder B Wave | 8   | Not Used |
| 3   | Angle Y Encoder A wave | 9   | Not Used |
| 4   | Angle Y Encoder B Wave | 10  | Not Used |
| 5   | Ground                 | 11  | Ground   |
| 6   | Not Used               | 7   | Not Used |


**J2: Z Axis Control & Encoder Signals**

| Pin | Function                      | Pin | Function                      |
| --- | ----------------------------- | --- | ----------------------------- |
| 1   | Z Axis Overtemperature Flag   | 7   | Z Axis Encoder B Wave         |
| 2   | Z Axis Motor PWM              | 8   | Z Axis Encoder A Wave         |
| 3   | Z Axis Motor Brake Signal     | 9   | Z Axis Limit Switch           |
| 4   | Z Axis Motor Direction Signal | 10  | Not Used                      |
| 5   | Ground                        | 11  | Ground                        |
| 6   | Not Used                      | 12  | Not Used                      |

**J3: Y Axis Control & Encoder Signals**

| Pin | Function                      | Pin | Function                      |
| --- | ----------------------------- | --- | ----------------------------- |
| 1   | Y Axis Overtemperature Flag   | 7   | Y Axis Encoder B Wave         |
| 2   | Y Axis Motor PWM              | 8   | Y Axis Encoder A Wave         |
| 3   | Y Axis Motor Brake Signal     | 9   | Y Axis Limit Switch           |
| 4   | Y Axis Motor Direction Signal | 10  | Not Used                      |
| 5   | Ground                        | 11  | Ground                        |
| 6   | Not Used                      | 12  | Not Used                      |

**J4: X Axis Control & Encoder Signals**

| Pin | Function                      | Pin | Function                      |
| --- | ----------------------------- | --- | ----------------------------- |
| 1   | X Axis Overtemperature Flag   | 7   | X Axis Encoder B Wave         |
| 2   | X Axis Motor PWM              | 8   | X Axis Encoder A Wave         |
| 3   | X Axis Motor Brake Signal     | 9   | X Axis Limit Switch           |
| 4   | X Axis Motor Direction Signal | 10  | Not Used                      |
| 5   | Ground                        | 11  | Ground                        |
| 6   | VCC (+3.3v or +5v)            | 12  | VCC (+3.3v or +5v)            |