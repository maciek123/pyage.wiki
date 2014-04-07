Pyage is agent-based platform for running evolutionary computations, written in python.

## Installation and running

Pyage runs on Python 2.X.

Pyage is hosted on [pypi](https://pypi.python.org/pypi/pyage), so you can install it using easy_install or pip command-line tool.
You should also install Pyro4 to allow running in distributed mode, currently version 4.17 is required.
```
easy_install pyage
easy_install Pyro4==4.17
```

Verify your installation with:
`python -m pyage.core.bootstrap pyage.conf.test_conf` It should run an example config built into pyage. Inspect pyage logfile for any errors.

To run EMAS, use `pyage.conf.femas_single` as the parameter, but make sure to set `AGENTS` environment variable to indicate how many aggregate-agents (islands) you want to run.


### Running your own configuration

Configuration module can be located anywhere in your system, so you can write your own config files. Config module should be visible on PYTHONPATH, and passed as argument to pyage.core.bootstrap (see above example).

To create your own configuration, you should start with copy of one of [built-in configuration sets](https://github.com/maciek123/pyage/tree/master/pyage/conf), then you can play with parameters.

Example configuration for EMAS would be:
```python
from pyage.core import address
from pyage.core.agent.agent import unnamed_agents
from pyage.core.agent.aggregate import AggregateAgent
from pyage.core.emas import EmasService
from pyage.core.locator import GridParentLocator
from pyage.core.migration import ParentMigration
from pyage.core.stats.gnuplot import TimeStatistics, StepStatistics
from pyage.core.stop_condition import StepLimitStopCondition
from pyage.solutions.evolution.crossover import SinglePointCrossover
from pyage.solutions.evolution.evaluation import FloatRastriginEvaluation
from pyage.solutions.evolution.initializer import float_emas_initializer
from pyage.solutions.evolution.mutation import UniformFloatMutation

agents_count = lambda: 5
agents = unnamed_agents(agents_count, AggregateAgent)

stop_condition = lambda: StepLimitStopCondition(1000)

aggregated_agents = lambda: float_emas_initializer(40, energy=100, size=50, lowerbound=-10, upperbound=10)

emas = EmasService

minimal_energy = lambda: 0
reproduction_minimum = lambda: 90
migration_minimum = lambda: 120
newborn_energy = lambda: 100
transferred_energy = lambda: 40

evaluation = FloatRastriginEvaluation
crossover = SinglePointCrossover
mutation = lambda: UniformFloatMutation(probability=1, radius=1)

address_provider = address.SequenceAddressProvider

migration = ParentMigration
locator = GridParentLocator


stats = StepStatistics
```

Parameters you may want to change:
- **agents_count** is the number of islands
- **float_emas_initializer(40, energy=100, size=50, lowerbound=-10, upperbound=10)** determines initial configuration inside every islands: 40 is size of the genotype, energy is initial value of agents energy, size is equal to number of agents initially placed on each island, and last two parameters denote range for random initial values into genotypes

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


### Running on many machines

Pyage can be run in distributed mode. It can be done in following steps:
* make sure all machines can open connection to each other (no blocking iptables etc.)
* on one of the machines run Pyro nameserver: `python -Wignore -m Pyro4.naming -n IP` IP should be replaced with actual IP address of this machine. We will refer to it as NS_IP.
* on all machines:
 1. set NS_HOSTNAME env. variable to value of NS_IP (ip of nameserver)
 2. set PYRO_HOST variable to ip of current machine
 3. Make sure to use `migration = PyroMigration` in your cofig module
 4. Run it as always: `python -m pyage.core.bootstrap CONF` replacing conf with your config module

## Example config file
Example configuration for running EMAS in distributed mode:
```python
# coding=utf-8
import os
import Pyro4

from pyage.core import address
from pyage.core.agent.agent import unnamed_agents
from pyage.core.agent.aggregate import AggregateAgent
from pyage.core.emas import EmasService
from pyage.core.locator import GridParentLocator
from pyage.core.migration import Pyro4Migration
from pyage.core.statistics import TimeStatistics
from pyage.core.stop_condition import StepLimitStopCondition
from pyage.solutions.evolution.crossover import SinglePointCrossover
from pyage.solutions.evolution.evaluation import FloatRastriginEvaluation
from pyage.solutions.evolution.initializer import float_emas_initializer
from pyage.solutions.evolution.mutation import UniformFloatMutation

agents_count = lambda: 5
agents = unnamed_agents(agents_count, AggregateAgent)
stop_condition = lambda: StepLimitStopCondition(100)
aggregated_agents = lambda: float_emas_initializer(40, energy=100, size=50, lowerbound=-10, upperbound=10)
emas = EmasService

minimal_energy = lambda: 0
reproduction_minimum = lambda: 90
migration_minimum = lambda: 120
newborn_energy = lambda: 100
transferred_energy = lambda: 40

evaluation = FloatRastriginEvaluation
crossover = SinglePointCrossover
mutation = lambda: UniformFloatMutation(probability=1, radius=1)
address_provider = address.SequenceAddressProvider

migration = Pyro4Migration

locator = GridParentLocator
ns_hostname = lambda: os.environ['NS_HOSTNAME']
pyro_daemon = Pyro4.Daemon()
daemon = lambda: pyro_daemon

stats = TimeStatistics
```

To learn implementaion details of migrating agents while running in distributed mode, read [Migration](https://github.com/maciek123/pyage/wiki/Migration) page.