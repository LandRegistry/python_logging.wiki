# Design Notes

## Centralised Logging

* [git submodule](http://git-scm.com/docs/git-submodule) employed.

## Auditing

* Specific "check-points" are mandated, so an explicit logger audit() call is implemented.
* audit() calls are checked to ensure that they are enabled - an error is raised if not.

## Configuration

* 'yaml' file used, so that errors can be captured in a separate file.
* Higher-level logging calls are also recorded (a logging 'feature') and there is no easy way to avoid that.

> After some intensive investigation, the only elegant (YAML) approach is to implement a "customFileHandlerFactory" or the like, with the name of an environment variable as one of its parameters and a default value as another. https://docs.python.org/3.4/library/logging.config.html#logging.config.dictConfig may also be relevant.

> See https://docs.python.org/3.4/library/logging.config.html#logging-config-dict-userdef for further details. See also  https://github.com/osantana/prettyconf and http://12factor.net, which are useful/interesting.  I also rediscovered http://pythonhosted.org/Logbook.

> http://pythonhosted.org/flask-appconfig may be useful for Flask applications.
