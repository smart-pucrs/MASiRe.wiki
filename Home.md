## Disaster Simulator

This is the source code of the Disaster Simulator for Multi-Agent Sysmte, currently supporting flooding environments. This simulator is inspired by the Multi-Agent Programming Contest (MAPC) and was initially developed by a team of students of AGES at PUCRS.

## How it works

The simulation work in two layers, the API and the Simulator. The API layer, responsible to get the agents information, validating, send for the simulation and send back to the agent, when he call.
The simulation layer is responsible to process this action, changing its internal attributes and the agents attributes.

See everything else exposed in:
- [**API**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API)
- [**Simulator**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator)