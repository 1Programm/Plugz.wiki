# Configuration

There are multiple steps and a specific order when configuring the Plugz Instance.

### 1. Default Configs
They are not always the first configurations to be registered, but they won‘t override existing configurations, so they can be thought of the basic and First configurations.

### 2. Profile config file
Configurations from the default or specified config file

### 3. Annotated @Config classes
Configurations registered by using the @ConfigSet annotation inside classes annotated with the @Config annotation

### 4. Configurations from Constructor args
The configurations passed to the constructor or the MagicEnvironment.Start method.

***

So configurations from step 4 will override all previous set configurations