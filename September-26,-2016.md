Today I helped Emma and Danielle make a custom scene for their UI. I also used arcade game 12 and learned how to set a game up with the newly imaged tablets. We also began troubleshooting console 10 and noticed that the RPM sensors for both the gyroscope and ice skater were broken. We confirmed that the ice skater was broken by running a diagnostic program on my laptop and a powerplank. The diagnostic process that we used is shown below.

![1](http://s22.postimg.org/io2pamcdt/IMG_0045.jpg)
This is the bottom of the plate that spins the gyroscope. We believe that the RPM sensor attached to the grey wire is not giving an accurate signal. We cannot currently test this because this sensor has a different type of port that won't connect to the standard powerplanks.

![2](http://s22.postimg.org/s7ce42zw1/IMG_0044_4.jpg)
These are the errors shown when the UI program tries to read the broken sensors. I believe that the program is trying to convert a null value (read due to the broken sensor) to a number which is not possible and therefore throwing the errors above.

![](http://s22.postimg.org/lw76nnynl/IMG_0048.jpg)
The diagnostic program I wrote on my laptop for the powerplank. It simply prints the value of a pin out to the serial monitor. We noticed that the broken sensors would not change value, however we tested a working one to confirm that the software was not at fault.

![](http://s22.postimg.org/ehhuvacs1/IMG_0049.jpg)
An overview of the powerplank setup I created under console 10. The black/white/orange cable is attached to the sensor we believe to be broken.