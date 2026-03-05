# Setup
To set up, here is the code
```js
import {startup, BeforeAndAfter} from 'js/mediaviewer.js';
startup(); //Loads up the library

 /**
   * Creates a before/after image comparison viewer
   * @param {String} container
   * @param {{
   *   before: string,
   *   after: string,
   *   orientation: 'horizontal'|'vertical',
   *   start?: number,                 // 0..100 (percent); default 50
   *   handle?: boolean,               // show handle; default true
   *   handleStyle?: {                 // optional handle theming
   *     backgroundColor?: string,     // line color
   *     width?: string,               // line thickness, e.g. '2px'
   *     knobSize?: string,            // e.g. '28px'
   *     iconColor?: string            // icon color inside knob
   *   }
   * }} config
   * @param {{}} styles  // extra CSS variables -> --before-after-*
   */
new BeforeAndAfter('.demo', {
// configurations
},
{
// CSS Before and After variables
});
```

# Configurations
| Label | Type | Values | Default | Description | Required |
| ----- | ---- | ------ | ------- | ----------- | -------- |
| before | string |  | `''` | Sets the before image side | :heavy_check_mark: |
| after | string | any  | `''` | Sets the after image side | :heavy_check_mark: |
| orientation | string | `horizontal`, `vertical` | `horizontal` | Changes sliding orientation | :heavy_multiplication_x: |
| handle | Boolean | `true`, `false` | true | Displays the handles | :heavy_multiplication_x: |

# Styles
| Variable | Name | Values | Default | Description |
| -------- | ---- | ------ | ------- | ----------- |
| `--before-after-bar-width` | bar-width | size | `2px` | Changes the bar width |
| `--before-after-handle-bg` | handle-bg | Color | `#fff` | Handle background |
| `--before-after-knob-size` | knob-size | size | `28px` | Knob size |
| `--before-after-pos` | pos | position | `50%` | bar default position |


# HTML
To operate in HTML, use the following code

```html
<!--Replace ... with any of the valid configurations-->
<div media-before-after before="..." after="..." ...></div>
<script src="autoloader.js" type="module"></script>
```
