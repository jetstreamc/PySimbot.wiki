> The purpose of this example is for creating your own Robot class and override the robot's logic to reach the objective.

By running this example, the default simulation will be shown up with the robots of your implementations. The robots will move based on your logic.

By default, the robot will not have the logic of moving to the objective. You have to extend the Robot Class and override the `update(self)` method to implement your robot's logic.

To do this, you can follow the below code.

```python
from pysimbotlib.core import PySimbotApp, Robot

class MyRobot(Robot):
    def update(self):
        distance = self.distance()
        if distance[0] < 10 or distance[1] < 10 or distance[-1] < 10:
            self.turn(-30)

        angle = self.smell()
        if angle < 0:
            self.turn(-2)
        elif angle > 0:
            self.turn(2)

        self.move(1)
```

MyRobot is the class that extends from `pysimbotlib.core.Robot` class. The logic of movement is wrapped in the `update(self)` method. The sensor values are retrieved by the instance's methods: `self.distance()` and `self.smell()`. The robot then checks for three distance sensors at front, front-right, and front-left of the robot as well as the smell sensor. The robot actions such as `turn()` and `move()` are performed based on these sensor values.

Based on MyRobot class, PySimbot can create the robot by your robot class. To do this, pass the MyRobot class to the PySimbotApp constructor.

```python
if __name__ == '__main__':
    app = PySimbotApp(robot_cls=MyRobot)
    app.run()
```

Combining all the code fragments, you will get

```python
from pysimbotlib.core import PySimbotApp, Robot

class MyRobot(Robot):
    def update(self):
        distance = self.distance()
        if distance[0] < 10 or distance[1] < 10 or distance[-1] < 10:
            self.turn(-30)

        angle = self.smell()
        if angle < 0:
            self.turn(-2)
        elif angle > 0:
            self.turn(2)

        self.move(1)

if __name__ == '__main__':
    app = PySimbotApp(robot_cls=MyRobot)
    app.run()
```

You may save & run the given code and see the result. In case that you save as `main.py`, you can run by enter the command

```shell
python main.py
```

There are many examples that extend the Robot class such as example 
[2](/jetstreamc/PySimbot/blob/master/example2_sensors.py), 
[3](/jetstreamc/PySimbot/blob/master/example3_randomwalk_robot.py), 
[4](/jetstreamc/PySimbot/blob/master/example4_custom_create_robots.py), 
[5](/jetstreamc/PySimbot/blob/master/example5_multiple_simulation.py), 
[6](/jetstreamc/PySimbot/blob/master/example6_multiple_simulation_advanced.py), 
[10](/jetstreamc/PySimbot/blob/master/example10_robot_see_each_other.py), 
[11](/jetstreamc/PySimbot/blob/master/example11_multiple_objectives.py), 
and [12](/jetstreamc/PySimbot/blob/master/example12_wasd_collision_avoidance_robot.py). 
If you want to run the example 3, you can enter the command
```
python example3_randomwalk_robot.py
```
