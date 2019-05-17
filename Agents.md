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

This action can throw a error.

| Error |
|:---:|
| Failed_wrong_param |
| Failed_insufficient_battery |

### photograph
Take a photo of a flood area.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action can throw a error.

| Error |
| :---: |
| Failed_wrong_param |
| Failed_location |

### rescue_victim
Get a victim in the current location. The victim is inserted in the physical storage of the agent.
This action can throw a error.

| Error |
|:---:|
| Failed_wrong_param | 
| Failed_location |

### analyze_photo
Analyze all photos in the virtual storage of the agent. If the photo have a victim, she becomes known.
This action can throw a error.

| Error |
| :---: |
| Failed_wrong_param |
| Failed_item_amount |

### collect_water
Collect a sample water in the current location.
This action can throw a error.

| Error |
|:---:|
| Failed_wrong_param |
| Failed_location | 

### deliver_physical
    
| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ type ] | String | type of the physical object to deliver |
| [ type , amount] | [ String , Int ] | type of the physical object to deliver and the amount |

This action can throw a error.

| Error |
|:---:|
| Failed_wrong_param |
| Failed_location |
| Failed_item_amount |
| Failed_unknown_item |
| Failed_invalid_kind |

### Errors

| Error | Meaning |
|:---:|:---:|
| Failed_wrong_param |
| Failed_location |
| Failed_item_amount |
| Failed_unknown_item |
| Failed_invalid_kind |
| Failed_unknown_facility |
| Failed_no_route |
| Failed_capacity |
| Failed_no_social_asset |