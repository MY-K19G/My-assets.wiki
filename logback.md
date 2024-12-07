# Logback Configuration for Logging

A detailed explanation of the logback.xml configuration file used for logging in a Spring Boot or Java application. It explains each section of the configuration and how it contributes to logging.

Table of Contents
- [Root Logger Configuration](https://github.com/MY-K19G/My-assets/wiki/logback#root-logger-configuration)
- [Console Appender](https://github.com/MY-K19G/My-assets/wiki/logback#console-appender)
- [File Appender](https://github.com/MY-K19G/My-assets/wiki/logback#file-appender)
- [Package-Specific Loggers](https://github.com/MY-K19G/My-assets/wiki/logback#package-specific-loggers)
- [Threshold Filter](https://github.com/MY-K19G/My-assets/wiki/logback#threshold-filter)
- [Async Appender](https://github.com/MY-K19G/My-assets/wiki/logback#async-appender)
- [Status Listener](https://github.com/MY-K19G/My-assets/wiki/logback#status-listener)

## Root Logger Configuration
The root logger is the top-level logger that determines the default logging behavior for the entire application.


```
<root level="INFO">
    <appender-ref ref="CONSOLE" />
    <appender-ref ref="FILE" />
</root>
```

### Explanation:
* level="INFO": This sets the global logging level to INFO, meaning only logs at the INFO level or higher (WARN, ERROR) will be recorded. Logs below INFO, such as DEBUG or TRACE, will be ignored globally unless specifically configured.
* `<appender-ref ref="CONSOLE" />`: Logs will be sent to the console.
* `<appender-ref ref="FILE" />`: Logs will be written to a file.
* This configuration means that logs will be shown both on the console and written to a file with a minimum level of INFO.


## Console Appender
The console appender outputs logs to the console (terminal or IDE output), which is especially useful for development.

```
<appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level [%thread] %logger{36} - %msg%n</pattern>
    </encoder>
</appender>
```

### Explanation:
* `class="ch.qos.logback.core.ConsoleAppender"`: Specifies that the logs should be output to the console.
* `<encoder>`: Defines the log format.
  * `%d{yyyy-MM-dd HH:mm:ss}`: Timestamp of the log message.
  * `%-5level`: The log level (e.g., INFO, DEBUG, ERROR), formatted to a fixed width.
  * `[%thread]`: The name of the thread that generated the log.
  * `%logger{36}`: The logger name, truncated to 36 characters.
  * `%msg`: The actual log message.
  * `%n`: A newline character.
* This configuration ensures that log messages will be well-formatted and include relevant metadata.