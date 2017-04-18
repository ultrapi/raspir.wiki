**raspir** is a simple C program to send IR codes to remote controlled devices.

The input is a simple text file with two columns: timing in microseconds and IR lamp on/off state

Input files can be created by running raspir in sample mode and connect a remote control with cables directly between the remote controls IR LED lamp and one of the GPIO inputs, the voltage level over IR diode usually about 1.3V appear to be acceptable to detect the IR LED on/off state. The raspberry PI model B is fast enough to sample and send for the Mitsubishi heat pump tested. PI Zero has not been tested but should probably work. 

A test flag -t is available to measure the timing error when sending data. Even if max error appear to stay between 20-50 microseconds and average error is below 1 microsecond I never experienced a failing send data. While sending the data the process use highest available priority.

The IR diode is connected with a resistor directly to any 3.3V GPIO pin and the power works at a distance of about 4 meter. Most digital cameras and smartphones can be used to verify that the IR lamp is sending data, as digital cameras usually detect IR light.

[[https://github.com/ultrapi/raspir/blob/master/images/gpio_led_circuit.png|alt=GPIO LED Circuit]][[https://github.com/ultrapi/raspir/blob/master/images/gpio_led_resistor.png|alt=GPIO LED-Resistor]]

R may be 33 Ohm if IR diode is 1.3V and 150mA, raspberry PI appear to deliver up to about 50mA.

### Sampling and sending
Sampling the IR code from remote control can be done using direct connection between IR diode and GPIO input. The input specification says that about 2V is required but it appear to detect LED on correctly even with the LED voltage of about 1.3V.
 
[[https://github.com/ultrapi/raspir/blob/master/images/led_to_gpio_wire_sampling_back.png|alt=LED sample wiring back]]   [[https://github.com/ultrapi/raspir/blob/master/images/led_to_gpio_wire_sampling_front.png|alt=LED sample wiring front]]

This high-precision cable artwork was used to sample codes from a Mitsubishi Electric MSZ-FH35VE heat pump remote control sending 18 bytes of code twice for each command. In the picture above the diode is connected to Gnd and GPIO pin 17.

To sample on pin 17 and waiting for trig use this command and then press button on remote control:
>sudo ./raspir -st -p 17 -o heat_10C.txt

To use the result file heat_10C.txt to send the same sequence on GPIO pin 21:
>sudo ./raspir -p 21 -i heat_10C.txt

The above method is generic as it sample all timings and it may work for any remote control.

For the Mitsubishi heatpump the 18 byte hex-code can be decoded at sampling using -d flag:
>sudo ./raspir -std -p 17

>23CB26010020480030800000000008200055

And the hex code can be used to send a command via GPIO:
>sudo ./raspir -p 21 -h 23CB26010020480030800000000008200055

The hex code can be decoded from a sample file:
>sudo ./raspir -d -i heat_10C.txt

A sample file can be generated from hex code:
>sudo ./raspir -h 23CB26010020480030800000000008200055 -o heat_10C.txt 

### Requirements and build
Install Wiring Pi: [http://wiringpi.com/download-and-install/](http://wiringpi.com/download-and-install/)

Run script ./compile.sh to compile raspir

### Motivation
This very simple C program may be interesting for four reasons:
1. It has been [claimed](https://www.stavros.io/posts/how-turn-your-raspberry-pi-infrared-remote-control/) that this method cannot be used.
2. The IR toy has a [bug](https://github.com/crleblanc/PyIrToy/issues/2) and cost over 10X more than components needed for raspir
3. It may be possible to use for any IR remote as the protocol and timing is sampled
4. Most geeks already has the components at home: IR LED and a a resistor

### GUI
A simple java gui example is available for Mitsubishi heatpump in project [jraspir](https://github.com/ultrapi/jraspir)

[[https://github.com/ultrapi/jraspir/blob/master/images/jraspir_screenshot.png|alt=GUI Example]]

