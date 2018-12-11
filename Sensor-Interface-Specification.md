# Sensor Interface Specification

The angular and position sensors are [HEDM550 quadrature encoders](http://hades.mech.northwestern.edu/images/d/d7/HEDS5500-encoder.pdf) utilising an A and B waveform to measure the speed and direction of the rotation. Each encoder has 1024 ticks per rotation.

## Computing Positions:

Multiplying the current encoder tick value by these scaling coefficients will calculate the distance/angle in meters/radians.

| Axis    | Scaling Factor | Final Unit |
| ------- | -------------- | ---------- |
| X Axis  | 5.8157e-5      | Meters     |
| Y Axis  | 5.8157e-5      | Meters     |
| Z Axis  | 2.2150e-5      | Meters     |
| X Angle | 1.5340e-3      | Radians    |
| Y Angle | 1.5340e-3      | Radians    |