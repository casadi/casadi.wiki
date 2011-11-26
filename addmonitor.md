Monitors are set by means of an option with datatype OT_STRINGVECTOR.

In order to add a monitor to a particular class, follow these steps:

1. Open the internal/node `*.cpp` associated with the class
2. Look in the constructor for `addOption("monitor"...`. If it is present, append "|mynewmonitor" to the list of allowed string values. If it is not, add this line:
```cpp
addOption("monitor",      OT_STRINGVECTOR, GenericType(),  "", "mynewmonitor", true);
```
