# Overview

The motor module IP cores provided in the 3-Software/VivadoIP directory are designed to interface a project in Vivado with the power amplifier attached to the crane. They will generate the PWM signal to send to the motor, and read in the limit switch status. They also contain safety features to stop the movement of the crane when either a limit switch is triggered or a thermal overload is detected.

# _motor_ IP Core 

<img src="https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/blob/master/5-Documentation/Pictures/motorCore.png?raw=true" width="400">

The _motor_ IP core contains only wire interfaces for supplying the settings to the core, allowing for logic on the FPGA fabric to directly interface with the motors. More information about the core (including its connections and parameters) can be found on the [_motor_ IP Core](https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/wiki/motor-IP-Core) page.

# _axi_motor_ IP Core

<img src="https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/blob/master/5-Documentation/Pictures/AXI_MotorCore.png?raw=true" width="400">

The _axi_motor_ IP core contains an AXI4-Lite interface which is used to configure the core. This allows for either code on the processing system or another AXI master device to interact with the motors. More information about the core (including its connections, parameters, and register map) can be found on the [_axi_motor_ IP Core](https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/wiki/axi_motor-IP-Core) page.