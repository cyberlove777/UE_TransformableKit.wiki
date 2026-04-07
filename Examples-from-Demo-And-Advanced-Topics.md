This page helps to recreate examples from demo project, step by step and covers some additional topics.
> [!NOTE]
> This tutorial focuses on the transformable component, and doesn't show in details how to do basic things such as use triggers, add meshes, etc. 
# Table Of Content
[Pickable object rotating and moving vertically](#pickable-object-rotating-and-moving-vertically) <br>
[Rotating door, interacted by pushing](#rotating-door-interacted-by-pushing) <br>
### Pickable object rotating and moving vertically
**Purpose:** This example demonstrates how to create object that rotates along it's axis and moves up and down repeatedly. <br>
**Topics:** ELoopReset, Seamless loop, Auto start. <br>
1. Create new blueprint class. <br>
2. Add Transformable Component, Static Mesh Component to the Root Node and Box Collision to the Static Mesh Component.
3. Set up mesh for Static Mesh component and trigger's size.
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-components.png">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-viewport.png">
</p>
4. Set up the Transformable component:<br>

| Details Section | Property | Value | Comment |
| --- | --- | :---: | --- |
Behavior |Behavior Type | ELoopReset | Seamless loop will be created |
Timings | Motion Duration | 4.0 | Sets the duration in seconds of half loop time for ELoopReset Mode |
Activation | Auto Activate | True | Component will start at Begin Play |
Selected Points | Point #1->Location->Z | 20 | Moving up |
Selected Points | Point #1->Actor Local Rotation->Y  | 180 | Half of loop |
Selected Points | Point #2[*]->Location->Z  | 180 | Return to the start |
Selected Points | Point #2[*]->Actor Local Rotation->Y  | 360 | Seamless loop |

[*]Add new spline point (#2) by holding ALT, grabbing Z axis and moving mouse down.<br>
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-points-1.png">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-points-2.png">
</p>
5. Add action on player enter trigger (Destroy object).<br><br><br>

### Rotating door, interacted by pushing
**Purpose:** This example demonstrates how to create rotating door can be opened by player push. <br>
**Topics:** EPingPong, Delegates, Transform direction, Stop Transform, Start Transform. <br>
> [!IMPORTANT]
> Pay attention to the pivot location of your mesh, as mesh will rotate around pivot.

> [!NOTE]
> This door is designed to be opened by two directions. Going through this guide you will easy understand how to make it open single side.

1. Create new blueprint class. <br>
2. Add Transformable Component, Static Mesh Component to the Root Node and two Box Collision components <strong>to the Static Mesh Component</strong>.
Add door mesh to Static Mesh Component. Set up (size and location) and name collision boxes as StraightTrigger (one direction) and Reverse (another direction). Let Straight one be further from positive Y Axis.
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/rotdoor-components.png">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/rotdoor-viewport.png">
</p>
3. Set up Transformable component: <br>

| Details Section | Property | Value | Comment |
| --- | --- | :---: | --- |
Behavior |Behavior Type | EPingPong | Use ping pong to move one and another direction |
Timings | Motion Duration | 0.8 | Full time to open the door by pushing, for heavier use higher values |
Timings | Initial Relative Transform Time | 0.5 | We want the door to be closed. 0.0 - opened one direction, 1.0 - opened another direction, and 0.5 - closed |
Selected Points | Point #0->Location | 0 | 0 for X,Y,Z; Door only rotates |
Selected Points | Point #0->Rotation | 0 | Opened for one direction by default |
Selected Points | Point #1->Location->X | 0 | Door only rotates |
Selected Points | Point #1->Rotation->Y | -180 | Opened for another direction |

<p align="left">
<img height="640px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/rotdoor-details.png">
</p>
4. Blueprints<br>
4.1 Stop transform on push end<br>
The idea of this script is to stop door rotating, when player stops pushing door. Call StopTransform function, when player moves out of trigger area.

<p align="left">
<img height="360px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/rotdoor-stop-transform-on-push-end.png">
</p>

4.2 Stop transform when door is fully opened (full loop end and straight transform end).<br>
When player pushes the door to the bitter end (one or another direction), door must stop. Call stop transform on Full Loop End and Straigh Transform End Delegates.
<p align="left">
<img height="360px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/rotdoor-stop-transform-on-loop-end.png">
</p>

4.3 Door activation.<br>
When player pushes door, need to check, if transform direction is right, based on trigger activation (correct it if needed) and Start Transform. 
<p align="left">
<img height="640px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/rotdoor-start-transform.png">
</p>

> [!TIP]
> To make this door open only 0..-90 degrees, set the Point #1->Rotation->Y to -90 and Initial Relative Transform Time to 0.0 (door will be closed at start). You'll also want to change Motion Duration time to 0.4.