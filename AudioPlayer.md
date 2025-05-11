# Setup
To set up, here is the code
```js
import {startup, AudioPlayer} from 'js/es6/mediaviewer.js';
startup(); //Loads up the library

/**
 * Creates an Audio player
 * @param {String} container Container to load the player
 * @param {{controls: Boolean, skipRate: Number, autoplay: Boolean, loop: Boolean, shuffle: Boolean, preloaded: 'auto'|'metadata'|'none', playlists:[...src:[{img: String, path: String, title: String, artist: String, album: String}], tracks: [...{src: string, kind: string, srclang: string, label: string}]]}} config 
 * @param {{}} styles Styles
 * @param {boolean} [trigger=true] Active the event
 */
new AudioPlayer('.demo', {
// configurations
},
{
// CSS AudioPlayer variables
});
```

# Configurations
| Label | Type | Values | Default | Description | Required |
| ----- | ---- | ------ | ------- | ----------- | -------- |
| autoplay | Boolean | `true`, `false`  | `false` | Automatically plays video on document click | :heavy_multiplication_x: |
| preloaded | String | `'auto'`, `'metadata'`, `'none'`  | `auto` | Adds a preload to the video | :heavy_multiplication_x: |
| controls | Boolean | `true`, `false`  | `true` | Adds controls | :heavy_multiplication_x: |
| loop | Boolean | `true`, `false`  | `true` | Loops audio | :heavy_multiplication_x: |
| shuffle | Boolean | `true`, `false`  | `true` | Shuffles audio | :heavy_multiplication_x: |
| playlists | Object[] |   | `[]` | Creates a playlists | :heavy_check_mark: |
| playlists.src | Object[] |  | `[]` | Generate sources for the video | :heavy_check_mark: |
| playlists.src.path | String |  | | Audio path | :heavy_check_mark: |
| playlists.src.image | String |  | | Audio image | :heavy_check_mark: |
| playlists.src.title | String |  | | Audio title | :heavy_check_mark: |
| playlists.src.artist | String |  | | Audio artist | :heavy_check_mark: |
| playlists.src.album | String |  | | Audio album | :heavy_check_mark: |
| playlists.tracks | Object[] |  | `[]` | Generates tracks to the video | :heavy_multiplication_x: |
| playlists.tracks.src | String |  | | Path to use as a track | :heavy_multiplication_x: |
| playlists.tracks.kind | String | `captions`, `chapters`, `descriptions`, `metadata`, `subtitles` |  | The type of track | :heavy_multiplication_x: |
| playlists.tracks.srclang | String |  |  | Soruce language | :heavy_multiplication_x: |
| playlists.tracks.label | String |  | | Label the track | :heavy_multiplication_x: |
| skipRate | Integer | + :infinity:   | `5` | Skips the number **of seconds** based on _left_/_right_ keys | :heavy_multiplication_x: |


# Styles
| Variable | Name | Values | Default | Description |
| -------- | ---- | ------ | ------- | ----------- |
| `--video-progress-background` | progress-background | Color | `rgb(125, 125, 125, .85)` | Progress background color |
| `--video-progress` | progress | Color | `#ff0000` | Video progress bar color |
| `--video-controls-color` | controls-color | Color | `#fff` | Color of video controls |
| `--video-volume-thumb` | volume-thumb | Color | `#fff` | Volume slider thumb color |
| `--video-volume-border` | volume-border | Color | `transparent` | Volume slider border color |
| `--video-volume-track-before` | volume-track-before | Color | `#e7e7e7` | Volume track before thumb color |
| `--video-volume-track-after` | volume-track-after | Color | `#c8c8c8` | Volume track after thumb color |
| `--video-bg` | bg | Color | `#000` | Video background color |
| `--video-checkpoint` | checkpoint | Color | `rgba(195, 195, 195, 0.85)` | Checkpoint overlay color |
| `--video-buffer` | buffer | Color | `rgba(151, 154, 154, 0.85)` | Buffer bar color |
| `--video-autoplay-checked` | autoplay-checked | Color | `rgb(151, 154, 154)` | Autoplay checkbox checked state color |
| `--video-autoplay-bg` | autoplay-bg | Color | `rgba(151, 154, 154, 0.5)` | Autoplay background color |
| `--video-autoplay-thumb` | autoplay-thumb | Color | `#fff` | Autoplay thumb color |
| `--video-cc-active` | cc-active | Color | `#ff0000` | Closed caption active color |
| `--video-preview-timestamp` | preview-timestamp | Color | `#fff` | Preview timestamp color |
| `--video-settings-bg` | settings-bg | Color | `rgba(35, 35, 35, 0.75)` | Settings menu background color |
| `--video-settings-color` | settings-color | Color | `#fff` | Settings menu text color |
| `--video-settings-hover` | settings-hover | Color | `rgba(172, 172, 172, 0.86)` | Settings hover color |
| `--video-pip-overlay` | pip-overlay | Color | `rgba(62, 62, 62, 0.45)` | PiP overlay color |
| `--video-pip-overlay-color` | pip-overlay-color | Color | `#fff` | PiP overlay text color |
| `--video-playlist` | playlist | Color | `rgba(0,0,0,0.85)` | Playlist background color |
| `--video-playlist-time` | playlist-time | Color | `#fff` | Playlist time text color |
| `--video-playlist-time-bg` | playlist-time-bg | Color | `rgba(0,0,0,0.85)` | Playlist time background color |
| `--video-error-bg` | error-bg | Color | `#000` | Error message background color |
| `--video-error-color` | error-color | Color | `#fff` | Error message text color |
| `--video-title-color` | title-color | Color | `#fefefe` | Video title text color |

