Today I spent 4th period helping some peers. At the end of the period, I discussed editiing the 
transitionTo function to make the transitions run in the reverse direction when returning home.
Ian showed me where this function is located in scene.js and I made some edits to make it work. 
In the version of scene.js on my computer, I have it working where .transitionTo() (scene.js line 
811 and 849) takes a parameter either 1 or -1 after the name of the screen to transition to. 
This declares the direction (1 for forwards, -1 for backwards) and also accepts null, meaning 
that .transitionTo will still work in all current implementations. The actual change occurs in
.draw() (scene.js line 849) where it multiplies by the number inputted to .transitionTo().

    <located in scene.js "draw" function below "transitionTo">
    var dx = windowWidth * easeInOutCubic(transDt / 1000, 0, 1, 1);
    activeTranslate[0] = windowWidth * transitionDirection - dx * transitionDirection;  //multiplies transition variables by direction variable
    this.pastScene.drawWithTranslate(-dx * transitionDirection, 0); //multiplies movement direction by direction variable



