The counter is a special type of gauge to write the value of an atomic long variable. By calling the Increment, Decrement or Reset methods, you can change the value in a thread safe way and optionally write the value directly to the event log. If you pass false as argument in the constructor, you need to explicitly call the Write() method to output the current value to the log. 

```csharp
var counter = logger.CountOperation("counter", "operation(s)", true, LogEventLevel.Debug);
counter.Increment();
counter.Increment();
counter.Increment();
counter.Decrement();
```
