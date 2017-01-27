**Objective:** Help with the Arm

**Progress:** Today we continued helping others program and we worked a bit on the maze. We are working on finishing up all the side projects in preparation for the presentations this weekend and next Tuesday. One of the most significant improvements we made was adding an image parameter to the touchpad libaray. Here is that code in scene-utils.js:

```javascript 
Touchpad.prototype.draw = function() {
  fill('#aaa');
  noStroke();
  rect(0, 0, this.width, this.height, 30, 30);
  if(this.img){
    image(this.img, this.imgx, this.imgy, this.width - this.imgx*2, this.height - this.imgy*2);
  }
};
```

**Moving Forward:** We are still waiting on the arm to be finished then we will move back to console 6.