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


![image](https://github.com/user-attachments/assets/9910b9cd-128d-4b7e-979c-5aa796a428df)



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


## File Appender
The file appender is used to write logs to a file, which is important for persistence and auditing.

```
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>logs/application.log</file>
    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <fileNamePattern>logs/application-%d{yyyy-MM-dd}.log</fileNamePattern>
        <maxHistory>30</maxHistory>
        <totalSizeCap>1GB</totalSizeCap>
    </rollingPolicy>
    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level [%thread] %logger{36} - %msg%n</pattern>
    </encoder>
</appender>
```
### Explanation:
* `class="ch.qos.logback.core.rolling.RollingFileAppender"`: This appender rolls over the log file periodically to avoid large file sizes.
* `<file>logs/application.log</file>`: The main log file to store log entries.
* `<rollingPolicy>`: Defines the file rollover policy.
  * `fileNamePattern` specifies that log files will be rolled over daily (e.g., application-2024-12-06.log).
  * `maxHistory="30"`: Retains logs for the last 30 days. Older logs are deleted.
  * `totalSizeCap="1GB"`: Limits the total size of all log files to 1GB.
* `<encoder>`: Same as the console appender, defines the format for each log entry.

## Package-Specific Loggers
You can define package-specific loggers for more granular control over logging, enabling different logging levels for different parts of your application.

```
<logger name="com.example" level="DEBUG" additivity="false">
    <appender-ref ref="CONSOLE" />
</logger>

<logger name="org.springframework" level="WARN" />
<logger name="org.hibernate.SQL" level="OFF" />
```

### Explanation:
* `name="com.example"`: This logger is specific to the com.example package.
* `level="DEBUG"`: Logs at the DEBUG level or higher (e.g., INFO, WARN, ERROR) for this package.
* `additivity="false"`: Prevents the logs from being passed to the root logger, so only the CONSOLE appender will be used for this package.
* `name="org.springframework"`: Sets the logging level for Spring Framework classes to WARN, meaning only WARN and ERROR logs will be shown.
* `name="org.hibernate.SQL"`: Disables Hibernate SQL logging (level="OFF").

## Threshold Filter
 The threshold filter allows filtering logs based on their level. In this case, only ERROR logs will be shown in a filtered console appender.

```
<appender name="FILTERED_CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
        <level>ERROR</level>
    </filter>
    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level [%thread] %logger{36} - %msg%n</pattern>
    </encoder>
</appender>
```

### Explanation:
* `filter class="ch.qos.logback.classic.filter.ThresholdFilter"`: Specifies the log level filter.
* `level="ERROR"`: Only logs with an ERROR level or higher will be processed by this appender.

## Async Appender
The async appender is useful for high-performance logging by writing logs asynchronously in a separate thread.

```
<appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
    <appender-ref ref="FILE" />
</appender>
```

### Explanation:
* `class="ch.qos.logback.classic.AsyncAppender"`: Specifies that logs should be written asynchronously.
* `<appender-ref ref="FILE" />`: The async appender references the file appender to write logs to the file.
* This configuration improves performance by offloading the logging task to a separate thread, ensuring the main application threads are not blocked by I/O operations.

## Status Listener
The status listener outputs internal Logback status messages to the console. This is helpful for troubleshooting configuration issues.

```
<statusListener class="ch.qos.logback.core.status.OnConsoleStatusListener" />
```

### Explanation:
* `class="ch.qos.logback.core.status.OnConsoleStatusListener"`: Specifies that Logback should log its internal status to the console.
* This is useful when debugging logback configuration issues.