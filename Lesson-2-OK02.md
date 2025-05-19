The second lesson found [here](https://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/os/ok02.html) describes how to make the ACT (previously OK) led blink by creating a delay. Slight changes had to be made to the original code to get the program to run on the Raspberry Pi Zero W. The changes discovered in the [previous lesson](https://github.com/wecodewithmichaelmccloskey/firstPiOS/wiki) continue into this lesson. Additionally, the pin must be set to turn the LED off. The GPIO Pin Output Set 1 register can be used to set the clear bit for pin 47, as it follows the same convention as for the GPIO Pin Output Clear registers.


![image](https://github.com/user-attachments/assets/0733993f-f6d4-4247-99ee-d88673b10647)


The delay code can stay identical to that given by the lesson, as it only uses a general purpose register. The value being stored in this register can be modified to change the length of the blinking time (though the blink time when using a delay may not be precise).

The new kernel.img file for lesson 2 must then replace the version for lesson 1 on the sd card of the Raspberry Pi in order for the new code to take effect. After powering on the Raspberry Pi, there are some initial blinks, not controlled by this code, then the blinking will change to the rate which was set by this main file.


https://github.com/user-attachments/assets/31e87fda-2d79-4d32-8158-c69f64db1191



