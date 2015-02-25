# Timer

A timer is used to measure how long an operation took.

```csharp
var logger = new LoggerConfiguration()
                .MinimumLevel.Debug()
                .WriteTo.Trace()
                .CreateLogger();

using (logger.BeginTimedOperation("Time a thread sleep for 2 seconds."))
{
     Thread.Sleep(2000);
}
```

By default the log level is Information and a GUID will be generated to uniquely identify this operation. You can also override those defaults.

```csharp
using (logger.BeginTimedOperation("Using a passed in identifier", "test-loop"))
{
   var a = "";
   for (int i = 0; i < 1000; i++)
   {
      a += "b";
   }
}
```

The output will be something like this:

```
2014-03-28 21:37:35.558 +01:00 [Information] Beginning operation "test-loop": "Using a passed in identifier"
2014-03-28 21:37:35.572 +01:00 [Information] Completed operation "test-loop": "Using a passed in identifier" in 00:00:00.0015726
```

As an option it is possible to specify a maximum time. When the operation takes more time than the maximum time, a warning will be generated.

```csharp
using (logger.BeginTimedOperation("This should execute within 1 second.",null, LogEventLevel.Debug, TimeSpan.FromSeconds(1)))
{
   Thread.Sleep(1100);
}
```

Example output:

```
2014-03-28 21:37:35.588 +01:00 [Debug] Beginning operation "f14ad055-ecbb-4b43-884b-ccada6af72de": "This should execute within 1 second."
2014-03-28 21:37:36.702 +01:00 [Warning] Operation "f14ad055-ecbb-4b43-884b-ccada6af72de": "This should execute within 1 second." exceeded the limit of 00:00:01 by completing in 00:00:01.0992064
```

As a property, the **TimedOperationId**, **TimedOperationDescription** and **TimedOperationElapsed** are available for the log events created by the timed operation.

Keep in mind that the TimedOperation will internally use a Stopwatch. So be aware of the frequency and what a Stopwatch will actually time. There are other alternatives, but not implemented here.