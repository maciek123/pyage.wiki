Pyage is agent-based platform for running evolutionary computations, written in python.

## Installation and running

Pyage is hosted on [pypi](https://pypi.python.org/pypi/pyage), so you can install it using easy_install or pypi command-line tool.

Verify your installation with:
`python -m pyage.core.bootstrap pyage.conf.test_conf` It should run an example config built into pyage. Inspect pyage logfile for any errors.

To run EMAS, use `pyage.conf.femas_single` as the parameter, but make sure to set `AGENTS` environment variable to indicate how many aggregate-agents (islands) you want to run.


### Running your own configuration

Configuration module can be located anywhere in your system, so you can write your own config files. Config module should be visible on PYTHONPATH, and passed as argument to pyage.core.bootstrap (see above example).

To create your own configuration, you should start with copy of one of [built-in configuration sets](https://github.com/maciek123/pyage/tree/master/pyage/conf), then you can play with parameters.

