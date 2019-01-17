# _axi_motor_ IP Core

<img src="https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/blob/master/5-Documentation/Pictures/AXI_MotorCore.png?raw=true" width="400">

The _axi_motor_ IP core contains an AXI4-Lite interface which is used to configure the core. This allows for either code on the processing system or another AXI master device to interact with the motors.

## Table of Contents
  * [Parameters](#parameters)
    + [Motor Core](#motor-core)
    + [AXI Bus](#axi-bus)
  * [Input Ports](#input-ports)
    + [Control Ports](#control-ports)
    + [Motor Feedback](#motor-feedback)
  * [Output Ports](#output-ports)
    + [Motor Commands](#motor-commands)
  * [AXI Register Map](#axi-register-map)

## Parameters

### Motor Core

#### Num Motor Limit Flags

This parameter defines the number of soft limit switch inputs the core provides. The bit width of the _MOTOR_LIMIT_SOFT_ port is defined using this paramerter. This parameter must be in the range 0-30, and be at least 1 less than the _C AXI DATA WIDTH_ parameter.

#### PWM CNT BIT WIDTH

This parameter defines the number of bits used in the counter creating the PWM waveform. All inputs that feed the PWM subsystem (such as the _PERIOD_ and _DUTY_ inputs) have their widths defined by this parameter. This parameter must be in the range 1-32 and be less than the _C AXI DATA WIDTH_ parameter. It has a default value of 32, and it is recommended to have it the same as the _C AXI DATA WIDTH_ parameter.

### AXI Bus

Note, these do not appear to be editable in the block diagram viewer.

**C AXI DATA WIDTH** - The width of the data bus. Defaults to 32 bits, does not usually need modification.

**C AXI ADDR WIDTH** - The width of the address bus. Defaults to 5 bits, does not usually need modification.

**C AXI BASEADDR** - The base memory address for the core on the AXI memory map.

**C AXI HIGHADDR** - The largest memory address assigned to the core on the AXI memory map

## Input Ports

### Control Ports

**pwm_clk** - Supplies the clock signal used by the PWM generator.

**axi_aclk** - Clock for the AXI bus

**AXI** - AXI4-lite bus connection

**axi_aresetn** - Active low reset signal from the AXI bus

### Motor Feedback

**motor_limit_hard** - Input from the limit switch physically located on the crane

**motor_limit_soft** - Bus input with each bit representing a limit switch. The size of this input port is determined by the _Num Motor Limit Flags_ parameter.

**motor_therm** - Input from the power amplifier signifying if a thermal overload of the motors has occurred.


## Output Ports

### Motor Commands

**motor_pwm** - PWM signal to send to the motor

**motor_direc** - Direction flag to send to the motor

**motor_brake** - Brake flag to send to the motor

## AXI Register Map