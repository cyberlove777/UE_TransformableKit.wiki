This page helps to recreate examples from demo project, step by step and covers some additional topics.
> [!NOTE]
> This tutorial focuses on the transformable component, and doesn't show in details how to do basic things such as use triggers, add meshes, etc. 

> [!IMPORTANT]
> If nothing is specified for the property, the value must be default. For example, if it is pointed for Spline Point #1->Location->Z and there is no info abount Spline Point#0, the Point#0 remains default (same value as object created), and for Point #1 only Z Location is changed.

> [!TIP]
> This example demonstrates the simplest possible concepts to convey on how to use transformable kit plugin, and it's not perfomance or optimization orientated. You may want to reconsider some blueprint code solutions for better perfomance and shipping builds, or even use Unreal C++ directly. 

# Table Of Content
[Pickable object rotating and moving vertically](#pickable-object-rotating-and-moving-vertically) <br>
[Rotating door, interacted by pushing](#rotating-door-interacted-by-pushing) <br>
[Floor button](#floor-button) <br>
[Vertical door, connected to floor button](#vertical-door-connected-to-floor-button) <br>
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
| --- | --- | --- | --- |
Behavior |Behavior Type | ELoopReset | Seamless loop will be created |
Timings | Motion Duration | 4.0 | Sets the duration in seconds of half loop time for ELoopReset Mode |
Activation | Auto Activate | True | Component will start at Begin Play |
Selected Points | Point #1->Location->X | 0| Reset value|
Selected Points | Point #1->Location->Z | 20 | Moving up |
Selected Points | Point #1->Actor Local Rotation->Y  | 180 | Half of loop |
Selected Points | Point #2[*]->Location->Z  | 180 | Return to the start|
Selected Points | Point #2->Actor Local Rotation->Y  | 360 | Seamless loop |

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
| --- | --- | --- | --- |
Behavior |Behavior Type | EPingPong | Use ping pong to move one and another direction |
Timings | Motion Duration | 0.8 | Full time to open the door by pushing, for heavier use higher values |
Timings | Initial Relative Transform Time | 0.5 | We want the door to be closed. 0.0 - opened one direction, 1.0 - opened another direction, and 0.5 - closed |
Selected Points | Point #1->Location->X | 0| Reset value|
Selected Points | Point #1->Rotation->Y | -180 | Fully opened for another direction |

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

### Floor button
**Purpose:** This example demonstrates how to create floor button, supposed to interact with player and other physics objects. <br>
**Topics:** EPingPong, Delegates, Transform direction, Stop Transform, Transform State, Ignored components, Action Points. <br>

1. Create new blueprint class. <br>
2. Add Transformable Component, two Static Mesh Components (name it ButtonBase and ButtonMovable) to the Root Node and one Box Collision component <strong>to the Static Mesh Component Button Movable</strong>. Make it thin and appear over a button a bit. Box collision (trigger) must be the child of ButtonMovable to move with button on interaction. <br>
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/floorbutton-components.png">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/floorbutton-viewport.png">
</p>
3. Set up Transformable component: <br>

| Details Section | Property | Value | Comment |
| --- | --- | --- | --- |
Behavior |Behavior Type | EPingPong | Use ping pong to move up and down |
Behavior |Ignored Component Refs | Add Element 0 -> ButtonBase | Add ButtonBase name to ignored components, as it don't have to move |
Behavior |Action Points | Add Element 0<br>Action Relative Time = 0.0 <br>Is OneShot = False | Add ActionPoint to auto stop when button is on edge up pos |
Behavior |Action Points | Add Element 1<br>Action Relative Time = 1.0 <br>Is OneShot = False | Add ActionPoint to auto stop when button is on edge down pos |
Timings | Motion Duration | 2.0 | Full time to move up or down |
Selected Points | Point #1->Location->X | 0| Reset value|
Selected Points | Point #1->Location->Z | -20 | Move down on pressed |

4. Blueprints<br>
4.1 Stop button at edge positions, connecting to Action Points Delegate. <br>
<p align="left">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/floorbutton-on-action.png">
</p>
4.2 Add Integer variable ObjectsOnButton with default value = 0. <br>
4.3 Add function to check if actor can affect button. Name it "Can Affect Button". <br>
<p align="left">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/floorbutton-can-affect.png">
</p>

> [!NOTE]
> There are two objects to interact with button in this example. If you deal with a bunch of objects to interact with button, use another way, for example, Blueprint Interfaces and check, Does object Implement Interface.

4.4 Process Actor Begin Overlap. <br>
The idea is to check, what value ObjectsOnButton has, and if there were no objects on button, and we added one, we should activate transform. We have to consider, that button can be either on it's default upper position (it means it doesn't move or Enabled = false) or returning to default position (moves, Enabled = true). At the end, we have to increase the number of Objects On Button in any case.
<p align="left">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/floorbutton-on-begin-overlap.png">
</p>

4.5 Process Actor End Overlap<br>
Let's decrease number of objects on button and check if it's value is 0. If so, we should activate moving to default position. Consider the current button state (disabled and at lower position or enabled and returning to upper position).
<p align="left">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/floorbutton-on-end-overlap.png">
</p>

### Vertical door, connected to floor button
**Purpose:** This example demonstrates how to create vertival door, which transform is based on another object's transform. <br>
**Topics:** EParametric, Manual Transform Control, Auto start. <br>
1. Create new blueprint class. <br>
2. Add Transformable Component and one Static Mesh Components to the Root Node. It's also possible to set Static Mesh Component as the Root Component. <br>
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/verticaldoor_components.png">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/floorbutton-viewport.png">
</p>
3. Set up Transformable component: <br>

| Details Section | Property | Value | Comment |
| --- | --- | --- | --- |
Behavior |Behavior Type | EParametric | This transform follows floor button transform |
Selected Points | Point #1->Location->X | 0| Reset value|
Selected Points | Point #1->Location->Z | 360| Move up on button pressed |
Activation | Auto Activate | True | Component will start following for reference at BeginPlay |

4. Blueprints:<br>
4.1 Add Object Reference Variable of class Actor and Name it OriginTransformableOwner. Make it visible (public) from level editor. This is the reference to the floor button, as we have to track it's transform.<br>
4.2 Save Transformable Component of the Floor Button to reference: Get Component By Class Output -> Promote to Variable. Name it TransformableToFollow.
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/verticaldoor_save_ref.png">
</p>
4.3 Add float Variable and name it MasterProgress. It will hold current Transform Progress of reference. <br>
4.4 Update Tick. Don't forget to compare floats properly.
<p align="left">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/verticaldoor_tick2.png">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/common-floats-eq.png">
</p>

