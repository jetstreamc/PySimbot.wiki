## Simulation Log

You can see the messages in the command window while running an example. It shows the simulation logs. 
Logs message show the current status of the application and will be automatically saved to .txt file.

[[/images/logging.png|Screenshot of Logging]]

## Build your own logs

Since PySimbot used [Kivy](https://kivy.org) as the engine, Logging system is already provided by [Kivy's Logger](https://kivy.org/doc/stable/api-kivy.logger.html) module.

You can integrate the Kivy's module to the PySimbot by this code.

```python
from pysimbotlib.core import PySimbotApp, Robot
from kivy.logger import Logger
from kivy.config import Config

Config.set('kivy', 'log_level', 'info')

class ExplorationRobot(Robot):
    def update(self):
        Logger.info("Smell Angle: {0}".format(self.smell()))
        Logger.info("Distance: {0}".format(self.distance()))

if __name__ == '__main__':
    app = PySimbotApp(robot_cls=ExplorationRobot, enable_wasd_control=True)
    app.run()
```

To create your own logs, you can specify two tags: **log_level** and **user's tag**.

The above code provide the logs in which the **log_level** is `INFO`, and **user's tag** is `Smell` and `Distance`.

For more information on Logging, see [Kivy's Logger](https://kivy.org/doc/stable/api-kivy.logger.html)