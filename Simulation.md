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