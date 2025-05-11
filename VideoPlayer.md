# Setup
To set up, here is the code
```js
import {startup, VideoPlayer} from 'js/es6/mediaviewer.js';
startup(); //Loads up the library

/**
 * Generate a new video element
 * @param {String} container 
 * @param {{autoplay: boolean, preloaded: 'auto'|'metadata'|'none', controls: boolean, playlists:[...{poster: string, title:string, src: [...{quality: string|number, path: string}], tracks:[...{src: string, kind: string, srclang: string, label: string}]}], start: number, end: number, skipRate: number}} config Configurations
 * @param {{}} styles Style configuration
 * @returns {Video} return the video element
 * @param {boolean} [trigger=true] Active the event
 */
const tracks = [{
    src:'tracks/chapters.vtt',
    kind: 'chapters',
    srclang: 'en',
    label: 'English'
},{
    src: 'tracks/en-US.vtt',
    kind: 'subtitles',
    srclang: 'en',
    label: 'English'
},{
    src: 'tracks/de-DE.vtt',
    kind: 'subtitles',
    srclang: 'de',
    label: 'German'
}],
src = [{
    quality: 'auto',
    path: 'videos/demo.mp4'
},{
    quality: 144,
    path: 'videos/demo_144p.mp4'
},{
    quality: 1080,
    path: 'videos/demo_1080p.mp4'
}];
new VideoPlayer('.demo', {
// configurations
},
{
// CSS Carousel variables
});
```

# Configurations
| Label | Type | Values | Default | Description | Required |
| ----- | ---- | ------ | ------- | ----------- | -------- |
| autoplay | Boolean | `true`, `false`  | `false`     | Changes the speed of the carousel **(in ms)** | :heavy_multiplication_x: |


# Styles
| Variable | Name | Values | Default | Description |
| -------- | ---- | ------ | ------- | ----------- |
| `--carousel-control-color` | control-color | Color | `#cdcdcd` | Control forecolor |
| `--carousel-indicator-color` | indicator-color | Color | `rgb(234, 234, 234)` | Indicator forecolor |
| `--carousel-captions-color` | captions-color | Color | `#eceaea` | Captions forecolor |

