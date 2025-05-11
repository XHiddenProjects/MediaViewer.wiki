# Setup
To set up, here is the code
```js
import {startup, VideoPlayer} from 'js/es6/mediaviewer.js';
startup(); //Loads up the library

/**
 * Generate a new video element
 * @param {String} container 
 * @param {{autoplay: boolean, preloaded: 'auto'|'metadata'|'none', controls: boolean, playlists:[...{poster: string, title:string, src: [...{quality: string|number, path: string}], tracks:[...{src: string, kind: string, srclang: string, label: string}]}], start: number, end: number, skipRate: number, embed: boolean}} config Configurations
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
| autoplay | Boolean | `true`, `false`  | `false` | Automatically plays video on document click | :heavy_multiplication_x: |
| preloaded | String | `'auto'`, `'metadata'`, `'none'`  | `auto` | Adds a preload to the video | :heavy_multiplication_x: |
| controls | Boolean | `true`, `false`  | `true` | Adds controls | :heavy_multiplication_x: |
| playlists | Object[] |   | `[]` | Creates a playlists | :heavy_check_mark: |
| playlists.poster | String |  |  | Poster for the video | :heavy_check_mark: |
| playlists.title | String |  |  | Title for the video | :heavy_check_mark: |
| playlists.src | Object[] |  | `[]` | Generate sources for the video | :heavy_check_mark: |
| playlists.src.quality | String\|Number |  |  | Quality of the video, use **"auto"** to set as default, else use numbers to generate the quality of the video | :heavy_check_mark: |
| playlists.src.path | String |  | | Video path that matches the quality | :heavy_check_mark: |
| playlists.tracks | Object[] |  | `[]` | Generates tracks to the video | :heavy_multiplication_x: |
| playlists.tracks.src | String |  | | Path to use as a track | :heavy_multiplication_x: |
| playlists.tracks.kind | String | `captions`, `chapters`, `descriptions`, `metadata`, `subtitles` |  | The type of track | :heavy_multiplication_x: |
| playlists.tracks.srclang | String |  |  | Soruce language | :heavy_multiplication_x: |
| playlists.tracks.label | String |  | | Label the track | :heavy_multiplication_x: |
| skipRate | Integer | + :infinity:   | `5` | Skips the number **of seconds** based on _left_/_right_ keys | :heavy_multiplication_x: |
| embed | Boolean | `true`, `false`   | `false` | Allows videos to be embedded by generating a URL for it | :heavy_multiplication_x: |


# Styles
| Variable | Name | Values | Default | Description |
| -------- | ---- | ------ | ------- | ----------- |
| `--carousel-control-color` | control-color | Color | `#cdcdcd` | Control forecolor |
| `--carousel-indicator-color` | indicator-color | Color | `rgb(234, 234, 234)` | Indicator forecolor |
| `--carousel-captions-color` | captions-color | Color | `#eceaea` | Captions forecolor |

