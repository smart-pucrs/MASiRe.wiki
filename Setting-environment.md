## Configuring the virtual environment

== Run the Disaster Simulator
After having the environment configured, you can run the simulation in a terminal at the root of this project directory, just type the following command in the terminal:

`python3 start_system.py <server-configuration-file>.json`

### PyCharm
To configure the project in pycharm:
- Click on the add settings button in the upper right corner of the IDE.
- Click Add Configuration '(+)'
- Click in python
- In Script path, choose the file 'start_system', located at the root of the project
- In Parameters, enter the minimum parameters to run the project, -conf '<configuratuon_file>', files/config.json default.
- Click in Apply and ok.

Now, just run the 'start_system' file

### Technologies

If you want to know more about the technologies used in this project, see the links below:

- [Flask](http://flask.pocoo.org/)
- [Flask-CORS](https://flask-cors.readthedocs.io/en/latest/)
- [PyJWT](https://pyjwt.readthedocs.io/en/latest/)
- [Eventlet](https://pypi.org/project/eventlet/)
- [Pyroutelib3](https://pypi.org/project/pyroutelib3/)
- [Requests](https://2.python-requests.org/en/master/)
- [Waitress](https://docs.pylonsproject.org/projects/waitress/en/stable/)