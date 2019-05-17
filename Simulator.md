## How the simulation works

First of all, the simulation need to be initialized. The configuration file is passed to the World object in the Simulation to process.
The World take the file information's e create the events based on the file.
Now, World have a list with all events that will occur during the simulation.

After this, the simulation will wait for process the step, controlled by the API.

When API send the jobs to process, the Simulator take every action and handle one by one, put every result in a list of actions results, formatting to json file and send back to the API.

## Events