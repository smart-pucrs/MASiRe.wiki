The API make the communication between the Simulator and the agents using json files.
When the ```start_system.py``` is called, you can inform how the API will work. See how in [Simulation parameters](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters).

### Topics:
- [**How this works:**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#how-this-works)
- [**Communicating with API:**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#communicating-with-api)
    - [**Commands:**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#commands)
        - [**connect_agent**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#connect_agent-)
        - [**validate_agent**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#validate_agent)
        - [**send_job**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#send_job)
        - [**get_job**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#get_job)
        - [**time_ended**](https://github.com/smart-pucrs/DisasterSimulator/wiki/API#time_ended)

# How this works

When you execute ```start_system.py```, the API only will be available when the simulation finishes initializing the environment. After this, the agents have a specific time to connect and validate the connection with the API.

Now that the connections are complete, the agents send your jobs, one per step, and the API is adding in a list.
When the time step ends, all jobs are sent to the simulation to be processed and the result of this jobs is storage. The agent needs to request the action result to the API sending your token.

After all steps are completed. The simulation end and the API will inform that the simulation ended for all requests.

# Communicating with API
The communication between the agent and API is made with json files. To send commands to API, use this URL:
```
http://localhost:<api-port>/<command>
```
 - **api-port:** Port of API.
 - **command:** A command listed below.

After sent a command, a json file is sent back to the agent informing the agent's situation.

## Commands:
### connect_agent :
First command to connect to server. This command can only be sent until the API wait time expires.

**Type:** POST
```
       {
              "name": "example_name",
              "<attribute>": <data>,
              ...
       }
```
The minimum required information is the **name** of the agent.

**Return:**
```
        {
              "can_connect": Boolean,
              "data": String,
              "message": String
        }
```
- **can_connect:**  "true" if the agent can connect, otherwise "false". 
- **data:** <token> if the agent connected, otherwise a empty string.
- **message:**
    - **"Agent already connected"**: The sent token is already registered in the API.
    - **"Time is up"**: The period to connect agents already ended.
    - **"All possible"**: The simulator reached the maximum capacity.
    - **""**: Nothing wrong occurred.

### validate_agent:
After connect a agent, the agent needs to validate the token to receive the agent's initial perceptions.

**Type:** POST
```
      "<token>"
``` 
**Return:**

After connect the agent with the Simulator, the API return the initial perceptions and the duration of each step, all this in the agent_response:
```
        {
              "agent_connected": Boolean,
              "info": Dictionary,
              "time": Int,
              "message": String
        }
```
- **agent_connected:** "true" if the agent was connected, otherwise "false".
- **info:** The initial perceptions of the simulation if the agent connected, otherwise a empty dictionary.

```
        "agent": {agent structure},
                "initial_percepts": [
                    {
                        "centerLat": -30.110815,
                        "centerLon": -51.21199,
                        "id": "2018-SampleSimulation",
                        "map": "files/map.osm",
                        "maxLat": -30.10862,
                        "maxLon": -51.2076,
                        "minLat": -30.11301,
                        "minLon": -51.21638,
                        "proximity": 0.00005
                    },
                    {
                        "flood": {flood info},
                        "photos": [photos...],
                        "victims": [victims...],
                        "water_samples": [water_samples...]
                    }
                ]
            },
            "message": "Validated agent",
            "time": 2.167011260986328
```

- **time:** The time left until the simulation start to process the steps if agent connected, otherwise the value "0".
- **Messages:**
    - **"Token is not a string":** The token sent is not a string.
    - **"Token not registered":** The token submitted was not previously registered.
    - **"Simulation is not online":** The simulator has not started yet.
    - **"":** Nothing wrong occurred.

### send_job:
Command to send a job for a specific agent.

**Type:** POST
```
       {
              "token": String,
              "action": String,
              "parameters": List
       }
```
- **token:** The token given by the API.
- **action:** A action listed in [Actions](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#Actions).
- **parameters:** The parameters of action.

**Return:**
After add the job, the API return a notification of the process.
```
        {
              "job_delivered": Boolean,
              "time": Int
              "message": String
        }
```
- **job_delivered:** "true" if the job was sent, otherwise "false".
- **time:** The time left until the simulation start to process the new step if the job was sent, otherwise the value "0".
- **Messages:**
    - **"Simulation already finished":** The simulator already finished.
    - **"Simulation still receiving connections":** The simulation still receiving connections until the wait time end.
    - **"Token not registered":** The sent token is not registered in the simulator.
    - **"The agent has already sent a job":** The agent can only send one job per step.
    - **"":** Nothing wrong occurred.
### get_job:
Command to get a result job of the last step process by the simulator.

**Type:** POST
```
    "<token>"
```
**Return:**
```
        {
              "simulation_state": Dictionary,
              "response": Boolean,
              "message": String
        }
```
- **simulation_state:** A dictionary containing the result of the action agent(**"action_results"**), the current and pending event of the simulator(**"current_event"** and **"pending_event"**).
```
        "simulation_state": {
                "action_results": {
                    agent Structure,
                "events": {
                    "current_event": {
                        "flood": {...},
                        "photos": [
                            {photo1, photo2, ...}
                        ],
                        "victims": [
                            {victim1, victim2, ...}
                        ],
                        "water_samples": [
                            {water_sample1, water_sample2, ...}
                        ]
                    },
                    "pending_events": [
                        [],
                        [],
                        [],
                        [],
                        []
                    ]
                }
            }
```
- **response:** "true" if nothing wrong occurred, otherwise "false".
- **Messages:**
    - **"Simulation already finished":** The simulator already finished.
    - **"Simulation ended":** The simulation ended.
    - **"Token not registered":** The sent token is not registered in the simulator.
    - **"No data from simulation":** The simulation has not processed any steps yet.
    - **"":** Nothing wrong occurred.
### time_ended:
Command to make the simulator process all jobs sent.

**Type:** GET

**Return:**

The API return a empty string.