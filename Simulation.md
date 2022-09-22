Simulation of the PySimbot is to experiment the robot navigation script. The robot will be moved according to your Python code. You can see how the robot moves in PySimbot window.

[[/images/simbot1.png| height=400px]]

## Start the simulation

To start the simulation, create the script file and named it as main.py

```python

from pysimbotlib.core import PySimbotApp

if __name__ == '__main__':
    app = PySimbotApp()
    app.run()
```

In command window, run the command

```shell
python main.py
```

After running the command above, the simulation window will be shown. It is created by the PySimbot's default configuration. When the simulation starts, the timer on the right panel will start counting. However, robot stays still because its PySimbot default Robot which has no command.

# Configure the simulation

PySimbot allows customization of many experiments. You can configure the class of Robot to run in the simulation, the maximum number of time in simulation, robot start position, and so much more.

## Defining robot class and the maximum simulation tick

`robot_cls` is the Python class that defines your robot.

`max_tick` is the maximum number of time steps for a simulation. 

To define these options, you can pass arguments to a PySimbotApp constructor as same as passing the `enable_wasd_control` in the first example. 
The code below create own [[Robot]] class called `RandomWalkRobot`, make it to have the random movement and sets the `max_tick` to 1000 iterations. Thus, `RandomWalkRobot` will run in simulation for 1000 iterations, then the simulation will terminate.

The RandomWalkRobot implements `update(self)`. It is the method that overrides the ability of the default Robot. This method will be run every time the simulation timer is ticked.

```python
from pysimbotlib.core import PySimbotApp, Robot
import random

class RandomWalkRobot(Robot):
    def update(self):
        r = random.randint(0, 3)
        self.move(5)
        if r == 1:
            self.turn(15)
        elif r == 2:
            self.turn(-15)

if __name__ == '__main__':
    app = PySimbotApp(robot_cls=RandomWalkRobot, max_tick=1000)
    app.run()
```

For the full list of simulation option, see [[API]]