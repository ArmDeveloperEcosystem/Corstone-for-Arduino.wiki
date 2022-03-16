 * AVH EC2 instance that is setup via the [Getting Started with Corstone for Arduino guide](https://github.com/ArmDeveloperEcosystem/Corstone-for-Arduino/wiki/Getting-Started-with-Corstone-for-Arduino).

## Guide

1. VNC into the AVH EC2 instance.
1. Start the Arduino IDE:
   1. `Applications` -> `Development` -> `Arduino IDE`
1. Select the *Arm Corstone-300* board
   1. `Tools` -> `Board: ...` -> `Arduino Corstone Boards` -> `Arm Corstone-300`
1. Open the `Button ` example:
   1. `File` -> `02.Digital` -> `Button`
1. Change the `buttonPin` constant variable value to `SW1`.
1. Change the `ledPin` constant variable value to `LED1`.
1. Click the `Verify` button to compile the sketch.
1. Click the `Upload` button to run the sketch.
   1. This will launch the Corstone-300 Fixed Virtual Platform (FVP)
1. The Corstone-300 FVP will launch, click the blue area of right most virtual switch, the right most virtual LED will turn on, click the blue area of right most virtual switch again to turn the virtual LED off.
1. You can close the Corstone-300 FVP by click on the `X` on the top right corner of the window.