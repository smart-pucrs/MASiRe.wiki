The API make the communication between the Simulator and the agents using json files.
When the start system is called, you can inform how the API will work. See how in [Simulation parameters](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters).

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
First command to connect to server. This command can only be sent until the API wait time expires.Return a string containing the token agent.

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
After try to connect the agent, the API return a result of the operation in a json file.
```
        {
          "can_connect": True or False,
          <"data": agent_token> or <"message": message>
        }
```
**Messages:**
- **"Agent already connected"**: The sent token is already registered in the API.
- **"Time is up"**: The period to connect agents already ended.
- **"All possible"**: The simulator reached the maximum capacity. 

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
          "agent_response": agent_response,
          if some error occur:
              "message": message
        }
```
**Messages:**
- **"Token is not a string":** The token sent is not a string.
- **"Token not registered":** The token submitted was not previously registered.
- **"Simulation is not online":** The simulator has not started yet.

### send_job:
Command to send a job for a specific agent.

**Type:** POST
```
    {
      "token": < token >,
      "action": < action name >,
      "parameters": [ <p1> ] or [ <p1> , <p2> ]
    }
```
**Return:**
After add the job, the API return a notification of the process.
```
        {
          "job_delivered": True or False,
          if success:
             "time": < time until the time_ended is called >
          else:
             "message": < message >
        }
```
**Messages:**
- **"Simulation already finished":** The simulator already finished.
- **"Simulation still receiving connections":** The simulation still receiving connections until the wait time end.
- **"Token not registered":** The sent token is not registered in the simulator.
- **"The agent has already sent a job":** The agent can only send one job per step.
### get_job:
Command to get a result job of the last step process by the simulator.

**Type:** POST
```
    "<token>"
```
**Return:**
```
        {
           if success:
              "simulation_state": <simulation state>
           else:
              "response": False,
              "message": message
        }
```
The simulation state contains the action agent result, the current event in the simulation and the pending event.

**Messages:**
- **"Simulation already finished":** The simulator already finished.
- **"Simulation ended":** The simulation ended.
- **"Token not registered":** The sent token is not registered in the simulator.
- **"No data from simulation":** The simulation has not processed any steps yet.

### time_ended:
Command to make the simulator process all jobs sent.

**Type:** GET

**Return:**

The API return a empty string.