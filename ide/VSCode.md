If use are used to [VS Code](https://code.visualstudio.com/), we recommend some settings.

### ToC
- [Running the Code](#running)
- [Testing](#testing)
- [Debugging](#debugging)

---

<a name="running"/>

### Running the Code
To run the code using tasks, set the following in the _tasks.json_ file:

```json
    {
        "python.pythonPath": "venv/bin/python3.6",
        "command": "${config:python.pythonPath}",
        "args": [],
        "tasks":[
            {
                "label": "Engine",
                "args": [
                    "${workspaceRoot}/src/execution/simulation.py",
                    "${workspaceRoot}/config/default_config.json",
                    "<url>",
                    "<engine_port>",
                    "<api_port>",
                    "<should_log>",
                    "<should_load_events>",
                    "<should_write_events>",
                    "<secret>"
                ],
                "presentation": {
                    "echo": true,
                    "reveal": "always",
                    "focus": false,
                    "panel": "shared",
                    "showReuseMessage": true,
                    "clear": false
                }
            },
            {
                "label": "API",
                "args": [
                    "${workspaceRoot}/src/execution/api.py",
                    "<url>",
                    "<api_port>",
                    "<engine_port>",
                    "<monitor_port>",
                    "<step_time>",
                    "<connection_time>",
                    "<start_method>",
                    "<should_log>",
                    "<social_assets_timeout>",
                    "<secret>",
                    "<number_of_agents>"
                ],
                "presentation": {
                    "echo": true,
                    "reveal": "always",
                    "focus": false,
                    "panel": "shared",
                    "showReuseMessage": true,
                    "clear": false
                }
            },
            {
                "label": "MASiRe",
                "dependsOrder": "parallel",
                "dependsOn": ["API","Engine"]
            }
        ]
    }
```
<a name="testing"/>

### Testing

Our tests are configured to run using [pytest](https://docs.pytest.org/). At _settings.json_ insert the following:

```json
    {
        "python.pythonPath": "venv/bin/python3",
        "python.testing.pytestArgs": ["src/tests/unity"],
        "python.testing.unittestEnabled": false,
        "python.testing.nosetestsEnabled": false,
        "python.testing.pytestEnabled": true
    }
```
<a name="debugging"/>

### Debugging

At the _launch.json_ file paste this code:

```json
    {
        "python.pythonPath": "venv/bin/python3",
        "configurations":[
            {
                "name": "Simulation Engine",
                "type": "python",
                "request": "launch",
                "program": "${workspaceRoot}/src/execution/simulation.py",
                "args": [
                    "${workspaceRoot}/<config_file>.json",
                    "<url>",
                    "<engine_port>",
                    "<api_port>",
                    "<should_log>",
                    "<should_load_events>",
                    "<should_write_events>",
                    "<secret>"
                ],
                "console": "integratedTerminal"
            },
            {
                "name": "API",
                "type": "python",
                "request": "launch",
                "program": "${workspaceRoot}/src/execution/api.py",
                "args": [
                    "<url>",
                    "<api_port>",
                    "<engine_port>",
                    "<monitor_port>",
                    "<step_time>",
                    "<connection_time>",
                    "<start_method>",
                    "<should_log>",
                    "<social_assets_timeout>",
                    "<secret>",
                    "<number_of_agents>"
                ],
                "console": "externalTerminal"
            },
            {
                "name": "Monitor",
                "type": "python",
                "request": "launch",
                "program": "${workspaceRoot}/src/execution/monitor.py",
                "args": [
                    "<url>",
                    "<monitor_port>", 
                    "<api_port>", 
                    "<record_matches>", 
                    "${workspaceRoot}/<config_file>.json", 
                    "<secret>"
                ],
                "console": "externalTerminal"
            }     
        ],
        "compounds": [
            {
                "name": "MASiRe - Full",
                "configurations": ["Simulation Engine", "API", "Monitor"],
            }
        ]
    }
```
