* source install should work out of the box in C++ and python

* ~~user can add paths to search at runtime (casadi static variable?)~~ (plugins are loaded on first use. so if you load the a plugin named xx ~~from different locations~~ (impossible), only the first will be used)

* ~~user can load plugins at a specific location `loadPlugin("ipopt",path="/home/me/plugindev/")`~~
  (same problem (why problem?) as above)