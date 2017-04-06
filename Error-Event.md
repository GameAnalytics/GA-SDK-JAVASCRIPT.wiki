## Error Events

Used to track custom error events in the game. You can group the events by severity level and attach a message.

To add a custom error event call the following function:
``` javascript
<!-- Traditional way -->
gameanalytics.GameAnalytics.addErrorEvent(gameanalytics.EGAErrorSeverity.Debug, "Something went bad in some of the smelly code!");
<!-- Command queue -->
GameAnalytics("addErrorEvent", "Debug", "Something went bad in some of the smelly code!");
```

&nbsp;

Field         | Type     | Description    | Example
:------------ | :------- | :------------- | :-----------
severity      | enum     | Severity of error | gameanalytics.EGAErrorSeverity.Debug<br>gameanalytics.EGAErrorSeverity.Info<br> gameanalytics.EGAErrorSeverity.Warning<br>gameanalytics.EGAErrorSeverity.Error<br>gameanalytics.EGAErrorSeverity.Critical  
message       | string   | Error message (can be null) | "Error when entering level12"
 
&nbsp;

> :information_source:  
> For more information on the error event go [here](http://www.gameanalytics.com/docs/ga-data/).

&nbsp;

[**NEXT &nbsp;→**](Design-Event)