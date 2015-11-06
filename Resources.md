## Full Screen P5.js
This P5.js code will set your canvas to be full screen on setup(). The second function will resize your canvas every time the browser window size or device orientation (portrait / landscape) changes.

    function setup() {
        createCanvas(windowWidth, windowHeight);
    }

    function windowResized() {
        resizeCanvas(windowWidth, windowHeight);
    }

##WebVR!!!
http://www.pbs.org/pov/blog/povdocs/2015/02/how-anyone-can-create-virtual-reality-experiences-with-one-line-of-code/