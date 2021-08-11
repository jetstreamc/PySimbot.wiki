# PySimbot

PySimbot is a software for simple robot simulation. In the simulation map, robots with a set of sensors and movements try to reach the food. PySimbot let you program the robot logic and take the food as much as possible.

## Installation

- Python3: The supported versions currently are [3.6-3.9](https://www.python.org/downloads/)
- (Optional) Virtualenv: To create the isolated Python environments. See more on [Virtualenv](https://virtualenv.pypa.io/en/latest/)
- Pip: The package installer for Python.
- Libraries, use the program such as cmd, powershell, or terminal. The command will be based on your OS.
- for Windows, `pip install -r requirements_windows.txt`
- for MacOS, `pip3 install -r requirements_macos.txt`
- for Linux, `pip3 install -r requirements_linux.txt`

## Getting Start

- Run an example code to understand how PySimbot works. There are many example codes for different use cases.

```Shell
python example1_wasd_robot.py
python example2_sensors.py
python example3_randomwalk_robot.py
...
```

- You can see the messages in the command window while running an example. It shows the simulation logs.
- The coding logic of the simulation is wrapped in the library. You mostly do nothing on handling the UI and physics of the simulation.
- Keep focusing on the robot logic.