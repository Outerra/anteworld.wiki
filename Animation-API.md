This page describes how to use current animation API of Outerra.

# Import
Outerra stores animations in custom file format with .anim extension. Such files are created only by Outerra`s own importer. If the FBX file has multiple animation tracks they can be imported all at once, othewise you need to import them one by one.

Note: Not all software can work with multiple animation tracks. For example: 3DS Max can work only with one.

# Load
The animations are represented by interface ot::animation. There are two possible way how to load them:
1) Using the interface creator itself
2) Using the `load_animation` method of the `geomob` interface

The difference between these two approaches is that you need to pass file path to the creator method but the load_animation searches the objdef folder. JavaScript example of the second approach:
```
var _animation;

function init(geomob)
{
  _animation = geomob.load_animation("name.anim", "", 0)
```
Animation loading is asynchronous => they cannot be used immediately. You can check if the loading is done by calling `.is_ready()` and `.is_failed()` on the animation object.

# Usage

Once you have loaded your animation you can apply it to your geomob by first calling `blend_animation` method of geomob's `animation_stack` interface and then calling `animate` method on the geomob himself. JavaScript example:

```
function play_my_animation(geomob, animation, coef)
{
  if (!animation.is_ready())
    return;

  geomob.get_animation_stack().blend_animation(animation, 1, true, coef);
  geomob.animate();
}
```
The coef passed to blend_animation is interpreted as relative and should be from range <0,1). It can be >= than 1. but the integral part is not considered. If you have, for example, animation which starts with frame 0 and ends with frame 30, coef 0.5 will animate the geomob exactly to frame 15 (the middle one) of that animation.

Note: coef 1. does not mean the last frame of the animation (as you might expect). In fact, it will result in the first frame of the animation! If you want the last frame pass coef 0.99999.