##Console 6
Today we continued working on the randomization of the weights in the Arm game. We have found this nasty bug where one generated number is very long and the steppers dont always follow the generated numbers. We thought it would be beneficial tomorrow to calibrate the steppers so that we know each is turning exactly the amount that we think they are. 

![](https://raw.githubusercontent.com/woakley5/Mechatronics-Log/master/IMG_0083.JPG)

> Here is the console as of today. The weights at the bottom aren't spinning the way that we would like. 

    void events::randomizeCups(){
        int heavyCup = rand() % 8;
        long unsigned int cupDistances[] = {0,0,0,0,0,0,0,0,0};
        for(int x = 0; x <= 8; x++){
          if(x == heavyCup){
            cupDistances[x] =  1 + (2 * rand ()) % 10;
          }
          else{
            cupDistances[x] = 2 + (2 * rand ()) % 10;
          }
        }
    
        manager.updateValue(amib2::cup1Location, cupDistances[0]);
        manager.updateValue(amib2::cup2Location, cupDistances[1]);
        manager.updateValue(amib2::cup3Location, cupDistances[2]);
        manager.updateValue(amib2::cup4Location, cupDistances[3]);
        manager.updateValue(amib2::cup5Location, cupDistances[4]);
        manager.updateValue(amib2::cup6Location, cupDistances[5]);
        manager.updateValue(amib3::cup7Location, cupDistances[6]);
        manager.updateValue(amib3::cup8Location, cupDistances[7]);
        manager.updateValue(amib3::cup9Location, cupDistances[8]);
    
        amib2::events::moveCupsToPosition();
        amib3::events::moveCupsToPosition();
      }

> For whatever reason I dont think that the generated values are being passed properly. We need to find a different way to generate the numbers.

##Maze
I also began working on the maze from a different console. Today I finished programming both the hardware and a very simple UI to control the X/Y axes. 

![](https://raw.githubusercontent.com/woakley5/Mechatronics-Log/master/IMG_0082.JPG)
>The maze I am trying to program

![](https://raw.githubusercontent.com/woakley5/Mechatronics-Log/master/IMG_0084.JPG)
>The control system before I implemented the UI with the sliders.