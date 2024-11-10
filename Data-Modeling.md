![Data Modeling](https://github.com/khshourov/draw.io/blob/main/reminderdb.dmd.png)

TimeSeriesData is essentially a map where each key is a TimePoint and each value is a list of RemindRequest objects. Here, TimePoint represents the number of seconds from the application’s start time. Later, we’ll introduce an interface to provide all the methods necessary for the application to function.

A RemindRequest is the core unit of work that the application performs. It contains the context with the information the user wants to be reminded of, with no specific encoding enforced to keep the application simple. The schedule field holds a list of time intervals at which the user should be notified. The insertAt field is used to calculate the delay between the expected and actual notification times. retry and retryAttempted track the number of allowed retries and the current retry count.

The userId field might seem confusing, as sessionId could be a better term here. However, since session data is transient and we won’t be saving it, we use userId to ensure we notify the user based on their latest session information, as stored in CallbackInfo.

The remaining models are fairly self-explanatory.