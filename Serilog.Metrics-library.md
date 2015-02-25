## What is Serilog

Like many other .NET libraries, Serilog provides basic diagnostic logging to files, the console, and so-on. It is easy to set up, has a clean API, and is portable between recent .NET platforms. See https://github.com/serilog/serilog/wiki for more information.

## What is Serilog.Metrics

This library (previously called Serilog.Extras.Timing) contains basic blocks to add metric measures to your code with direct logging to Serilog. It extends the ILogger with Timers, Counters, Meters, Gauges and Health check functionality. Together with the Serilog library this provides a convenient way to measure and output the values to sinks. Especially when using sinks that support writing the properties of Serilog (like ElasticSearch, MongoDB, RavenDB etc), you can use the measured information in your analytics.

## How to get started

Install the NuGet package

```powershell
Install-Package Serilog.Metrics
```

## Measures
Available measures:

* [[Timer|Timer]]
* [[Counter|Counter]]
* [[Gauge|Gauge]]
* [[Meter|Meter]]
* [[Health check|Healthcheck]]