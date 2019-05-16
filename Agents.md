## Agent Structure
## Personal Perceptions
## Roles
When the agent is connected in the simulation, a role is attributed for him, randomly, and create a restriction for his actions.

| Role | Restrictions|
| :---: | :---: |
| Car | Cannot move in flood area |
| Drone | Cannot carry a social asset |
| Boat | Cannot move in a area out of flood radius |

The features of each role is defined in the simulator configuration file, see more in [Configuring the Simulator]().
## Actions
### Move
Move the agent on the map. As parameters, requires a list with the latitude and longitude of destiny coordinate or the name of a facility.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ latitude , longitude ] | [ Float , Float ] | Coordinate x and y of the destination |
| [ facility ] | [ String ] | The facility destination |

Can return a error message.

| Error | Message |
|:---:|:---:|
| Failed_wrong_param | Less than 1 or more than 2 parameters were given |
| Failed_wrong_param | Unknown Facility |
| Failed_insufficient_battery | Not enough battery to complete this step |

### photograph
Take a photo of a flood area.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

Can return a error message.

| Error | Message |
| :---: | :---: |
| Failed_wrong_param | Parameters were given |
| Failed_location | The agent is not in a location with a photograph event |

### rescue_victim
Get a victim in the current location. The victim is inserted in the physical storage of the agent.

| Error | Message |
|:---:|:---:|
| Failed_wrong_param | Parameters were given |
| Failed_location | No victim by the given location is known |

### analyze_photo
Analyze all photos in the virtual storage of the agent. If the photo have a victim, she becomes known.

| Error | Message |
| :---: | :---: |
| Failed_wrong_param | Parameters were given |
| Failed_item_amount | The agent has no photo to analyze |

### collect_water
Collect a sample water in the current location.

| Error | Message |
|:---:|:---:|
| Failed_wrong_param | Parameters were given |
| Failed_location | The agent is not in a location with a water sample |

### deliver_physical
    
| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ type ] | String | type of the physical object to deliver |
| [ type , amount] | [ String , Int ] | type of the physical object to deliver and the amount |

| Error | Message |
|:---:|:---:|
| Failed_wrong_param | Less than 1 or more than 2 parameters were given |
| Failed_location | The agent is not located at the CDM |
| Failed_item_amount | The agents has no victims or water samples to deliver |
| Failed_unknown_item | No physical item with this ID is stored |
| Failed_invalid_kind | Invalid item to deliver |
| Failed_item_amount | The given amount is less than 1 |
| Failed_item_amount | The given amount is greater than what the agent is capable of carrying | 
| Failed_unknown_item | No item by the given name is known |