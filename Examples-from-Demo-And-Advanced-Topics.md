This page helps to recreate examples from demo project, step by step and covers some additional topics.
> [!NOTE]
> This tutorial focuses on the transformable component, and doesn't show in details how to do basic things such as use triggers, add meshes, etc. 
# Table Of Content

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
4.1 Behavior->Behavior Type = <strong>ELoopReset</strong> (We'll create seamless loop).<br>
4.2 Timings->Motion Duration = <strong>4.0</strong> (Sets the duration in seconds of half loop time for ELoopReset Mode).<br>
4.3 Activation->Auto Activate = <strong>True</strong> (Component will start at Begin Play).<br>
4.4 Add new spline point (#2) by holding ALT, grabbing Z axis and moving mouse down.<br>
4.4 Spline Points->Point #1 (<strong>Not #0</strong>): <br>
Location->Z = <strong>20</strong> (Moving Up)<br>
Actor Local Rotation->Y = <strong>180</strong> (Half of loop)<br>
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-points-1.png">
</p>
4.4 Spline Points->Point #2: <br>
Location->Z = <strong>0</strong> (Return to the start)<br>
Actor Local Rotation->Y = <strong>360</strong> (Seamless rotation loop)<br>
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-points-2.png">
</p>
5. Add action on player enter trigger (Destroy object).<br><br><br>

### Rotating door
**Purpose:** This example demonstrates how to create rotating door can be opened by player push. <br>
**Topics:** EPingPong, Delegates, Transform direction, Stop Transform, Start Transform. <br>
1. Create new blueprint class. <br>
2. Add Transformable Component, Static Mesh Component to the Root Node and two Box Collision components to the Static Mesh Component.
Add door mesh to Static Mesh Component. Name collision boxes as Straight (when door opens) and Reverse (closes). Let Straight one be further of positive Y Axis.
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/rotdoor-viewport.png">
</p>
