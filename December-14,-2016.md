##Console 6
Today I got 2 tablet mode working on our console. This required a slight change in the master .ino file like this:

    //Original code under setup
    void setup() {
      setupMultiInterfaceBoard();
      manager.setupDebug(STATE_IDLE);
    }

    //New code with Serial3 initialization for slave tablet
    void setup() {
      setupMultiInterfaceBoard();
      manager.setup(STATE_IDLE, &Serial, &Serial3);
    }

What I found is that any tablet::events::~~~~~ event is called from the Arduino, it is sent to both the master and slave tablet simultaneously. I plan to use this by making tablet events that only apply to the slave tablet. These will have a matching hardware event that the master tablet can call. The tablet event will be called immediately, however only the slave table will interpret it. For example, I added some events to transition to an instructions scene. I made a hardware and tablet event called "showDirections." When the user selects a game on the master tablet, it will call the showDirections event on the master AMIB. This will in turn call the tablet showDirections event which will be sent back to both tablets. Only the slave tablet will have an event handler set up for that event so only it will respond. It will respond by transitioning to the appropriate directions scene for the game that the user selected. Here is a link to the repository I set up will all of the slave code for console 6: https://github.com/woakley5/MechUIConsole06Slave