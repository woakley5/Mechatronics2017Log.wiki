##Console 6
**Objective:**  Work on getting the arm to reset cups by itself & fix some bugs in ballchecking

**Progress:**  Today I worked on writing an algorithm for making the arm reset the cups by itself. At the core, it works as a recursive algorithm which calls a function on the Arduino. When the Arduino finishes moving, it calls the same function in the UI again, however an index increases which tells which cup to move next. This cycle continues until it has reached the end of the array storing cups. I worked a bit on this over break but got it working well today. We also discussed what to add to the last set of buoyancy sliders. Liam and I kind of messed around with a diver drawing behind the tank and put in a air tube for making bubbles. We also talked about making the last set of buoyancy objects a shark and diver which could potentially be connected to an air source to blow bubbles. We thought this might be a fun way to make the game more engaging and interactive. I finished up the day by connecting the arm table lock pistons to the same air port. This freed one up for this bubble mechanism that I started prototyping. 

I also transferred ownership of some repositories on my account to the dpengineering organization. This includes the MechUIConsole06Slave and ArcadeDocs repository. I wrote some documents over the break about setting up and configuring the arcade tablets.

**Moving Forward:**  We would like to fix some bugs where ballchecking freezes and continue prototyping our bubble mechanism. We are almost done with the console!!

_____
![](https://github.com/woakley5/Mechatronics2017Log/blob/master/IMG_0153.JPG)
>The buoyancy tank being filled up today