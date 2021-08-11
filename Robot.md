## Robot in PySimbot

In PySimbot, Robot is displayed by the circle as shown in the below image. The stripe in the circle indicates the front side of the robot.

[[/images/robot.png|Robot Image]]

## Sensors
Two kinds of robot sensors are defined.

* **8 distance sensors**
    
    Measuring the distance from the edge of the robot to the obstacle and wall. The sensor are located around the robots in 8 directions (+45 degrees for every sensor starting from the robot front edge). These sensors has operational length of 100 pixels. If there is no obstacle and wall in the operation  range, the sensors will return 100.

* **1 smell sensor**

    Measuring the angle in degree (-180 to 180) from the robot center position to the specified food. If the food is on the left of robot the angle will be negative. If the food is on the right of the robot the angle will be positive.

## Movements
Two operations allowed for changing the robot position and turning angle.

* **turn( `degree` )** 

    To turn the robot around its center for `degree` degree. The negative degree means turn left. On the other hand, the positive degree means turn right.

* **move( `step` )** 

    To go forward or backward for `step` pixels. Use positive value to go forward and negative value to go backward.

## Robot Class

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