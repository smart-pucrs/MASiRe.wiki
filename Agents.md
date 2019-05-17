This page contains the information about the agent and how it operates in the simulation environment.
## Topics

- [**Agent Structure**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#agent-structure)
- [**Roles**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#Roles)

## Agent Structure
The agent structure contains this format:

```
   {
            "abilities": [
                [
                    "photo",
                    7.2,
                    2.3
                ],
                [
                    "victim",
                    0
                ],
                [
                    "water",
                    0
                ]
            ],
            "actual_battery": 20,
            "destination_distance": 0,
            "is_active": true,
            "last_action": "pass",
            "last_action_result": true,
            "location": [
                -30.10886594295846,
                -51.210424290064694
            ],
            "max_charge": 20,
            "physical_capacity": 10,
            "physical_storage": 1,
            "physical_storage_vector": [],
            "role": "drone",
            "route": [],
            "social_assets": [],
            "speed": 7,
            "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoiY2FyIn0.7son9oUUuWMMG7rvYElgZmZE0U9c88S3eUkQJzSTU5k",
            "virtual_capacity": 10,
            "virtual_storage": 10,
            "virtual_storage_vector": []
        }
```

When the agent connect with the simulator or get a job sent, the API return the perceptions of the simulation in a Dictionary contains the agent status, like the one above.

## Roles
When the agent is connected in the simulation, a role is attributed for him, randomly, and create a restriction for his actions.

| Role | Restrictions|
| :---: | :---: |
| Car | Cannot move in flood area |
| Drone | Cannot carry a social asset |
| Boat | Cannot move in a area out of flood radius |

The features of each role is defined in the simulator configuration file, see more in [Simulation parameters](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters).