Simulation of the PySimbot mimics the movement of the mobile robot that pretends to reach the food (or objective) with the given set of sensors and possible movements in the given environment. The robot is bounded by the wall and cannot move pass through the obstacles.

[[/images/simbot1.png|Screenshot]]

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

## Control the robot manually

By default, you cannot manually control a robot. However, you can enable the WASD keys for the testing purpose.
- W - move the robot 5 pixels forward.
- A - left turn the robot 5 degrees around its center.
- S - move the robot 5 pixels backward.
- D - right turn the robot 5 degrees around its center.

To enable WASD control, pass the `enable_wasd_control=True` argument to the PySimbotApp constructor. You can try it by running this code.

```python
from pysimbotlib.core import PySimbotApp

if __name__ == '__main__':
    app = PySimbotApp(enable_wasd_control=True)
    app.run()
```

## Defining the maximum simulation tick

`max_tick` is the maximum number of frames for a simulation. To define the `max_tick` option, you can pass `max_tick` argument to a PySimbotApp constructor as same as passing the `enable_wasd_control`. The code below sets the `max_tick` to 1000 iterations. After 1000 iterations, the simulation will terminate. This code also create own [[Robot]] class called RandomWalkRobot, make it to have the random movement, and use it in the simulation.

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
    app = PySimbotApp(robot_clas=RandomWalkRobot, max_tick=1000)
    app.run()
```

## Simulation options

You can configure the PySimbotApp in several ways by passing the parameters to the PySimbotApp's constructor.

|  parameter                   |Type               |  description                                                                            |
|:-----------------------------|-------------------|:----------------------------------------------------------------------------------------|
| `robot_cls`                  | Robot-based Class | Class of the robot for initializing all robots in the simulation                        |
| `num_robots`                 | int               | Number of robots created in the simulation                                              |
| `num_objectives`             | int               | Number of foods created in the simuation (index of food start at 0)                     |
| `robot_default_start_pos`    | Tuple[int,int]    | Starting position of the robot in XY pixels unit.                                       |
| `obj_default_start_pos`      | Tuple[int,int]    | Starting position of the food in XY pixels unit.                                        |
| `interval`                   | float             | Minimum time interval in seconds between each frame of simulation                       |
| `max_tick`                   | int               | Maximum number of frame for a simulation                                                |
| `map`                        | str               | Map name as defined in pysimbotlib/maps folder. Default value is 'default'              |
| `theme`                      | str               | Theme as defined pysimbotlib/themes folder. Default value is 'default'                  |
| `customfn_create_robots`     | function          | Function that returns a list of robots. PySimbotApp will override the robots initialization process by this function  |
| `simulation_forever`         | bool              | Enable/Disable simulation in the infinite loop. If `True`, you can test your robots multiple times or you can try algorithm that based on the iterative improvement. |
| `customfn_before_simulation` | function          | Task to runs before each simulation. You can do things such as managing map, or writing a log file. |
| `customfn_after_simulation`  | function          | Task to runs after each simulation. You can do things such as writing a log file.       |
| `enable_wasd_control`        | bool              | Enable/Disable the WASD control using keyboard.                                         |
| `food_move_after_eat`        | bool              | Enable/Disable changing position of food after the robot eat.                           |
| `save_wasd_history`          | bool              | Enable/Disable the WASD history. In each simulation, the values of `distance()`, `smell()`, `move` and `turn` when user control the robots would be recorded to file. |
| `robot_see_each_other`       | bool              | Enable/Disable the robot to see the other robots. This also related to distance calculation and robot-to-robot collision. |

To see how each option works, the fast way is to try the examples. See more in the [[Examples]] page.