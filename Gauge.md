# Gauge

The gauge allows you to perform a measurement of a value. For example to get the current items in a queue. Although you can read the value and write it to the log, this gauge operation will do that in a consistent way. You need to invoke the Write() method to perform the gauge and write to log.

```csharp
  var queue = new Queue<int>();
  var gauge = logger.GaugeOperation("queue", "item(s)", () => queue.Count());

  gauge.Write();

  queue.Enqueue(20);

  gauge.Write();

  queue.Dequeue();

  gauge.Write();
```
