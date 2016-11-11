##Console 6
Today Liam and I worked on tweaking the GOLF game. We adjusted the frequency at which the holes change so the game can be made easier or harder. [Here](https://www.youtube.com/watch?v=2HKS-w4_CH8) is a link to a video that shows the new GOLF game.

    if(gameEnabled){

    if(millis() % difficultySpeed.value == 0){
      int r = random(1,4);
      Serial.println(r);
      switch(r){
        case 1:
          events::changeHole4();
        case 2:
          events::changeHole3();
        case 3:
          events::changeHole2();
      }

    }

>The code that controls the speed of the golf holes. Notice how the if loop is now triggered by _difficultySpeed.value_. This is so that we can adjust the value in the UI based on the user's desired difficulty level. The lower the number, the faster the holes will change. We have found that 500 is a good medium level difficulty.

