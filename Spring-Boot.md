### 1. Logging

Spring Boot 支持日志框架：[Java Util Logging](https://docs.oracle.com/javase/7/docs/api/java/util/logging/package-summary.html) ， [Log4J2](https://logging.apache.org/log4j/2.x/) 及 [Logback](http://logback.qos.ch/)，默认使用 Logback 。

#### 1.1. Logback 
* 默认配置文件方式
```
// application.properties
logging.file=spring-boot-logback.log
logging.level.root=WARN
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate=ERROR
```

* 引用外部配置文件  

Spring Boot 默认会加载 `classpath:logback-spring.xml` 或 `classpath:logback-spring.groovy` 。 
```
// application.properties
// 自定义文件名
logging.config=classpath:my-logback.xml

// my-logback.xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <property name="PATTERN" value="%d [%t] %p %c - %m%n" />

  <springProfile name="default">
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
      <file>spring-boot-log.log</file>
      <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <fileNamePattern>spring-boot-logback.%d{yyyyMMdd}.log</fileNamePattern>
        <maxHistory>30</maxHistory>
      </rollingPolicy>
      <encoder>
        <pattern>${PATTERN}</pattern>
      </encoder>
    </appender>

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
      <encoder>
        <pattern>${PATTERN}</pattern>
      </encoder>
    </appender>
	
    <root level="debug">
      <appender-ref ref="FILE" />
      <appender-ref ref="STDOUT" />
    </root>
  </springProfile>

</configuration>
```

#### 1.2. Log4j2
1. 配置 POM 文件
* 排除 `spring-boot-starter-logging`
```
<exclusions>
  <exclusion>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-logging</artifactId>
  </exclusion>
</exclusions>
```

* 引入 `spring-boot-starter-log4j2`
```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
```

2. 配置 `log4j2.xml`  
Spring Boot 默认会加载 `logging.config=classpath:log4j2-spring.xml` 或 `logging.config=classpath:log4j2.xml` 。 
```
// log4j2.xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
  <Appenders>
    <Console name="Console" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
    </Console>
  </Appenders>
  <Loggers>
    <Logger name="org.springframework.web.servlet" level="info">
      <AppenderRef ref="Console"/>
    </Logger>
    <Root level="error">
      <AppenderRef ref="Console"/>
    </Root>
  </Loggers>
</Configuration>
```
