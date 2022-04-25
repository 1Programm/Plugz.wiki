# The Plugs - Lifecycle
Plugz has 6 lifecycle states and for each exists a separate annotation to register a method as a lifecycle method which is called at that specific phase.<br><br>

## 1. Instantiation
When calling new MagicEnvironment(…) (or MagicEnvironment.Start(…))<hr>

1. Args configuration:<br>
The args from the constructor (or the Start(…) method) are passed to the configuration manager.<br>
Also some default configurations will be set in the configuration manager.

2. Default instances registration:<br>
Instances such as the ILogger, PlugzConfig, and IAsyncManager will be registered in the instance manager.

## 2. Setup
When calling the env.setup() method.<hr>

1. Config initialization:<br>
The config manager will try to scan for some configuration file specified by the [config.profile] property which can be set through the args configuration (ex.: -config.progile test)<br>
If no profile is specified it will try to search for plugz.xml, plugz.(yml/yaml), plugz.properties and will ignore it if there is no such file.<br>
If a profile is specified it will try to seach for plugz-PROFILE.xml, plugz-PROFILE.(yml/yaml), plugz-PROFILE.properties and if it could not find any of them a MagicSetupException will be thrown.

2. Collecting Scan-Urls:<br>
The environment will get all urls and dependency urls and collect them.

3. PreSetup Phase (@PreSetup):<br>
First is the url - scan for ISubsystem and ILogger implementations as well as classes annotated with @Config.<br>
Than classes annotated with @Config are instantiated and all found @SetConfig values will be registered in the config manager.<br>
The logger scannning follows and tries to find an ILogger implementation either by specifying the config property [log.implementation] or by simply having some implementation on the classpath.<br>
Following that all found subsystems will be instantiated.<br>
Than the classes annotated with @Service will be instantiated.<br>
Finally all @PostSetup methods will be invoked.

## 3. Startup
When calling the env.startup() method.<hr>

1. Checking Waiting dependencies:<br>
Service classes and classes specified and found by the subsystems must have resolved their waiting dependencies or an error will be thrown.

2. Register ShutdownHook:<br>
If the config property [core.shutdownhook.enabled] is set to true a shutdown hook will be registered in the runtime which will call env.shutdown() automatically.

3. PreStartup Phase (@PreStartup):<br>
All methods annotated by @PreStartup are invoked.

4. Subsystems startup:<br>
The method startup() will be called on all subsystems.

5. PostStartup Phase (@PostStartup):<br>
All methods annotated by @PostStartup are invoked.

## 4. Environment is running.<hr>

## 5. Shutdown
When env.shutdown() is called either by hand or from the shutdown hook listener.<hr>

1. PreShutdown Phase (@PreShutdown):<br>
All methods annotated by @PreShutdown are invoked.

2. Subsystems shutdown:<br>
The method shutdown() will be called on all subsystems in reversed order.

3. PostShutdown Phase (@PostShutdown):<br>
The methods annotated by @PostShutdown are invoked.