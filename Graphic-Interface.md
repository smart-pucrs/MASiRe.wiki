## Topics

- [**Interface**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#interface)
- [**Record a Simulation**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#record-simulation)
- [**Replay**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#replay)

### Interface
All message send from API to Multiagent System also is sent to the monitors connected by Socket.
All possible messages can be found in [protocol](https://github.com/smart-pucrs/DisasterSimulator/wiki/Protocol).

- [**Connect a Monitor**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#connect-a-monitor)
- [**Disconnect a Monitor**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#disconnect-a-monitor)
- [**Data Structure**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#data-structure)
#### Connect a Monitor

To connect a monitor to the API, you just instantiate a new socket object, binding to the API url, emit a ```'connect monitor'``` event and done.

#### Disconnect a Monitor

To disconnect a monitor to the API, just emit a ```'disconnect monitor'``` event.

#### Data Structure

Every message sent from API is storage in the monitor class, that responsible to managing the current match and step of Graphic Interface. This data is send to html page and handle in javascript.The API protocol can be found at this link. The data structure of each event is detailed below.

##### Initial percepts:

```
{
   'status': 1 if everything is fine, otherwise 0,
   'map_percepts': {
      'osm': 'files/map1.osm',
      'minLon': -51.1475000,
      'maxLon': -51.1068000,
      'minLat': -29.7911000,
      'maxLat': -29.7701000,
      'centerLat': -29.7806000,
      'centerLon': -51.1271500
   },
   'message': '' if everything is fine, otherwise a string with the error
}
```
##### Percepts:

```
{
   'status': 1 if everything is fine, otherwise 0,
   'environment': {
       'events': {...}    // same format of the events sent to the agents,
       'step': step,     // int that represent the current step,
   },
   'total_steps': maxstep    // int that represent the amount of steps
   'message': '' if everything is fine, otherwise a string with the error
}
```

##### End and Bye:

```
{
   'status': 1 if everything is fine, otherwise 0,
   'report': {
       token1: {'total_victims': victims(int), 'total_photos': photos(int), 'total_water_samples': water_samples(int),
       token2: ...} 
   }   // A dict containing all tokens in the simulator and your statistics,
   'message': '' if everything is fine, otherwise a string with the error
}
```

### Record a Simulation

You can record your simulation just typing ```-record True``` after the first command.

Example:

    ```python3 start_system.py <...> -record True <...>```

> <...> can be whatever simulation parameter (-sp, -ap, ect...).

All replays are recorded in the replays folder in the project root directory.

### Replay

To watch a replay, typing after in the terminal 

    ```python<Version> watch.py -match file_name.txt```

, where <Version> means the version of the Python Interpreter, and will be shown in ```http://127.0.0.1:8000```by default. You can define the port that will host the replay. Just typing

    ```python<Version> watch.py -match file_name.txt -port <Port>```

where ```<PORT>``` is the port chosen.