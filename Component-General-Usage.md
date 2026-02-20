This page contains basic information about Transformable Kit UE Plugin (Transformable Component) principles, properties, blueprints and usage.
# Table Of Content
[General Info About Component](#general-info-about-component) <br>
[Adding Component To Actor](#adding-component-to-actor) <br>
[Choosing necessary transform mode](#choosing-necessary-transform-mode) <br>
[Setting Motion Duration](#setting-motion-duration) <br>
[Setting up spline points and corresponding actor rotation](#setting-up-spline-points-and-corresponding-actor-rotation) <br>
[Setting up non linear (by speed) transform](#setting-up-non-linear-transform) <br>
[Ignored components](#ignored-components) <br>
[Auto pauses](#auto-pauses) <br>
[Action Points](#action-points) <br>
[Sweep and physics settings](#sweep-and-physics-settings) <br>
[Delegates](#delegates)<br>
[Other Settings](#other-settings) <br>
[Blueprint Properties And Functions](#blueprint-properties-and-functions) <br>

### General Info About Component
1. Actor, [component attached to](#adding-component-to-actor), [moves along spline trajectory](#setting-up-spline-points-and-corresponding-actor-rotation), from first spline point to last (ordered by input keys).<br>
2. There are 5 different [behaviours](#choosing-necessary-transform-mode) (modes) of transform.
2. [Actor rotation](#setting-up-spline-points-and-corresponding-actor-rotation) can be set at every spline point. Rotations are interpolated between points.<br>
3. Transform motion is linear (by default). To set transform non-linear, [use float curves](#setting-up-non-linear-transform).<br>
4. Motion doesn't auto start (by default). Auto start [can be set by settings](#other-settings).<br>
5. During transform, component itself doesn't transform against World (but transforms against owning Actor). <br>
6. Ignored components of owning Actor (that won't transform in World) [can be set](#ignored-components). <br>
5. Auto pauses after key points (half/full loop end and others) [can be set](#auto-pauses). Dynamic pauses can be set using blueprints. <br>
6. There is [powerfull delegates system](#delegates) to bind your actions to key events (half/full loop end, pause end and others). <br>
7. There is Action Point System. [You can set Action Point](#action-points) at any place along spline and bind action, when point is reached by Actor. <br>

### Adding Component To Actor

To use Transformable Component, first of all add it to the Actor you are editing.
It is prefered to use Blueprint Editor, but is also possible to add component to actor in scene.
<p align="left">
<img src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/general/AddComponent.gif">
</p>

> [!IMPORTANT]
> Transformable Component must not be the Root Component of the Actor. It should be child element of another Root Component.

### Choosing necessary transform mode
There are 5 modes to use. 
1. One Shot Mode is for one time transforms
2. One Shot Reverse is for one time forward + backward transform
3. Loop Reset is for Looped forward transform
4. Ping Pong is for Looped forward + backward transform
5. Parametric mode is for transform based on another one.
<p align="left">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/general/Modes.gif">
<img height="300px" src="https://raw.githubusercontent.com/cyberlove777/UE_TransformableKit/refs/heads/main/assets/images/general/Param.gif">
</p>

To select mode, open Blueprint that contains Transformable Component, and go to Details Panel. Go to section "Behaviour" -> Property "Behaviour Type" and select necessary transform mode.
<p align="left">
<img height="300px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/ModesSelectionCompressed.gif">
</p>

### Setting Motion Duration
Motion Duration is time, which takes to perform full straight (or backwards) transform, i.e. to perform transform from first spline point to last one (or from last one to first).<br><br>
One Shot mode takes Motion Duration time to perform full straight transform. <br>
One Shot Reverse takes Motion Duration time to perform full straight transform, and one more Motion Duration time to perform backwards transform. <br>
Loop Reset takes Motion Duration time to perform full straight transform. Loop time is Motion Duration time.<br>
Ping Pong takes Motion Duration time to perform full straight transform, and one more Motion Duration time to perform backwards transform. Loop time is double Motion Duration time.<br><br>
To change Motion Duration select Transformable Component, go to Details Panel to Timings Section and set value.
> [!WARNING]
> Do not change Duration property of Spline directly, especially at runtime. Set Motion Duration Property in editor or using blueprints.

### Setting up spline points and corresponding actor rotation
To edit transform trajectory, go to Spline Points section and edit spline points. For every point you can setup Actor Local Rotation. It is rotation, that will be applied at actor when it reaches corresponding Spline Point. Actor rotation between spline points is linear interpolated.  
<p align="left">
<img height="500px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/Spline.gif">
</p>
It is also possible to create seamless closed loop trajectory for Loop Reset Mode. In this case, last point should have the same location as the first. But Actor Rotation Values can be not exactly the same, but can have values = Angle_of_Point0 ±360 * k, k ∈ Z , and the loop will be seamless.
<p align="left">
<img height="500px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/SeamlessLoop.gif">
</p>

### Setting up non linear transform
To create non linear transform, create a float curve asset and setup it. Float curve represents X as Relative Motion Duration Time, any Y as Transform Progress. Relative Motion Duration Time and Transform Progress values are limited: [0; 1] (0 for Relative Motion Duration Time represents 0.0 seconds and 1.0 is Motion Duration in seconds; Transform Progress is relative by itself: when Actor is at first spline point, progress is 0.0, and when Actor is at last point, Progress is 1.0.). Thus, the first point of float curve should be (0;0) and last point should be (1;1).
<p align="left">
<img height="400px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/FloatCurve2.png">
</p>
To set a curve, select Transformable Component, go to "Behaviour" -> "Parametric Curve" and select your asset. Example result:
<p align="left">
<img height="400px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/CurveBasedLoop.gif">
</p>

### Ignored components
If Actor has components, that won't have to be transformed, use Ignored Components Property. Select Transformable Component, go to "Behaviour" and add new element to "Ignored Components Refs" array. Enter the name of component, as it is written in Components Panel.
<p align="left">
<img height="400px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/Ignored.png">
</p>

### Auto pauses
Auto pauses can be set for some modes.
Auto pause settings can be found in such way: select Transformable Component -> Go to "Timings" Section. <br><br>
One Shot and Parametric modes don't support auto pauses.<br>
One Shot Reverse mode supports pause before reverse transform. You can edit property "Pause Before Reverse Duration" and set time of pause in seconds.<br>
Loop Reset mode supports pause before next loop. You can edit property "Pause Before Next Loop Duration" and set time of pause in seconds.<br>
Ping Pong mode supports both of those pauses. <br><br>
Pauses will be triggered when Actor reaches the condition. As pause time exhausted, the transform continues.

### Action Points
Action Points are array of points along spline, which broadcasts delegate as Actor reaches one from one or another side. You can add Action Point: select Transformable Component and go to "Behaviour" seсtion -> Action Points. Add new one and change property "Action Relative Time" from 0.0 (Spline start) to 1.0 (Spline end). Action point will be visualized red at spline. For each Action point you can set is it one shot or not. If point is oneshot, it will work only once.
Action Point is struct, which contains fields: float ActionRelativeTime, bool IsOneshot, bool IsActive. IsActive turns false for one shot points after activation.
<p align="left">
<img height="600px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/ActionPointVis2.png">
</p>

### Sweep and physics settings
You can set Sweep Property to true, for blocking collisions. Go to "Behaviour" Section -> Sweep Property -> enable checkbox. In this case, root component will interact with world. Be sure your root component is set up for blocking collisions.<br><br>
There is also a special delegate OnHit - which broadcasts when hit occurs, and Transform stops. To enable, go to "Behaviour" Section -> "Stop On Hit Something" -> enable checkbox. <br><br>
You can set physics teleport settings - for example to save inertia and speed of Actor, moving along Spline. To edit this, go to go to "Behaviour" Section -> "Teleport Type" and select option you need.
<p align="left">
<img height="150px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/Sweep.png">
</p>

### Delegates
There are a couple delegates for different modes:
1. OnStopTransform invoked when transform finishes (One Shot and One Shot Reverse modes). <br>
2. OnEndStraight invoked when straight part of transform is finished (One Shot Reverse and Ping Pong modes). <br>
3. OnEndLoop invoked when transform loop is finished (Loop Reset and Ping Pong modes). <br>
4. OnEndPause invoked when pause time is exausted (works also when pause time was set by BP function in runtime) - all modes except Parametric. <br>
5. OnActionPointReached invoked when Actor reaches active Action Point from one or another side. Point must be active (for oneshot Action Points it will be called once) - all modes except Parametric. <br>
6. OnHit invoked when root element of actor hits something during transform, and transform stops. Sweep setting must be true and "Stop On Hit Something" property must be true. 

### Other Settings
1. Auto Start option allows to start transform at Begin Play. To enable, go to "Activation" Section -> enable "Auto Start" checkbox.
2. Draw Debug Editor enables spline trajectory, spline points and Action Points (only active) drawing in editor. To enable, go to "Behaviour" section, enable "Draw Debug Path Editor".
3. Initial Relative Transform Time is property to set custom start position at spline. Let's assume 0.0 is start of spline, 1.0 - end of spline, then values between 0.0 and 1.0 represents some point at spline. Setting this property such a value changes Actor start point. For example, if Motion Duration is 10.0s, and Initial Relative Transform Time = 0.5, start point corresponds center of spline (by length). To use it, go to "Timings" section and set property value.

### Blueprint Properties And Functions
1. Properties - available getters and setters

| Property type | Property Name | Description | Can be changed at runtime? |
| --- | --- | --- | :---: |
`Enum` | `BehaviorType` | Transformable [mode](#choosing-necessary-transform-mode) | Yes[*] |
`bool` | `Sweep` | [Enable](#sweep-and-physics-settings) blocking collision for root element | Yes |
`Enum` | `TeleportType` | Physics [teleport type](#sweep-and-physics-settings) for transform | Yes |
`bool` | `StopOnHitSomething` | [Stop and broadcast delegate](#sweep-and-physics-settings) on blocking collision | Yes |
`FloatCurve` | `ParametricCurve` | [Float curve](#setting-up-non-linear-transform) for non-linear transforms | Yes[**] |
`bool` | `DrawDebugPathEditor` | [Draw](#other-settings) spline trajectory, spline and action points | No[***] |
`float` | `MotionDuration` | [Time](#setting-motion-duration) straight transform takes | Yes |
`float` | `PauseBeforeReverseDuration` | [Pause](#auto-pauses) before reverse duration | Yes |
`float` | `PauseBeforeNextLoopDuration` | [Pause](#auto-pauses) before next loop duration | Yes |
`struct[]` | `ActionPoints` | Array of structs, contains info about [Action Points](#action-points) | Yes |
`float` | `InitialRelativeTransformTime` | Relative time, [to change start](#other-settings) point at spline | No |
`ComponentRef[]` | `IgnoredComponentsRefs` | Array of Actor components, [that won't participate in transform](#ignored-components) | No |
`Rotator[]` | `ActorRotationPoints` | Array of Rotators, [corresponding actor rotation](#setting-up-spline-points-and-corresponding-actor-rotation) at spline points | Yes |

[ * ]: Setting mode to Loop Reset with Action Point Relative Time = 0.0 won't work, use 1.0 instead. <br>
[ ** ]: May produce jitter effect at change frame, depending on curve.<br>
[ *** ]: Spline trajectory is drawn in Begin Play. Action Points are drawn at every frame.<br>

2. Blueprint functions

| Return value type | Function name | Parameters | Comment |
| :---: | --- | --- | --- |
`void` | `DrawDebugSpline` | `bool DrawSpline = true` <br> `bool DrawActionPoints = true` <br>  `bool PersistentLines = false` <br> `float LifeTime = 0.f` <br> `uint8 DepthPriority = 0` <br>  `float Thickness = 3.5f` | Debug function to draw spline and Action Points. Doesn't work at Shipping mode. |
`void` | `StartTransform` | - | Starts transform |
`void` | `StopTransform` | - | Stops transform |
`void` | `ResetTransform` | - | Resets transform as it was at Begin Play |
`void` | `ToggleDirectionTransform` | - | Changes the direction of transform (Straight -> Reverse, Reverse -> Straight) |
`void` | `SetTransformDirection` | `bool bIsStraight` - new transform is straight (true) or reversed (false) | Sets the direction by boolean value |
`void` | `SetTransformTime` | `double NewTime` - new value for Transform Time[*] <br> `bool IsRelative = false` - if this value is relative (i.e. ∈ [0;1], the absolute value will be calculated as Motion Duration * RelativeValue) | Sets new Transform Time [*] Value |
`float` | `GetTransformTime` | `bool IsRelative = false` - if return value relative (true) or absolute (false) | returns current Transform Time[*] Value |
`double` | `GetTransformProgress` | - | returns current Transform Progress[**] |
`float` | `GetPauseTime` | - | returns remaining pause time, or 0.0 if there is no pause at the moment |
`void` | `SetPauseTime` | `float NewPauseTime` - new pause time | Sets pause time, pauses transform immediately |
`bool` | `IsEnabled` | - | If component is enabled |
`bool` | `IsStraightTransform` | - | returns true, if transform is straight, false otherwise |

[ * ]: Transform Time shows absolute progress of transform against Motion Duration Time. Thus, relative value is 0.0 at beginning of the spline, and 1.0 at the end of the spline. Transform Time is always linear! <br>
[ ** ]: Transform Progress is relative transform progress considering float curve, if curve is set - Transform Progress may be non linear againts relative transform time. If float curve is not set, Transform Progress equals relative transform time. If float curve is set, X is relative Transform Time and Y is Transform Progress.<br>