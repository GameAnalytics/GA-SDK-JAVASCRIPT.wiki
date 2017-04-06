To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-JAVASCRIPT/archive/master.zip)

Unzip the downloaded .zip and include this in your project (the files are located in the **dist** folder):

``` html
<script src="/path/to/GameAnalytics.js" />
```

or

``` html
<script src="/path/to/GameAnalytics.min.js" />
```

**GameAnalytics.js** includes local logging to the console and is 60Kb in size, while **GameAnalytics.min.js** is without logging and is 48Kb in size. It is recommended to start out with using **GameAnalytics.js** to quickly if you have instrumented the SDK correctly to send events and then you can switch to **GameAnalytics.min.js** in production if you need to save the extra kilobytes.

### npm

If you use Node.js you can also install the SDK via npm:

``` shell
npm install gameanalytics
```

And use it like this:

``` javascript
var ga = require('gameanalytics');

ga.GameAnalytics.setEnabledInfoLog(true);
```

### The JavaScript GA snippet
It is also possible to use the following snippet to asynchronously load GameAnalytics SDK when your website loads and still be able to configure, initialize and send events before the SDK is fully loaded (just like you can do with Google Analytics). The code should be added near the top of the **<head>** tag and before any other script or CSS tags:

``` javascript
<!-- GameAnalytics -->
<script>
(function(w,d,a,m){var s='script';var g='GameAnalytics';w[g]=w[g]||function(){(w[g].q=w[g].q||[]).push(arguments)},a=d.createElement(s),m=d.getElementsByTagName(s)[0];a.async=1;a.src='http://download.gameanalytics.com/js/GameAnalytics.js';m.parentNode.insertBefore(a,m)})(window,document);

GameAnalytics("setEnabledInfoLog", true);
GameAnalytics("initialize", "GAME_KEY", "SECRET_KEY");
</script>
<!-- End GameAnalytics -->
```

The above code does four main things:

1. Creates a **<script>** element that starts asynchronously downloading the GameAnalytics.js JavaScript library from **http://download.gameanalytics.com/js/GameAnalytics.js**
2. Initializes a global **GameAnalytics** function (called the GameAnalytics() command queue) that allows you to schedule commands to be run once the GameAnalytics.js library is loaded and ready to go.
3. Adds a command to the **GameAnalytics()** command queue to enable info logging.
4. Adds another command to the **GameAnalytics()** command queue to initialize the SDK (replace **GAME_KEY** and **SECRET_KEY** with your actual keys).

&nbsp;

[**NEXT &nbsp;→**](How-to-build)