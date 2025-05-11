# Setup
To set up, here is the code
```js
import {startup, Carousel} from 'js/es6/mediaviewer.min.js';
startup(); //Loads up the library

/**
 * Creates a carousel
 * @param {HTMLDivElement} container Container to create the carousel in
 * @param {{speed: number, interval:number, autoplay:boolean, loop:boolean, slides: string[], start: number, controls: boolean, indicator: boolean, transition: 'slide'|'fade'|'none'}} config Carousel configuration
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

