##Console 6
**Objective:** Squash 'em bugs 

**Progress:** Today we fixed a pretty significant bug in Ballchecking that also happened to fix another minor problem we were having. We noticed that Ballchecking hasn't been able to find the ball if it isn't as a sensor ever since we added a pause while the Arm was homing. We found these two events to be pretty unrelated, however it turns out that the new event call to unpause the scene when the arm was done homing was preventing Ballchecking from working correctly. In order for Ballchecking to work properly, all AMIB's must respond that they are "ready" or in other words not doing anything. The loop we wrote to check if the homing was done never allowed this AMIB ready call to occur, which essentially froze Ballchecking. To combat this we did two things. First, we eliminated the homeArm event from the ARM state's enter function like this:

    void enter(){
        events::resetCups();
        //events::homeArm();
        events::showInstructions();
     }

This eliminates the ballchecking problem because it is never called when ballchecking is in progress. We then added the home arm function after the cups randomize. This is really the only time when the arm has to home anyways, so it actually saves time because the Arm isnt homing as often. We still needed to have a place, however, where the homing would be marked as complete so that the UI could unpause. This was done in AMIB3's moveCups() function like this:
 
    void enter(){
      ...
      weightStepper7.disableStepper();
      weightStepper8.disableStepper();
      weightStepper9.disableStepper();
      master::events::homeArm();
      //master::events::unpauseScene();
    }

Now, instead of immediately unpausing the scene when the cups are done randomizing, the function homes the arm which then unpauses the scene upon completion. Changing this sequence of events ended up fixing that bug of freezing Ballchecking and ended up being a better solution overall due to the timesaving and lack of arm "twitching" during Ballchecking. 👌 👌 👌

**Moving Forward:** Still haven't fixed that other Ballchecking bug that crashes the whole machine sometimes. Probably have to get Doug involved. Also finish up the Arm Guess Scene on the slave tablet.