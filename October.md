During October we moved over to Console 6 where we will be working full time on writing everything from scratch. 

##Reverse Golf
We implemented reverse golf by allowing the user to control all gates except for the last one. When the sensor at the bottom of the lift senses a ball, the game will reset. The holes open randomly when the game is enabled. This will continue unless the last sensor is triggered. The plan is to have this then present the user with an option to continue or play again, where the last gate will be released and the ball will be allowed to continue over the last hole or drop through to start again.
Reverse Golf is in a working state, however we are planning on revising the up/down action of the holes as it is somewhat hectic right now. Here is the current plan for changing that:

###Current
 
    int x = random(10000);
    if(x >= 0 && x < 9900){
      delay(20);
    }
    if(x >= 9900 && x < 9933){
      events::changeHole4();
      delay(20);
    }
    if(x >= 9933 && x < 9966){
      events::changeHole3();
      delay(20);
    }
    if(x >= 9660 && x < 10000){
      events::changeHole2();
      delay(20);
    }

> This whole code block runs in the void loop function when the boolean "gameEnabled" is true. The problem with this is that the random number generator is somewhat sporadic and triggers the actuators too frequently to effectively play the game. 

###Plan for Future
    if(millis() % 1000 == 0){
      int r = random(3);
      switch(r){
        case 1:
          events::changeGate4();
        case 2:
          events::changeGate3();
        case 3:
          events::changeGate2();
      }

> The thinking for this new code block (replacing upper in loop) is that every 1000 milliseconds the computer will select a hole to change. This will hopefully make it so that the timing is more consistent across games and it will be easier for the player to follow.

