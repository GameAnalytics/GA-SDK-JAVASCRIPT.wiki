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

###npm

If you use node modules you can also install the SDK via npm:

``` shell
npm install gameanalytics
```

And use it like this:

``` javascript
var ga = require('gameanalytics');

ga.GameAnalytics.setEnabledInfoLog(true);
```

<br><br>
[**NEXT &nbsp;→**](How to build)