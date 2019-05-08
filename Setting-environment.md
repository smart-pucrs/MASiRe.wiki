## Configuring the virtual environment
### Pre steps

To set up the virtual environment of this project the python interpreter must be at version 3.6 (or later). The download can be found on [Python Interpreter](https://www.python.org/downloads/release/python-367/).

To set up the python interpreter on your machine see [Python SetUp](https://docs.python.org/3/using/windows.html).

Verify if you have the 'pip' installed typing on the terminal

<b>`pip --version`</b>

If installed, the current version of pip was shown and you can proceed with the environment configuration, if not you can download and install 
pip through this link [Pip Installation](https://pip.pypa.io/en/stable/installing/)

### Setting up a virtual environment

Setting up a venv is a lot straightforward, all we need to do is run a few commands at a terminal console.

We need to go to the project folder.

<b>`cd <PROJECT DIRECTORY>`</b> 

Then we create a folder named "venv".

<b> `mkdir venv` </b>

Now we setup a virtual environment with this command.

<b> `python3 -m venv venv` </b>

And activate it.

<b> `source venv/bin/activate` </b>

After running this command you will see in the terminal that at the start of the line is a (venv), this mean that all you run from now will be applied only into this virtual environment

### PyCharm

If the virtual environment was not already set by the IDE, you must configure it to run the project.
- Opening the IDE you can use the shortcut `ctrl + alt + s` to open the project settings
- Once popped up on the screen, open the `Project: Desastres` tab
- Select `Project Interpreter`
- On the right side of the path to the current virtual environment or the '' field, click on the engine and Add...
- Select the `Existing environment` radio button
- On the right side of "" or the old path of the environment, select the ... button and chose the path to the interpreter

Tip: The interpreter probably is inside the `.virtualenvs` folder created on your user profile

### Technologies

If you want to know more about the technologies used in this project, see the links below:

- [Flask](http://flask.pocoo.org/)
- [Flask-CORS](https://flask-cors.readthedocs.io/en/latest/)
- [PyJWT](https://pyjwt.readthedocs.io/en/latest/)
- [Eventlet](https://pypi.org/project/eventlet/)
- [Pyroutelib3](https://pypi.org/project/pyroutelib3/)
- [Requests](https://2.python-requests.org/en/master/)
- [Waitress](https://docs.pylonsproject.org/projects/waitress/en/stable/)