This is primarily a bugfix and cleanup release. The build system got a nice cleanup
and the API didn't change much, if at all. An incomplete set of changes is listed below:

* Internally used `casadi.py` was renamed `casadi_loader.py`.
  This should not affect any end-user python code, but if you build from source uncleanly or install to a location that you specified with earlier versions, there may be a lingering `casadi.py` or `casadi.pyc` that spoils the installation. Remove it.

* add the ability to use system packages OR packages in external_packages ([#1108](https://github.com/casadi/casadi/issues/1108))

* lots of sundials cleanup ([#1198](https://github.com/casadi/casadi/issues/1198), [#1231](https://github.com/casadi/casadi/issues/1231), [#1235](https://github.com/casadi/casadi/issues/1235), [#1236](https://github.com/casadi/casadi/issues/1236))


[The full list is here](https://github.com/casadi/casadi/issues?page=1&q=is%3Aissue+is%3Aclosed+milestone%3A%22Version+2.1.0%22)