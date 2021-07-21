<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/DcMotor_Wiring.png" width=600 height=600></img>
<br>
_It's super important to make sure all your DcMotors have their encoder cords plugged in!_

# Dissecting the Components

Previously we were only able to move forward, backward, and rotate. However this is pretty limited. We know that when we made TeleOps, our robot has a lot more of a range of motion. We learned that we could add and subtract `drive`, `strafe`, and `turn` components in order to make our Mecanum robot drive and strafe intuitively with our joysticks. An important note to remember, however, is that each DcMotor required a different combination of addition and subtraction in order to move properly. It went a bit like this (I'm ignoring the power parameter we used to regulate how fast we went):

```Java
fr.setPower(drive - strafe - turn);
fl.setPower(drive + strafe + turn);
br.setPower(drive + strafe - turn);
bl.setPower(drive - strafe + turn);
```
Let's think about this another way however. What if our robot was instead a point on a coordinate grid. This point could translate (move in straight lines) in the **x** and **y** direction and rotate. Well our `drive` component is a value that changes our robot's **y**, and our `strafe` component is a value that changes our **x**.
<br>
<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/StrafeDiagram.PNG" width=300 height=300>
```Java
// yPow = drive | xPow = strafe | rPow = turn
fr.setPower(yPow - xPow - rPow);
fl.setPower(yPow + xPow + rPow);
br.setPower(yPow + xPow - rPow);
bl.setPower(yPow - xPow + rPow);
```
**So when you think about it, the power components we supply should be proportional to the distances we move in each respective direction.** If our `xPow` is greater than our `yPow`, our robot's distances traveled in the x-direction should be greater than that of the y. If our `xPow` is equal to our `yPow`, we should be moving diagonally, and therefore our x and y distances traveled should be equal. What if we were to dissect these combinations of x, y, and r components to solve for our distances traveled in those respective directions. Well you guys already did this technically. In your `getPosition()` method, you dissected the combinations above to solve for the distance the robot moved in the y direction. Take a look:
```Java
public double getPosition(){
   return (fr.getCurrentPosition() + fl.getCurrentPosition() + br.getCurrentPosition() + bl.getCurrentPosition()) / 4.0;
}
```
Let's substitute as a proof of concept. _(Note: This is just pseudocode)_
```Java
frDist = yDist - xDist  - rDist
flDist = yDist + xDist  + rDist
brDist = yDist + xDist  - rDist
blDist = yDist - xDist  + rDist

// What are we effectively doing by adding all these motor distances together?
// The xDist components all cancel out, and so do the rDist components.
  (yDist - xDist  - rDist)
  (yDist + xDist  + rDist)
  (yDist + xDist  - rDist)
+ (yDist - xDist  + rDist)
__________________________
=  yDist x 4

// All that is left to do is divide by 4.0 in order to calculate our robot's distance traveled in the y-direction.
// This all comes together in your getPosition() method as...
(frDist + flDist + brDist + blDist) / 4.0;
```
Cool, right? Now let's solve for the robot's distance traveled in the x-direction. The final equation will look a lot like the way you solved for the y-distance. This is because we need to get the `yDist` and `rDist` values to cancel out! Let's bite this problem in pieces by first trying to cancel out the `yDist` components. If you want to pause and try some algebra for yourself, go for it!
<br><br><br><br><br><br>
### Solution (Get ready for a whole buncha math):

We want to solve for `xDist`, so we need to use some primetime algebra skills and eliminate our `yDist` and `rDist` values.
```Java
frDist = yDist - xDist  - rDist
flDist = yDist + xDist  + rDist
brDist = yDist + xDist  - rDist
blDist = yDist - xDist  + rDist

// Let's use these four equations and first solve for `yDist`:

frDist = yDist - xDist - rDist      flDist = yDist + xDist + rDist      brDist = yDist + xDist - rDist      flDist = yDist - xDist + rDist
               + xDist + rDist                     - xDist - rDist                     - xDist + rDist                     + xDist - rDist
______________________________      ______________________________      ______________________________      ______________________________
frDist + xDist + rDist = yDist      flDist - xDist - rDist = yDist      brDist - xDist + rDist = yDist      blDist + xDist - rDist = yDist
```
Now we can technically set all these equations equal to one another since `yDist` should be the same for all motors.
Let's do this in pairs. If we start to solve for `rDist` we'll get to a point where our resulting equations are equal to each other.
<br>
_Note: A single slash "/" means divide and an asterisk "*" means to multiply_

```Java
frDist + xDist + rDist = flDist - xDist - rDist         brDist - xDist + rDist = blDist + xDist - rDist         
-frDist - xDist                         + rDist         -brDist + xDist                         + rDist         
_______________________________________________         _______________________________________________         
(2 * rDist) = flDist - frDist - (2 * xDist)             (2 * rDist) = blDist - brDist + (2 * xDist)         

```
Finally, we have boiled it down to two equations. Let's set these equal to each other, to remove `rDist`. Then solve for x!
```Java
flDist - frDist - (2 * xDist) = blDist - brDist + (2 * xDist)
                + (2 * xDist)   -blDist + brDist
_____________________________________________________________
flDist - frDist - blDist + brDist = 4 * xDist

// Finally we can solve for xDist by dividing by 4 on each side
(flDist - frDist - blDist + brDist) / 4 = xDist
```

And voila this is our `xDist` equation. Ready for the `rDist` equation?
Just joking. We tried that already, it doesn't have much practical use for autos so we won't use it.
Let's update our Mecanum class's `getPosition()` method with the new `yDist` and `xDist` equations.

### Updating `getPosition()`
Our `getPosition()` method should do the following:
* take no parameters
* use the equations above to calculate and store the robot's y-distance traveled in a double called `yDist`
* use the equations above to calculate and store the robot's x-distance traveled in a double called `xDist`
* return a Point of `(xDist, yDist)` (use the org.opencv.core version)

_Remember: Use the DcMotor's _`getCurrentPosition()`_ method to get a motor's current distance traveled._

<br></br>
It should look a little something like this:
```Java
public Point getPosition(){
   double yDist = (fr.getCurrentPosition() + fl.getCurrentPosition() + br.getCurrentPosition() + bl.getCurrentPosition()) / 4.0;
   double xDist = (fl.getCurrentPosition() - fr.getCurrentPosition() + br.getCurrentPosition() - bl.getCurrentPosition()) / 4.0;
   return new Point(xDist, yDist);
}
```

## Writing the Strafe Method
Now it's important to remember we'll be using a **Linear OpMode**. If you navigate to your Lab3 folder and open up LinearTeleOp, you'll find it has three methods: `initialize()`, `BREAKPOINT()`, `runOpMode()`. Technically a LinearOpMode only has the `runOpMode()` method, but we added in the other two to help you out.
<br></br>






