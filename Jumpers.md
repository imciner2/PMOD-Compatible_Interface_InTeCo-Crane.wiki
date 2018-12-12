# Jumper Configuration

The interface board contains two sets of jumpers to select the appropriate power and signal routing for the interface box and development board.

<img src="https://raw.githubusercontent.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/master/5-Documentation/Pictures/BoardTop.png" width="750">

## Power Jumper P2

The crane interface box uses voltage rails supplied by the development board to power the opto-isolator circuitry providing signal isolation and level translation.
This interface operates on either 3.3v or 5v, depending on what the development board is capable of using.

Select the jumper position corresponding to the voltage rail supplied to the PMOD J4 connector.
Note: All the PMOD connectors on the interface board will use the voltage rail from J4, so ensure that every PMOD is capable of handling the voltage level (e.g. if J4 supplies 5v, then all other PMODs must be connected to 5v tolerant PMOD ports on the development board).

## USB/PCI Jumper P3

The signal routing for the Z axis encoder is different depending on whether the interface box is connecting to a RTDAC USB interface or a PCI interface. This is selected inside the interface box through jumpers. This interface board also provides a method of selecting the signal to use, so the internal jumper configuration does not need to be modified.

If the crane interface box usually is connected to a PCI cartd in a computer, then the set of jumpers on P3 should be on the PCI setting. If a USB interface is usually used, then select the USB jumper setting.