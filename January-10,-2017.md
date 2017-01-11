##Console 6

Console 6 will be "under construction" for the next week. Erin should be laser cutting new parts today and Liam will be back tomorrow.

##Maze

**Objective:** Get the maze working with a trackpad.

**Progress:** Today we revisited the maze project from a few months ago because a new gear system was installed that should remove the stuttering that was experienced last time we worked on it. We reused the UI from last time and it worked perfectly after we adjusted the microstepping to match the new transmission. We are now working on applying the trackpad library to our UI. We are having trouble getting the values produced by the trackpad to send to the Arduino correctly. Here is the declaration and onChange function of the trackpad:

    function MazeControlScene(){
    ....
        this.touchpad = new Touchpad(10, 10, windowWidth - 20, windowHeight - 20, this.touchpadChanged.bind(this));
        this.addActor(this.touchpad);
    .... 
    }
    

    MazeControlScene.prototype.touchpadChanged = function(x, y){
      console.log(x * 4);
      manager.change(MAZE.master.values.xPosition, x * 4);
      manager.change(MAZE.master.values.yPosition, (2900 - y) * 4);
      console.log("somethings happening");
    }

**Moving Forward:** Tomorrow we are going to look more into the conversion error we had above. Also we will help install some of the hardware on console 6.
