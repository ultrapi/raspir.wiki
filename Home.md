Welcome to the raspir wiki!

raspir is a simple C program sending IR codes to remote controlled devices.

The input is a simple file with two columns: timing in microseconds and IR lamp on/off state

Input files can be created by running raspir in sample mode and connect a remote control with cables directly between the remote controls IR LED lamp and one of the GPIO inputs, the voltage level over IR diode usually about 1.3V appear to be acceptable to detect the IR LED on/off state. The raspberry PI model B is fast enough to sample and send for the Mitsubishi heat pump tested. PI Zero has not been tested but should probably work. 

A test flag -t is available to measure the timing error when sending data, and even if max error appear to stay between 20-50 microseconds and average error below 1 microsecond I never experienced a failing send data. While sending the data the process use highest available priority.

The IR diode is connected with a resistor of 33 Ohm directly to any 3.3V GPIO pin and the power works at a distance of about 4 meter. Most digital cameras and smartphones can be used to verify that the IR lamp is sending data, as digital cameras usually detect IR light.

[[https://github.com/ultrapi/raspir/blob/master/images/gpio_led_circuit.png|alt=GPIO LED Circuit]]

R may be 33 Ohm if IR diode is 1.3V and 150mA.
