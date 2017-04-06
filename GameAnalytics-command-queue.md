The [JavaScript GA snippet](Download-and-Installation#the-javascript-ga-snippet) defines a global ga function known as the "command queue". It's called the command queue because rather than executing the commands it receives immediately, it adds them to a queue that delays execution until the analytics.js library is fully loaded.

In JavaScript, functions are also objects, which means they can contain properties. The GA snippet defines a **q** property on the **GameAnalytics** function object as an empty array. Prior to the GameAnalytics.js library being loaded, calling the ga() function appends the list of arguments passed to the **GameAnalytics()** function to the end of the **q** array.

For example, if you were to run the GA snippet and then immediately log the contents of **GameAnalytics.q** to the console, you'd see an array, two items in length, containing the two sets of arguments already passed to the **GameAnalytics()** function:

``` javascript
console.log(GameAnalytics.q);

// Outputs the following:
// [
//   ['setEnabledInfoLog', true],
//   ['initialize', 'GAME_KEY', 'SECRET_KEY']
// ]
```

&nbsp;

[**NEXT &nbsp;→**](How-to-build)