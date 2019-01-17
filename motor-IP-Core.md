# _motor_ IP Core 

<img src="https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/blob/master/5-Documentation/Pictures/motorCore.png?raw=true" width="400">

The _motor_ IP core contains only wire interfaces for supplying the settings to the core, allowing for logic on the PL fabric to directly interface with the motors.

## Table of Contents
  * [Parameters](#parameters)
  * [Input Ports](#input-ports)
    + [Control Ports](#control-ports)
    + [Motor Feedback](#motor-feedback)
    + [Motor Commands](#motor-commands)
  * [Output Ports](#output-ports)
    + [Motor Commands](#motor-commands-1)
    + [Status Flags](#status-flags)

## Parameters

The IP core has several parameters that affect its operation.

### Limit Mask Dir 0
This parameter represents which limit switches stop the motor when it is travelling in direction 0. When a 1 is placed in the mask, the limit switch will prevent the motor from moving when direction 0 is selected and the limit switch is triggered.

Bit 0 in the mask corresponds to the limit switch connected to the _MOTOR_LIMIT_HARD_ port. Bits 1 and above correspond to the limit switches connected to the _MOTOR_LIMIT_SOFT_ ports, with bit 1 in the mask corresponding to bit 0 in the _MOTOR_LIMIT_SOFT_ port. This parameter is always 31 bits long, no matter how many limit switch inputs there are.

### Limit Mask Dir 1

This parameter represents which limit switches stop the motor when it is travelling in direction 1. When a 1 is placed in the mask, the limit switch will prevent the motor from moving when direction 1 is selected and the limit switch is triggered.

Bit 0 in the mask corresponds to the limit switch connected to the _MOTOR_LIMIT_HARD_ port. Bits 1 and above correspond to the limit switches connected to the _MOTOR_LIMIT_SOFT_ ports, with bit 1 in the mask corresponding to bit 0 in the _MOTOR_LIMIT_SOFT_ port. This parameter is always 31 bits long, no matter how many limit switch inputs there are.

### Num Motor Limit Flags

This parameter defines the number of soft limit switch inputs the core provides. The bit width of the _MOTOR_LIMIT_SOFT_ port is defined using this paramerter. This parameter must be in the range 0-30, with a default value of 30.

### Pwm Cnt Bit Width

This parameter defines the number of bits used in the counter creating the PWM waveform. All inputs that feed the PWM subsystem (such as the _PERIOD_ and _DUTY_ inputs) have their widths defined by this parameter. This parameter must be in the range 1-32, with a default value of 32.

## Input Ports

### Control Ports

**PWM_CLK** - Supplies the clock signal used by the PWM generator.

**RESET** - Active high reset signal. When 1, the core is reset.

**ENABLE** - When 1, the core is enabled and the PWM is being generated. When 0 the PWM is stopped. Note that the other parts of the core (e.g. limit switch feedback and brake control) remain active when the core is disabled.

### Motor Feedback

**MOTOR_LIMIT_HARD** - Input from the limit switch physically located on the crane

**MOTOR_LIMIT_SOFT** - Bus input with each bit representing a limit switch. The size of this input port is determined by the _Num Motor Limit Flags_ parameter.

**MOTOR_THERM** - Input from the power amplifier signifying if a thermal overload of the motors has occurred.

### Motor Commands

**BRAKE** - When 1, sends the brake command to the motor to stop all movement and disables the PWM counter.

**DIRECTION** - Tells the motor to drive in the specified direction (either 1 or 0).

**PERIOD** - Bus input containing the counter value corresponding to the period of the PWM. When the counter reaches this value, it rolls over and begins another period. The size of this input port is determined by the _Pwm Cnt Bit Width_ parameter.

**DUTY** - Bus input containing the counter value corresponding to the duty cycle of the PWM. When the counter reaches this value, it transitions the PWM output from high to low. The size of this input port is determined by the _Pwm Cnt Bit Width_ parameter.

## Output Ports

### Motor Commands

**MOTOR_PWM** - PWM signal to send to the motor

**MOTOR_DIREC** - Direction flag to send to the motor

**MOTOR_BRAKE** - Brake flag to send to the motor

### Status Flags

**LIMIT_FLAGS** - When 1, the limit switch is activated and preventing motor movement. Bit 0 corresponds to the hardware limit switch, while the remaining bits correspond to the soft limit switches. The size of this port is _Num Motor Limit Flags_+1.

**THERM_FLAG** - When 1, a thermal overload has been detected and the motor stopped.