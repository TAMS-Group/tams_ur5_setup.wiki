## Conversion

## Measurements

The following picture shows the measuring setup.

[[/images/2016-05-31 15.56.59.png|alt=measuring setup|align=left]]

We want to test if our new power supply can reach 2A at 48 Volt without getting an error due to a fuse. So that we are safe when we connect a DC/DC converter from 48V to 24V and use up to 2A.
For the measurement we connect two measuring instruments, one for the voltage and one for the current. And a resistor with a range of 0 to 100 Ohm.

The fist measurement shows the values for the voltage and the current with the maximum resistance. The result is 0.41A at 47.7V. The touch panel of the UR5-Robot shows a current of 1.0A and a voltage of 48.0V.

[[/images/2016-05-31 15.56.32.png|alt=measuring setup|align=left]]

Now we reduce the resistance to check if there is a fuse which prohibits a current over 2A. The measurement shows that we can reach 1.82A with the measuring instrument and 2.3A on the touch panel without any interruption.

[[/images/2016-05-31 15.56.46.png|alt=measuring setup|align=left]]

With this result we assume that we can connect a DC/DC converter to get 24V and reach 2A, eventually a transistor is needed which filter some peaks when we turn on the gripper or work with full weight. 