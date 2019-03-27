The goal of the timer session bean for this project is to update the database every 30 seconds. To do this, the annotation @Schedule is used:

```java
@Schedule(hour = "*", minute = "*", second = "30")
```

To start this script at the startup of the Web application, the @Startup annotation is used.
