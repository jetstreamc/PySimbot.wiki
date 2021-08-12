## Example 1: WASD Robot

Manually control the robot by WASD keys. To try this example, run this command

```shell
python example1_wasd_robot.py
```
By running this example, the PySimbot will create the Simulation which contains the robot, food, and obstacles. The robot, by default, will have no moving logic. However, this example allows the WASD control to show the robot movements which are `move(5)`, `move(-5)`, `turn(5)`,  and `turn(-5)`.

The key point of this example is to pass the `enable_wasd_control=True` to the PySimbotApp constructor to enable this function.

```python
app = PySimbotApp(enable_wasd_control=True)
```

The purpose of this example is for testing the PySimbot environment and understanding how can the robot moves in the environment.

> Full code of this example is available at [example1_wasd_robot.py](../../blob/master/example1_wasd_robot.py)