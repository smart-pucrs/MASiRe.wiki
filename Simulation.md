## Topics

- [**How the simulation works**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#how-the-simulation-works)
- [**Events**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#Events)
- [**Roles**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#Roles)
- [**Actions**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#Actions)

## How the simulation works

First of all, the simulation need to be initialized. The configuration file is passed to the World object in the Simulation to process.
The World take the file information's e create the events based on the file.
Now, World have a list with all events that will occur during the simulation.

After this, the simulation will wait for process the step, controlled by the API.

When API send the actions to process, the Simulator take every action and handle one by one, put every result in a list of actions results, formatting to json file and send back to the API.

## Events

The current events available in the simulation are:

- [**Event**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#event)
- [**Victim**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#victim)
- [**Photo**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#photo)
- [**Water sample**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#water-sample)
- [**Social Assets**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#social-assets)

### Event
The simulator work with a generic type of disaster event. In the configuration file, you can set some kind of properties that can be abstracted to real world. Example, you can defined if a event will be propagated along the region of origin, representing a flood disaster, or the speed reduction of that area.

The main event are responsible for generate all others events. A example of a event are:

```
     {
              "identifier": 0,
              "active": true,
              "dimensions": {
                  "location": {
                      "lat": -30.1098256,
                      "lon": -51.2115133
                  },
                  "radius": 0.11488385818638981,
                  "shape": "circle"
              },
              "type": "event",
              "keeped": bool,
              ...
      }
```

### Victim
The victims is create when a main event or photo is create. They have a life time and size generate randomly by the configuration file.
A victim have this format:

```
      {
              "identifier": 1,
              "lifetime": 18,
              "location": {
                   "lat": -30.1112706,
                   "lon": -51.2130629
              },
              "size": 5,
              "type": "victim"
       }
```

### Photo
Created when a main event begins, it have a list of victims what can only be visible if a agent analyzes it. 
A photo have this format:

```
       {
              "identifier": 2,
              "location": {
                   "lat": -30.110234,
                   "lon": -51.2119344
              },
              "size": 3,
              "type": "photo",
              "victims": []
        }
```

### Water sample
Created when a main event begins, can be collected by the agent and deliver to the CDM.
A water sample have this format:

```
        {
              "identifier": 3,
              "location": {
                   "lat": -30.1103825,
                   "lon": -51.2120283
              },
              "size": 4,
              "type": "water_sample"
         }
```

### Social assets

Social assets are agents who enter during the simulation to assist the an agents. The simulation generates all the social assets that are available during its execution. An agent can search for all social assets within a specific radius, passed by parameter. After a search, the social assets vector of the agent can have a social asset information like this example above.

```
{
       ...,
       "social_assets": [{
            "profession": profession<String>,
            "abilities": [...],
            "resources": [...],
            "location": {
                 "lat": lat<Float>,
                 "lon": lon<Float>
            }
       }]
}
```

If the agent who searched for the assets is interested in someone, a call is made for him to enter the simulation. When a social asset enters the simulation, it becomes an agent, containing the same characteristics as the originals, and can perform the same actions.

## Roles
When the agent is connected in the simulation, a role is attributed for him, randomly.

| Role |
| :---: |
| Car |
| Drone |
| Boat |

The features of each role is defined in the simulator configuration file, see more in [Simulation parameters](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters).

## Actions
The Actions available in the current version of the simulator are:
- [**pass**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#pass)
- [**move**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#move)
- [**takePhoto**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#takePhoto)
- [**rescueVictim**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#rescueVictim)
- [**analyzePhoto**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#analyzePhoto)
- [**collectWater**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#collectWater)
- [**deliverPhysical**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#deliverPhysical)
- [**receivePhysical**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#receivePhysical)
- [**deliverVirtual**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#deliverVirtual)
- [**receiveVirtual**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#receiveVirtual)
- [**searchSocialAsset**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#searchSocialAsset)
- [**requestSocialAsset**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#requestSocialAsset)
- [**carry**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#carry)
- [**getCarried**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#getCarried)
- [**deliverAgent**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#deliverAgent)
- [**deliverRequest**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#deliverRequest)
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
| [Failed_unknown_facility](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors)|
| [Failed_no_route](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors)|

### takePhoto
Take a photo of a flood area. This photo will be add in the virtual vector of the agent. A photo can have victims.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### rescueVictim
Get a victim in the current location. The victim is inserted in the physical storage of the agent.
This action can throw a error.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) | 
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### analyzePhoto
Analyze all photos in the virtual storage of the agent. If the photo have a victim, she is activated.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### collectWater
Collect a sample water in the current location.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) | 

### deliverPhysical

Action that deliver a physical object (victims or water samples). You can call it without passing the amount of the object to deliver, but only one object will be removed.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ item_type ] | [ String ] | type of the physical object to deliver |
| [ item_type , amount] | [ String , Int ] | type of the physical object to deliver and the amount |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_item](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_no_match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### receivePhysical

Action that allow a agent receive a physical item from other agent.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ item_type , amount , agent_token] | [ String , Int , String ] | type of the physical object to receive, the amount and the agent token that will deliver the item |
| [ item_type , agent_token] | [ String , Int ] | type of the physical object to deliver and the agent token that will deliver the item |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_item](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_no_Match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_Token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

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
| [Failed_unknown_token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_no_match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### receiveVirtual

Action that allow a agent receive a virtual item from other agent.

| Parameters | Type | Meaning |
|:-----:|:-----:|:-----:|
| [ item_type , amount , agent_token] | [ String , Int , String ] | type of the virtual object to receive, the amount and the agent token that will deliver the item |
| [ item_type , agent_token] | [ String , Int ] | type of the virtual object to deliver and the agent token that will deliver the item |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) | 
| [Failed_unknown_item](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_no_match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |


### searchSocialAsset

Search and list all social assets in the radius given. 

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ radius ] | [ Float ] | The radius the the search |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### requestSocialAsset

Open and wait a social asset connect to the simulation. The social asset must inform the requesting token and the current step in order to validate its connection in the simulation.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ id ] | [ Int ] | The id of the social asset |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_Social_Asset_request](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### carry

Action that allow an agent carry other agent. This action needs to be synchronized with ```getCarried``` action.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ token ] | [ String ] | Token of the agent that want to be carried |

This action can throw a error.

| Error |
|:---|
| [Failed_no_match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_capacity](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### getCarried

Action that allow an agent be carried to other agent. This action needs to be synchronized with ```carry``` action.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ token ] | [ String ] | Token of the agent that want to be carry this agent |

This action can throw a error.

| Error |
|:---|
| [Failed_no_match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### deliverAgent

Action that allow the agent deliver an agent carried. This action needs to be synchronized with ```deliverRequest``` action.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ token ] | [ String ] | Token of the agent that will be delivered |

This action can throw a error.

| Error |
|:---|
| [Failed_no_match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

### deliverRequest

Action that allow the agent be delivered from other agent. This action needs to be synchronized with ```deliverAgent``` action.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [ token ] | [ String ] | Token of the agent that will deliver |

This action can throw a error.

| Error |
|:---|
| [Failed_no_match](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |
| [Failed_unknown_token](https://github.com/smart-pucrs/DisasterSimulator/wiki/Agents#errors) |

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
| Failed_No_Macth | No action was found to synchronize the the action given |
| Failed_Capacity | The agent has no capacity enough |
| Failed_Unknown_Token | The token given don't exists |