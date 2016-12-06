# [XboxController.java](https://github.com/FRC3571/2016TestBot/blob/master/src/org/usfirst/frc/team3571/robot/utilities/XboxController.java)
This class has been designed to make the implementation of an Xbox controller into the robot code simple and easy.
### Features
* All **Buttons** and **Axis** are mapped to their respectable names
* All **Buttons** contain multiple state values
 * **Current** is the value of the button for this run
 * **Previous** is the value of the button for previous run
 * **ChangedDown** if the button has beet pressed this run
 * **ChangedUp** if the button has beet released this run
* All **Buttons** are able to run **commands**
* Remapped **Dpad** into its corresponding **up**, **down**, **left**, and **right** values while also keeping the **angle** value
* **Triggers** contain a **combined** value (Right - Left)
* All **Axis** have dead zones which are off by default
* All Buttons and Axis are classes therefore they support pass by reference

***

### Warning
As of now the class gets new values only when `refresh()` is called

***

### Constructors
These initialize the class and can be used like in the couple following examples

```Java
XboxController driver = new XboxController(0);
XboxController operator = new XboxController(1, 0.25)
XboxController operator2 = new XboxController(2, 0.25, 0.25)
```
`XboxController(int port);`<br/>
This is the simplest constructor which disables the deadzones and only requires the port number of the controller

`XboxController(int port, double deadZone)` <br/>
`XboxController(int port, double leftDeadZone, double rightDeadZone)` <br/>
These are the same as the first one except these initializers also initialize the deadzones of both of the sticks on the controller

***

### Public Objects
These are user usable objects <br/>
Examples:
```Java
if (!driver.Buttons.B.Current) //Here the drivers B button is used to stop everithing
{
	drive.arcadeDrive(driver.LeftStick.Y, driver.LeftStick.X);
	elevator.set(operator.Trigers.Combined);
}
else {
	drive.stopMotors();
	elevator.stopMotor();
}
```
* `public Axis LeftStick`
* `public Axis RightStick`
* `public triggers Triggers`
* `public ButtonRemap Buttons` <br/>
Container for the 10 buttons on the controller
* `public POV DPad` <br/>
The Direction Pad

***

###  Public Methods
These are used to make the class do something <br/>
Example: 
```Java
if (operator.Triggers.Combined != 0){ //Physical feedback for the operator
	operator.vibrate(RumbleType.Combined, 1);
}
else{
	operator.vibrate(RumbleType.Combined, 0);
}
```
* `public void vibrate(RumbleType type,double value)` <br/>
Sends values to the controllers rumble motors but only accepts values between 0 and 1 <br/>
Ex: `driver.vibrate(RumbleType.Left, 0.5);`
* `public double getRawAxis(int i)` <br/>
returns the double value
* `public double getMagnitude(StickSides stick)` <br/>
Gets the magnitude of the Stick
* `public void setDeadZones(double leftStick, double rightStick)` <br/>
Sets the deadzones of the sticks
* `public boolean getRawButton(int i)` <br/>
Returns the boolean value of the button spesified
* `public Button[] getButtonArray()` <br/>
Returns the array of the first 10 buttons
* `public int getButtonCount()` <br/>
Gets the total number of buttons that the controller has
* `public void refresh()` <br/>
**Needs to run once per run** <br/>
refreshes the values in the entire class and applies dead zone correction onto both sticks

***

### Sub Classes
These are used to construct the Object 
* **Axis** 
  * `public double X`
  * `public double Y`
  * `double deadZone` <br/>
The next are hidden
  * `void applyDeadzone()`
  * `void set()` 
* **Button** 
  * `public boolean current`
  * `public boolean last`
  * `public boolean changedDown`
  * `public boolean changedUp`
  * `public void runCommand(Command command,CommandState state)` <br/>
  Sets up a command to run on a certain event) <br/>
  **Ex:** `driver.Buttons.A.runCommand(command, CommandState.WhilePressed);`
* **POV** 
  * `public boolean Up`
  * `public boolean Down`
  * `public boolean Left`
  * `public boolean Right`
  * `public int degrees`
* **triggers** 
  * `public double Right`
  * `public double Left`
  * `public double Combined`
  * `public Axis getAxis(Sides x, Sides y)` <br/>
  This is used to remap the triggers to the Axis class
* **ButtonRemap** <br/>
Used only to remap an array of buttons onto their respectable names <br/>
Use **Buttons** which is an instance of this class and do not touch ButtonRemap

***

### Containers
Hold constants
* **CommandState** 
  * WhenPressed
  * Toggle
  * WhilePressed
  * WhileNotPressed
  * Cancel
* **Sides** 
  * Left
  * Right
  * Combined
* **StickSides**
  * Left
  * Right
* **ButtonNumbers** <br/>
Contains the **id number** for each of the buttons