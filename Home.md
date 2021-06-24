

## There are 7 log-levels included :

* Trace – Detailed messages with sensitive app data.
* Debug – Useful for the development environment.
* Information – General messages, like the way we mentioned earlier.
* Warning – For unexpected events.
* Error – For exceptions and errors.
* Critical – For failures that may need immediate attention.

## Serilog Enrichers
To enable Structured Logging and to unleash the full potential of Serilog, we use enrichers. These enrichers give you additional details like Machine Name, ProcessId, Thread Id when the log event had occurred for better diagnostics. It makes a developer’s life quite simpler.

## Serilog Sinks
Serilog Sinks in simpler words relate to destinations for logging the data. In the packages that we are going to install to our ASP.NET Core application, Sinks for Console and File are included out of the box. That means we can write logs to Console and File System without adding any extra packages. Serilog supports various other destinations like MSSQL,SQLite, SEQ and more.


Reference 
https://codewithmukesh.com/blog/serilog-in-aspnet-core-3-1/