This page describes algorithms which implementations are built into Pyage.

## Evolutionary algorithm
Pseudocode:

    Initialization: generate initial population
    while stop condition not reached:
        Evaluation: assign fitness value to each individual
        Selection: select the best-fit individuals for reproduction - parent
        Crossover: Parents give birth to new offspring
        Mutation: Random changes in individuals

Implemented by [Agent](https://github.com/maciek123/pyage/blob/master/pyage/core/agent/agent.py#L34)

Example configuration: [here](https://github.com/maciek123/pyage/blob/master/pyage/conf/fconf.py)

## Evolutionary multi-agent system (EMAS)
Pseudocode:

    Initialization: generate initial population of agents, each of them has a genotype and initial energy level
    while stop condition not reached:
        each agent agent can perform any of the following actions:
            Death if energy level falls below minimum
            Migrate (possibly to different physical machine)
            Move somewhere (inside the same computing island)
            Meet a neighbor which results in energy transfer to agent with higher fitness level and possibly reproduction

    Reproduction: 
        newborns genotype is created by crossing over parents genotypes and applying mutation operator
        both parents transfer some energy to newborn individual
        new agent is placed somewhere near its parents


Implemented by [EmasAgent](https://github.com/maciek123/pyage/blob/master/pyage/core/emas.py#L12)

Example configuration: [here](https://github.com/maciek123/pyage/blob/master/pyage/conf/femas_single.py)