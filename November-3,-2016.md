##Console 6
Today I continued working on Console 6. I attempted to revise the randomization of the weights with a new system that tried updating values in the loop of each Arduino instead of a specific event. Here is a snippet of the code:

    void loop(){
      if(cup1Location.changed && cup2Location.changed && cup3Location.changed && cup4Location.changed && cup5Location.changed && cup6Location.changed){
        weightStepper1.setTargetPositionInRevolutions(cup1Location.value/2.0);
        weightStepper2.setTargetPositionInRevolutions(cup2Location.value/2.0);
        weightStepper3.setTargetPositionInRevolutions(cup3Location.value/2.0);
        weightStepper4.setTargetPositionInRevolutions(cup4Location.value/2.0);
        weightStepper5.setTargetPositionInRevolutions(cup5Location.value/2.0);
        weightStepper6.setTargetPositionInRevolutions(cup6Location.value/2.0);
      }
      int breakTime = millis();
      while(!weightStepper1.motionComplete() || !weightStepper2.motionComplete() || !weightStepper3.motionComplete() || !weightStepper4.motionComplete() || !weightStepper5.motionComplete() || !weightStepper6.motionComplete()){
        weightStepper1.processMovement();
        weightStepper2.processMovement();
        weightStepper3.processMovement();
        weightStepper4.processMovement();
        weightStepper5.processMovement();
        weightStepper6.processMovement();
        if(millis > breakTime + 5000){
          break;
        }
      }
    }
>Loop function for amib2

Ideally, this code should update the stepper position whenever a value change on the master is sensed. In practice, this works the first time however gets messed up in subsequent attempts to randomize the cups. I think I need to implement a way that resets the values after randomizing.