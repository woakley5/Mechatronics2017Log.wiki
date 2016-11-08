##Console 6
Today on console 6 we 5 balls to loop around the track in the Ballchecking state. [Here](https://youtu.be/3SiA-AbQ-Uc) is a link to a video of it working. One of the biggest challenges was making it cycle so that the balls did not get jammed in one specific spot while they were advancing. Here is an image of a block that the ball passes through between locations 3 and 4.

![](https://raw.githubusercontent.com/woakley5/Mechatronics2017Log/master/Screen%20Shot%202016-11-07%20at%207.21.51%20PM.png)

This jam can occur because each block takes a different amount of time to pass through. Ideally we would avoid this with sensors, however a majority of the ball checking sensors aren't working due to design flaws in their distance from the track. Here is the code we run in loop to cycle the balls:

    if(loopRunning.value == true){
      events::advanceAll();
      delay(1000);
    }

    void events::advanceAll(){
        events::advanceLocation3();
        events::advanceLocation4();
        events::advanceLocation5();
        events::advanceLocation1();
        events::advanceLocation2();
    }
>The code written to cycle the ball. Each location has events associated with them to advance the ball past that specific location. They are ordered as such from shortest to longest in duration because one event doesn't run until the previous has completed. We would like to replace the loopRunning.value with a statement that reads all sensors and advances balls when all locations are occupied.

##Maze
I also worked a bit on the maze today. I tried fixing the problem of the "jumpiness" experienced when using the slider. I tried attaching it to the normal test PowerPlank and the issue still occurred. The next step is to write a loop where the motor will advance one step at a time to see how much a step really is. Here is an image of the maze attached to the normal PowerPlank.

![](https://raw.githubusercontent.com/woakley5/Mechatronics2017Log/master/IMG_0092.JPG)