### Setting up your development environment

One of the first challenges is getting everything properly set up for development. The first thing you’ll need to install is the Arduino IDE [[here]](https://www.arduino.cc/en/Main/Software)

Once you have the IDE set up, the next step is to add the Espressif ESP32 core.
The instructions are in the Github repo [[here]](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/mac.md), and they work as documented. Make absolutely certain you get the latest Arduino core for the ESP32! Older versions have a bug in the implementation of micros() that will cause the LMIC library (which we’ll cover later) to stop working. Without getting into all the details, with an older version of the core the value returned by micros() will reset to zero periodically, and this causes the LMIC library to schedule actions for a time that is never reached.