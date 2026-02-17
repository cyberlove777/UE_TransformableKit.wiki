# Table Of Content
[General Info About Component](#general-info-about-component) <br>
[Adding Component To Actor](#adding-component-to-actor) <br>
[Choosing necessary transform mode](#choosing-necessary-transform-mode) <br>
[Setting Motion Duration](#setting-motion-duration) <br>
[Setting up spline points and corresponding actor rotation](#setting-up-spline-points-and-corresponding-actor-rotation) <br>


### General Info About Component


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

### Setting up spline points and corresponding actor rotation
To edit transform trajectory, go to Spline Points section and edit spline points. For every point you can setup Actor Local Rotation. It is rotation, that will be applied at actor when it reaches corresponding Spline Point. The rotation between spline points is linear interpolated.  
<p align="left">
<img height="500px" src="https://github.com/cyberlove777/UE_TransformableKit/blob/main/assets/images/general/Spline.gif">
</p>