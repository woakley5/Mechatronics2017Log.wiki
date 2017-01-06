##Console 6
**Objective:** Work on bugs and improving UI

**Progress:** Today we continued working on the UI for our console. One of the main things we were trying to do is have the stage pause when the Arm is resetting so that the user cannot interrupt the reset process. This proved to be harder than we expected due to the fact that there isn't really a place to call a scene pause without it being overridden by a Ballchecking function. I found a workaround by checking if the next scene was the Arm scene so that we could manually pause the scene in BCSketch. Here is that code:

    BCSketch.prototype.finished = function() {
      console.log("Transition to " + nextScene);
      this.stageName.resume();

      if(nextScene == 'armRandomizeScene'){ //makes stage pause for arm resetting when entering arm game
        this.stageName.pause("Resetting Arm");
      }
      ...
    }

The scene is then resumed by a tablet event in our custom Arm scene. We also made some more progress on our diver. [Here](https://www.youtube.com/watch?v=IFtokJbXT-g) is a video of that working. Also, here is a picture of the finished mechanism:
![](https://raw.githubusercontent.com/woakley5/Mechatronics2017Log/master/IMG_0164.JPG)
>We still need to make some changes. Most importantly, the threaded rod used to hang the figures is the wrong size for the holes. Right now it works, however it can fall out easily. Also we should make a new attachment block for the backs of the figures because the current ones aren't tapped.

**Moving Forward:** Keep looking for bugs, that nasty freezing one didn't pop up today. Hopefully it fixed itself!(Doubt it though....)
  