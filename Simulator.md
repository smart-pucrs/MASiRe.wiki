## Topics

- [**How the simulation works**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#how-the-simulation-works)
- [**Events**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#Events)
- [**Actions**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#Actions)

## How the simulation works

First of all, the simulation need to be initialized. The configuration file is passed to the World object in the Simulation to process.
The World take the file information's e create the events based on the file.
Now, World have a list with all events that will occur during the simulation.

After this, the simulation will wait for process the step, controlled by the API.

When API send the jobs to process, the Simulator take every action and handle one by one, put every result in a list of actions results, formatting to json file and send back to the API.

## Events

The simulation have, in the current version, the events listed below:

- [**Flood**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#flood)
- [**Victim**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#victim)
- [**Photo**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#photo)
- [**Water sample**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#water-sample)

### Flood
The Flood is the main event of the simulation because is responsible to generate the victims,photos and samples water. When a Flood is create, a list of nodes is put as his attribute, defining that area as flood area.
Only boats and drone can move in a flood area.
A flood have this format:

```
     {
              "active": true,
              "dimensions": {
                  "coord": [
                      -30.1098256,
                      -51.2115133
                  ],
                  "radius": 0.11488385818638981,
                  "shape": "circle"
              },
              "type": "flood"
      }
```

### Victim
The victims is create when a flood or photo is create. They have a life time and size generate randomly by the configuration file.
A victim have this format:

```
      {
              "lifetime": 18,
              "location": [
                   -30.1112706,
                   -51.2130629
              ],
              "size": 5,
              "type": "victim"
       }
```

### Photo
Created when a flood begins, it have a list of victims what can only be visible if a agent analyzes it. 
A photo have this format:

```
       {
              "location": [
                   -30.110234,
                   -51.2119344
              ],
              "size": 3,
              "type": "photo",
              "victims": []
        }
```

### Water sample
Created when a flood begins, can be collected by the agent and deliver to the CDM.
A water sample have this format:

```
        {
              "location": [
                   -30.1103825,
                   -51.2120283
              ],
              "size": 4,
              "type": "water_sample"
         }
```

## Actions
The Actions available in the current version of the simulator are:
- [**pass**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#pass)
- [**move**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#move)
- [**photograph**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#photograph)
- [**rescue_victim**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#rescue_victim)
- [**analyze_photo**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#analyze_photo)
- [**collect_water**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#collect_water)
- [**deliver_physical**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#deliver_physical)
- [**deliver_virtual**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#deliver_virtual)
- [**search_social_asset**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#search_social_asset)
- [**get_social_asset**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#get_social_asset)
- [**charge**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#charge)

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
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_insufficient_battery](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### photograph
Take a photo of a flood area.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### rescue_victim
Get a victim in the current location. The victim is inserted in the physical storage of the agent.
This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) | 
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### analyze_photo
Analyze all photos in the virtual storage of the agent. If the photo have a victim, she becomes known.
This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### collect_water
Collect a sample water in the current location.
This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) | 

### deliver_physical

Action that deliver a physical object (victims or water samples). You can call it without passing the amount of the object to deliver, but only one object will be removed.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ item_type ] | [ String ] | type of the physical object to deliver |
| [ item_type , amount] | [ String , Int ] | type of the physical object to deliver and the amount |

This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_unknown_item](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### deliver_virtual

Action that deliver a virtual object (photo). You can call it without passing the amount of the object to deliver, but only one object will be removed.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ item_type ] | [ String ] | type of the virtual object to deliver |
| [ item_type , amount ] | [ String , Int ] | type of the virtual object to deliver and amount |

This action can throw a error.

|Error|
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_item_amount](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) | 
| [Failed_unknown_item](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### search_social_asset
This action search a social asset closes to the agent. If founded, the social asset is inserted in the physical storage.

| Parameters | Type | Meaning |
|:---:|:---:|:---:|
| [ profession ] | [ String ] | The profession of social asset to search |

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_no_social_asset](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### get_social_asset

This action can throw a error.

| Error |
| :--- |
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_invalid_kind](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_no_social_asset](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

### charge
This action fully charges the agent battery. Can only be called in the CDM.

| Parameters | Type | Meaning |
| :---: | :---: | :---: |
| [] | empty | Do not receive parameters |


This action can throw a error.

| Error |
|:---|
| [Failed_wrong_param](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |
| [Failed_location](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulator#errors) |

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