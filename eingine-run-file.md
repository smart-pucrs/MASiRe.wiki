There are two kinds of parameters to the simulation, the essential ones and the customizable

#### Essential
This parameter is necessary to run the simulation and will not work without it.

- **Config file:** Referenced by the mark **'-conf'**, it is the location where the configuration file is located. The simulation needs the full path or the file needs to be in the root of the project, anyway else it will not work.
- **Python version:** Only necessary on systems with two Python versions installed (Note that every Linux based system comes with one version of Python already installed). Indicates if the version to be used is 2 or 3. The default value is '' and it uses the mark **'-pyv'** to be referenced

#### Customizable
These parameters are not necessary and will only edit the way the simulation behaves.

- **URL:** The base URL that the simulation is running. The default value is '127.0.0.1' and it uses the mark **'-url'** to be referenced.
- **Simulation port:** The port that the simulation will listen. The default value is '8910' and it uses the mark **'-sp'** to be referenced.
- **API port:** The port that the simulation will listen. The default value is '12345' and it uses the mark **'-ap'** to be referenced.
- **Global:** Indicates to the simulation that you want to install the dependencies on your global interpreter (the python that you see when you type 'python -V' in the terminal) and runs the simulation with your global interpreter. The default value is 'False' and it uses the mark **'g'** to be referenced.
- **Step time:** The time the simulation takes to start a new step(Note that too short times can cause errors due to processing time, 1 sec is the minimal recommended time). The default value is '30' and it uses the mark **'-step_t'** to be referenced.
- **Connection time:** The time the simulation will permit the agents to connect to it, after that the agents can no longer connect, just do actions. The default value is '60' and it uses the mark **'-first_t'** to be referenced.
- **Start method:** The simulation can be started after all connection are made or for pressing a button. The methods available are 'time' and 'button'. The default values is 'time' and it uses mark **'-mtd'** to be referenced.
- **Logs:** Set if the simulator will print all processes status during the simulation. The default values is 'true' and it uses mark **'-log'** to be referenced.
- **Monitor port:** The port where the monitor will works. The default values is '8000' and it uses mark **'-mp'** to be referenced.
- **Record simulation:** Use to record all matches of the simulation and save in a fie. The default values is 'false' and it uses mark **'-record'** to be referenced.
- **Social assets timeout:** Define a timeout for the social assets connect to the simulation. The default values is '5' and it uses mark **'-sa_timeout'** to be referenced.
- **Load simulation:** The simulator are able to load events from a file, useful to reuse the same map for different type of algorithms. The default values is 'false' and it uses mark **'-load_sim'** to be referenced. 
- **Write simulation:** As a complement to previous feature, the simulation can save all events generate in a match to be loaded in other instance. The default values is 'false' and it uses mark **'-write_sim'** to be referenced.
- **Secret:** This value will be used to authentication of HTTP request between the components of the simulator. The default values is '' and it uses mark **'-secret'** to be referenced.