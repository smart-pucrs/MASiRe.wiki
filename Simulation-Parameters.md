### There are two kinds of parameters to the simulation, the excential ones and the customizable

#### Excentials
This parameter is necessary to run the simulation and will not work without it.
- Config file: Passed by the mark '-conf', it is the location where the configuration file is located. The simulation needs the full path or the file needs to be in the root of the project, anyway else it will **not** work.
- Python version: Only necessary on systems with two Python versions installed (Note that every Linux based system comes with one version of Python already installed). Indicates if the version to be used is 2 or 3. The default value is '' and it uses the mark '-pyv' to be referenced

#### Customizable
These parameters are not necessary and will only edit the way the simulation behaves.
- Url: The base url that the simulation is running. The default value is '127.0.0.1' and it uses the mark '-url' to be referenced
- Simulation port: The port that the simulation will listen. The default value is '8910' and it uses the mark '-sp' to be referenced
- API port: The port that the simulation will listen. The default value is '12345' and it uses the mark '-ap' to be referenced
- Global: Indicate to the simulation that you want to install the dependencies on your global interperter (aka the python that you see when you type 'python -V' in the terminal) and runs the simulation with your global interpreter. The default value is 'False' and it uses the mark 'g' to be referenced
- Step time: The time the simulation takes to start a new step(Note that too short times can cause errors due to processing time, 1sec is the minimal recomended time). The default value is '30' and it uses the mark '-step_t' to be referenced
- Connection time: The time the simulation will permit the agents to connect to it, after then the agents can no longer connect, just do actions. The default value is '60' and it uses the mark '-first_t' to be referenced