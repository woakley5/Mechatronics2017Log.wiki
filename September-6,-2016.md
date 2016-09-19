Today we got both the Arm and Motion Machine working on one central power plank.
Each device can be controlled by using individual states in the command prompt. 
We still have bugs where only one event can be in operation at a time, for example the
arm cannot move while the lift is moving a ball up. One operation will execute once 
the current one is finished, however we would like to have multiple events run 
simultaneously.