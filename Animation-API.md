This page describes how to work with animations in Outerra.

# Import
Outerra stores animations in custom file format with .anim extension. Such files are created only by Outerra`s own importer. If a FBX file has multiple takes they can be imported all at once. You can also import them one by one - each from a separate FBX file.

![](https://i.imgur.com/LQ9xPlt.png)

If you are going to import animations for one model from multiple FBX files you just need to move the newly imported .anim files to the actual model folder. Such FBX files, used only for animation import, do not need to contain anything except of bones.

Note: Not all software can work with multiple animation tracks. For example: 3DS Max can work only with one.

# The API
## Loading animations
In code we work with the animations using the `ot::animation` interface. There are two possible ways of loading them:
1) Using the interface creator `get`
2) Using the `load_animation` method of the `geomob` interface

The difference between these two approaches is that you need to pass full file path to the creator method but the `load_animation` searches in the objdef directory of the model you call it for. If the animation file (passed to either of these methods) is not found the returned value is null. JavaScript example of the second approach:
```
var _animation;

function init(geomob)
{
  _animation = geomob.load_animation("name.anim", "", 0);
  if (!_animation) {
    // handle missing animation file
  }
}
```
Animation loading is asynchronous => they cannot be used immediately. You have to check if the loading is done by calling `is_ready()` of the animation. You can also check if there was an error while loading the animation by calling `is_failed()`. If this method returns true the animation will never be ready.

## Playing animations

Once you have loaded your animation you can apply it to your geomob by first calling `blend_animation` method of geomob's `animation_stack` interface and then calling `animate` method on the geomob himself. JavaScript example:

```
function play_my_animation(geomob, animation, coef)
{
  //ensure the animation is loaded before we try to play it
  if (!animation || !animation.is_ready())
    return;

  geomob.get_animation_stack().blend_animation(animation, 1, true, coef);
  geomob.animate();
}
```
The coef passed to blend_animation is relative and should be from range <0,1). It can be >= than 1. but the integral part is not considered.

Note: coef 1.0 does not mean the last frame of the animation (as you might expect). In fact, it will result in the first frame of the animation! If you want the last frame pass coef 0.99999.