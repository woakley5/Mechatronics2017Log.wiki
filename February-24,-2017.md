**Objective:** Get the Infinity Mirror UI to work with the hardware

**Progress:** Today, we worked on getting the UI to work with the Arduino. The implementation was simple enough, we just had to add a ```manager.change()``` statement to the UI to update the values whenever there is a change on the touchpad. Here is the code we used:

```js
 if(Math.abs(curPhi-prePhi) > 70){
    manager.change(INFINITYMIRROR.master.values.phiTabletInt, phi);
    this.phiLabel.text = "Phi: " + phi/100.0;
  }
  if(Math.abs(curTheta-preTheta) > 0.5){
    manager.change(INFINITYMIRROR.master.values.thetaTabletInt, theta);
    this.thetaLabel.text = "Theta: " + theta/100.0;
  }
  prePhi = curPhi;
  preTheta = curTheta;
```

The reason we included the if statements was to limit the touchpad output to a circular radius rather than a square. Currently, this setup works for a while, however the upper right quadrant crashes the Arduino for whatever reason. We also created a Wheel/Slider UI to test the value inputs and it does act a little funky. We think this is because of the high frequency of updates sent and the fact that the movements take a significant amount of time to finish.

**Moving forward:** Fix the crash bug.