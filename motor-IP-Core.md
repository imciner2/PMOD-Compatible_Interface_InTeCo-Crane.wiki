# _motor_ IP Core 

<img src="https://github.com/imciner2/PMOD-Compatible_Interface_InTeCo-Crane/blob/master/5-Documentation/Pictures/motorCore.png?raw=true" width="400">

The _motor_ IP core contains only wire interfaces for supplying the settings to the core, allowing for logic on the PL fabric to directly interface with the motors.

## Parameters

The IP core has several parameters that affect its operation.

### Limit Mask Dir 0
This parameter represents which limit switches stop the motor when it is travelling in direction 0. When a 1 is placed in the mask, the limit switch will prevent the motor from moving when direction 0 is selected and the limit switch is triggered.

Bit 0 in the mask corresponds to the limit switch connected to the MOTOR_LIMIT_HARD port. Bits 1 and above correspond to the limit switches connected to the MOTOR_LIMIT_SOFT ports, with bit 1 in the mask corresponding to bit 0 in the MOTOR_LIMIT_SOFT port. This parameter is always 31 bits long, no matter how many limit switch inputs there are.

### Limit Mask Dir 1

This parameter represents which limit switches stop the motor when it is travelling in direction 1. When a 1 is placed in the mask, the limit switch will prevent the motor from moving when direction 1 is selected and the limit switch is triggered.

Bit 0 in the mask corresponds to the limit switch connected to the MOTOR_LIMIT_HARD port. Bits 1 and above correspond to the limit switches connected to the MOTOR_LIMIT_SOFT ports, with bit 1 in the mask corresponding to bit 0 in the MOTOR_LIMIT_SOFT port. This parameter is always 31 bits long, no matter how many limit switch inputs there are.

### Num Motor Limit Flags

This parameter defines the number of soft limit switch inputs the core provides. The bit width of the MOTOR_LIMIT_SOFT port is defined using this paramerter. This parameter must be in the range 0-30, with a default value of 30.

### Pwm Cnt Bit Width

This parameter defines the number of bits used in the counter creating the PWM waveform. All inputs that feed the PWM subsystem (such as the PERIOD and DUTY inputs) have their widths defined by this parameter. This parameter must be in the range 1-32, with a default value of 32.

## Input Ports

### PWM_CLK

### RESET

### MOTOR_LIMIT_HARD

### MOTOR_LIMIT_SOFT

###