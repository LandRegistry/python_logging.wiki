# Design Notes

## Centralised Logging

* [git submodule](http://git-scm.com/docs/git-submodule) employed.

## Auditing

* Specific "check-points" are mandated, so an explicit logger audit() call is implemented.
* audit() calls are checked to ensure that they are enabled - an error is raised if not.

## Configuration

* 'yaml' file used, so that errors can be captured in a separate file.
* Higher-level logging calls are also recorded (a logging 'feature') and there is no easy way to avoid that.