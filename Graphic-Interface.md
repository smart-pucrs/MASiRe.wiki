## Topics

- [**RESTful**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#restful)
- [**Interface**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#interface)
- [**Record a Simulation**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#record-simulation)
- [**Replay**](https://github.com/smart-pucrs/DisasterSimulator/wiki/Graphic-Interface#replay)

### RESTful

The graphic interface is a RESTful application. The API use the POST request to save simulation data into the monitor, and the the html/javascript, hosted by flask, make the GET request to show the data in browser.

### Interface

The interface provide actions as: change speed between steps, show information from some entity, change matches and show the simulation parameters.

![Graphic Interface](https://github.com/smart-pucrs/DisasterSimulator/blob/master/docs/gui.png)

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