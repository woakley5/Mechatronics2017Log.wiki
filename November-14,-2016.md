##Console 6
Today we worked on testing the arm on Console 6. We successfully found positions for all of the Arms and recorded them on this chart:

![](https://raw.githubusercontent.com/woakley5/Mechatronics2017Log/master/FullSizeRender.jpg)

We found that slowing the arm is much more accurate, however the system is still not quite stiff enough to go to the exact same position every time. The positioning of the arm must be very accurate in order to pick up and move the cup as shown below:

![](https://raw.githubusercontent.com/woakley5/Mechatronics2017Log/master/IMG_0104.JPG) 

We wrote a demo to test the location consistency of all cups with these new coordinates. We found that the demo works well some times, however many times the locations for the outermost cups are off in the angle. Here is the code for the demo:

    long unsigned int angles[] = {721,695,652,557,390,220,130,87,62, 505, 470, 435, 350, 313, 280};
    long unsigned int distances[] = {1185,795,442,140,10,160,465,825,1210, 970, 890, 840, 840, 890, 970};
    for(int x = 8; x >= 0; x--){
      manager.updateValue(amib3::armDistance, distances[x]);
      manager.updateValue(amib3::armAngle, angles[x]);
      events::moveArmTogether();
      delay(5000);
      events::changeLowerPiston();
      delay(1000);
      events::changeUpperPiston();
      delay(1000);
      events::changeUpperPiston();
      delay(3000);
      events::changeUpperPiston();
      delay(1000);
      events::changeLowerPiston();
      delay(1000);
      events::changeUpperPiston();
      delay(1000);
    }
    events::homeArm();

>The two arrays at the top hold the positions of all cup locations. The code after then goes through the steps to move to those locations and pick up a cup then move again and put it back down.
