## Disaster Simulator

This is the source code of the Disaster Simulator for Multi-Agent System, currently supporting flooding environments. This simulator is inspired by the [Multi-Agent Programming Contest (MAPC)](https://multiagentcontest.org/2018/) and was initially developed by a team of students of [AGES](http://www.ages.pucrs.br/) at PUCRS.

[[img/masire-screenshot.png]]

## Run Simulation

To run the simulation, do the following steps:

- [**Setting environment**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Setting-environment)
- Type ```python3 start_system.py -conf <file-configuration>``` in the project root folder
  - if you don't have a configuration file, use the default config `files/config.json`
- Send command
  - [**Command list**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#commands)

## How it works

The simulation work in two layers, the API and the Simulator. The API layer, responsible to get the agents information, validating, send for the simulation and send back to the agent, when he call.
The simulation layer is responsible to process this action, changing its internal attributes and the agents attributes.The simulator have a graphic interface that shows what happens in the simulation on your browser, ```127.0.0.1:8000``` by default.

See everything in more detail in:
- [**API**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API)
- [**Simulator**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator)
- [**Graphic Interface**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface)