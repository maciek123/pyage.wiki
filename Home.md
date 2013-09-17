Pyage is agent-based platform for running evolutionary computations, written in python.

## Installation and running

Pyage is hosted on [pypi](https://pypi.python.org/pypi/pyage), so you can install it using easy_install or pypi command-line tool.

Verify your installation with:
`python -m pyage.core.bootstrap pyage.conf.test_conf` It should run an example config built into pyage. Inspect pyage logfile for any errors.

To run EMAS, use `pyage.conf.femas_single` as the parameter, but make sure to set `AGENTS` environment variable to indicate how many aggregate-agents (islands) you want to run.


### Running your own configuration

Configuration module can be located anywhere in your system, so you can write your own config files. Config module should be visible on PYTHONPATH, and passed as argument to pyage.core.bootstrap (see above example).

To create your own configuration, you should start with copy of one of [built-in configuration sets](https://github.com/maciek123/pyage/tree/master/pyage/conf), then you can play with parameters.

### Extending platform with your own components

Pyage is highly flexible so you are welcome to implement new components.

Suppose that you want to customize statistics collected during simulation and receive them via SMS. 
You should then implement [https://github.com/maciek123/pyage/blob/master/pyage/core/statistics.py](statistics) component. It is very simple and has only two methods:
* update, called after every step
* summarize, called when computations are done

In our case it may be for example:

```python
from pyage.core.statistics import Statistics

class SmsStatistics(Statistics):
    def update(self, step_count, agents):
        pass #do nothing

    def summarize(self, agents):
        msg = "computation finished" # add more details here if needed
        self.__send_sms(msg, YOUR_PHONE_NR)

    def __send_sms(msg, nr):
         #SMS sending logic here
```

and then our new sms statistics module can be use in configuration file: 
`stats = SmsStatistics`
