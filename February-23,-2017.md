**Objective:** Get the library working with the infinity mirror. 

**Progress:** Today we made some great progress in getting the infinity mirror working. We set up the libray successfully after getting an email back from Luke Seale and have it working with the phi and theta value inputs. Now we are working on an X/Y coordinate system like the touchpad and getting those X/Y coordinates to translate to phi and theta values. Here is some math that Liam and I worked on today:
![](https://raw.githubusercontent.com/LiamSearson/Mechatronics-Log/master/Photos%20(4)/IMG_20170223_124829.jpg)
Basically, we are taking the distance from the middle of the touchpad (the origin) and making that the magnitude of the tilt. Then, the inverse tangent of the x and y values relative to the origin will be used to get the direction of the tilt. The math works perfectly when printing to the Chrome console as seen here:
![](https://raw.githubusercontent.com/LiamSearson/Mechatronics-Log/master/Photos%20(4)/IMG_20170223_124836.jpg)
Tomorrow, we will work on sending those values to the Arduino.

**Moving forward:** Make the UI pass the calculated values to the Arduino and use the library to translate them to stepper movements.