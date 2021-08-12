## Simulation Log

While running the example such as [example2_sensors.py](/jetstreamc/PySimbot/blob/master/example2_sensors.py), you can see the messages in the command window. It shows the simulation logs.

[[/images/logging.png|Screenshot of Logging]]

Log messages will show the current status of the PySimbotApp and it will automatically save to .txt file.

## Create your own message logs

Since PySimbot is made on top of [Kivy](https://kivy.org) engine, Logging system is already provided by [Kivy's Logger](https://kivy.org/doc/stable/api-kivy.logger.html) module.

You can integrate the Kivy's module to the PySimbot by the below code. It is the manually-controlled robot that reports the sensors values to Logger.

```python
from pysimbotlib.core import PySimbotApp, Robot
from kivy.logger import Logger
from kivy.config import Config

Config.set('kivy', 'log_level', 'info')

class ExplorerRobot(Robot):
    def update(self):
        Logger.info("Smell Angle: {0}".format(self.smell()))
        Logger.info("Distance: {0}".format(self.distance()))

if __name__ == '__main__':
    app = PySimbotApp(robot_cls=ExplorerRobot, enable_wasd_control=True)
    app.run()
```

In the above code, the `Logger.info()` command generates the message with the `INFO` log_level. 

The above code will provide two **user's tag** which are `Smell` and `Distance`.

Note that. The message that is passed to the function contains the comma ( : ) sign to separate the user's tag and message.

> Both user's tag and message are passed to the Logger function by using comma ( : ) sign to indicate the ends of the user's tag.

## More on Logging

You may configure the [Kivy's Config](https://kivy.org/doc/stable/api-kivy.config.html) to enable/disable the log, control the minimum log level, set the log file path, or the maximum messages in the log file.

For more information on Logging, see [Kivy's Logger](https://kivy.org/doc/stable/api-kivy.logger.html) module.