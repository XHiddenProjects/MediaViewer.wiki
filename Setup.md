This is a basic setup of how to use the MediaViewing library.

**Index.html**
```html
<!DOCTYPE HTML>
 <html>
  <head>
   ...
  </head>
  <body>
    <div class="demo"></div>
    <!--For this example demo.js is the file I'll be using-->
    <script type="module" src="path_to_script.js"></script>
  </body>
</html>
```
**demo.js**
```js
// Add or Remove other media viewing libraries 
import {startup, Carousel, Gallery, VideoPlayer, AudioPlayer,...} from 'js/es6/mediaviewer.min.js';
startup(); //Loads up the library
```
Use the [Table](https://github.com/XHiddenProjects/MediaViewer/wiki#introduction) to know what viewers are supported







