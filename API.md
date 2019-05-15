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