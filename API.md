The API make the communication between the Simulator and the agents using json files.
When the ```start_system.py``` is called, you can inform how the API will work. See how in [Simulation parameters](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters).

### Topics:
- [**How this works:**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#how-this-works)
- [**Communicating with API:**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#communicating-with-api)
    - [**Commands:**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#commands)
        - [**Connect agent**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#connect-agent)
        - [**Validate agent**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#validate-agent)
        - [**Connect a social asset**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#connect-social-asset)
        - [**Send action**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#send-action)
        - [**Disconnect agent**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#disconnect-agent)
        - [**Services**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#Services)
- [**Socket communication**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#socket-communication)
    - [**Events**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#events)
        - [**Initial percepts**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#initial-percepts)
        - [**Percepts**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#percepts)
        - [**End**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#end)
        - [**Bye**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#bye)

# How this works

When you execute ```start_system.py```, the API only will be available when the simulation finishes initializing the environment.After that, the agents have a specific time to connect and validate the connection with the API. When a connection is established, the map and agent initial percepts are sent to the agent connected.

Finishing the connection step, by all agents connected or timeout, the  percepts of environment is sent to all agents e the API wait for all actions or the timeout.

With all actions, or timeout, the API send the actions for the simulator and wait for the result. After receive the result, the API will format the response for all agents and for the graphic interface with the information that this entities needed. 

This cycle will repeated until the last step of the simulator. After that, if has another map to be process, the API will send a report for all agents and the initial percepts of the new environment.

# Communicating with API

The API communicates between the agents, the simulator and the graphical interface.

## Commands
### Connect agent
To connect the agent to  API, send a json object with the format below as a **HTTP** request to ```http://<base-url>:<api-port>/connect_agent```.

```
{
	"name": example_name<String>,
	<Attribute> : <Value> ...
}
```

For the connection to succeed, you must enter at least the name of the agent in the json object sent.
After that, a token will be given to the agent as response. This token will be necessary to make all iterations with the API.

Now all messages from API to Agent or vice-versa will happens using Socket.

### Validate agent

To validate a agent, just emit a event "register_agent" with the token given when the connection was established as string.

```"Token"```

### Connect Social Asset

A social asset just can be connected during the simulation steps. To connect the asset, the agent must send a json object with the Token that made the request, the Current step of the simulation and the information of the social asset, like the agent connection phase, as **HTTP** request to ```http://<base-url>:<api-port>/connect_agent```.

Example: 

```
{
       "main_token": token<String>,
       "step": current_step<Int>,
       "name": name_of_asset<String>
}
```

After that, emit the event ```register_agent``` with the token received. The nexts steps will be the same as a normal agent.

### Send Action

To send a action for the API, emit the event "send_action" with a json object as below.

```
{
       "token": token<String>,
       "action": action<String>,
       "parameters": [...]           //parameters of the action chosen
}
```

To see all actions available and yours parameters, go to ..... 

### Disconnect agent
To disconnect a agent, just emit the event "disconnect_agent" with his token and will be done.

```
{
      "token": token<String>
}
```
### Services

The simulation also provide kinds of services that can be called in every moment of the simulation to help the agent. All services call messages contains what service can access and your parameters.

The current services available are:

#### Route Calculator

This service calculate a route from the initial to target position, considering the speed reduction of the active events. The parameters are:

```
{
       "service": "calculate_route",
       "parameters": [start_lat<float>, start_lon<float>, end_lat<float>, end_lon<float>, agent_abilities<list>, agent_speed<int>]
}
```

# Socket communication

For the API/Agents communication, we use socketio which provide a real-time bi-lateral message exchange.
All messages are made by a **protocol** defined as:

```
{
      "type": type<String>,
      "attribute": ...,
      ....
}
```

The **type** of message will define which attribute will be passed in the message.

## Events

The API works with four type of messages:

### Initial percepts

Sent after the agent registers, contains all percepts of map and the agent in self that will not change along the simulation, like agent type, agent speed (for now, the simulation dont allow agents upgrades) and map boundaries.

```
{
      "type": "initial_percepts",
      "map_percepts": { ... map attributes ...},
      "agent_percepts": { ... agents attributes ... }
}
```

### Percepts

Sent along the simulation after the simulator process all actions. Contains the agents and the environment percepts.

```
{
       "type": "percepts",
       "agent": { ... agents percepts ... },
       "environment": { ... environment percepts ... }
}
```

### End

Sent after the last step are processed. Contains a report of the agent during the current match, with the total events completed. Also, this message means that the simulation will be restarted, so the agent can reset all your information and wait for the next percepts.

```
{
       "type": "end",
       "report": { ... report itens ...}
}
```

### Bye

Sent after the simulation process all matches defined. Contains a report for the agent during all the matches. Also means that the simulation will be finished.

```
{
       "type": "bye",
       "report": { ... report itens ...}
}
```