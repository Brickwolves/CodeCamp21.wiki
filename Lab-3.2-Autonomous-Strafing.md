<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/DcMotor_Wiring.png" width=600 height=600></img>
<br>
_It's super important to make sure all your DcMotors have their encoder cords plugged in!_


# Dissecting the Components

When we made a TeleOp, we learned that we could add and subtract `drive`, `strafe`, and `turn` components in order to make our Mecanum robot drive intuitively with our joysticks. An important note, however, is that each DcMotor required a different combination of addition and subtraction in order to move properly. It went a bit like this (I'm ignoring the power parameter we used to regulate how fast we went):

```Java
fr.setPower(drive - strafe - turn);
fl.setPower(drive + strafe + turn);
br.setPower(drive + strafe - turn);
bl.setPower(drive - strafe + turn);
```
Let's think about this another way however. 
<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/StrafeDiagram.PNG" width=300 height=300>
