## Essential Questions: 
1. Should we support plugins made up of HTML, JS, and CSS as content types?
2. Will the screen frontend be part of the Rails app?
3. If not, how will it access the JS and CSS assets that accompany the HTML it loads?


## Related Questions:
1. Should we consider using WebGL?
2. What browser spec will be required / recommended to run the screen front end?  If we standardize on some advanced browser like the latest Chrome, we could use fancy CSS3 animations, WebGL, and other smarmy, hoity-toity garbage.
3. Modular support for transitions? (Can plug-ins add new transition functionality: fades)


##Types of JS interactivity on frontend:
* Graphical transitions
* Custom HTML5/JS/CSS animations
* Group of text panels (interactive and non-interactive)
* Touch-based UI elements:
* Web View (iFrame-esque.....BUT NOT THOSE RUDDY iFRAMES) for Google Maps, anything else we might want to show
* Hardware-based input (buttons, Kinect, etc)