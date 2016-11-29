##Console 6
Today we continued working on a problem where the scene fails to unpause after the arm has completed its movement. Ideally, the code should work like this:

    //AMIB3 code 
    void events::moveFromWeightToScale(){
      events::moveFromWeightToIntermediate();
      events::moveFromIntermediateToScale();
      master::events::finishedAction();
    }

    //Master AMIB Code
    void events::finishedAction(){
      tablet::events::finishedAction();
    }

>This code should execute when "moveFromIntermediateToScale" on the slave AMIB has completed. Our issue right now is that the call from master::events::finishedAction() on AMIB3 to the master is not happening. We tried implementing manager.updateFromSlave(3); in loop like the documentation says, however this is still not working. Mr. Stewart believes that it is a problem with the manager library and he will look into it.

Right now we simply implemented a 20 second timer to unpause the scene while we get this problem worked out. Here is that code from the UI:

    ArmControlScene.prototype.moveToScale = function(){
      stage.pause("Moving weight");
      var timeout = window.setTimeout(this.resumeScene, 20000);
      ARM.master.events.moveFromWeightToScale();
    } 
      
    ArmControlScene.prototype.resumeScene = function() {
      stage.resume();
    }     

We also added a button to change the table lock for the scale. Here is an image of when the new UI is paused:

![](https://raw.githubusercontent.com/woakley5/Mechatronics2017Log/master/Screen%20Shot%202016-11-28%20at%209.18.58%20PM.png)