## Debugging and Logging

ZooDB provides several facilities for debugging and logging database activities

### DBTracer

The `DBTracer` class allows tracking calls to the ZooDB API. Calls can be printed with the `print()` method. The Recording can be reset with the `reset()` method.

### DBLogger

The `DBLogger` has a public static Java `Logger` instance, which can be configured via `DBLogger.setLoggingLevel()`. The logging level is also used by the `DBLogger` to control the output of it's own INFO, WARNING and SEVERE messages. When using the `Logger` without `DBLogger.setLoggingLevel()`, the Logger must be connected to a console, otherwise it will not show any messages.

The `DBLogger` can also be used to control the debug output of ZooDB via the `setVerbosityLevel(level)` method. Setting `level` to `0` means no debugging output. Increasing levels for `level` increase the amount of debug output. The current maximum `level` is `3`.

### DB Statistics

The `ZooJdoHelper.getStatistics()` method gives access to the `DBStatistics` class which records numerous server statistics, for example related to page I/O.

### ZooCheckDb

The tools `ZooCheckDb` is a command line tool that prints out numerous statistics on a database file, for example how many pages are used for various indexes, and so on.

### Other Tools

There is also a tool for command line queries: `ZooQuery`

Another tool allows comparing two databases: `ZooCompareDb`