Welcome to Synchronous Tasks!
<br></br>
You can strafe, you can turn, you can move a servo! But you can't do them at the same time... Autonomous periods are only 30 seconds. Certainly not enough time to be strafing, turning, and then stopping just to raise the bulldozer. When we do autos, we want to be able to lift our bulldozer, WHILE moving at the same time! 
<br></br>
<br></br>
Well, we have one solution here: we can create two different strafe methods. One that strafes while setting the bulldozer to UP, and another that strafes while setting the bulldozer to DOWN. We can call them strafeBullDozerUp() and strafeBullDozerDown(). But say you have multiple pieces of hardware that you want to control while strafing. For example, let's say we have an arm and a claw. Okay, well we can create new strafe methods for setting the claw and arm to their respective positions. We'll call them strafeArmUpClawOpen(), strafeArmUpClawClose(), strafeArmDownClawOpen()... oh wait a sec. We now have like 8 different methods... Making new methods is not feasible whatsoever. We want to have a single strafe method, that executes a customizable task when it runs. Well, meet Java Interfaces.

## Interfaces
**A Java interface is basically an outline for a class.** For example, if a car company is designing their cars, they know automatically every car needs to drive. They can create an interface, that outlines what methods every `Vehicle` needs to be able to do. They have a blueprint for their blueprints basically.