# API
This section provides list and description of PySimbot objects.

- [Robot](#Robot)

## Robot

We design the robot class based on the concept of Object-Oriented Programming (OOP).
Robot is the class in the `pysimbotlib.core`. It defines the basic functions of the robot such as sensing the distances around, moving and turning.

The [Robot Class](/jetstreamc/PySimbot/blob/master/pysimbotlib/core/Robot.py) contains following properties and methods.

|     Property      |        Type       |                             Description                             |
|:------------------|:-----------------:|:--------------------------------------------------------------------|
| `color`           | Tuple[r,g,b,a]    | color of the robot                                                  |
| `eat_count`       | int               | number of foods that robot has eaten                                |
| `collision_count` | int               | number of collisions that the robot made                            |
| `just_eat`        | bool              | flag that would be True if the robot ate food in the last iteration |
| `stuck`           | bool              | flag that would be True when the robot is stuck to the wall         |

|     Method             | Return Type |                                    Description                                                      |
|:-----------------------|:-----------:|:----------------------------------------------------------------------------------------------------|
| `update()`             | None        | Update the robot state for each simbot's iteration                                                  |
| `set_color(r,g,b,a)`   | None        | Color the robot. The values of (r, g, b, a) are between 0 to 1. (a is optional, default to 1)       |
| `turn(degree)`         | None        | Turn the robot by the specifying degree (floating point number)                                     |
| `move(step)`           | None        | Move the robot forward by the specified step (integer number). The robot will not move if collides. |
| `distance()`           | Tuple[float,...,float]| Get the 8 sensor distances in pixels from the sensors around the robot side               |
| `smell(index)`         | float       | Get the turning angle to the food corresponding to the food index. (index is optional, default to 0)|
| `smell_nearest()`      | float       | Get the turning angle to the nearest food                                                           |

## Extending the Robot class

You can create your own Robot code by extends the `pysimbotlib.core.Robot` class. The `update()` method should be overridden and perform a robot logic.

```python
from pysimbotlib.core import PySimbotApp, Robot

class CircularRobot(Robot):
    def update(self):
        self.move(5)
        self.turn(15)
```

By passing your own class as a parameter of PySimbotApp constructor, the simulation will replace the default robot with your own robot.

```python
if __name__ == '__main__':
    app = PySimbotApp(robot_cls=CircularRobot)
    app.run()
```

By combining all code segments. You can create a new script file, and name it as main.py

```python
from pysimbotlib.core import PySimbotApp, Robot

class CircularRobot(Robot):
    def update(self):
        self.move(5)
        self.turn(15)

if __name__ == '__main__':
    app = PySimbotApp(robot_cls=CircularRobot)
    app.run()
```

Then, in the command window, run the command

```shell
python main.py
```