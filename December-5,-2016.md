##Console 6
Today we started working on the Magnetic Arms UI and tweaking the game so it worked similarly to the golf game. We implemented the same events that we use on Golf to reset the game and have the UI respond appropriately. Unfortunately we had to remove the old UI because it controlled the magnets in a different way than we have them set up now. Here is the code for resetting the UI when a ball is sensed in the ball return piston:

    if(!digitalRead(BALL_DUMP_ELEV_SENSOR) && !gameResetting){
        gameResetting = true;
        tablet::events::resetGame();
        events::reset();
        events::depositBall();
    }

This all happens in the loop() function so whenever the game is running and the ball falls down from the arms, it will reset automatically with no need for the user to do anything. Here is a picture of the UI:
![](https://raw.githubusercontent.com/LiamSearson/Mechatronics-Log/master/Screenshot%20(2).png)
We still need to make the UI reset after the game is won.