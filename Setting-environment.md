## Configuring the virtual environment

### Terminal
To run from the terminal there is no need to extra configuration, just use the command below:

`python3 start_system.py <server-configuration-file>.json`

> Note that the 'server-configuration-file' is the path to the configuration file you will use to run the simulation, see [parameters info](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters) for more information

### PyCharm
To configure the project in PyCharm first you will need to open it in the IDE and then proceed with the following steps:
1. Click on the 'Add Configurations' button in the upper right corner of the IDE. It will pop a new window
2. Click on the plus button, '+', in the opened window. It will show a list of options.
3. Select 'Python' in the list
4. When you selected 'Python' it should have showed up some new input boxes and some more information. Locate the 'Script path' input box and type the **full** path to the file 'start_system.py', it can also be done using the explorer icon and navigating to the 'start_system' file.
5. Locate the 'Parameters' input box and type the essential parameters (see [parameters info](https://github.com/smart-pucrs/DisasterSimulator/wiki/Simulation-parameters) for more information)
6. Click in 'Apply' and 'Ok' in the lower right corner of the window.

The location where before was 'Add Configurations' should now be 'start_system'. If it is not, repeat the steps checking if anything was wrong during the procedure. If it is, then look to the right of it and you should see a green button similar to an arrow, click in it to run the simulation. The red squared button will stop it.

### Output explanation
First of all the simulation needs to create and configure an environment to run the Python script. Since it will always try to install the dependencies, the first time will show a lot of packages being installed if none were installed, the next time you run the simulation you should see a lot of messages saying that the requirement is already satisfied, it means that the dependency is installed in the interpreter that the simulation is using. None of the messages are errors, just messages that can be ignored.

After the environment is ready to use, the simulation will start both the servers, each one will prompt a message with its URL, it is not an error and can be ignored as well.
The outputs can be seen in both the terminal and in the PyCharm IDE terminal.

### Technologies

If you want to know more about the technologies used in this project, see the links below:

- [Flask](http://flask.pocoo.org/)
- [Flask-CORS](https://flask-cors.readthedocs.io/en/latest/)
- [Flask RESTful](https://flask-restful.readthedocs.io/en/latest/)
- [PyJWT](https://pyjwt.readthedocs.io/en/latest/)
- [Eventlet](https://pypi.org/project/eventlet/)
- [Pyroutelib3](https://pypi.org/project/pyroutelib3/)
- [Requests](https://2.python-requests.org/en/master/)
- [Waitress](https://docs.pylonsproject.org/projects/waitress/en/stable/)