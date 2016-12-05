##Console 6
Today we finally solved the problem we have been working on for weeks. We can finally get the tablet to respond to events called on it from the Arduinos and we fixed the problem where the arms would put the cups back to the wrong place. [Here](https://www.youtube.com/watch?v=or1qiWnGePM) is a video of the whole system working. It turns out the problem was caused by the values being updated on AMIB3 from the master. We wanted changes of these values to be local to AMIB3 due to the intermediate movements, however the MANAGER_PASS_ON calls on the master were overriding the positions changes made on AMIB3 after the initial update. We fixed this by doing two things:

    //ARM.cpp AMIB1

    void loop(){
        MANAGER_PASS_ON(amib2, cup1Location);
        MANAGER_PASS_ON(amib2, cup2Location);
        MANAGER_PASS_ON(amib2, cup3Location);
        MANAGER_PASS_ON(amib2, cup4Location);
        MANAGER_PASS_ON(amib2, cup5Location);
        MANAGER_PASS_ON(amib2, cup6Location);
        MANAGER_PASS_ON(amib2, cup1Location);
        MANAGER_PASS_ON(amib3, cup7Location);
        MANAGER_PASS_ON(amib3, cup8Location);
        MANAGER_PASS_ON(amib3, cup9Location);
        MANAGER_PASS_ON(amib3, armDistance);
        MANAGER_PASS_ON(amib3, armAngle);
        //MANAGER_PASS_ON(amib3, destinationPosition);
        //MANAGER_PASS_ON(amib3, startingPosition);
        manager.updateFromSlave(3);
      }

> We removed the MANAGER_PASS_ON calls in loop for the startingPosition and destinationPosition values

    //ARM.cpp AMIB1

     void events::moveFromWeightToScale(){
        manager.updateValue(amib3::startingPosition, startingPosition.value);
        manager.updateValue(amib3::destinationPosition, destinationPosition.value);
        amib3::events::moveFromWeightToScale();
     }

     void events::moveFromScaleToWeight(){
        manager.updateValue(amib3::startingPosition, startingPosition.value);
        manager.updateValue(amib3::destinationPosition, destinationPosition.value);
        amib3::events::moveFromScaleToWeight();
     }  
>We replaced these calls with updates only when the event is initially called. This allows the value to be freely updated on AMIB3 without override from the master.