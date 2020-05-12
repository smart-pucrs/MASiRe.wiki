### Actions available in MASiRe:
1. Actions for interacting with the simulator:
    - [**pass**](#pass)
    - [**searchSocialAsset**](#searchSocialAsset)
    - [**requestSocialAsset**](#requestSocialAsset)
2. Actions for interacting with the environment:
    - [**move**](#move)
    - [**charge**](#charge)
3. Actions for interacting with other agents:
    - [**deliverPhysical**](#deliverPhysical)
    - [**receivePhysical**](#receivePhysical)
    - [**deliverVirtual**](#deliverVirtual)
    - [**receiveVirtual**](#receiveVirtual)
    - [**carry**](#carry)
    - [**getCarried**](#getCarried)
    - [**deliverAgent**](#deliverAgent)
    - [**deliverRequest**](#deliverRequest)
4. Actions for completing tasks:
    - [**takePhoto**](#takePhoto)
    - [**rescueVictim**](#rescueVictim)
    - [**analyzePhoto**](#analyzePhoto)
    - [**collectWater**](#collectWater)
5. [Common Errors](#errors)

---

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