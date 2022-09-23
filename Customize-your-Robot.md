You can create your own robot by Python code, customize it, and configure to use it in a simulation.

## Extending the Robot class

You can create your own Robot code by extends the `pysimbotlib.core.Robot` class. The `update()` method should be overridden and perform a robot logic.

```python
from pysimbotlib.core import PySimbotApp, Robot

class CircularRobot(Robot):
    def update(self):
        self.move(5)
        self.turn(15)
```

## Run simulation with your class

By passing your robot class as a parameter of PySimbotApp constructor, the simulation will replace the default robot with your own robot.

```python
if __name__ == '__main__':
    app = PySimbotApp(robot_cls=CircularRobot)
    app.run()
```

## Put them together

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