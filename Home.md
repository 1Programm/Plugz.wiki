# Welcome to the Plugz2 Engine


## How to start:

### 1. Import (local) maven dependency
> com.programm.plugz:plugz-magic:0.1-SNAPSHOT

### 2. Bootstrap the engine
```java
[…]

public static void main(String[] args) {
   MagicEnvironment.Start(args);
}

[…]
```

### 3. Use service classes, lifecycle methods and autowirings

Simple Service class with 2 lifecycle methods and an autowired logger instance which is always present
```java
import com.programm.plugz.api.auto.Get;
import com.programm.plugz.api.lifecycle.PostStartup;
import com.programm.plugz.api.lifecycle.PreShutdown;
import com.programm.plugz.api.Service;

@Service
public class MyService {

   @Get private ILogger log;

   @PostStartup
   public void onStart() {
      log.info(„Hello World!“);
   }

   @PreShutdown
   public void onStop() {
      log.info(„Goodbye :D“);
   }

}
```