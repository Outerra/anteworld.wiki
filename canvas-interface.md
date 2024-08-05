Canvas interface is used to draw lines, texts, images etc. on screen.

| Type   | Name | Parameters | Parameter Description | Returns | Description |
|--------|------|------------|-----------------------|---------|-------------|
| method | **destroy**  | - | - | - | Destroy the canvas |
| method | **get_size** | - | - | **return:** float2  | Get the size |
| method | **set_size** | const float2& **new_size** | **new_size** - new size | - | Set the size |
| method | **load_identity** | - | - | - | Set all transformations to identity |
| method | **translate** | float **x** <br> float **y**  | **x** - translation on the x-axis<br>**y** - translation on the y-axis | - | Apply 2D translation |
| method | **rotate**  | float **angle** | **angle** - rotation angle in radians (CW)  | - | Apply rotation transformation |
| method | **scale** | float **x** <br> float **y** | **x** - scale factor on the x-axis<br>**y** - scale factor on the y-axis | - | Apply scale transformation |
| method | **set_line_params**         | float **width** <br> float **smooth_size** | **width** - line width<br>**smooth_size** - line smooth size | -                        | Set line parameters |
| method | **push_state**  | - | - | - | Push current state to stack |
| method | **pop_state** | - | -  | - | Pop state from stack  |
| method | **fill_rect** | float **x** <br> float **y** <br> float **w** <br> float **h** <br> ot::color **color** | **x** - x position<br>**y** - y position<br>**w** - width<br>**h** - height<br>**color** - rectangle color  | -  | Draw filled rectangle  |
| method | **load_font** | const coid::token& **path**  | **path** - font file path | **return:** uint | Load a font and return its handle |
| method | **load_image**  | const coid::token& **path** | **path** - image file path  | **return:** uint  | Load an image and return its handle |
| method | **draw_text**   | uint **font** <br> float **x** <br> float **y** <br> const coid::token& **text** <br> ot::color **color**  | **font** - font handle<br>**x** - x position<br>**y** - y position<br>**text** - text to draw<br>**color** - text color | - | Draw text |
| method | **draw_text_wh**            | uint **font** <br> float **x** <br> float **y** <br> float **w** <br> float **h** <br> ot::anchor **anchor** <br> const coid::token& **text** <br> ot::color **color** <br> ot::color **background_color** | **font** - font handle<br>**x** - x position<br>**y** - y position<br>**w** - width<br>**h** - height<br>**anchor** - anchor flags<br>**text** - text to draw<br>**color** - text color<br>**background_color** - background color | - | Draw text with anchor flags |
| method | **draw_text_ft**            | const coid::token& **font** <br> uint **pixel_height** <br> float **x** <br> float **y** <br> const coid::token& **text** <br> ot::color **color** | **font** - font handle<br>**pixel_height** - font size in pixels<br>**x** - x position<br>**y** - y position<br>**text** - text to draw<br>**color** - text color | -  | Draw text with specified font size  |
| method | **draw_image** | uint **image_id** <br> float **x** <br> float **y** <br> ot::color **color**  | **image_id** - image handle<br>**x** - x position<br>**y** - y position<br>**color** - image color  | - | Draw an image  |
| method | **draw_image_wh** | uint **image_id** <br> float **x** <br> float **y** <br> float **w** <br> float **h** <br> ot::color **color**  | **image_id** - image handle<br>**x** - x position<br>**y** - y position<br>**w** - width<br>**h** - height<br>**color** - image color | - | Draw an image with specified width and height  |
| method | **draw_image2** | uint **image_id** <br> float **x** <br> float **y** <br> ot::color **color** | **image_id** - image handle<br>**x** - x position<br>**y** - y position<br>**color** - image color | - | Draw an image (variant 2) |
| method | **draw_image2_scale** | uint **image_id** <br> float **x** <br> float **y** <br> float **w** <br> float **h** <br> ot::color **color**  | **image_id** - image handle<br>**x** - x position<br>**y** - y position<br>**w** - width<br>**h** - height<br>**color** - image color | -  | Draw a scaled image (variant 2)  |
| method | **draw_line**  | float **x** <br> float **y** <br> float **x2** <br> float **y2** <br> ot::color **color** | **x** - start x position<br>**y** - start y position<br>**x2** - end x position<br>**y2** - end y position<br>**color** - line color | - | Draw a 2D line   |
| method | **draw_circle**  | float **x** <br> float **y** <br> float **radius** <br> uint **subdivs** <br> ot::color **color**   | **x** - x position<br>**y** - y position<br>**radius** - circle radius<br>**subdivs** - subdivisions<br>**color** - circle color | - | Draw a 2D circle |
| method | **clear** | - | -  | -  | Clear the canvas  |
| method | **set_auto_clear**  | bool **on**  | **on** - enable or disable auto clear  | -  | Enable or disable auto clear each frame |
| method | **set_screen_offset** | const float2& **offset**  | **offset** - screen offset | - | Set the screen offset |
| method | **set_color** | ot::color **color**  | **color** - global modulation color  | - | Set the global modulation color  |
| method | **set_visible**  | bool **e**   | **e** - visibility flag   | -   | Set the visibility   |
| method | **is_visible**  | - | - | **return:** bool   | Check if visible |
| method | **get_rt_texture** | - | - | **return:** ref<texture_2d> | Get rt texture. |