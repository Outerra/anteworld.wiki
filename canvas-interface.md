Canvas interface is used to draw lines, texts, images etc. on screen.

## Getting interface in script
### JavaScript
```js
    this.canvas = this.$query_interface("ot::js::canvas.create", true, true);
```

### Lua
```lua
    self.canvas = query_interface("lua.ot.canvas.create", true, true)
```

## Methods


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void destroy();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Destroy the canvas</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>float2 get_size() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> float2</td>
    <td>Get the size</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_size(const float2& new_size);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>new_size:</strong> new size</td>
    <td></td>
    <td>Set the size</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void load_identity();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Set all transformations to identity</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void translate(float x, float y);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>x:</strong> translation on the x-axis<br><strong>y:</strong> translation on the y-axis</td>
    <td></td>
    <td>Apply 2D translation</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void rotate(float angle);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>angle:</strong> rotation angle in radians (CW)</td>
    <td></td>
    <td>Apply rotation transformation</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void scale(float x, float y);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>x:</strong> scale factor on the x-axis<br><strong>y:</strong> scale factor on the y-axis</td>
    <td></td>
    <td>Apply scale transformation</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_line_params(float width, float smooth_size);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>width:</strong> line width<br><strong>smooth_size:</strong> line smooth size</td>
    <td></td>
    <td>Set line parameters</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void push_state();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Push current state to stack</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void pop_state();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Pop state from stack</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void fill_rect(float x, float y, float w, float h, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>w:</strong> width<br><strong>h:</strong> height<br><strong>color:</strong> rectangle color</td>
    <td></td>
    <td>Draw filled rectangle</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint load_font(const coid::token& path);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>path:</strong> font file path</td>
    <td><strong>return:</strong> uint</td>
    <td>Load a font and return its handle</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>uint load_image(const coid::token& path);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>path:</strong> image file path</td>
    <td><strong>return:</strong> uint</td>
    <td>Load an image and return its handle</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_text(uint font, float x, float y, const coid::token& text, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>font:</strong> font handle<br><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>text:</strong> text to draw<br><strong>color:</strong> text color</td>
    <td></td>
    <td>Draw text</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_text_wh(uint font, float x, float y, float w, float h, ot::anchor anchor, const coid::token& text, ot::color color, ot::color background_color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>font:</strong> font handle<br><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>w:</strong> width<br><strong>h:</strong> height<br><strong>anchor:</strong> anchor flags<br><strong>text:</strong> text to draw<br><strong>color:</strong> text color<br><strong>background_color:</strong> background color</td>
    <td></td>
    <td>Draw text with anchor flags</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_text_ft(const coid::token& font, uint pixel_height, float x, float y, const coid::token& text, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>font:</strong> font handle<br><strong>pixel_height:</strong> font size in pixels<br><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>text:</strong> text to draw<br><strong>color:</strong> text color</td>
    <td></td>
    <td>Draw text with specified font size</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_image(uint image_id, float x, float y, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>image_id:</strong> image handle<br><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>color:</strong> image color</td>
    <td></td>
    <td>Draw an image</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_image_wh(uint image_id, float x, float y, float w, float h, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>image_id:</strong> image handle<br><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>w:</strong> width<br><strong>h:</strong> height<br><strong>color:</strong> image color</td>
    <td></td>
    <td>Draw an image with specified width and height</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_image2(uint image_id, float x, float y, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>image_id:</strong> image handle<br><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>color:</strong> image color</td>
    <td></td>
    <td>Draw an image (variant 2)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_image2_scale(uint image_id, float x, float y, float w, float h, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>image_id:</strong> image handle<br><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>w:</strong> width<br><strong>h:</strong> height<br><strong>color:</strong> image color</td>
    <td></td>
    <td>Draw a scaled image (variant 2)</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_line(float x, float y, float x2, float y2, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>x:</strong> start x position<br><strong>y:</strong> start y position<br><strong>x2:</strong> end x position<br><strong>y2:</strong> end y position<br><strong>color:</strong> line color</td>
    <td></td>
    <td>Draw a 2D line</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void draw_circle(float x, float y, float radius, uint subdivs, ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>x:</strong> x position<br><strong>y:</strong> y position<br><strong>radius:</strong> circle radius<br><strong>subdivs:</strong> subdivisions<br><strong>color:</strong> circle color</td>
    <td></td>
    <td>Draw a 2D circle</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void clear();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>Clear the canvas</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_auto_clear(bool on);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>on:</strong> enable or disable auto clear</td>
    <td></td>
    <td>Enable or disable auto clear each frame</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_screen_offset(const float2& offset);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>offset:</strong> screen offset in pixels</td>
    <td></td>
    <td>Set screen offset</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>

  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_color(ot::color color);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>color:</strong> Global modulation color</td>
    <td></td>
    <td>Set the global modulation color</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>void set_visible(bool e);</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td><strong>e:</strong> Visibility flag</td>
    <td></td>
    <td>Set the visibility</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>bool is_visible() const;</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> bool</td>
    <td>Check if visible</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>


  <tr>
    <td colspan="3">
      <pre lang="cpp"><code>ref&lt;texture_2d&gt; get_rt_texture();</code></pre>
    </td>
  </tr>
  <tr>
    <th width="500">Parameter Description</th>
    <th width="500">Returns</th>
    <th width="500">Description</th>
  </tr>
  <tr>
    <td></td>
    <td><strong>return:</strong> ref<texture_2d></td>
    <td>Get rt texture</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
</table>

