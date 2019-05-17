This page contains the information about the agent and how it operates in the simulation environment.
## Topics

- [**Agent Structure**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#agent-structure)
- [**Roles**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#Roles)
- [**Actions**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#Actions)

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
## Actions
The Actions available in the current version of the simulator are:
- [**pass**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#pass)
- [**move**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#move)
- [**photograph**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#photograph)
- [**rescue_victim**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#rescue_victim)
- [**analyze_photo**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#analyze_photo)
- [**collect_water**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#collect_water)
- [**deliver_physical**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#deliver_physical)
- [**deliver_virtual**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#deliver_virtual)
- [**search_social_asset**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#search_social_asset)
- [**get_social_asset**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#get_social_asset)
- [**charge**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#charge)

### pass
This action does nothing. Its can be used for wait a flood starts.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action does not throws errors

### move
Move the agent on the map. As parameters, requires a list with the latitude and longitude of destiny coordinate or the name of a facility.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ latitude , longitude ] | [ Float , Float ] | Coordinate x and y of the destination |
| [ facility ] | [ String ] | The facility destination |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_insufficient_battery](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### photograph
Take a photo of a flood area.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### rescue_victim
Get a victim in the current location. The victim is inserted in the physical storage of the agent.
This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) | 
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### analyze_photo
Analyze all photos in the virtual storage of the agent. If the photo have a victim, she becomes known.
This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### collect_water
Collect a sample water in the current location.
This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) | 

### deliver_physical

Action that deliver a physical object (victims or water samples). You can call it without passing the amount of the object to deliver, but only one object will be removed.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ [ item_type ] ] | String | type of the physical object to deliver |
| [ [ item_type , amount] | [ String , Int ] | type of the physical object to deliver and the amount |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_item](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### deliver_virtual

Action that deliver a virtual object (photo). You can call it without passing the amount of the object to deliver, but only one object will be removed.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ item_type ] | [ String ] | type of the virtual object to deliver |
| [ item_type , amount ] | [ String , Int ] | type of the virtual object to deliver and amount |

This action can throw a error.

|Error|
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) | 
| [Failed_unknown_item](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### search_social_asset
This action search a social asset closes to the agent. If founded, the social asset is inserted in the physical storage.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ profession ] | [ String ] | The profession of social asset to search |

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_no_social_asset](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### get_social_asset

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_no_social_asset](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### charge
This action fully charges the agent battery. Can only be called in the CDM.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |


This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### Errors

| Error | Meaning |
|:---|:---:|
| Failed_wrong_param | The parameters given do not match with the requirements action |
| Failed_location | The current location does not have the event requires |
| Failed_item_amount | The amount informed is not compatible with the item amount |
| Failed_unknown_item | The agent does not have the item informed |
| Failed_invalid_kind | The item kind informed does not exits |
| Failed_unknown_facility | The facility informed does not exits |
| Failed_no_route | The destination does not have a valid route |
| Failed_capacity | The agent's capacity has reached the limit |
| Failed_no_social_asset | The social asset informed was not found |