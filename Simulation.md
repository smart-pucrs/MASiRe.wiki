## Topics

- [**How the simulation works**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#how-the-simulation-works)
- [**Events**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#Events)

## How the simulation works

First of all, the simulation need to be initialized. The configuration file is passed to the World object in the Simulation to process.
The World take the file information's e create the events based on the file.
Now, World have a list with all events that will occur during the simulation.

After this, the simulation will wait for process the step, controlled by the API.

When API send the jobs to process, the Simulator take every action and handle one by one, put every result in a list of actions results, formatting to json file and send back to the API.

## Events

The simulation have, in the current version, the events listed below:

- [**Flood**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#flood)
- [**Victim**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#victim)
- [**Photo**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#photo)
- [**Water sample**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#water-sample)
- [**Social Assets**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation#social-assets)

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

### Social assets

Social assets are agents who enter during the simulation to assist the original agents. The simulation generates all the social assets that are available during its execution. When an agent searches for any assets within a given radius, all that are within the area and available at that step are returned. 

If the agent who searched for the assets is interested in someone, a call is made for him to enter the simulation. When a social asset enters the simulation, it becomes an agent, containing the same characteristics as the originals, and can perform the same actions.

```
not implemented yet
```