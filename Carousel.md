# Setup
To set up, here is the code
```js
import {startup, Carousel} from 'js/es6/mediaviewer.js';
startup(); //Loads up the library

/**
 * Creates a carousel
 * @param {String} container Container to create the carousel in
 * @param {{speed: number, interval: number, autoplay: boolean, loop: boolean, slides: string[], start: number, controls: boolean, indicator: boolean, transition: 'slide'|'fade'|'none'}} config Carousel configuration
 * @param {{}} styles Carousel styles 
 * @param {boolean} [trigger=true] Active the event
 */
new Carousel('.demo', {
// configurations
},
{
// CSS Carousel variables
});
```

# Configurations
| Label | Type | Values | Default | Description | Required |
| ----- | ---- | ------ | ------- | ----------- | -------- |
| speed | Number | + :infinity:     | 500     | Changes the speed of the carousel **(in ms)** | :heavy_multiplication_x: |
| interval | Number | + :infinity:  | 5000    | How long to wait until next slide **(in ms)** | :heavy_multiplication_x: |
| autoplay | Boolean | `true`, `false` | true | Automatically play the slides | :heavy_multiplication_x: |
| loop | Boolean | `true`, `false` | true | Loop around the slides | :heavy_multiplication_x: |
| slides | String[] | | `[]` | Slides to insert into the carousel | :heavy_check_mark: |
| captions | String[] | | `[]` | Slides to insert into the carousel | :heavy_multiplication_x: |
| start | Number | + :infinity: | 0 | Starts at the index of the slide, 0=_begining slide_ | :heavy_multiplication_x: |
| controls | Boolean | `true`, `false` | false | Insert controls on the carousel | :heavy_multiplication_x: |
| indicator | Boolean | `true`, `false` | false | Insert indicators on the carousel | :heavy_multiplication_x: |
| transition | String | `none`, `slide`, `fade` | "none" | Give transition to the slides | :heavy_multiplication_x: |

# Styles
| Variable | Name | Values | Default | Description |
| -------- | ---- | ------ | ------- | ----------- |
| `--carousel-control-color` | control-color | Color | `#cdcdcd` | Control forecolor |
| `--carousel-indicator-color` | indicator-color | Color | `rgb(234, 234, 234)` | Indicator forecolor |
| `--carousel-captions-color` | captions-color | Color | `#eceaea` | Captions forecolor |


# HTML
To operate in HTML, use this following code

```html
<!--Replace ... with any of the valid configurations-->
<div media-carousel controls data-indicator ...>
    <img src="images/img1.jpg" alt="Rome" .../>
    <img src="images/img2.jpg" data-caption="Tiger" .../>
    <img src="images/img3.jpg" data-caption="Sailboat" .../>
</div>
<script type="module" src="./demos/autoloader.js"></script>
```

