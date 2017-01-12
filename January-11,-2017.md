##Maze

**Objective:** Program the maze so that it is ready for SolidWorks World

**Progress:** Today we finished the maze so that it works like a trackpad rather than making every touchpad value absolute. This proved to be a bigger challenge because of the way that output from the trackpad was converted to input to the Arduino. We ended up having to change the Touchpad library back to the original so we could measure the change in touch rather than simply the location of touch. We also had to run checks so that the user couldn't make the maze move outside its physical limits. Here is the code on the UI side:

```js
MazeControlScene.prototype.touchpadChanged = function(y, x){
  if(xPos <= 2800 && xPos >= 100){
    xPos += x * 10;
    manager.change(MAZE.master.values.xPosition, xPos);
  }
  else if (xPos > 2800){
    xPos = 2800;
  }
  else if (xPos < 100){
    xPos = 100;
  }

  if(yPos <= 2800 && yPos >= 100){
    yPos += y * 10;
    manager.change(MAZE.master.values.yPosition, (2900 - yPos));
  }
  else if (yPos > 2800){
    yPos = 2800;
  }
  else if (yPos < 100){
    yPos = 100;
  }

  console.log(xPos, 2900 - yPos);
}
```

![](https://raw.githubusercontent.com/woakley5/Mechatronics2017Log/master/IMG_0183.JPG.jpeg)
>Emma and Kailey testing the maze with the new touchpad

**Moving Forward:** We need to check in with the Console 6 hardware updates to see if any help is needed