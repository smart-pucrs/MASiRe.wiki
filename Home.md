## Disaster Simulator

This is the source code of the Disaster Simulator for Multi-Agent Sysmte, currently supporting flooding environments. This simulator is inspired by the Multi-Agent Programming Contest (MAPC) and was initially developed by a team of students of AGES at PUCRS.

## How it works

The simulation work in layers. The API layers, responsible to get the agents information, validating, send to simulation and send back to the agent, when his ask.
The simulation layer is responsible to process this action, changing its internal attributes and the agents attributes.