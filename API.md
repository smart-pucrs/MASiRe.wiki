The API make the communication between the Simulator and the agents using json files.
When the start system is called, you can inform how the API will work. See how in [Simulation parameters](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters).

## Communicating with API
To send commands to API, use this URL:
```
http://localhost:<api-port>/<command>
```
 - <b> api-port: </b> Port of API.
 - <b> command : </b> A command listed below.

After sent a command, a json file is sent back to the agent informing the agent's situation.

### Commands: