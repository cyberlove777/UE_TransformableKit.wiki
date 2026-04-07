This page helps to recreate examples from demo project, step by step and covers some additional topics.
> [!NOTE]
> This tutorial focuses on the transformable component, and doesn't show in details how to do basic things such as use triggers, add meshes, etc. 
# Table Of Content

### Pickable object rotating and moving vertically
**Purpose:** This example demonstrates how to create object that rotates along it's axis and moves up and down repeatedly. <br>
1. Create new blueprint class. <br>
2. Add Transformable Component, Static Mesh Component to the Root Node and Box Collision to the Static Mesh Component.
3. Set up mesh for Static Mesh component and trigger's size.
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-components.png">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-viewport.png">
</p>
4. Set up the Transformable component:<br>
4.1 Behavior->Behavior Type = **ELoopReset** (We'll create seamless loop)<br>
4.2 Timings->Motion Duration = **4.0** (Sets the duration in seconds of half loop time for ELoopReset Mode)<br>
4.3 Activation->Auto Activate = **True** (Component will start at Begin Play)<br>
4.4 Spline Points->Point #1 (Not #0): <br>
Location->Z = **20** (Moving Up)<br>
Actor Local Rotation->Y = **180** (Half of loop)<br>
<p align="left">
<img height="200px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/examples/pickable-points-1.png">
</p>
